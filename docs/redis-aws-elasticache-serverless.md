# AWS ElastiCache Serverless 与本系统的兼容性

应用要上 AWS，选了 ElastiCache Serverless（Valkey 9.0）。本文核实流传的结论，逐条对照 AWS 官方文档和 Spring Session 源码行为，评估对本系统部署侧的实际影响。相关用法背景见 [redis-usage.md](redis-usage.md)。

## 结论核实

流传的说法逐条对官方文档（[Supported commands](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SupportedCommands.html)、[Serverless 配置固定值](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/RedisConfiguration.html)）：

| 说法 | 判定 | 依据 |
|---|---|---|
| 固定为集群模式 | 对 | serverless 参数 `cluster-enabled yes` 固定，所有 slot 对客户端呈现为单个虚拟节点 |
| 必须开 TLS | 对 | serverless 强制 TLS（公共端点还要求 TLS 1.3 + IAM 认证） |
| 用户名加密码登录 | 对 | 用 ACL/RBAC 用户（用户名 + access token），不支持旧式 requirepass |
| 一个地址，6379 读写、6380 只读 | 对 | 官方参数表：Primary 6379 / Read 6380，6380 需 READONLY 且最终一致 |
| 填 `spring.data.redis.cluster.nodes` | 对但要补 | 见下方"连接配置"，还要 username、password、TLS |
| 不支持 CONFIG | 对，且范围更大 | `config` 在**所有** ElastiCache（含节点型）都禁；serverless 连参数组都没有，引擎参数全部固定 |
| 不支持 KEYS | 对 | serverless 禁用清单里有 `keys`；但 **SCAN 支持**，这条没提是遗漏 |
| 不支持 PSUBSCRIBE | 对 | serverless 禁用清单：`psubscribe`/`punsubscribe`；节点型不受限 |
| 不支持 keyspace 通知 | 对 | `notify-keyspace-events` 固定为空字符串，文档原话"Keyspace events are currently not supported on serverless caches" |
| 普通 SUBSCRIBE 可以用 | 对 | `SUBSCRIBE`/`PUBLISH` 都在支持列表；serverless 内部把它转发为 sharded pub/sub，对客户端透明 |
| 依赖过期事件要改代码或换节点型 | 对 | 两条路都能走通，见下 |

补两条说法没提、但影响判断的：

- **Lua 支持但必须带 key**：EVAL/EVALSHA 可用，但脚本调用必须声明至少一个 key，零 key 直接报错。Redisson 的 RLock/RIdGenerator 都带 key，不受影响。
- **OBJECT、CLIENT KILL、SLOWLOG、MEMORY、MONITOR 等也在 serverless 禁用清单**，排障手段变少。

## 对本系统的影响

按 redis-usage.md 的七类用法逐条过。

### 阻断点：Spring Session indexed（用法 1）

这是唯一的硬阻断。`spring.session.data.redis.repository-type=indexed` 在 Spring Session 4（本项目 Spring Boot 4.1.2）会做三件事，两件在 serverless 上失败：

1. 启动时执行 `CONFIG SET notify-keyspace-events Egx` → CONFIG 被禁，报错。解法：配 `spring.session.data.redis.configure-action=none`（或暴露 `ConfigureRedisAction.NO_OP` bean）跳过。
2. 注册 PSUBSCRIBE 订阅 `__keyevent@*__:expired` / `__keyevent@*__:del` → serverless 直接拒绝，`ERR unknown command 'psubscribe'`。**没有开关可关**，这是 spring-data-redis #2815、#3075 里 Spring 团队给出的口径：indexed 与 serverless 不兼容。
3. 过期会话的兜底清理 cron（默认每分钟扫 expirations ZSet）不依赖通知，仍能删过期会话。

失去过期事件后 `SessionDestroyedEvent` 不再发布——本系统没有监听这个事件的代码，功能上无损。`kickOutUser`（改密码踢人、禁用踢人共五处调用）走 `findByPrincipalName`，靠的是 principalName 索引数据不是事件，仍然可用。但代价是日志持续刷 psubscribe 错误，且官方口径为不支持组合，后面版本行为没有兼容承诺。

三条出路：

| 路线 | 改动 | 代价 |
|---|---|---|
| A. 降级到非 indexed 会话仓库 | 配置改一行 | 失去 `findByPrincipalName`，五处 `kickOutUser` 要自己维护 userId→sessionId 映射（Redis SET + 随 session 写入/删除），代码改动中等 |
| B. 换节点型 ElastiCache 集群 | 零代码 | 参数组里把 `notify-keyspace-events` 设为 `EA`，PSUBSCRIBE 可用，indexed 原样跑；注意 CONFIG 依然被禁，NO_OP bean 仍需要 |
| C. 保持 serverless + 忍错误日志 | 配置 `configure-action=none` | 事件全无，接受不支持状态，靠 cleanup cron 兜底 |

### 完好可用：其余六类用法

- **Spring Cache 注解缓存**（用法 2）：GET/SET/DEL + TTL，全部支持。
- **Pub/Sub 广播**（用法 3）：本项目自建框架用的是 `ChannelTopic` + 普通 SUBSCRIBE，恰好不踩 PSUBSCRIBE 的坑；PUBLISH/SUBSCRIBE serverless 支持。
- **Redisson**（用法 4）：RLock 的 Lua 脚本带 key，满足"至少一个 key"要求；集群模式 Redisson 原生支持。有一点没验证：Redisson 某些路径会调 `OBJECT`/`CLIENT` 类命令（都在 serverless 禁用清单），上之前要在测试环境跑一遍同步锁和 ID 生成。
- **流水号 INCR**（用法 5）、**TTL 短值**（用法 6，含 SET NX 的 `setIfAbsent`，单键操作集群安全）、**ZSet 收件箱**（用法 7）：全部支持。
- **SCAN**：本系统所有批量删除都是 SCAN 不是 KEYS，运气好，直接可用。注意 AWS 明确警告 serverless 上重 SCAN 会拖慢扩缩容；本系统的 scan 都是夜间任务、count 1000，可接受。

### 连接配置

从 host/port 切到集群模式，四个键都要动：

```properties
spring.data.redis.cluster.nodes=<serverless-endpoint>:6379
spring.data.redis.username=<rbac-user>
spring.data.redis.password=<access-token>
spring.data.redis.ssl.enabled=true
```

Redisson starter 是否正确读到 `cluster.nodes` 并切到 ClusterServersConfig，需要实际验证（版本组合是 redisson-starter 4.8.0 + Boot 4.1.2）。

### 运维差异

- **淘汰策略固定 `volatile-lru`**：与本项目自建 redis.conf 的选择一致，行为不变；永久密钥 key（`rsa:key`、`cordys:security:session-token-key`）不会被淘汰。
- **无参数组、无 CONFIG**：`maxmemory`、慢日志、客户端缓冲区都看不了也调不了，排障只能靠 CloudWatch 指标（EngineCPUUtilization、ECPUs、ThrottleRate）。
- **容量按 ECPU 计费**：夜间全量 SCAN 会烧 ECPU，SessionJob 和流水号清理任务的执行频率值得观察。
- **6380 只读口**：本系统用不上，无需处理。
- **测试环境不受影响**：embedded-redis 起的是单机 Redis，与部署侧选型无关。

### 手动管理与排障入口

ElastiCache 不可公网访问，手动看数据、排查 key 走 SSH/SSM 隧道进 VPC。

SSM 端口转发（推荐，免堡垒机、操作进 CloudTrail）：

```bash
# EC2（应用所在 VPC 内装了 ssm-agent 的机器）
aws ssm start-session \
  --target i-xxxx \
  --document-name AWS-PortForwardingConfiguration \
  --parameters '{"portNumber":["6379"],"localPortNumber":["6379"]}'

# 本地另开终端
redis-cli --tls -h 127.0.0.1 -p 6379 --user <rbac-user> -a <token>
```

应用在 Fargate 上就用 ECS Exec，target 换成 `ecs:<集群>_<任务>_<容器>`，转发方式相同。

图形界面：RedisInsight 容器跑在 VPC 内（EC2 或 Fargate 小任务），通过同一条隧道访问它的 web 端口；支持 TLS + ACL 用户登录，可看 key、内存分布、慢查询。多人长期使用再考虑 Client VPN。

两个注意点：手动管理认证选 RBAC 用户而不是 IAM auth（IAM token 15 分钟过期，CLI 里没法用）；TLS 证书校验报错时 redis-cli 加 `--cacert`，RedisInsight 里上传 CA 证书。

## 建议

默认走 **B（节点型集群）**：本系统对 indexed 会话 + PSUBSCRIBE + principalName 踢人有三处真实依赖，serverless 每条路都要动代码或接受不支持状态，而节点型集群只需参数组一行配置。Serverless 的收益（免容量规划、按量计费）对会话这种常驻负载并不明显，放弃它换来的改动不值得——除非后续把会话仓库降级（路线 A）的改造本来就在计划内。

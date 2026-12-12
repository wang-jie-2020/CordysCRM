# Redis 用法与 AWS ElastiCache 选型回顾

本文是决策汇总：系统现在怎么用 Redis，AWS Serverless Redis 有什么特性，这些特性落在当前用法上有哪些影响、怎么取舍。证据和逐条核实过程在两份支撑文档里：

- [redis-usage.md](redis-usage.md)：七类用法的代码位置和配置项盘点。
- [redis-aws-elasticache-serverless.md](redis-aws-elasticache-serverless.md)：AWS 官方文档逐条核实，含 Spring Session 源码行为分析。

## 当前系统的 Redis 用法

后端共七类用法，统一走 StringRedisTemplate，异常吞掉记日志，不阻断主流程。

| 模式 | 承载的业务 | 关键结构 |
|---|---|---|
| Spring Session（indexed） | 登录态，多节点共享，重启不丢 | principalName 索引支撑按用户踢人（五处调用）；SessionJob 夜间清理孤儿会话 |
| Spring Cache 注解 | 表单、字段、部门树、license 缓存 | TTL 1 小时，@CachePut 与 @CacheEvict 成对出现 |
| Pub/Sub 广播 | SSE 站内通知、停止导出线程 | 自建轻量框架，普通 ChannelTopic + SUBSCRIBE |
| Redisson | 组织架构同步互斥锁、分布式 ID | RLock + RIdGenerator，全默认配置 |
| INCR 流水号 | 业务单据编号 | 按年/月/日周期取号，定时任务清理过期周期 |
| 带 TTL 的短值 | 邮箱验证码、临时附件归属、同步状态、会话密钥、通知已读标记 | set(key, value, ttl)，会话密钥 key 永久 |
| ZSet 收件箱 | 每用户的站内通知 | member 为通知 id，score 为时间戳，超 5 条裁剪 |

两条约定影响后面的判断：批量删除一律 SCAN 不用 KEYS；除 Pub/Sub 外全是单键操作，集群模式天然安全。

## AWS ElastiCache Serverless 的特性

ElastiCache Serverless（Valkey 9.0）是一组固定配置，无参数组、无 CONFIG，引擎参数全部不可调。

强制项：集群模式、TLS、ACL 用户名 + access token 登录、单地址双端口（6379 读写，6380 只读）。

禁用清单里与本系统相关的：

| 禁用项 | 影响 |
|---|---|
| CONFIG | 所有 ElastiCache（含节点型）都禁；Spring Session 启动时 CONFIG SET 会失败 |
| KEYS | SCAN 仍可用，本系统不受影响 |
| PSUBSCRIBE | Spring Session indexed 依赖它订阅过期事件，无开关可关 |
| keyspace 通知 | notify-keyspace-events 固定为空，官方文档明说 serverless 不支持 |
| OBJECT / CLIENT KILL / SLOWLOG / MEMORY 等 | 排障手段变少，只能靠 CloudWatch 指标 |

可用项：普通 SUBSCRIBE/PUBLISH（内部转 sharded pub/sub，客户端透明）、EVAL/EVALSHA（必须声明至少一个 key）、单键读写、SCAN。计费按 ECPU，夜间重 SCAN 会推高费用。

## 影响：七类用法逐条落点

七类用法里六类原样可用。这些用法全是单键操作（注解缓存、INCR、TTL 短值、ZSet），Pub/Sub 用的恰好是普通 ChannelTopic 不踩 PSUBSCRIBE，Redisson 的 Lua 脚本带 key 满足要求，SCAN 全部来自夜间任务且 count 1000，量级可接受。

唯一的硬阻断是 indexed 会话。它在启动和运行期做三件事：CONFIG SET（被禁，可用 `configure-action=none` 跳过）、PSUBSCRIBE 过期事件（serverless 直接拒绝，无开关）、过期会话兜底清理 cron（不依赖通知，仍可用）。失去过期事件后功能上无损，本系统没有监听 SessionDestroyedEvent 的代码，踢人走 principalName 索引数据；但代价是错误日志持续刷，且 indexed + serverless 这个组合处于官方口径的"不支持"状态。

## 取舍

会话仓库怎么落地有三条路。

| 路线 | 改动 | 代价 |
|---|---|---|
| A. serverless + 会话降级为非 indexed | 配置一行 | 失去 findByPrincipalName，五处踢人要自己维护 userId→sessionId 映射，代码改动中等 |
| B. 换节点型 ElastiCache 集群 | 参数组一行 `notify-keyspace-events=EA` | 零代码，indexed 原样跑；CONFIG 依然被禁，仍需 configure-action=none |
| C. serverless + 忍 psubscribe 错误日志 | configure-action=none | 接受不支持状态，靠 cleanup cron 兜底 |

建议走 B。会话是常驻负载，serverless 按 ECPU 计费的弹性收益对它不明显；B 只花参数组一行配置，就保住 indexed 会话、按用户踢人和 Pub/Sub 的全部现状。A 的会话改造值得做的前提是它本来就在计划内，否则不值得为 serverless 单独付这笔代码成本。

走 B 的实际改动收敛为三处：连接配置四件套（cluster.nodes、username、password、ssl.enabled）、`spring.session.data.redis.configure-action=none`、测试环境验证 Redisson starter 在集群模式下的自动配置（redisson-starter 4.8.0 + Boot 4.1.2 组合未验证）。

若最终坚持 serverless（A 或 C），功能层面没有要舍弃的，代价集中在会话路线的选定上；无论哪条路，Redisson 集群验证和连接四件套都逃不掉。

顺带清理两项，与 AWS 无关：`spring.redis.redisson.file` 这个注释状态的预留配置口删掉；`spring.session.timeout` 的双值不一致（jar 内 43200s / 部署 30d）借迁移统一。

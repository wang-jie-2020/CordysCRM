# Redis 用法

后端对 Redis 的使用分七类模式，本文按模式整理实际用法、代码位置和对应的配置项，不罗列引用点。

## 1. HTTP 会话存储（Spring Session）

依赖 `spring-boot-starter-session-data-redis`，配置 `spring.session.data.redis.repository-type=indexed`，使用 `RedisIndexedSessionRepository` 把会话存到 Redis，支撑多节点共享和重启后不丢登录态。会话超时 `spring.session.timeout=43200s`（部署配置里覆盖为 `30d`，两个值不一致，以外部配置为准）。

indexed 模式相比默认的 `RedisSessionRepository` 会额外维护按索引查找的辅助结构：`principalName` 索引让 `SessionUtils.kickOutUser` 能用 `findByPrincipalName(username)` 找到某用户的所有会话并踢人；会话过期事件监听也让踢人能清理干净。代价是每个会话多占一批 key。

代码把用户对象存进 session（`sessionAttr:user`），同时把 userId 写到 `PRINCIPAL_NAME_INDEX_NAME` 作为索引。`SessionJob` 每晚定时 scan `spring:session:sessions:*`，删除没绑定用户的孤儿会话，并兜底处理 Redisson 建的会话过期时间为 -1 的情况（手动续 30 秒）。

- 代码位置：`SessionUtils`、`SessionJob`

## 2. Spring Cache 注解缓存

配置 `spring.cache.type=redis`，`RedisConfig` 中定义全局 `RedisCacheManager`：TTL 1 小时，key 用 `StringRedisSerializer`，value 用 `GenericJacksonJsonRedisSerializer`（保留 Jackson2 兼容格式，便于兼容已有 Redis 数据），禁缓存 null。

用法是标准注解，key 统一 `orgId:formKey` 这类业务键：

- `@Cacheable`：`field_cache`、`sub_fields_cache`、`form_cache`、`license_cache`、`dept_tree_cache`
- `@CachePut` + `@CacheEvict` 成对出现：表单保存时更新 `form_cache` 并逐出 `field_cache`

代码位置：`cn.cordys.config.RedisConfig`、`ModuleFormService`、`ModuleFieldService`、`ModuleFormCacheService`、`LicenseService`、`OrganizationUserService`

## 3. Pub/Sub 跨节点广播

自建了一套轻量发布订阅框架，典型场景是"操作落在 A 节点，要让 B/C 节点也感知"。

- `TopicConstants` 集中定义 topic：`download-topic`、`sse-topic`
- `MessagePublisher` 用 `StringRedisTemplate.convertAndSend` 发布，异常吞掉记日志
- `RedisConfig.redisContainer` 把 `MessageSubscriber` 挂到所有 topic 上
- `MessageSubscriber` 按 channel 名路由到 `TopicConsumer` 接口的实现类

两个消费者：

- `SSEConsumer`：消费 `sse-topic`，解析 `NoticeRedisMessage` 后由 `SseService` 广播站内通知
- `ExportConsumer`：消费 `download-topic`，通知各节点停掉对应导出线程（`ExportThreadRegistry.stop`）

代码位置：`cn.cordys.common.redis.*`、`cn.cordys.crm.system.consumer.*`

## 4. Redisson 分布式锁

依赖 `redisson-spring-boot-starter`，无额外配置文件，全走 Redisson 默认值（单机模式、默认连接池和序列化）。两处使用：

- 第三方组织架构同步时按 `orgId` 加 `RLock`，`tryLock()` 失败直接报"当前正在执行同步任务"，finally 里 unlock（`ThirdDepartmentService`）
- `NumGenerator` 用 `RIdGenerator` 生成分布式数字 ID，从 100001 起步，SYSTEM 范围有特殊拼接逻辑（`cn.cordys.common.uid.NumGenerator`）

代码位置：`cn.cordys.crm.integration.sync.service.ThirdDepartmentService`、`cn.cordys.common.uid.NumGenerator`

## 5. 自增计数器（流水号）

`SerialNumGenerator` 用 `opsForValue().increment(key)` 原子取号生成业务流水号，key 形如 `serial:orgId:formKey:counterDate:prefix`。计数周期（年/月/日）由表单规则决定，配套定时任务 scan 清理过期周期和已无表单归属的 key；规则变更时单独清理不再使用的前缀。

代码位置：`cn.cordys.common.uid.SerialNumGenerator`

## 6. 带 TTL 的简单状态/凭证存储

短命字符串值，统一 `opsForValue().set(key, value, ttl)`：

| 用途 | key 前缀 | TTL | 代码位置 |
|---|---|---|---|
| 邮箱验证码 | `PREFIX + email` | 10 分钟，验证通过即删 | `PersonalCenterService` |
| 临时附件归属 | `TEMP_OWNER_PREFIX + id`（值 `orgId:userId`） | 有 TTL，下载时校验归属 | `AttachmentService` |
| 三方同步状态 | 按 orgId | 过期秒数，前端轮询"是否正在同步" | `ThirdDepartmentService` |
| 会话令牌密钥 | `cordys:security:session-token-key` | 永久，启动时 `setIfAbsent` 保证多节点共享同一密钥 | `SessionTokenKeyInitializer` |
| 通知已读标记 | `USER_READ_PREFIX + userId` | 值为 `"True"`/`"False"` | `InSiteNoticeSender`、`NotificationService` |

## 7. ZSet 当用户通知收件箱

站内通知的核心结构：每用户一个 ZSet（`user:notify:{userId}`），member 是通知 id，score 是时间戳；消息正文另存为 `MSG_PREFIX + id` 的 String。

- 发送：`opsForZSet().add(userRedisKey, id, 时间戳)` + 正文 set；超 5 条裁剪（`removeRange(0, -6)`）并删除被裁掉的正文
- 已读/清空：ZSet remove + 正文 delete，已读标记写 `"True"`

代码位置：`InSiteNoticeSender`、`AnnouncementService`、`NotificationService`、`SseService`

## 横向约定

- 一律用 `StringRedisTemplate`，复杂对象用 `JSON.toJSONString` 存字符串，不直接存对象
- key 前缀常量 + 冒号分层（`cordys:security:session-token-key`、`serial:orgId:form:...`）
- 批量删除用 `scan`（`Cursor` + count 1000），不用 `keys`
- Redis 异常一律 try/catch 吞掉记日志，缓存故障不阻断主流程
- DB 事务里写通知时用 `NoticeRedisSync.afterCommit`，保证事务提交后才写 Redis/广播，避免回滚留脏缓存
- 测试用 embedded-redis（testcontainers）连真实 Redis 跑集成测试，连接参数由容器动态注入

## 配置项汇总

代码和依赖之外，Redis 相关的行为都由这几个配置项决定：

| 配置项 | 值 | 作用 |
|---|---|---|
| `spring.session.data.redis.repository-type` | `indexed` | 会话存储用 `RedisIndexedSessionRepository`，支持按用户名索引查会话（踢人用），代价是每会话额外维护索引 key |
| `spring.session.timeout` | `43200s`（jar 内）/ `30d`（部署覆盖） | 会话有效期；代码注释里两个值都出现，实际以部署配置为准 |
| `spring.cache.type` | `redis` | 启用 RedisCacheManager，支撑 `@Cacheable` 等注解缓存 |
| `spring.data.redis.host/port/password` | `127.0.0.1:6379` + 密码 | 连接参数，Lettuce 和 Redisson 共用同一组 |
| `spring.redis.redisson.file` | 注释状态 | Redisson 自定义配置文件的预留口，未启用，Redisson 全部走默认值 |

Redisson 没有额外调优，只用 `RLock`（同步锁）和 `RIdGenerator`（分布式 ID，从 100001 起步），细节见第 4 节。

Redis 服务端侧（内置部署）只设了三样有业务含义的：`maxmemory 1G` + `maxmemory-policy volatile-lru`（只淘汰带 TTL 的 key，永久密钥 key 不受影响）、`appendonly no`（不开 AOF，靠 RDB）、`notify-keyspace-events ""`（默认关闭，Spring Session indexed 启动时自行打开过期事件）。

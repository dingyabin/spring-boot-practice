# AGENTS.md

本文件是本仓库的协作约定，适用于整个仓库。开始修改前先读本文件；若未来某个子目录出现自己的 `AGENTS.md`，按就近原则优先执行。

## 项目定位

- `spring-boot-practice` 是一个基于 Maven 的多模块 Spring Boot 练习/演示仓库，不是单一可部署产品。
- 当前共 20 个模块：6 个共享基础库、14 个可独立启动的演示应用。模块清单以根 `pom.xml` 为准。
- 仓库以示例代码为主，包含演示用账号、口令、密钥、localhost 地址、简化实现和占位接口，不能直接当作生产安全方案。
- 没有 README、Maven Wrapper、CI 配置、代码格式化/检查插件、Flyway/Liquibase；数据库脚本需手工执行。

## 技术栈

| 范畴 | 选型 |
| --- | --- |
| 语言与构建 | Java 8（`source/target=1.8`）、Maven 多模块、UTF-8、Lombok 1.18.24、`flatten-maven-plugin`（`${revision}`） |
| 核心框架 | Spring Boot 2.7.14（`javax.*` API，不是 `jakarta.*`）、Spring MVC、Spring AOP、Spring Security、Spring Session Data Redis、Spring Cache |
| 微服务/配置 | `spring-nacos-demo` 使用 Spring Cloud 2021.0.9、Spring Cloud Alibaba 2021.0.6.0、Nacos Config |
| 数据访问 | MySQL Driver 8.0.33、MyBatis-Plus 3.5.7、HikariCP、ShardingSphere-JDBC 4.1.1（`sharding-jdbc-spring-boot-starter`） |
| 缓存与分布式 | Redis（Lettuce、`spring-data-redis`）、Redisson 3.19.0、Lock4j 2.2.7、Sa-Token 1.38.0、Caffeine 2.9.3 |
| 消息与定时 | RocketMQ Client 5.3.0、Spring Scheduling、ShedLock 4.48.0、本地消息表模式（自定义注解 + AOP） |
| 可观测与容错 | Micrometer + `micrometer-registry-prometheus` 1.12.0、Spring Boot Actuator、Resilience4j 1.7.1 |
| 工具库 | Hutool 5.8.19 BOM、Jackson、Fastjson 1.2.83、Fastjson2 2.0.56、JJWT 0.12.5、EasyExcel 4.0.3、Kaptcha 2.3.2、ip2region 2.7.0、阿里云 OSS SDK 3.17.4、Apache Commons、Guava 33.2.1 |

注意事项：

- 各模块的 JSON 库并不统一（Jackson、Fastjson 1.x、Fastjson2 并存），沿用所在模块的现有选择，不要顺手全仓迁移。
- 依赖版本以根 `pom.xml` 的 `dependencyManagement` 和各模块 `pom.xml` 为准；不要把“记忆中的版本”当成仓库事实，也不要无理由升级主框架。
- ShardingSphere 代码与配置按 4.1.1 编写，`spring-data-sharding/src/main/resources/application-v5.2.1.yml` 只是参考文件，当前依赖版本未切换。

## 目录职责

### 根目录

- `pom.xml`：父 POM，统一 Java 8、Lombok、编译器、`flatten-maven-plugin`、内部模块和常用三方库版本管理，以及 `<modules>` 列表。
- `.gitignore`：忽略 `target/`、`.idea/`、`*.iml`、`.flattened-pom.xml` 等生成物；构建产物不要入库。
- 各一级目录对应一个 Maven 模块；根目录没有业务源码。

### 共享基础模块（被其他模块依赖，不能反向依赖演示应用）

| 模块 | 目录职责 |
| --- | --- |
| `api-common` | 统一响应与异常：`Result<T>`、`PageResult<T>`、`BizException`。保持轻量，不引入 Spring。 |
| `common-utils` | 通用工具：Jackson `JsonUtil`、IP 归属地 `Ip2RegionHelper`、ZIP 读取 `ZipFileReadResolver`、阿里云 OSS `AliYunOssUtil`、`BaseEnum`/`EnumUtil`。 |
| `spring-web-common` | Web 公共自动配置：统一过滤器、traceId、请求体重复读、Jackson 时间格式、字段脱敏、字段翻译、动态 JSON 字段、`BaseController`。 |
| `redis-helper-starter` | Redis 工具 Starter：`RedisHelper`、`AbstractRedisHelper`、Lua 限流器、Redis 消息监听基类与自动配置。 |
| `security-data-common` | 安全数据层：用户/角色/权限实体、Mapper/XML、Service、`MybatisConfig` 自动配置及 `security_admin.sql`。 |
| `spring-jdbc-dao` | DAO 增强：MyBatis-Plus 分页、字段加解密拦截器、`@EncryptField`、`ModelUtil`、自动填充处理器。 |

### 演示应用模块（可启动）

`spring-session`、`prometheus-demo`、`spring-security-demo`、`sa-token-demo`、`redis-template-demo`、`spring-cache-demo`、`spring-nacos-demo`、`distributed-ids-tool`、`distributed-lock-tool`、`spring-data-sharding`、`spring-resilience4j-demo`、`spring-scheduler-demo`、`captcha-demo`、`spring-rocket-demo`。

### 模块内部通用结构

- 源码位于 `src/main/java/<基础包>/`；按职责放入 `controller`、`service`/`impl`、`mapper`、`domain`/`entity`/`model`/`vo`、`config`、`annotation`、`aop`、`util`、`listener` 等包。没有该层时不要为了形式强行新建。
- 资源位于 `src/main/resources/`：`application*.yml`/`bootstrap.yml`、`mapper/*.xml`、`script/*.sql`/`*.lua`、`bat/`、打包脚本等。
- 测试位于 `src/test/java/`，包名与被测类保持一致；JUnit 5 由 `spring-boot-starter-test` 提供。
- `target/` 是构建输出，禁止手工修改或提交。
- 基础包：除 `spring-session` 使用历史包 `com.example.springsessiondemo` 外，其余主要使用 `com.dingyabin.<主题>`（如 `com.dingyabin.redis`、`com.dingyabin.distributeId`、`com.dingyabin.security`）。
- 仓库内已有历史拼写/命名（如 `intecepter`、`reqest`、`desensization`、`distributeId`），不要在无关任务中批量重命名包或类。

## 各模块功能

| 模块 | 功能与关键点 |
| --- | --- |
| `api-common` | 定义统一返回结构 `Result<T>`（默认 `code=0`、`msg=请求成功！`、`data`）、分页结构 `PageResult<T>`、业务异常 `BizException`；仅被其他模块作为依赖使用。 |
| `common-utils` | 提供通用能力：Jackson 版 `JsonUtil`、基于 `ip2region.xdb` 的 `Ip2RegionHelper`、ZIP 条目解析 `ZipFileReadResolver`、阿里云 OSS 上传/预签名 URL 工具 `AliYunOssUtil`、按 code 查枚举的 `BaseEnum`/`EnumUtil`。OSS 工具内凭据为空占位，运行前需自行配置。 |
| `spring-web-common` | 通过 `META-INF/spring.factories` 自动装配 Web 公共能力：`WebCommonFilter`（traceId 注入到 MDC 和响应头、可重复读请求、访问日志、`HttpServletRequestBodyProcessor` 请求体预处理扩展）、统一 Jackson `LocalDate/LocalTime/LocalDateTime` 格式、`@Desensitization` 字段脱敏、`@Conversion` 字段翻译（`ConversionInterface` 注册到 `ConversionSerializer`）、`@DynamicPropertyModel`/`@DynamicProperty` 控制 JSON 字段是否输出、`BaseController` 的 fallback 方法。配置前缀为 `web.common.config`。 |
| `redis-helper-starter` | Redis 操作的 Starter：`RedisHelper` 封装 String/List/Hash/Set/ZSet 常用操作、JSON 序列化转换、pipeline 批量执行与发送频道消息；`RedisLimiterHelper` 通过 Lua 脚本做固定窗口计数限流（`limiter.redis.enable=true` 才装配）；`BaseRedisListenerConfig`/`BaseRedisMessageListener` 为 Redis 发布订阅提供扩展基类。通过 `META-INF/spring.factories` 自动配置。 |
| `security-data-common` | 安全域数据层：`sys_user`、`sys_role`、`sys_authority`、`sys_user_role`、`sys_role_authority` 对应实体、Mapper 接口/XML、`ServiceImpl` 服务；`MybatisConfig` 自动扫描 Mapper 并注册服务 Bean；`security_admin.sql` 提供表结构与种子数据（演示用户口令字段为散列值）。供安全演示模块复用。 |
| `spring-jdbc-dao` | 数据访问增强：`@EncryptField` 标记加密字段，`MybatisEncryptInterceptor` 在参数绑定前加密并在之后还原入参，`MybatisDecryptInterceptor` 对查询结果解密，`MybatisMetaHelper` 缓存并处理加密字段；`MybatisPlusEncryptProperties` 对应 `mybatis-plus.encrypt.enable/encryptKey`；另有 `EncryptHelper`（AES + `#ENCODE#` 前缀）、`ModelUtil`、分页插件 `MybatisPlusConfig`、字段自动填充 `MyBatisPlusMetaObjectHandler`。注意：只有 `MybatisPlusHelperConfiguration` 通过 `spring.factories` 按开关自动装配；分页/自动填充类是否生效取决于应用组件扫描范围。 |
| `spring-session` | Spring Session 与权限演示：基于 Redis 的 HttpSession（30 分钟、命名空间 `king:spring:session`、`X-Auth-Token` 请求头解析会话）；自定义 `@NoNeedLogin`、`@HasRole`、`@HasPermit` 注解与拦截器，`UserContext` 通过 ThreadLocal 保存当前用户；示例接口 `/login`、`/get`、`/noNeedLogin`、`/limit`（Redis 限流）；还包含 `TransformService` 按批把 `sample_data` 迁移到 `sample_data_copy` 并用 `transform_task` 记录任务进度的并发示例（需显式调用，不会自动启动）；提供 `Dockerfile` 与 `docker-compose.yml`。默认数据库 `weight_manager`、端口 8080。 |
| `prometheus-demo` | Micrometer/Prometheus 监控示例：`@MonitorReport` + `InvocationMonitorAspect` 统计调用计数、按返回结果区分的计数和耗时；`InvocationMonitorService` 操作 `MeterRegistry`；`ReturnVerifyHelper` 支持自定义返回值校验；Actuator 仅暴露 `prometheus`，管理端口 8081、业务端口 8080；含 `GlobalExceptionHandler`。`src/main/resources/bat/开关.bat` 是本机启动 Prometheus/Grafana 的演示脚本，路径为硬编码。 |
| `spring-security-demo` | Spring Security + JWT + Redis 认证演示：无状态安全过滤链，`DaoAuthenticationProvider` + BCrypt 校验数据库用户；自定义 `JwtAuthenticationFilter` 从 `token` 请求头解析 JWT，并从 Redis 读取 `loginUser:{id}` 缓存构建认证；`SecurityConfig` 从 `sys_authority` 加载 URL 权限规则；提供 `/login`、`/logout`、`/sys/info`、`/sys/update`、`/sys/save`、`/sys/select`；`CustomerAuthenticationEntryPoint`/`CustomerAccessDeniedHandler` 输出 JSON 错误；`JwtUtils` 负责签发/解析。依赖 `spring-web-common`、`redis-helper-starter`、`security-data-common`，数据库 `security_admin`。 |
| `sa-token-demo` | Sa-Token 认证演示：登录/注销、Session 中保存 `LoginUserCache`、`@SaCheckLogin`/`@SaCheckRole` 注解鉴权；`StpInterfaceImpl` 从 `UserContextHolder` 获取当前用户角色/权限；`SaUserContextInterceptor` 在请求前加载会话用户、请求后清理 ThreadLocal；`GlobalExceptionHandler` 将未登录/无角色/无权限异常转为统一返回；集成 Redis 存储 Session。控制器中登录校验为硬编码演示账号，数据库配置虽存在但登录流程未查询数据库。 |
| `redis-template-demo` | Redis 与发布订阅演示：启动类启用 `RedisHelper`；`RedisListenerConfig` 提供自定义监听线程池，`SystemRedisListener` 订阅 `first-channel`，`PatternRedisListener` 订阅 `first-channel*`；`RedisTest` 为依赖本地 Redis 的集成测试。 |
| `spring-cache-demo` | 缓存演示：基于 Caffeine 的 Spring Cache（`cache.caffeine.*` 配置默认及各 cacheName 的大小/过期策略）、自定义 `BaseCaffeineCacheManager`、Spring `CacheManager` 形式的 Caffeine + Redis 两级缓存（`MultiLevelCache`/`MultiLevelCacheManager`）和手动两级缓存基类 `SimpleMultiLevelCacheManager`；`CacheController` 提供 `/test1`、`/test2`、`/test3`；`FileUploadController` 的 `/file/upload` 演示上传到阿里云 OSS；另有 assembly 生成 zip 发布包及 `bin.sh` 启动脚本。第二级缓存和文件上传依赖 Redis/OSS。 |
| `spring-nacos-demo` | Nacos 配置中心演示：`bootstrap.yml` 配置 Nacos 地址、命名空间、分组与共享配置；`ConfigProperties` 绑定可动态刷新的 `tom.*` 配置；`NacosListenerManager` 扫描 `BaseNacosConfigChangeListener` 并注册配置变更监听，`PrintChangeListener` 为示例；`ConfigController` 的 `/get` 返回当前配置。依赖本地 Nacos（`127.0.0.1:8848`，命名空间 `TEST`）及对应 dataId 配置内容。 |
| `distributed-ids-tool` | 分布式 ID 生成演示：统一接口 `IDistributeId`，三种实现——`SnowflakeDistributeId`（Hutool Snowflake，按本机 IP 从 `ip_worker_config` 取 workerId）、`DataBaseRangeDistributeId`（`distribute_ids_range` 号段，按 version 乐观锁更新、使用阈值触发异步预取）、`LeafAllocDistributeId`（Leaf 风格双 Segment 缓冲、根据使用时长动态调整 step、从 `leaf_alloc` 加载并定时同步 tag）；`IdController` 提供 `/get`、`/get2`、`/get5`、`/get3`、`/get4`、`/get6` 及动态 JSON 字段/字段翻译示例。MySQL `sys_common`，`sql/sys_common.sql` 仅包含 `distribute_ids_range` 与 `ip_worker_config` 的建表数据，`leaf_alloc` 表需另行准备。 |
| `distributed-lock-tool` | 分布式锁演示：`LockService` 使用 Lock4j `@Lock4j` 注解锁和 `LockTemplate` 手动加/解锁；`RedissonConfig` 读取 `redisson.config.*` 创建 `RedissonClient`；`LockController` 提供 `/get`、`/get2`；依赖本地 Redis 与 `lock4j.*` 配置。 |
| `spring-data-sharding` | ShardingSphere-JDBC 4.1.1 + MyBatis-Plus 分库分表示例：数据源 `db0`（`sys_common`）、`db1`（`weight_manager`），逻辑表 `order` 按 `cusid % 2` 同时分库分表（`db0/db1` × `order_0/order_1`），逻辑表 `number` 位于 `db1` 并使用 `CustomerIdShardingAlgorithm` 做精确/范围分片；含 `OrderController`、`CustomerController`、`Number0Controller` 的 CRUD 接口、`LocalDateTypeHandler` 与 `ShardingTest`；启动类排除 `DataSourceAutoConfiguration`。`application-v5.2.1.yml` 仅供升级参考，未启用。 |
| `spring-resilience4j-demo` | 容错与异步、SSE 演示：`@RateLimiter`/编程式限流、`@Retry` 与自定义 `RetryResultPredicate`；`AsyncController` 演示 `ResponseBodyEmitter`、`StreamingResponseBody` 和 EasyExcel 流式导出（其中 `/test2` 读取的 `E:\...` 视频文件是个人本机路径，仅作演示）；`SseController` + `SseSessionManager` 实现 SSE 连接、在线会话查询、单播、广播、断开、心跳保活和异常连接清理，`SseConfig` 提供调度线程池并开启定时任务；使用 `logback-spring.xml` 输出 traceId。 |
| `spring-scheduler-demo` | 定时任务与本地消息表演示：`SpringAnnotationSchedulerTask` 演示 `@Scheduled` + ShedLock；`SimpleSchedulerTask` + `DynamicSchedulerTaskConfig`（`SchedulingConfigurer`）从 `dynamic_task` 表读取 cron 动态调度（cron 修改后下次触发生效）；`DynamicSchedulerTaskSwitchConfig` 在属性 `spring.task.scheduling.dynamicSchedulerTaskStartAndStop=true` 时通过反射定时启停任务；`@LocalMessage` + `LocalMessageAopProcessor` 将方法调用上下文写入 `local_message_record`，`InvokeService` 在事务提交后按同步/异步方式通过反射执行并可重试；`MockController` 提供 `/test`、`/test2` 示例。`DynamicSchedulerTask` 当前被注释掉未注册；`local_message_record`、`shedlock` 等表结构未随仓库 SQL 提供。MySQL `sys_common`。 |
| `captcha-demo` | 验证码演示：`CaptchaConfig` 配置 Kaptcha 字符集、尺寸、干扰线、水波及背景色；`SimpleWordsKaptchaGenerateService` 生成普通字符验证码；`ClickWordsKaptchaGenerateService` 生成点选汉字验证码（随机背景图、写汉字、移除一个并打乱顺序）；`KaptchaController` 的 `/get` 直接输出图片、`/get2` 返回 Base64，当前注入的是点选实现（其 `createBase64Kaptcha` 尚未实现，返回 `null`）；`ImageCaptchaService` 从 `image_captcha` 表抽取正确图片并用混淆/其他验证码图片补齐；依赖 `spring-jdbc-dao`、`spring-web-common` 与 MySQL `sys_common`；`pom.xml` 在 package 阶段复制启动脚本。 |
| `spring-rocket-demo` | RocketMQ 客户端演示：`RocketConfig` 创建并启动 `DefaultMQProducer`，同时通过 `BeanPostProcessor` 扫描带 `@RocketListener` 的 `AbstractListener` Bean 创建并启动 `DefaultMQPushConsumer`（订阅指定 topic、`*` tag）；`RocketSenderHelper` 提供静态发送方法；`SimpleRocketListener` 消费 `TEST_TOPIC`；`RocketMain` 启动后发送测试消息。端口 8081，依赖本地 NameServer `localhost:9876`（`rocket.*` 配置）。 |

## 模块依赖方向

- 依赖只能从演示应用指向共享基础模块，禁止共享模块依赖任何演示应用，禁止出现循环依赖。
- 主要内部依赖关系：
  - `spring-web-common` → `api-common`
  - `spring-security-demo` → `spring-web-common`、`redis-helper-starter`、`security-data-common`
  - `sa-token-demo` → `api-common`、`security-data-common`
  - `spring-session` → `redis-helper-starter`
  - `redis-template-demo` → `api-common`、`redis-helper-starter`
  - `spring-cache-demo` → `api-common`、`redis-helper-starter`、`common-utils`
  - `distributed-ids-tool`、`spring-data-sharding`、`spring-resilience4j-demo`、`spring-scheduler-demo`、`spring-rocket-demo` → `spring-web-common`
  - `captcha-demo` → `spring-web-common`、`spring-jdbc-dao`
  - `distributed-lock-tool`、`spring-nacos-demo` → `api-common`
  - `prometheus-demo` 无内部模块依赖
- 修改共享模块会同时影响多个演示应用：优先用配置项、条件注解或应用内覆盖实现差异，不要为了单个 demo 直接改变全局默认行为；改完至少编译所有直接依赖方。
- `api-common` 保持不依赖 Spring；`common-utils` 不依赖 Web 模块。新增通用能力优先放入合适的共享模块，避免在各 demo 中复制。
- 依赖版本优先放根 `pom.xml` 的 `dependencyManagement` 统一管理；模块内只声明 `groupId/artifactId`，不要重复写已托管的版本。内部模块依赖使用 `${project.version}`/根 POM 管理。

## 代码约定

### 兼容性与格式

- 仅使用 Java 8 语法和 JDK 8 API；不要引入 `var`、record、文本块、switch 表达式等更高版本语法。
- 坚持 Spring Boot 2.7 / Java EE 的 `javax.servlet`、`javax.annotation` 等命名空间；不要混入 `jakarta.*` 或 Spring Boot 3 依赖。
- 统一 UTF-8；4 空格缩进、不使用 Tab；大括号沿用现有 K&R 风格（`{` 不单独换行）。仓库没有格式化插件，保持与所在文件一致的最小改动，禁止无关的全文件重排。
- 类名 UpperCamelCase，方法与字段 lowerCamelCase，常量 UPPER_SNAKE_CASE；枚举实现 `BaseEnum` 时按仓库惯例提供 `getCode()`/`getValue()`。
- 保留现有版权/许可证头和有效注释；新增公共类/方法及非直观逻辑写简洁中文 Javadoc/注释，不要写与代码不符的注释。

### 分层与依赖注入

- 控制器只做参数接收、调用服务、返回结果；业务逻辑放 Service；数据库访问放 Mapper/XML。不要把业务逻辑堆进 Controller、Entity 或拦截器。
- 新代码沿用所在模块的 Bean 注入风格；既有类以 `@Resource` 字段注入为主，不要为了统一风格去改无关旧类。新类可使用构造器注入，但应避免字段注入 + 构造器混用造成歧义。
- CRUD 使用 MyBatis-Plus 的 `ServiceImpl`/`BaseMapper`/Wrapper；自定义 SQL 放 `src/main/resources/mapper/*.xml` 并配置命名空间和 `resultMap`。不要在 `last()` 或 XML 中拼接未校验的用户输入。
- 新增功能若需要“多实现/可扩展”，沿用仓库已有的“接口 + 抽象基类 + Spring 自动收集实现”模式（参考 `KaptchaGenerateService`、`BaseNacosConfigChangeListener`、`BaseRedisMessageListener`、`SimpleSchedulerTask`、`ConversionInterface`、`DynamicPropertyResolverInterface`）。
- 配置类使用 `@Configuration`/`@ConfigurationProperties`；公共 Starter 的新 Bean 通过 `META-INF/spring.factories` 的 `EnableAutoConfiguration` 注册（Spring Boot 2.7 方式，不要使用 Boot 3 的 `AutoConfiguration.imports`），并配合 `@ConditionalOnProperty`、`@ConditionalOnMissingBean`、`@ConditionalOnClass` 保证默认安全。

### 响应、异常与日志

- 引入 `api-common` 的模块，新接口优先返回 `Result<T>`/`PageResult<T>`；业务失败用 `Result.fail(...)` 或抛出 `BizException`，不要在 Controller 中吞异常后返回含糊结果。已有返回裸对象/字符串的模块保持原约定，不做无关改造。
- 保持现有接口路径、请求参数、响应字段、HTTP 方法、错误码（如 `Result` 默认成功 `code=0`）兼容；确需变更时必须说明影响并同步调用方/文档。
- 新代码使用 SLF4J（`@Slf4j` + `{}` 占位符）记录带上下文的信息；不要新增 `System.out.println`/`printStackTrace()`，不要静默吞异常，不要在日志中输出口令、Token、密钥或完整敏感数据。既有 demo 中的打印语句可保留，但不要复制到新代码。
- 禁止使用 `new Thread()` 或无限队列随意创建线程池；需要异步时使用有界线程池/框架线程池，并在销毁时关闭（参考 `InvokeService` 的 `ExecutorService.shutdown`/`shutdownNow` 处理）。

### 安全与资源

- 使用 ThreadLocal 保存请求上下文时必须成对清理（参考 `UserContext`、`UserContextHolder` 与拦截器 `afterCompletion`），防止线程复用导致用户串号/内存泄漏。
- 新写拦截器先判断 `handler instanceof HandlerMethod` 再强转，避免静态资源等请求触发 `ClassCastException`。
- 所有产生的流、连接、线程池等资源用 try-with-resources 或显式关闭；不要依赖 GC。
- 文件上传/下载路径使用相对路径、配置项或临时目录，禁止硬编码本机盘符和绝对路径。
- 认证密码继续使用 BCrypt（或项目已有的更强方案），不要把明文/可逆加密当作密码存储方案。现有演示中的硬编码账号、`CORS *`、`permitAll` 等只是演示配置。

### 测试

- 使用 JUnit 5（`org.junit.jupiter.api.Test`），测试类放 `src/test/java` 对应包下，Spring Boot 集成测试用 `@SpringBootTest` 时需说明所需外部环境。
- 新逻辑优先写不依赖外部服务的单元测试；需要 MySQL、Redis、Nacos、RocketMQ 的集成测试，在测试类注释/最终说明里写清前置条件，不要假设这些服务在任意环境都可用。
- 测试禁止写入仓库外固定绝对路径（如 `F:\`、`E:\`）；临时文件用 JUnit `@TempDir` 或项目内临时目录。
- 现有测试参考：`redis-template-demo` 的 `RedisTest` 依赖本地 Redis；`spring-data-sharding` 的 `ShardingTest` 依赖本地 MySQL 分片库；`captcha-demo` 的 `CaptchaConfigTest` 会往 `F:\captcha.jpg` 写文件；`prometheus-demo` 与 `spring-security-demo` 的 `contextLoads` 会启动 Spring 上下文并依赖相应中间件/数据库。不要盲目照搬这些测试写法。

### 其他

- 一次改动只解决一个目标；发现与本任务无关的问题，在最终说明中记录，不要顺手重构/升级/格式化。
- 不确定某个行为时，以当前模块源码、`pom.xml`、`application*.yml` 和本文件为准；不要凭框架记忆断言仓库支持了某功能。
- 不要声称执行了未执行的测试、启动过未启动的服务，或验证过未验证的中间件交互。

## 提交约定

- 以 `master` 为基线开发（当前只有 `master` 分支）；如无明确要求，不要改写已推送历史、不要 `force push`、不要创建无关标签。
- 提交信息遵循 Conventional Commits，中文摘要，格式：`<type>(<scope>): <摘要>`。
  - 常用 `type`：`feat` 新功能、`fix` 缺陷修复、`refactor` 重构、`perf` 性能优化、`docs` 文档、`test` 测试、`build` 构建/依赖、`chore` 杂项、`style` 纯格式（尽量少用）、`revert` 回滚。
  - `scope` 用模块名或子领域，如 `spring-web-common`、`security-data-common`、`distributed-ids-tool`、`conversion`、`security`、`scheduler`、`agents`。
  - 摘要写清“改了什么/为什么”，不要使用“修改”“优化”“修复fix”“111”等无信息量的标题；参考仓库中较好的示例：`feat(security): 添加对象字段解密功能`、`fix(conversion): 修复ConversionSerializer上下文序列化器创建`。
  - 示例：
    - `feat(web-common): 新增字段脱敏序列化支持`
    - `fix(distributed-ids-tool): 修复号段并发预取可能重复的问题`
    - `docs(agents): 新增仓库协作约定`
- 一个提交只包含一个逻辑变更；格式化、重命名与功能改动分开提交。提交正文写清设计取舍、配置项变化、数据库脚本/兼容性影响；破坏性变更使用 `!` 或 `BREAKING CHANGE:` footer 明确说明。
- 提交前完成：检查 `git diff`、确认没有生成物/密钥/本机路径、编译受影响模块并运行相关测试；如受外部服务限制未运行测试，在提交说明或交付说明中写明原因和替代验证（如编译通过）。
- 只暂存本次任务相关文件；不要顺手提交别人的未完成改动、`.idea/`、`target/`、`.flattened-pom.xml`、日志、IDE 配置、个人脚本或本机数据库文件。

## 禁止事项

1. **禁止提交生成物与本机环境文件**：`target/`、`.idea/`、`*.iml`、`*.ipr`、`*.iws`、`.vscode/`、`.flattened-pom.xml`、构建出的 jar/zip、日志文件、本机数据源配置等一律不入库；不要手工修改 `target/` 下的内容。
2. **禁止提交或硬编码真实凭据**：不要新增/复制真实数据库口令、AccessKey/Secret、JWT 密钥、加密密钥、Nacos 账号、OSS 桶凭据、Token、Cookie 等。仓库现有 `application*.yml`、`JwtUtils`、`AliYunOssUtil`、`captcha-demo/application.yml` 等处的值仅为本地演示配置；修改配置优先使用环境变量/外部配置/占位符，并检查 diff。
3. **禁止提交本机绝对路径/个人路径**：包括但不限于 `D:\prometheus-*`、`F:\captcha.jpg`、`E:\电影\...`、`/home/...`、`/var/...` 等硬编码；使用配置项、相对路径、临时目录。现有 `AsyncController`、`CaptchaConfigTest`、`prometheus-demo` 的 bat、`start.sh` 等文件中的绝对路径只是历史遗留，不要模仿。
4. **禁止在未确认环境时执行破坏性或外部写操作**：不自动执行含 `DROP TABLE`/`TRUNCATE`/`DELETE` 的 SQL 脚本（仓库 SQL 脚本会重建表）、不执行 `FLUSHALL`/`FLUSHDB`/批量删除 Redis key、不向生产/共享 MySQL、Redis、Nacos、RocketMQ、OSS、Prometheus/Grafana 发送数据或修改配置。涉及外部服务的命令先确认目标和环境；默认只对本地开发环境操作，必要时先询问用户。
5. **禁止擅自升级/降级核心版本或混用不兼容 API**：不得无理由更换 Spring Boot 2.7.14、Java 8、MyBatis-Plus 3.5.7、ShardingSphere 4.1.1、MySQL Driver 8.0.33 等基线；不得引入 Java 9+ 语法、`jakarta.*` API 或 Spring Boot 3 自动配置方式；不得把 ShardingSphere 配置切到 v5 文件而继续依赖 4.1.1。确需升级时先说明兼容性与验证计划。
6. **禁止破坏既有对外契约**：不要无故修改已有接口路径、响应结构、字段名/JSON 属性名、错误码、数据库表名/列名、Redis key 规则、认证头/Token 头、端口等。关键契约示例：`Result.code=0` 成功、`traceId` 请求/响应头、`spring-security-demo` 的 `token` 请求头与 `loginUser:{id}` Redis key、`spring-session` 的 `X-Auth-Token` 会话头与 `king:spring:session` 命名空间、`sa-token-demo` 的 `x-token` Token 名、MyBatis 表 `sys_*`/`distribute_ids_range`/`ip_worker_config`/`leaf_alloc`/`dynamic_task`/`local_message_record`/`image_captcha` 等。必须修改时需同步调用方、数据迁移方案与说明。
7. **禁止把演示代码当生产实现**：不要保留或新增“绕过鉴权、任意 CORS、明文口令、未校验用户输入、无限循环、空实现返回 `null` 却不说明”的做法。若确实需要占位/简化，必须在代码注释或最终交付中明确标注限制与风险。
8. **禁止无关重构**：不要批量重命名历史包（如 `intecepter`、`reqest`、`desensization`）、不要移动类、不要全局替换 JSON 库/日志框架/DI 风格、不要对未改动文件做格式化；除非任务明确要求并完成全仓引用检查。
9. **禁止绕过共享模块的边界**：共享库不得依赖演示应用，`api-common` 不得引入 Spring，不得为单个模块需求悄然改变所有消费者共用的自动配置默认行为；需要差异化时用配置/条件/扩展点实现。
10. **禁止吞掉异常与泄漏资源**：不要新增空 catch、忽略失败结果或只打印堆栈；不要遗漏 ThreadLocal 清理、流关闭、线程池关闭；不要把敏感信息写进日志或响应。
11. **禁止在仓库根之外创建/修改交付物而不说明**：临时验证文件放在可清理的临时目录；不要把临时数据库导出、日志、jar 遗留在仓库内。不要改动 `.git` 历史，除非用户明确要求。
12. **禁止虚假报告**：未执行的测试、未启动的服务、未验证的中间件行为不得写成“已通过/已验证”；只陈述实际命令和真实结果。

## 构建、运行与验证

### 环境

- 需要 JDK 8、Maven 3.x；仓库没有 `mvnw`，使用系统 `mvn`。
- 多数演示应用依赖本地中间件；数据库脚本、端口、账号、地址均为开发演示默认值，需按本机环境准备或覆盖配置。

### 常用命令（在仓库根执行）

```bash
# 编译并打包指定模块及其依赖的内部模块（推荐）
mvn -pl <module> -am clean package

# 运行指定模块的测试（同样带上内部依赖；部分测试需要本地 MySQL/Redis 等）
mvn -pl <module> -am test

# 全量编译/打包（耗时较长，部分模块集成测试依赖外部服务）
mvn clean package

# 跳过测试仅做编译验证（仅在外部依赖不可用且已说明原因时使用）
mvn -pl <module> -am -DskipTests package
```

- 修改共享模块后，至少执行依赖它的模块编译（使用 `-am` 会一并构建上游模块）。
- 打包后的可执行 jar 位于各应用模块的 `target/`（如 `spring-session/target/spring-session.jar`）；也可在 IDE 中直接运行各模块启动类。
- 端口冲突提示：大多数应用配置为 `8080`；`spring-rocket-demo` 为 `8081`；`prometheus-demo` 业务端口 `8080`、管理/Actuator 端口 `8081`。不要同时启动占用相同端口的模块，除非先改端口配置。

### 外部依赖与数据

- MySQL：`localhost:3306`，涉及库名 `security_admin`、`sys_common`、`weight_manager`（示例配置含演示账号口令，禁止用于生产）。
- Redis：`localhost:6379`（Lettuce）；`spring-session`、`spring-security-demo`、`sa-token-demo`、`redis-template-demo`、`spring-cache-demo`、`distributed-lock-tool` 均可能需要。
- Nacos：`127.0.0.1:8848`（`spring-nacos-demo`，命名空间 `TEST`、分组 `SPRING-NACOS-DEMO` 等见 `bootstrap.yml`）。
- RocketMQ：NameServer `localhost:9876`（`spring-rocket-demo`）。
- Prometheus/Grafana：`prometheus-demo` 仅暴露指标，本地演示脚本在 `prometheus-demo/src/main/resources/bat/`；默认地址分别为 `9090`/`3000`。
- 阿里云 OSS：`spring-cache-demo` 上传接口使用 `AliYunOssUtil`，运行前必须补齐凭据，不要在仓库内填写真实 AK/SK。
- 数据库脚本是手动的，且可能包含破坏性重建语句：
  - `security-data-common/src/main/resources/security_admin.sql`：`sys_*` 安全表与种子数据；
  - `distributed-ids-tool/src/main/resources/sql/sys_common.sql`：`distribute_ids_range`、`ip_worker_config`（不含 `leaf_alloc`）；
  - `spring-scheduler-demo/src/main/resources/script/dynamic_task.sql`：`dynamic_task`（不含 `local_message_record`、`shedlock` 等）。
  - 其他演示表（如 `weight_manager` 相关表、`image_captcha`、分片 `order_0/1`、`number_0/1` 等）需按实体与配置自行准备；仓库未提供全部 DDL，也没有自动建表/迁移机制。
- 执行 SQL 前确认目标库是本机/获批环境；脚本中的 `DROP TABLE IF EXISTS` 会清空已有数据，默认不要自动执行。

### 完成改动前的检查清单

1. 确认改动属于正确的模块与分层，未越过共享模块依赖方向。
2. `mvn -pl <module> -am clean package`（或等价的编译/测试命令）通过；记录实际执行的命令和未执行项的原因。
3. 新增/修改了配置项时，同步修改对应 `application*.yml` 与说明，并检查默认值对现有应用无破坏。
4. 新增/修改了表结构时提供对应 SQL 脚本并说明执行顺序、破坏性与回滚方式；不要假设脚本会自动执行。
5. `git diff` 只包含本任务相关改动；无密钥、本机路径、生成物、无关格式化。
6. 若增删模块、改变技术栈/构建方式、端口、关键外部契约或自动化规则，同步更新本 `AGENTS.md` 的模块表和相关约定。

## 新增模块与依赖的额外规则

- 新模块必须在根 `pom.xml` 的 `<modules>` 中注册，`groupId` 继承 `com.dingyabin`，`parent` 指向根 POM，保持 Java 8。
- 新的共享库需在根 `pom.xml` 的 `dependencyManagement` 中声明；共享库通过 `META-INF/spring.factories` 自动装配时，必须考虑未使用该能力的应用不受影响。
- 新的可启动应用需添加 `spring-boot-maven-plugin`、启动类和 `application.yml`，选择未被占用的端口，并确认其依赖的内部模块已在根 POM 管理。
- 新增第三方依赖前先检查根 POM 是否已管理、仓库是否已有同类能力；避免重复引入同一个库的不同大版本/JSON 实现。
- 新模块/新能力完成后，更新本文件的“目录职责”“各模块功能”“依赖方向”等对应部分，保持文档与代码一致。

# 中间件服务部署

本机 IDE 开发使用 [docker-compose.dev.yml](docker-compose.dev.yml)，只启动独立的 RabbitMQ 和 Redis，向宿主机发布回环端口。环境准备、跨项目连接及统一管理命令见[本机开发基础设施](../dev-infra/README.md)。

本仓库维护 middleware-service 后端、RabbitMQ Streams 和 Redis 的生产部署配置。后端代码独立管理，部署时拉取到本仓库的 `middleware-service/` 子目录；本机开发使用本仓库独立的 docker-compose.dev.yml，不向生产 Compose 添加开发端口。

## 目录与职责

```text
middleware-service-deploy/
├── README.md
├── docker-compose.yml            # 生产部署
├── docker-compose.dev.yml        # IDE 开发，仅运行 RabbitMQ 和 Redis
├── .env.example                 # 统一部署参数模板
├── platform.yaml.example        # 平台身份与展示信息模板
├── rabbitmq/                    # 镜像、五流初始化、插件与广播地址
├── redis/                       # 镜像、认证入口、AOF 配置
└── middleware-service/          # 后端仓库，独立拉取与提交
```

实际 `.env`、`platform.yaml` 不进入版本控制。持久数据存放于 Docker 命名卷，不放入 Git；后端仓库中的 data 占位不是数据备份。接口和业务契约以 backend 仓库的 `description/api/readme.md` 为入口。

---

## 首次部署

1. 将后端仓库拉取到 `./middleware-service`，确认其中包含 Dockerfile、requirement.txt 和完整 app 源码。
2. 准备配置：

```bash
cp .env.example .env
cp platform.yaml.example platform.yaml
```

修改 `.env` 中 RabbitMQ 和 Redis 的密码；不要使用示例值。修改 platform.yaml 中每个平台的 secret，代号与密钥必须唯一。注册中心代码须与 `RABBITMQ_REGISTRY_PLATFORM_CODE` 一致，默认 registry。

platform.yaml 示例包含 registry、knowledge-accumulation、platform-a、ops-platform 和 idea-garden。knowledge-accumulation 用于用户总表、主用户三分区画像全表同步、登录成功缓存及管理员总表接口；若使用用户登录或画像同步功能，必须保留这个固定平台代码并设置独立密钥。ops-platform 用于用户反馈通道开关、整批拉取与清理、截图读取及处理结果发布，以及消费创意提审包并发布创意处理结果，需与 `FEEDBACK_OPS_PLATFORM_CODE` 一致。idea-garden 用于发布创意提审包并消费运维处理结果，需与 `IDEA_SUBMISSION_SOURCE_PLATFORM_CODE` 一致。registry 与 knowledge-accumulation 均可全量同步用户与管理员，单用户资料更新及管理员单条增删由 registry 操作，用户登录缓存写入及主用户三分区画像全表同步仅 knowledge-accumulation 可操作。platform/list 返回全部配置平台及 supports_a2a（是否参与 A2A 协议）、is_sub_management_platform（是否为子管理平台）、is_management_entry（是否为管理平台入口）和 supports_auto_ops（是否参与自动化运维），四个标记独立、默认 false，按实际情况设置，不改变平台登录、反馈及消息流权限。平台 A2A 子平台接口要求 supports_a2a 和 is_sub_management_platform 同时为 true，并填写非空 a2aresponsibility，说明后续 A2A 协作职责，例如“负责解答合同相关问题。”；其他平台默认空字符串，平台列表同步返回。原 show_in_list 已移除，旧 platform.yaml 需删除该字段后再更新后端。

description 支持 Markdown 字符串，可用 YAML 的 `|` 保留换行；后端原样返回，展示由调用端渲染。密钥直接写在 YAML 中，不展开环境变量。

3. 在本仓库目录验证并启动：

```bash
docker compose config --quiet
docker compose up -d --build --wait
docker compose ps
curl http://127.0.0.1:22000/middleware-service/api/health
```

后端代码在 `/workspace`，使用 Python 3.12，单实例、单 worker，容器内部监听 8000。宿主机默认绑定 `127.0.0.1:22000` 和 Docker 网关 `172.17.0.1:22000`，不绑定局域网地址。端口与网关通过 `.env` 中的 `BACKEND_PORT`、`DOCKER_HOST_GATEWAY` 配置；部署前执行 `docker network inspect bridge` 核对实际网关地址。其他 Compose 的调用方配置 `extra_hosts: ["host.docker.internal:host-gateway"]`，并使用 `MIDDLEWARE_BASE_URL=http://host.docker.internal:22000`，无需加入公共网络。

平台 YAML 只读挂载到 `/data/platform-config/platform.yaml`；源文件缺失会拒绝挂载，不自动创建同名目录。将文件权限设为 `0640`，并把其所属组的数字 GID 写入 `.env` 的 `PLATFORM_CONFIG_GID`，由主 Compose 的 `group_add` 授予非 root 应用读取权限。端口与权限均在主 `docker-compose.yml` 维护，不需要 `docker-compose.override.yml`；旧部署迁移时应移除覆盖文件，避免自动合并旧配置。

---

## 中间件与消息流

RabbitMQ 与 Redis 只通过 Compose 内部网络供后端访问，分别为 rabbitmq:5552、redis:6379，不发布宿主机端口。RabbitMQ 与后端统一注入账号密码及 vhost，Redis 与后端统一注入独立的 Redis 密码。

| 环境变量 | 默认流名称 | 生产方 | 消费方 |
| --- | --- | --- | --- |
| `RABBITMQ_REQUEST_STREAM` | `ingestion-requests` | 子平台 | registry |
| `RABBITMQ_RESULT_STREAM` | `ingestion-results` | registry | 目标子平台 |
| `RABBITMQ_DELETION_REQUEST_STREAM` | `deletion-requests` | 子平台 | registry |
| `RABBITMQ_DELETION_RESULT_STREAM` | `deletion-results` | registry | 目标子平台 |
| `RABBITMQ_FILE_PERMISSION_STREAM` | `file-permission-adjustments` | registry | 目标子平台 |

五个流名必须互不相同。RabbitMQ 容器每次启动幂等声明 durable、非自动删除的 Stream，保留已有流中的消息和 offset。初始化与回查完成后才通过健康检查；后端只检查流是否存在，不补建。

后端等待 RabbitMQ 与 Redis 健康后启动。运行期间 `/health` 只表示应用存活，不持续探测所有中间件；中间件故障时相关业务接口可能返回 503。

生产和开发 Compose 的 RabbitMQ 服务均设置 `init: true`，由 Docker init 作为 PID 1 回收健康检查和 Erlang CLI 遗留的孤儿子进程。Python 启动器继续负责初始化、停止信号转发和等待 broker。不要只依赖启动器的 `server.wait()` 回收其他后代进程；直接使用 docker run 启动该镜像时也需添加 `--init`。健康检查间隔仍为 10 秒。

---

## 环境参数

全部可注入变量见 `.env.example`，Compose 只将 environment 中显式列出的参数传入容器。

| 参数 | 默认值或用途 |
| --- | --- |
| `BACKEND_PORT` | 宿主机 API 端口，默认 22000。 |
| `DOCKER_HOST_GATEWAY` | 宿主机 Docker 网关绑定地址，默认 172.17.0.1，须与实际配置一致。 |
| `PLATFORM_CONFIG_GID` | 平台 YAML 所属组的数字 GID，默认 1000；通过附加组供容器读取。 |
| `PLATFORM_SESSION_TTL_SECONDS` | 平台会话 90 秒。 |
| `PLATFORM_HEARTBEAT_INTERVAL_SECONDS` | 建议心跳 30 秒，须小于会话有效期。 |
| `PLATFORM_SESSION_CLEANUP_INTERVAL_SECONDS` | 失活资源清理间隔 10 秒。 |
| `USER_CACHE_TTL_SECONDS` | 用户登录 TTL 90 秒，有效查询时续期。 |
| `FEEDBACK_OPS_PLATFORM_CODE` | 默认 ops-platform，决定半自动化运维平台角色。 |
| `FEEDBACK_MAX_FILES`、`FEEDBACK_MAX_FILE_BYTES` | 单条用户反馈最多 5 张截图（仅 png/jpg/jpeg/webp），单张最多 10485760 字节（10 MiB）。 |
| `FEEDBACK_MAX_ITEMS_PER_BATCH`、`FEEDBACK_BATCH_ACK_RECEIPT_TTL_SECONDS` | 单活跃反馈收集批次最多 5000 条，结批 ack 回执保留 86400 秒。 |
| `FEEDBACK_RESULT_MAX_PER_PLATFORM`、`FEEDBACK_RESULT_LEASE_SECONDS`、`FEEDBACK_RESULT_RECEIPT_TTL_SECONDS` | 各子平台处理结果队列最多 1000 条，认领租约 300 秒，ack 回执保留 86400 秒。 |
| `IDEA_SUBMISSION_SOURCE_PLATFORM_CODE` | 默认 idea-garden，创意园源平台代号，须与 platform.yaml 一致且不同于 `FEEDBACK_OPS_PLATFORM_CODE`。 |
| `IDEA_SUBMISSION_QUEUE_MAX_SIZE`、`IDEA_SUBMISSION_LEASE_SECONDS`、`IDEA_SUBMISSION_RECEIPT_TTL_SECONDS` | 创意提审与处理结果双向队列各自最多 1000 条，认领租约 300 秒，ack 及去重回执保留 86400 秒。 |
| `PLATFORM_A2A_MAX_INFLIGHT_PER_PLATFORM` | 默认消费窗口 3，范围 1～100；平台 YAML 的 a2a_max_inflight 可覆盖。 |
| `PLATFORM_A2A_MAX_TASKS_PER_PLATFORM` | 子平台未完成请求和顶层未确认单聊反馈各自最多 1000 条。 |
| `PLATFORM_A2A_LEASE_SECONDS` | 请求与单聊反馈租约 300 秒，使用对应 pull 显式续租。 |
| `PLATFORM_A2A_PULL_RECEIPT_TTL_SECONDS` | 领取幂等回执保留 86400 秒，不能短于租约。 |
| `PLATFORM_A2A_COMPLETION_RECEIPT_TTL_SECONDS` | 子平台完成请求、顶层确认单聊反馈的幂等回执保留 86400 秒。 |
| `RABBITMQ_USER`、`RABBITMQ_PASSWORD` | RabbitMQ 首次初始化账号与后端连接身份。 |
| `RABBITMQ_VHOST` | 默认 `/`，同步注入初始化与后端。 |
| `RABBITMQ_REGISTRY_PLATFORM_CODE` | 默认 registry，决定注册中心业务角色。 |
| `REDIS_PASSWORD` | Redis 与后端统一密码，必须非空。 |
| `REDIS_DB`、`REDIS_KEY_PREFIX`、`REDIS_MAX_CONNECTIONS` | 默认 0、middleware-service、20。 |
| `INGESTION_CACHE_*`、`REVIEW_CACHE_*`、`DELETION_CACHE_*`、`DELETION_REVIEW_CACHE_*`、`FILE_PERMISSION_CACHE_*` | 五类独立预取缓存，每个平台每流默认 100 条、4194304 字节原始负载。 |

用户资料、主用户三分区画像、登录 token 映射、平台管理员、用户反馈批次与处理结果队列、创意提审与处理结果双向队列以及平台 A2A 请求及反馈存储在 Redis。平台会话、消息预取与发布锁仍在单进程内存中，保持后端单实例。模板不注入尚未接入的 Stream 保留时间或容量预留参数。

---

## 用户反馈与处理结果队列

使用现有 Redis 与独立截图目录 `/workspace/data/feedback/file` 实现两条完全解耦的协同链路，不新增 RabbitMQ 流。接口契约见后端仓库的[用户反馈与处理结果 API](middleware-service/description/api/feedback.md)，设计与配置见[用户反馈与结果队列服务](middleware-service/description/capability/application/feedback.md)。

- **上行反馈批次链路**（`/middleware-service/api/feedbacks/*`）：由 `ops-platform` 调用 `channel-switch` 控制接收开关（未 `ack` 关闭后重开续接原 `batch_id`）；业务子平台在通道开启时提交反馈与截图，Redis Lua 原子强制「一人一平台一批次限一条」；`ops-platform` 幂等整批 `pull` 并通过 `GET /middleware-service/api/resource/feedbacks/{file_id}` 流式下载截图，修复完成后关闭通道并调用结批 `ack` 统一清除本批缓存与磁盘截图。
- **下行处理结果链路**（`/middleware-service/api/feedback-results/*`）：不按批次隔离，由 `ops-platform` 按 `target_platform_code` 发布单条处理结论，各业务子平台按独立 FIFO 队列单条 `pull`（带认领租约）与单条 `ack`；上行批次 `ack` 不影响下行结果队列中的未消费消息。

升级时重建后端镜像并执行 `docker compose up -d --wait backend`，使新增 `feedback-files` 卷与 `FEEDBACK_*` 参数注入生效。

---

## 创意提审与处理结果队列

使用现有 Redis 实现 `idea-garden` 与 `ops-platform` 之间的双向纯 JSON FIFO 队列，不落盘、不新增数据卷或 RabbitMQ 流。接口契约见[创意提审与处理结果 API](middleware-service/description/api/idea-submission.md)，设计与配置见[创意提审双向队列服务](middleware-service/description/capability/application/idea-submission.md)。

- **上行创意提审队列**（`/middleware-service/api/idea-submissions/*`）：由 `idea-garden` 发布多版本打包提审包并按 `submission_id` 原子去重，`ops-platform` 按 FIFO 顺序单条 `pull`（带认领租约，超期自动回队头）与 `ack`。
- **下行处理结果队列**（`/middleware-service/api/idea-submission-results/*`）：由 `ops-platform` 按 `(submission_id, status)` 去重发布审核或落地状态结果，`idea-garden` 按 FIFO 顺序单条 `pull` 与 `ack`。

升级时确认 `platform.yaml` 已配置 `idea-garden` 与 `ops-platform`，按需在 `.env` 调整 `IDEA_SUBMISSION_*` 参数并执行 `docker compose up -d --build --wait backend`。

---

## 平台 A2A

平台 A2A 使用现有 Redis，不新增 RabbitMQ 流或附件卷。接口与行为以[平台 A2A API](middleware-service/description/api/platform-a2a.md)和[实现说明](middleware-service/description/capability/application/platform-a2a.md)为准。

只有 knowledge-accumulation 可发布广播、首次单聊和续聊请求并读取反馈。子平台必须同时启用 supports_a2a、is_sub_management_platform，并填写非空 a2aresponsibility，才能接收请求与回复。is_management_entry 不授予顶层权限。

平台 YAML 可设置 a2a_max_inflight，必须为 1～100 的整数；省略或 null 时使用环境默认窗口。子平台窗口用于领取请求，knowledge-accumulation 的窗口用于领取单聊反馈，两种消费方向独立。领取自动补齐剩余窗口，无需传 limit。

子平台提交回复即完成原请求，无需 requests/ack。广播反馈按广播 ID 聚合读取并整轮关闭；单聊反馈由顶层逐条领取、确认。Redis 数据由现有 redis-data 卷持久化，运行可靠性沿用下文的 Redis 持久化边界。

升级时按模板补充所需参数和平台窗口，重建后端镜像并执行 `docker compose up -d --wait backend`。新增参数均有默认值，无需覆盖已有 .env 或 platform.yaml，也无需重建中间件数据卷。

---

## 升级与配置变更

分别更新 deploy 与后端仓库，核对已有 `.env` 和 platform.yaml。已有部署补充 REDIS_PASSWORD，不覆盖原凭据，不用示例文件覆盖实际配置。

增加新流或变更 RabbitMQ 初始化脚本时，先启动中间件，再更新后端：

```bash
docker compose build rabbitmq redis backend
docker compose up -d --wait rabbitmq redis
docker compose up -d --wait backend
```

平台 YAML 在后端启动时加载一次；修改后执行 `docker compose restart backend`。修改 `.env` 后执行 `docker compose up -d --wait` 以重建受影响容器，单纯 restart 不会重新注入环境变量。后端重启会让平台访问令牌失效，各平台需重新登录；Redis 中未过期的用户登录状态与 RabbitMQ 消费进度保留。

RabbitMQ 默认账号与 vhost 仅在空卷首次初始化。已有卷修改 `.env` 不会更改 broker 内的现有账号密码或创建新 vhost，需先完成对应账号与权限维护。Redis 密码由启动时环境配置；轮换时同步重建 Redis 与后端容器。更改流名不会迁移原消息或 offset。

已有 RabbitMQ 容器启用 init 必须重新创建，单纯 restart 不会增加 init。仅重建 RabbitMQ 服务并复用原项目名、hostname 和 rabbitmq-data 卷，例如生产目录执行：

```bash
docker compose up -d --no-deps --wait rabbitmq
```

本机开发使用 `docker compose --env-file .env -f docker-compose.dev.yml up -d --no-deps --wait rabbitmq`。重建会短暂中断连接，调用平台需按既有故障恢复规则重连或重新登录；不要删除卷。出现 PIDs 持续增长、健康检查或 docker exec 报 resource temporarily unavailable 时，应检查孤儿进程回收及 Docker 资源，不能仅通过延长健康检查间隔掩盖累积。

用户登录缓存新契约要求 knowledge-accumulation 通过 PUT /middleware-service/api/user/login-cache 写入 userid 和用户 access_token。其他平台 POST 同一路径时用用户 access_token 查询，平台认证仍由请求头 Bearer token 完成；旧值为 1 的登录记录不会被视为新的有效 token 登录，需在用户成功登录后重新写入。

本次用户资料扩展支持 departments 多部门名称列表。总表省略该字段会按 [] 清空原部门，单用户增量更新省略时保留，[] 清空，显式 null 拒绝；旧 Redis 资料缺字段按 [] 读取，无需迁移。单用户资料响应和登录查询响应新增 departments，严格校验响应字段的调用方需同步 DTO。完整契约见[用户 API](middleware-service/description/api/user.md)。

用户资料同时支持 employment_status（employed 在职、resigned 离职），仅作为资料标识，不改变登录、文件权限或管理员判断。全表注册返回 count 和逐用户状态 users；增量更新与登录查询返回当前任职状态，调用方需同步响应 DTO。全表省略状态会按 employed 覆盖原值，增量省略保留旧值，旧资料缺字段按 employed 读取；无需 Redis 数据迁移或新增环境变量。

注册中心现可调用 POST /middleware-service/api/platform/token/verify 只读校验其他平台令牌；已认证平台可调用 POST /middleware-service/api/user/file-permission 按可信 userid 查询本平台文件等级。两者不续期被查询会话或用户登录，具体权限和错误边界见[平台 API](middleware-service/description/api/platform.md)及[用户 API](middleware-service/description/api/user.md)。这些接口复用现有配置，不新增卷或 RabbitMQ 流。

`knowledge-accumulation` 现可通过 POST /middleware-service/api/user/portraits/full-table 全量同步主用户三分区画像（存入独立 Redis Hash，与 `/api/user/full-table` 写入分离，避免 `registry` 误清空画像；`/api/user/full-table` 仅在移除表外用户时级联清理对应画像）。其他已认证平台调用 POST /middleware-service/api/user/info 时将在基础资料中联合返回可选字段 `portrait`（无画像时为 `null`），不新增卷或环境变量，见[用户 API](middleware-service/description/api/user.md)。

---

## 持久化与运维

| 命名卷 | 挂载位置 | 内容 |
| --- | --- | --- |
| `rabbitmq-data` | `/var/lib/rabbitmq` | 流消息、offset 与 broker 数据。 |
| `redis-data` | `/data` | Redis AOF 数据。 |
| `backend-files` | `/workspace/data/ingestion-request/file` | 待入库请求附件，registry ack 后清理。 |
| `deletion-files` | `/workspace/data/deletion-request/file` | 兼容历史带附件删除申请；新删除申请不上传文件。 |
| `feedback-files` | `/workspace/data/feedback/file` | 用户反馈临时截图，仅 `ops-platform` 可读取，结批 `ack` 成功后统一清理。 |

Redis 使用 AOF everysec、无周期 RDB，异常断电不保证零丢失。当前两个中间件均为单节点，不提供高可用；持久卷不能替代备份。不要通过 `docker compose down -v` 更新配置，它会删除持久卷中的业务数据。

```bash
docker compose logs --tail=100 backend rabbitmq redis
docker compose exec redis sh -c 'REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli ping'
docker compose exec rabbitmq rabbitmq-diagnostics -q check_running
```

停止容器可使用 `docker compose stop`，保留命名卷。备份和恢复时需同时考虑 RabbitMQ 消息引用的入库附件，以及 Redis 反馈元数据与 `feedback-files` 卷，保持消息、消费状态和文件的一致性。

原个人助理任务队列已从后端移除，本次同步下线 `assistant-files` 卷及 `ASSISTANT_*` 环境变量；生产升级确认旧卷无保留需求后，可按需手动执行 `docker volume rm` 清理历史孤立卷。

---

## 提交前验证记录

2026-10-22 从两个仓库当前 Git 提交候选范围导出独立快照，未复制实际 .env、platform.yaml、tests、scripts 或 data 中的本机配置。完成三镜像构建、pip check、独立 Compose 首次启动、三服务健康、五流初始化、平台登录、用户 token 写入及姓名查询、registry 管理员总表同步，以及文件权限调整 publish/pull/ack 验证。

验证使用随机凭据、独立项目名、临时端口和新命名卷。结束后已删除本次测试容器、网络和卷，未修改既有部署或业务数据。后端本机 217 项回归测试通过；测试源码按后端白名单策略不提交。

2026-11-02 修复 RabbitMQ 子进程回收：生产和开发 Compose 启用 init。使用原开发卷重建后，RabbitMQ 恢复 healthy，PIDs 从 52774 降至约 40；五个 Stream 的属性和总计 16 条消息与重建前一致。连续五次执行现有健康检查，未发现僵尸进程，采样 PIDs 为 44（与自动健康检查重叠时短暂为 83），没有逐次累积。

另以同一镜像、独立无网络临时容器构造 25 个孤儿子进程：未启用 init 时残留 25 个僵尸进程，启用后为 0；测试容器均已清理。该对照验证回收机制，不将重建前无法进入容器直接枚举的任务全部认定为已确认的僵尸进程。健康检查频率和业务流配置保持原值，未删除数据卷。

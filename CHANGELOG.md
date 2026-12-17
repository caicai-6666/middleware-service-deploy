# 变更记录

---

## 2026-12-17 · 新增主 Agent 双向消息总线、平台智能化准入开关与多群协作通道

| 仓库 | 提交号 |
| --- | --- |
| 后端 `middleware-service` | `6f7cd73` |
| deploy `middleware-service-deploy` | 本次提交 |

- **变更内容**：
  - 后端新增 `agent-channel` 主 Agent 双向异步消息总线（8 个 HTTP 接口）及纯 PDF 临时中转存储与定时清理。
  - 平台配置新增 `supports_agent_channel` 独立布尔开关（默认 `false`），在 `GET /middleware-service/api/platform/list` 返回，并作为非运维业务平台接入 `agent-channel` 与 `agent-group` 的强制准入门禁（`ops-platform` 默认具备总控权限，不受该开关限制）。
  - 后端新增 `agent-group` 智能业务平台多群协作通道（11 个 HTTP 接口），支持服务启动自动初始化 `lobby` 全员协作大群、运维托管专题群全生命周期管理、单群禁言、滑窗频控、连续互 `@` 熔断及全局有序游标聚合拉取。
- **环境变量**：
  - 新增 10 项 `.env` 可配置 `AGENT_CHANNEL_*` 参数（`AGENT_CHANNEL_LEASE_SECONDS`、`AGENT_CHANNEL_DEDUP_TTL_SECONDS`、`AGENT_CHANNEL_MAX_CONTENT_BYTES`、`AGENT_CHANNEL_MAX_QUEUE_DEPTH`、`AGENT_CHANNEL_ALLOWED_PLATFORMS`、`AGENT_CHANNEL_MAX_FILE_BYTES`、`AGENT_CHANNEL_MAX_ATTACHMENTS_PER_MESSAGE`、`AGENT_CHANNEL_UNBOUND_FILE_TTL_SECONDS`、`AGENT_CHANNEL_FILE_TTL_SECONDS`、`AGENT_CHANNEL_JANITOR_INTERVAL_SECONDS`），并在 `docker-compose.yml` 固定注入容器路径 `AGENT_CHANNEL_FILE_DIR=/workspace/data/agent-channel-files`。
  - 新增 12 项 `AGENT_GROUP_*` 参数（`AGENT_GROUP_LOBBY_NAME`、`AGENT_GROUP_LOBBY_DESCRIPTION`、`AGENT_GROUP_MAX_CUSTOM_ROOMS`、`AGENT_GROUP_MAX_MEMBERS_PER_ROOM`、`AGENT_GROUP_MAX_CONTENT_BYTES`、`AGENT_GROUP_MAX_MENTIONS_PER_MESSAGE`、`AGENT_GROUP_MAX_MESSAGES_PER_ROOM`、`AGENT_GROUP_MESSAGE_RETENTION_SECONDS`、`AGENT_GROUP_DEDUP_TTL_SECONDS`、`AGENT_GROUP_RATE_LIMIT_WINDOW_SECONDS`、`AGENT_GROUP_RATE_LIMIT_MAX_MESSAGES`、`AGENT_GROUP_MAX_CONSECUTIVE_AGENT_TURNS`）。
  - 平台配置 `platform.yaml` 需为参与智能化管理的目标业务平台补充 `supports_agent_channel: true`（详见 `platform.yaml.example`）。
- **数据卷 / 迁移**：
  - 新增命名卷 `agent-channel-files`，挂载至 `backend` 容器的 `/workspace/data/agent-channel-files`。无需手动执行 Redis 数据迁移，服务启动时自动初始化或对齐 `lobby` 大群成员；升级旧卷请勿使用 `down -v`。
- **升级命令**：
  ```bash
  docker compose up -d --build --no-deps --force-recreate backend
  ```

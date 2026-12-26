# 砚桥 YQ-02A｜Nexus 源码模块地图

| 项目 | 内容 |
| --- | --- |
| 调查对象 | `https://github.com/nexus-research-lab/nexus` |
| 调查版本 | `v0.4.1`，commit `9e39f58`（`9e39f588830da92bc73dc8591e70935793d36bc8`） |
| 提交日期 | 2026-12-24 10:52:15 +08:00 |
| 许可证 | Apache-2.0 |
| 调查日期 | 2026-12-26 |
| 调查方式 | 只读浅克隆到工作区外的临时目录，静态阅读源码、路由、迁移、测试文件与规范文档 |
| 未执行内容 | 未构建、未运行测试、未启动 Nexus、未调用模型或外部服务；所有“测试存在”均不代表测试通过 |
| 约束遵守 | 未修改 Nexus 源码、未修改砚桥工程代码、未引入 Nexus、未开发 DSH Adapter、未重跑 N01、未改 DSH 配置、未做安全审计 |

## 0. 结论摘要

1. Nexus 是一个以 **Go 后端 + React Web + 桌面壳** 组成的 Agent 工作台宿主。仓库内完整实现了 Agent、Workspace、DM、Room、Goal、WorkGraph、Execution 编排、Project、Automation、Echo、Skill、Connector、Web 工作台和 SQLite/PostgreSQL 持久化等“产品控制面”。
2. **最大的边界不是产品功能，而是运行时**：Agent loop、模型调用、工具循环、上下文压缩、Transcript、记忆抽取与召回、AutoDream 写入等由闭源 `nxs` 运行时（或外部 Claude Code）负责，不在本仓库源码内。仓库只开源了产品宿主、Bridge 适配边界和部分记忆维护编排。
3. **Web 账号与 Team 依赖兄弟仓库 `nexus-control`**：本仓库的 `deploy/docker-compose.yml` 从 `../../nexus-control` 构建 Control 服务；桌面/本地单用户走 `LocalAuthority`，不依赖 Control。团队、在线账号、订阅等能力需要 Control/Relay 配套。
4. 14 个模块中，绝大多数在源码中均有实际实现和接线，不是只有 README 描述。主要“只有数据结构/部分接线”的点包括：Project 设置中的协调者/线程模型等字段只存不用、Project 旧 `goal` 字段保留但前端不再写入、`echo_attempts` 已被迁移退役、`providers` 包中若干 OAuth Provider 未进入 Connector 目录。
5. 对砚桥最关键的复用结论：**直接复用 Nexus 产品宿主与数据模型，不重写 Agent/Room/Goal/WorkGraph/Automation 等能力；把 DSH 适配限制在 Runtime/Bridge 边界；同时明确主智能体当前固定跑 `nxs`、普通 Agent 的 runtime 类型是用户级全局偏好而非按 Agent 配置**。这两点会直接影响砚桥后续 Runtime 方案。

---

## 1. Nexus 整体源码目录结构

仓库约 4,577 个文件。顶层结构如下（文件数为静态统计，含测试与资源）：

```text
nexus/
├── cmd/            18 个文件   可执行入口：nexus-server、nexusctl、nexuscfg、nexus-runtime-launcher、nexus-delta、nexus-cli-shim
├── db/            322 个文件   迁移：migrations/sqlite 与 migrations/postgres 各 161 个 SQL
├── deploy/         13 个文件   Dockerfile、docker-compose、nginx 等部署资产
├── desktop/       159 个文件   Windows WPF/WebView2、macOS AppKit/WKWebView、Chrome 扩展
├── docs/           63 个文件   架构、规范、指南、测试说明
├── internal/     1689 个文件   Go 后端主体
├── scripts/        49 个文件   开发、检查、桌面打包脚本
├── skills/         98 个文件   20 个随包 Skill 目录（含 automation、goal-manager、execution-orchestrator 等）
├── tools/           4 个文件   trimcheck 等开发工具
├── web/          2136 个文件   React/Vite 前端、browser-tests、smoke-tests
├── AGENTS.md / CLAUDE.md / design.md
├── go.mod / go.sum            Go 1.26.6；桥接依赖 nexus-agent-sdk-bridge v0.3.2
├── makefile                   TAG ?= 0.4.1
└── README.md / README_zh.md
```

`internal/` 的主要分层与规模：

| 目录 | 文件数 | 职责 |
| --- | ---: | --- |
| `internal/app` | 52 | 应用装配、HTTP/WebSocket 组合根、execution/goal/workgraph 的 app 适配 |
| `internal/service` | 824 | 领域服务：agent、workspace、dm、room、goal、orchestration、project、automation、echo、skills、connectors、runtimehost 等 |
| `internal/storage` | 245 | SQL 仓储、workspace JSONL/transcript、输入队列、Room ledger |
| `internal/handler` | 133 | HTTP/WebSocket 边界：agent、room、goal、execution、project、automation、echo、skill、connector、workspace 等 |
| `internal/runtime` | 96 | Runtime Manager、Client 适配、Round/Interrupt/Subagent、Permission、AutoDream 调用、进程策略 |
| `internal/mcp` | 77 | 宿主统一 `nexus` MCP、`nexus.command` 领域命令、Feishu Docx/Connector 授权等 MCP 工具 |
| `internal/protocol` | 34 | HTTP/WS/前端/Runtime 共享协议模型 |
| `internal/connectors` | 39 | Provider 注册、OAuth/Device、凭据加密、Feishu Docx 客户端、应用注册 |
| `internal/message` | 23 | Runtime 事件到消息投影、去重、结果/工具调用/附件处理 |
| `internal/chat` | 15 | DM/Room 的领域映射、mention、handoff、可见性投影 |
| `internal/automation` | 19 | Automation 类型、调度计算、运行态、任务搜索 |
| `internal/echo` | 1 | Echo 领域模型与默认策略 |
| `internal/infra` | 73 | 文件系统、认证上下文、日志、confinedfs、duework、hostmemory 等 |
| `internal/migration` | 17 | 状态根/工作区迁移与修复 |
| `internal/cli` | 26 | `nexusctl` / `nexuscfg` CLI |

架构边界可对照 `docs/nexus-architecture-blueprint.md:14-24`、`:64-66`、`:117-129`：Product → Bridge → Runtime；Product 不直接依赖闭源 Runtime；`nxs` 及其内部 SDK 不进入本仓库源码或构建依赖。

---

## 2. 14 个模块的源码位置、入口、实现、测试与复用判断

> 证据等级约定：
> - **[已实现/已接线]**：源码中存在完整实现，且能从路由/服务/存储/运行时装配中看到调用链。
> - **[外部依赖]**：本仓库有宿主实现，但关键执行依赖闭源 `nxs`、外部 Claude Code、兄弟 `nexus-control` 或第三方服务。
> - **[仅数据/部分接线]**：有字段、结构或历史迁移，但当前未接入实际行为。
> - **[仅文档/未找到实现]**：只在文档或规范中看到，源码中未找到对应实现。
> - **[未运行验证]**：本次仅静态调查，未构建、未运行、未调用外部服务。

### 2.1 Agent 创建、管理与配置

- **源码位置**
  - 服务：`internal/service/agent/`（`crud.go`、`service.go`、`ready.go`、`factory_record.go`、`runtime_settings.go`、`workspace.go`、`deletion.go`、`prompt_*.md`、`managed_skills.go`、`contacts.go`、`creation_request.go`）
  - 仓储：`internal/storage/agentrepo/`（`sql.go`、`model.go`、`scan.go`、`contacts.go`、`creation_request.go`）
  - 协议：`internal/protocol/agent.go`
  - HTTP：`internal/handler/agent/`；路由 `internal/app/server/routes.go:302-318`
  - 前端：`web/src/features/agents/`、`web/src/pages/contacts/`、`web/src/features/contacts/`
  - 迁移：`db/migrations/sqlite/00001_initial.sql`、`00050_agent_skill_ids.sql`、`00056_agent_disabled_skill_ids.sql`、`00101_agent_connector_ids.sql`、`00121_agent_business_tags.sql`、`00126_agent_creation_requests.sql`
- **核心入口与调用关系**
  - `POST /nexus/v1/agents` → `handler/agent.HandleCreateAgent` → `agent.Service.CreateAgent`（`internal/service/agent/crud.go:215-220`）
  - 创建流程：生成 Agent ID/Workspace 路径 → 打开受限 workspace → 写 `AGENTS.md`/情绪状态 → 初始化 workspace → `agentrepo.SQLRepository.CreateAgent`（`internal/storage/agentrepo/sql.go:91-130`，事务写入 `agents`/`profiles`/`runtimes`）
  - 主智能体：`EnsureReady`（`internal/service/agent/ready.go:17-92`）按 owner 自动创建 `is_main=true` 的默认 Agent
  - 配置更新：`UpdateAgent`（`internal/service/agent/crud.go:294-305`）→ `runtime_version` CAS → 同步 `.nexus/settings.json` 非敏感投影（`internal/service/agent/runtime_settings.go:19-55`）
  - 删除：`DeleteAgent` → `applyAgentDeletion`（`internal/service/agent/deletion.go:14-72`）→ 先删持久身份，再清理 Task/Session/Goal/Transcript/Workspace
  - 通讯录/私域：`service/agent/contacts.go`、`handler/agent/communication.go`、`handler/room/agent_private_domain.go`
- **实际实现**
  - Agent CRUD、名称校验（2–40 字符，中英文/数字/空格/下划线/连字符）、幂等创建请求、主智能体、Profile 模板、头像、描述、业务/风格标签、联系人、私域会话投影、删除级联。
  - 每 Agent 配置：`provider`、`model`、`permission_mode`、`allowed_tools`、`disallowed_tools`、`max_turns`、`max_thinking_tokens`、`mcp_servers`、`connector_ids`、`skill_ids`、`disabled_skill_ids`、`setting_sources`。
  - 默认普通 Agent 绑定 `imagegen`、`visualize`、`automation`、`goal-manager`、`execution-orchestrator`、`computer-use`、`nexus-configuration`、`nexus-product-guide`；主智能体额外绑定 `nexus-manager`（`internal/service/agent/factory_record.go:126-140`、`managed_skills.go:17-21`）。
  - Runtime 类型选择在 `internal/service/runtimeselection/service.go:72-151`：普通 Agent 使用用户偏好 `agent_runtime_kind`；**主智能体固定为 `nxs`**（`internal/service/runtimeselection/service.go:252-259`）。当前只有 `nxs` 与 `claude` 两种（`internal/runtime/provider/compatibility.go:5-10`）。
- **相关测试（仅静态存在，未执行）**
  - `internal/service/agent/service_test.go`、`agent_internal_test.go`、`runtime_settings_memory_test.go`
  - `internal/handler/agent/agent_handler_test.go`、`subagent_task_security_test.go`
- **是否可被砚桥直接复用**
  - **可以直接复用**。Agent CRUD、配置、主智能体、联系人、删除清理与 Web 管理界面均在仓库内实现并接线。
- **配置或二次开发**
  - 必须配置 LLM Provider/模型；否则启动会警告且 Agent 调用失败。
  - 需要明确：当前**不支持按 Agent 选择 runtime 类型**，只支持用户级全局 `agent_runtime_kind`；主智能体固定 `nxs`；Workspace 路径由系统生成，不支持自定义 Agent 工作目录。
  - 若砚桥需要“每个 Agent 不同执行环境/主智能体跑 DSH”，需要二次开发 runtime 选择与主智能体假设。
- **尚未确认**
  - 实际模型调用、runtime 启动、Web 创建/编辑流程未运行验证。
  - `nxs` 对 `options` 中全部字段的实际消费情况无法在本仓库确认。
- **状态判定**：**[已实现/已接线]**；运行依赖 `nxs`/Provider，**[未运行验证]**。

### 2.2 Agent Workspace

- **源码位置**
  - 服务：`internal/service/workspace/`（`initializer.go`、`initializer_templates.go`、`initializer_skill.go`、`host_skills*.go`、`user_skills.go`、`file.go`、`files.go`、`file_tree.go`、`mutation.go`、`upload.go`、`memory.go`、`live*.go`、`path.go`、`platform_skills.go`）
  - 存储：`internal/storage/workspace/`（`paths.go`、`confined_path.go`、`overlay_replay.go`、`input_queue*.go`、`transcript_*.go` 等）
  - HTTP：`internal/handler/workspace/handlers.go`；路由 `internal/app/server/routes.go:319-332`
  - 前端：`web/src/features/conversation/room/workspace/room-workspace-view`、`web/src/features/memory/`
  - 迁移/规范：`docs/specs/workspace-isolation-spec.md`
- **核心入口与调用关系**
  - Agent 创建/`EnsureReady` → `InitializeAgentWorkspace` → `EnsureInitializedOnceForAgentAt`（`internal/service/workspace/initializer.go:39-108`）
  - 初始化内容：创建 `.agents`、`.claude`，写 `AGENTS.md`、`USER.md`、`SOUL.md`、`TOOLS.md`（主智能体只写 `USER.md`/`SOUL.md`，`initializer_templates.go:13-83`），写 `.agents/emotion.json`，部署托管 Skill，准备 runtime CLI shim（`initializer.go:234-258`）
  - 文件 API：`GET /agents/{id}/workspace/tree|files|search|memory|file|download`、`PUT .../file`、`POST .../upload|entry`、`PATCH .../entry`、`DELETE .../entry`（`routes.go:319-332`）
  - 文件写入/读取均经 `confinedfs` 绑定 workspace 根，拒绝符号链接/路径逃逸；文件修改带 `expected_revision` 冲突检测（`handler/workspace/handlers.go:122-149`）
- **实际实现**
  - 工作区初始化、模板文件、受限文件树/懒加载目录、文件名搜索、批量 stat、文件读写、创建/重命名/删除、上传（含去重）、下载/内联预览、桌面端 reveal、实时文件事件。
  - `MEMORY.md` 与 `memory/` 的只读投影、正文记忆删除并同步清理索引（`internal/service/workspace/memory.go:62-116`）；**初始化阶段不创建 `MEMORY.md`**，测试明确期望初始只有 `AGENTS.md`/`USER.md`/`SOUL.md`/`TOOLS.md`，见 `internal/service/workspace/service_test.go:120-140`。
  - 平台/宿主/用户/Agent 私有 Skill 的部署与运行时可见性投影（`initializer_skill.go`）。
- **相关测试（仅静态存在，未执行）**
  - `internal/service/workspace/service_test.go`、`file_tree_test.go`、`initializer_and_skills_test.go`、`live_diff_test.go`、`walk_permission_unix_test.go`
  - `internal/storage/workspace/` 下 10 个测试文件
  - `internal/handler/workspace/large_file_integration_test.go`、`mutation_failure_integration_test.go`、`revision_integration_test.go`、`tree_integration_test.go`
- **是否可被砚桥直接复用**
  - **可以直接复用**。Workspace 是文件系统接口，不绑定具体 Agent runtime；适合作为砚桥的本地成果/工作目录基础。
- **配置或二次开发**
  - 配置 `WORKSPACE_PATH`/`NEXUS_STATE_ROOT`；Linux 多用户隔离需 `NEXUS_RUNTIME_ISOLATION_MODE=enforce` 与 launcher。
  - 若 DSH 作为 runtime，需要适配 DSH 对 `AGENTS.md`、`.agents/skills`、`.nexus/settings.json`、workspace 根目录约定的读取/写入；当前仓库只实现了对 `nxs`/Claude 的投影约定。
  - 若砚桥要做全文知识检索/文档索引，属于后续知识中心能力，不是 Workspace 现有能力。
- **尚未确认**
  - 大文件、Office/PDF 预览、桌面 reveal、实际 runtime 写入行为未运行验证。
  - `MEMORY.md` 的实际生成与召回完全依赖 `nxs`，本仓库只做读取/删除投影。
- **状态判定**：**[已实现/已接线]**；runtime 写入路径依赖 `nxs`，**[未运行验证]**。

### 2.3 DM 和 Rooms 多 Agent 协作

- **源码位置**
  - DM：`internal/service/dm/`（`service.go`、`request.go`、`round.go`、`fork.go`、`input_queue.go`、`main_inbox*.go`、`resident_target.go`、`runtime_client*.go`、`goal_*.go`、`subagent_task.go`）
  - Room：`internal/service/room/`（`crud.go`、`service.go`、`agent_resolution.go`、`member.go`、`conversation_crud.go`、`conversation_fork.go`、`private_domain.go`）与 `internal/service/room/realtime/`（`chat.go`、`public_mentions.go`、`input_queue.go`、`public_handoff.go`、`directed_message.go`、`execution*.go`、`goal_*.go`、`recovery.go`）
  - 共用宿主：`internal/service/runtimehost/`（`host.go`、`agent_round.go`、`goal.go`、`runtime_wake_gate.go`）
  - 领域映射：`internal/chat/dm/`、`internal/chat/room/`（mention、handoff、可见性投影）
  - 协议/存储：`internal/protocol/room.go`、`internal/storage/roomrepo/`、`internal/storage/workspace/room_*`、`internal/storage/inbox/`
  - HTTP/WS：`internal/handler/room/`、`internal/handler/websocket/`；路由 `internal/app/server/routes.go:367-391`、`internal/app/server/routes.go:280`（`/chat/ws`）
  - 前端：`web/src/pages/room/`、`web/src/features/conversation/room/`、`web/src/pages/contacts/`
- **核心入口与调用关系**
  - DM：`GET /rooms/dm/{agent_id}` → `room.Service.EnsureDirectRoom`（`internal/service/room/crud.go:18-35`）创建/获取 `room_type=dm` 的 Room；聊天通过 WebSocket `/nexus/v1/chat/ws` → `handler/websocket/control.go:183-224` → `dm.Service.HandleRealtimeChat`（`internal/service/dm/request.go:34-43`）
  - Room：`POST /rooms`、`POST /rooms/{id}/members`、`POST /rooms/{id}/conversations` 等（`routes.go:367-388`）；聊天 → `roomRealtime.HandleChat`（`internal/service/room/realtime/chat.go:165-248`）→ `prepareRoomChat` → 目标解析 → round/slot → `runtimehost.ExecuteAgentRound` → `runtime.Manager` → Bridge → `nxs`/Claude
  - 用户输入目标解析：显式 `target_agent_ids` → 正文 `@` 别名 → `host_agent_id` 且 `host_auto_reply_enabled` → 否则不启动 Agent（`docs/specs/room-collaboration-spec.md:89-103`）
  - Agent 公区 `@`：source slot 成功后由 `collectPublicMentionWakes`（`internal/service/room/realtime/public_mentions.go:37-142`）创建幂等 handoff，写入 ledger，进入目标 guide/queue/新轮
  - Room 输入队列：`HandleInputQueue`（`internal/service/room/realtime/input_queue.go:114-241`），支持 enqueue/delete/reorder，幂等与恢复
- **实际实现**
  - DM：持久会话、主窗口/Project 协调者/线程常驻会话、inbox、运行中输入（guide/queue）、JSONL 输入队列、历史/分叉（fork）、外部 IM 回复、Goal/Execution 上下文。
  - Room：Group Room 成员/群主/参与暂停、话题对话/分叉、公区消息、`@` mention 与 durable handoff、私域 directed message、回复路由、公开/私域可见性、输入队列、共享实时快照、执行/评审 outbox 对接、取消/恢复、Room 级 Skill。
  - **重要约束**：DM 允许主智能体作为唯一成员；**Group Room 禁止主智能体进入成员列表**（`internal/service/room/agent_resolution.go:72-108`、`crud.go:57-64`）。主智能体通过主窗口/Project 协调者/线程工作，不直接作为 Room 成员。
- **相关测试（仅静态存在，未执行）**
  - `internal/service/dm/`：`chat_test.go`、`input_queue_test.go`、`goal_lifecycle_test.go`、`goal_runtime_test.go`、`round_runner_test.go`、`runtime_session_test.go`、`main_inbox_test.go`、`rewrite_test.go`、`coordinator_session_test.go` 等
  - `internal/service/room/`：`room_test.go`、`runtime_test.go`；`realtime/` 下 `chat_delivery_test.go`、`collaboration_test.go`、`execution_test.go`、`goal_lifecycle_test.go`、`goal_runtime_test.go`、`guidance_and_state_test.go`、`integration_test.go`、`lifecycle_test.go`、`queue_test.go`
  - `internal/chat/room/room_chat_test.go`、`internal/handler/websocket/*_test.go`、`internal/storage/workspace/room_history_test.go`
- **是否可被砚桥直接复用**
  - **可以直接复用**。DM/Room 的协作协议、队列、handoff、持久化与前端界面均在仓库内实现。
- **配置或二次开发**
  - 需要创建非主智能体作为 Room 成员；配置模型/Provider；Room 群主接管与 Room Skill 可选。
  - 若砚桥要让 DSH 作为 Room 成员执行，需要 DSH Runtime 适配；当前只有 `nxs`/Claude。
  - 在线 Team/跨机器协作依赖 `nexus-control` + Relay，不在本仓库内。
  - 若业务上希望主智能体直接进入 Group Room，需要修改 `normalizeGroupAgentIDs`/`ensureGroupMemberAgent` 的明确约束，属于二次开发。
- **尚未确认**
  - 真实多 Agent Room round、`@` 解析、handoff 唤醒、WS 重连快照、输入队列恢复未运行验证。
  - 外部 IM/Team 通道依赖外部服务和 Control，未验证。
- **状态判定**：**[已实现/已接线]**；Runtime 执行依赖 `nxs`/Claude，**[未运行验证]**。

### 2.4 Goals

- **源码位置**
  - 服务：`internal/service/goal/`（`service.go`、`transition.go`、`lifecycle.go`、`continuation.go`、`tool.go`、`steering.go`、`usage*.go`、`objective*.go`、`room.go`、`runtime.go`、`cleanup.go`、`execution_binding.go`、`resume.go`）
  - 关联服务：`internal/service/goalobjective/`、`internal/service/goalexecution/`、`internal/service/objectivealignment/`
  - 存储：`internal/storage/goal/`（`repository.go`、`create.go`、`event.go`、`continuation_plan.go`、`usage_*.go`）
  - 协议：`internal/protocol/goal.go`
  - HTTP/WS：`internal/handler/goal/`、`internal/app/goal/`、`internal/handler/websocket/goal_rpc_*`；路由 `internal/app/server/routes.go:503-516`
  - MCP：`internal/mcp/command/goal/`（`operation/registry.go`）
  - Skill：`skills/goal-manager/SKILL.md`
  - 迁移：`00025_session_goals.sql`、`00026_goal_codex_statuses.sql`、`00027_goal_budget_token_total.sql`、`00028_goal_remove_cleared_status.sql`、`00051_goal_token_totals.sql`、`00052-00055_goal_usage_*.sql`、`00058_goal_event_orphan_cleanup.sql`、`00099_goal_actual_token_zero_repair.sql`、`00104_goal_continuation_plans.sql`、`00105_goal_only_orphan_binding_recovery.sql`、`00113_remove_goal_execution_tool_surface.sql`、`00114_goal_command_receipts.sql`
  - 前端：`web/src/features/conversation/shared/goal/`、`web/src/lib/api/conversation/goal-api.ts`
- **核心入口与调用关系**
  - HTTP：`GET /goals/current`、`POST /goals`、`PATCH /goals/{id}`、`POST /goals/{id}/pause|resume|clear`、`GET /goals/{id}/events|usage|execution-binding`（`routes.go:503-516`）
  - WebSocket：`set_goal` 转为 `/goal <objective>` host command；`/goal` 由 `service/slashcommand` 路由到 Goal command；模型通过 `nexus.command` domain `goal` 调用 5 个操作：`get_goal`、`create_goal`、`retarget_goal`、`audit_objective_alignment`、`update_goal`（`internal/mcp/command/goal/operation/registry.go:13-21`）
  - 创建：`goal.Service.Create`（`internal/service/goal/service.go:77-207`）→ 校验 owner/session/lead → 写 Goal + 事件 + usage scope → 可触发 continuation
  - 状态机：`changeStatus` → `canTransition`（`internal/service/goal/transition.go:227-291`）；模型完成/阻塞入口 `CompleteByModel`/`BlockByModel`（`internal/service/goal/tool.go:17-46`）
  - 续跑：`PlanContinuationForSession`（`internal/service/goal/continuation.go:95-114`）→ 受 `GoalAutoContinueEnabled`、预算、最大续跑次数、抑制状态约束 → DM/Room 起内部 round
  - Goal 与 Execution 绑定：`goalexecution.NewExplicitExecutionCoordinator`（`internal/service/goalexecution/execution.go:83-91`），支持 Goal-only、WorkGraph-only、Goal+WorkGraph 三种模式
- **实际实现**
  - Goal 状态：`active`、`paused`、`complete`、`blocked`、`budget_limited`、`usage_limited`（`internal/protocol/goal.go:15-25`）。
  - 预算/用量：token 预算、实际 token、输入/输出/缓存/推理 token、运行时间；usage scope 与 source checkpoint/evidence；预算耗尽转 `budget_limited`，运行时用量限制转 `usage_limited`。
  - 自动续跑：Goal continuation 计划、lease/claim、抑制（no_progress/runtime_failure/user_stopped）、恢复、最大续跑次数；Room lead/creator 身份与协作归因。
  - 完成审计：Objective Alignment、Goal+Execution 完成 readiness、Room 完成 readiness；Goal 事件审计；Goal command receipts。
  - 用户控制：暂停/恢复/清除、目标 retarget、版本/修订 CAS、owner 鉴权。
- **相关测试（仅静态存在，未执行）**
  - `internal/service/goal/continuation_test.go`、`lifecycle_test.go`、`objective_test.go`、`ownership_test.go`、`usage_test.go`
  - `internal/storage/goal/repository_test.go`、`usage_test.go`
  - `internal/service/goalexecution/coordinator_test.go`
  - `internal/mcp/command/goal/operation/registry_test.go`、`result_test.go`
- **是否可被砚桥直接复用**
  - **可以直接复用**。Goal 的状态机、预算、续跑、审计、Room 协作和 UI 均较完整。
- **配置或二次开发**
  - 配置 `NEXUS_GOAL_ENABLED`、`NEXUS_GOAL_AUTO_CONTINUE_ENABLED`、`NEXUS_GOAL_MAX_CONTINUATIONS_PER_RUN`、Provider/模型。
  - 若 DSH 作为执行 runtime，DSH 需要能调用 `nexus.command`/goal-manager Skill（或宿主提供等价命令入口），否则 Goal 续跑/模型完成/阻塞无法工作。
  - 不建议重写 Goal 状态机；砚桥只需在目标/项目层做映射。
- **尚未确认**
  - 真实续跑、token 结算、Room Goal 完成审计、模型调用未运行验证。
  - `goal_events` 与 UI 展示的一致性未运行验证。
- **状态判定**：**[已实现/已接线]**；续跑与用量依赖 Runtime，**[未运行验证]**。

### 2.5 WorkGraphs

- **源码位置**
  - 编排服务：`internal/service/orchestration/`（`service.go`、`plan_document.go`、`plan_document_contract.go`、`plan_proposal.go`、`plan_materialization.go`、`plan_validation.go`、`dispatch.go`、`review_dispatch.go`、`outbox.go`、`command_*.go`、`completion_audit*.go`、`runtime_graph*.go`、`work_binding.go`、`work_retry.go`、`background_coordinator.go`）
  - 模板/沉淀：`internal/service/workgraphworkflow/`（`service.go`、`builtins.go`、`methodology_builtins.go`、`authoring.go`、`draft_state.go`、`save_confirmation.go`、`parameters.go`）
  - 存储：`internal/storage/orchestration/`（`execution.go`、`plan.go`、`assignment.go`、`attempt.go`、`submission.go`、`review_dispatch.go`、`dispatch.go`、`runtime_graph.go`、`workgraph.go`、`background_deadline.go`）与 `internal/storage/workgraphworkflow/`
  - 协议：`internal/protocol/execution.go`、`execution_plan_proposal.go`、`execution_view.go`、`execution_runtime_graph.go`、`workgraph_workflow.go`
  - MCP：`internal/mcp/command/execution/operation/`（`adapter.go`、`plan.go`、`work.go`、`workflow.go`、`goal.go`）
  - HTTP：`internal/handler/execution/handlers.go`；路由 `internal/app/server/routes.go:519-590`
  - App 适配：`internal/app/workgraph/adapter.go`、`internal/app/execution/`
  - Skill/规范：`skills/execution-orchestrator/`、`docs/specs/execution-orchestration-spec.md`、`docs/specs/execution-graph-spec.md`、`docs/guides/workgraph-methodology-templates.zh-CN.md`
  - 前端：`web/src/features/conversation/shared/execution/`、`web/src/features/capability/workgraph-distillations/`
  - 迁移：`00061_execution_orchestration.sql`、`00064_runtime_execution_graph.sql`、`00070_execution_plan_proposals.sql`、`00097-00103_execution_*.sql`、`00116_workgraph_workflows.sql`、`00118-00119_*.sql`、`00144_workgraph_artifact_contracts.sql`、`00160-00168_workgraph_*.sql`
- **核心入口与调用关系**
  - 模型入口：`nexus.command` domain `execution`。核心操作见 `internal/mcp/command/execution/operation/adapter.go:340-369`：`get_execution`、`prepare_plan_execution`、`plan_execution`、`abandon_execution`、`assign_work`、`assign_work_batch`、`configure_dispatch`、`record_checkpoint`、`submit_work`、`review_work`、`block_work`、`resume_work`、`take_over_work`、`audit_execution_alignment`、`promote_execution_to_goal`。
  - 模板/草图操作：`workflow.go` 的 `BuildWorkGraphAuthoring` 提供 6 个库/草图操作（`inspect_workgraph_library`、`extract_workgraph_preview`、`get_workgraph_preview`、`revise_workgraph_preview`、`select_workgraph_preview_revision`、`save_workgraph_preview`）；隐藏编辑/提炼会话另有 `revise_workgraph_preview`、`select_workgraph_preview_revision`、`distill_workgraph`。
  - 创建：`prepare_plan_execution` 校验 Plan Document → `plan_execution` 物化不可变 Plan Revision 与 Work Item；`goal_binding` 可取 `none/current/inherit`，只有 sealed proposal 才能绑定 Goal。
  - 责任流转：`assign_work`/`assign_work_batch` → durable outbox → `app/execution` → DM/Room 起 work-bound round；`submit_work` → `review_work` → Acceptance；`take_over_work`/`block_work`/`resume_work`/`configure_dispatch`/`record_checkpoint` 支持重试、阻塞、恢复、自动派发策略与检查点。
  - 后台协调：`background_coordinator.go:75-196` 通过 duework loop 消费 cancellation/Room/review outbox，并做 subagent/恢复 saga；`storage/orchestration` 持久化所有状态。
  - 历史/视图：`GET /executions/latest|history|{id}|{id}/graph-node`、`POST /executions/{id}/recover|retry`（`routes.go:519-543`）读取 managed WorkGraph 历史与 Runtime Graph 投影；`GET/POST /workgraph/*` 管理模板库/草图/编辑器。
- **实际实现**
  - 受管 WorkGraph：Execution（active/waiting/paused/completed/failed/cancelled/superseded）、不可变 Plan Revision、稳定 Work Item + 不可变 Spec、硬/软依赖、输出范围 claim、Assignment、Attempt、Submission、Acceptance、Review Dispatch、Cancellation Dispatch、Completion Audit、Outbox、Checkpoint、Dispatch Policy、Subagent reconciliation。
  - 三种产品模式：Goal-only、WorkGraph-only、Goal+WorkGraph；Goal/Execution binding 有 `standalone/reserved/pending/confirmed/conflict` 五态（`docs/specs/execution-orchestration-spec.md:157-177`）。
  - 模板/沉淀：13 个内置模板（4 个执行导向 + 9 个方法论模板，`builtins.go:54`、`methodology_builtins.go:12`），支持从完成态 Execution 提取草图、版本化编辑、保存为命名 WorkGraph、动态 Slash 命令展开（`service/workgraphworkflow/service.go:178-259`、`:554-589`）。
  - Runtime Graph：独立记录 Agent/Subagent/Tool/Gate 节点与 invoke/spawn/guard/loop_back/retry 边，只读合并进 ExecutionGraphView，不是 WorkGraph 责任状态（`docs/specs/execution-graph-spec.md:16-27`）。
  - 重要区分：普通聊天、Goal-only、Room `@` mention **不会自动产生 WorkGraph**；必须由模型/用户显式调用 Execution 命令并物化 Plan。
- **相关测试（仅静态存在，未执行）**
  - `internal/service/orchestration/`：`service_test.go`、`plan_test.go`、`dispatch_test.go`、`execution_view_cache_test.go`、`recovery_test.go`、`runtime_graph_test.go`、`work_binding_test.go`、`context_and_admission_test.go`
  - `internal/storage/orchestration/`：`dispatch_test.go`、`execution_test.go`、`plan_proposal_test.go`、`repository_test.go`、`runtime_graph_test.go`
  - `internal/storage/workgraph_integration_test.go`、`workgraph_runtime_test.go`、`workgraph_read_benchmark_test.go`
  - `internal/handler/execution/handlers_test.go`、`recovery_test.go`、`graph_node_test.go`
  - `internal/app/server/workgraph_test.go`
  - `internal/service/workgraphworkflow/service_test.go`、`save_metadata_test.go`
  - `internal/mcp/command/execution/operation/handler_test.go`、`workflow_and_round_test.go`
- **是否可被砚桥直接复用**
  - **可以直接复用，但复杂度高**。这是 Nexus 最重的模块之一，涵盖责任状态机、持久 outbox、恢复、模板、前端画布与命令协议。
- **配置或二次开发**
  - 基本无需配置；需要 Runtime 支持 `nexus.command`/MCP 与 `execution-orchestrator` Skill。
  - 业务自定义优先通过“保存命名 WorkGraph 模板”或新增 Skill/模板实现，不建议改核心编排状态机。
  - 若 DSH 作为执行 runtime，需保证其能调用 `nexus.command` 并遵循 `execution_context`/`allowed_actions`；否则只能复用宿主状态模型，无法完成真实执行。
- **尚未确认**
  - 真实模型驱动的 Plan 物化、多 Agent 派发、评审回交、取消/重试、模板保存与前端画布未运行验证。
  - 内置模板共 13 个，方法论文档列出 12 个（代码多 `decision-brief`），属于文档清单差异，不影响实现判断。
- **状态判定**：**[已实现/已接线]**；执行依赖 Runtime，**[未运行验证]**。

### 2.6 Execution

- **源码位置**
  - Runtime：`internal/runtime/`（`manager.go`、`client.go`、`round.go`、`lifecycle.go`、`interrupt.go`、`resources.go`、`sandbox.go`、`autodream.go`、`subagent_*.go`、`goal_*.go`、`exec/`、`permission/`、`provider/`、`clientopts/`、`workspaceisolation/`）
  - 会话宿主：`internal/service/runtimehost/`、`internal/service/dm/round.go`、`internal/service/room/realtime/execution*.go`
  - 编排/执行：`internal/service/orchestration/`、`internal/app/execution/`（`cancellation.go`、`recovery.go`、`scheduled_dispatch.go`、`command_context.go`）
  - 消息投影：`internal/message/`（`processor.go`、`event_mapper.go`、`reducer.go`、`task_event.go`、`workgraph_artifact.go`）
  - 启动入口：`cmd/nexus-server/main.go`、`cmd/nexus-runtime-launcher/main.go`
  - 桥接依赖：`go.mod` 中 `github.com/nexus-research-lab/nexus-agent-sdk-bridge v0.3.2`
  - 规范：`docs/nexus-architecture-blueprint.md`、`docs/specs/execution-orchestration-spec.md`、`docs/specs/permission-runtime-spec.md`、`docs/specs/failure-recovery-spec.md`
- **核心入口与调用关系**
  - DM：`dm.roundRunner.run`（`internal/service/dm/round.go:99-183`）→ `executeRound` → `service.ExecuteAgentRound`（`runtimehost`）→ `runtime.Manager` → Bridge client → `nxs`/Claude。
  - Room：`roomRealtime` 的 slot 执行复用 `runtimehost`，每个成员独立 runtime session；`execution_runtime.go` 等处理 work/review binding、协调轮、取消。
  - Runtime Manager：`internal/runtime/manager.go:52-74` 管理 `session_key → Client`、运行中 round、subagent、background task、资源准入；`internal/runtime/client.go:22-37` 定义宿主所需最小 Client 能力。
  - 编排驱动：`service/orchestration` 的 outbox → `internal/app/execution`（`scheduled_dispatch.go`、`recovery.go`、`cancellation.go`）→ DM/Room/runtime；取消支持精确 Room slot 或 runtime round（`cancellation.go:48-107`）。
  - 模型工具面：`internal/app/runtime/` 组装统一 `nexus` MCP 与 Connector MCP（`app_services.go:540-573`）；`internal/mcp/command/tool.go:35-133` 统一暴露 Goal/Execution/Computer/Automation/Subagent/FollowUp/Thread domain。
- **实际实现**
  - Session/Round 生命周期、并发准入、资源上限、空闲回收、进程策略指纹、流式事件、中断/取消、权限请求与回调、工具策略、Subagent 生命周期、上下文用量、Goal usage 记账、Execution 上下文注入、Runtime Graph 观察、outbox 恢复、崩溃重启恢复。
  - 隔离与安全：`confinedfs`、workspace isolation、Linux UID/GID + Landlock launcher、桌面沙箱、工具权限、owner/agent/session 授权；见 `internal/runtime/workspaceisolation/`、`docs/specs/workspace-isolation-spec.md`。
  - **不在仓库内**：Agent loop、模型请求与 Provider 适配（`nxs`）、工具循环、Transcript 权威写入、Compact、记忆抽取/召回/AutoDream 写入、Session Fork 的 runtime 实现。
- **相关测试（仅静态存在，未执行）**
  - `internal/runtime/manager_test.go`、`authority_test.go`、`client_message_test.go`、`execution_context_test.go`、`sandbox_and_policy_test.go`、`subagent_test.go`
  - `internal/runtime/exec/round_test.go`、`terminal_test.go`
  - `internal/runtime/clientopts/desktop_sandbox_test.go` 等
  - `internal/service/dm/round_runner_test.go`、`runtime_session_test.go`、`main_inbox_test.go`
  - `internal/service/room/realtime/execution_test.go`、`goal_runtime_test.go`
  - `internal/handler/execution/handlers_test.go`、`recovery_test.go`
- **是否可被砚桥直接复用**
  - **宿主侧 Execution 控制面可直接复用**：会话/轮次、并发、权限、取消、恢复、Subagent、outbox、工具策略、Runtime Graph 均在本仓库。
  - **真正执行 Agent 的 Runtime 不在本仓库**：需要 `nxs` 可执行文件或 Claude Code。对砚桥而言，这是必须单独决策的边界。
- **配置或二次开发**
  - 配置 Provider/模型、`NEXUS_NXS_COMMAND_PATH`、Runtime 并发/超时/内存上限、`NEXUS_RUNTIME_ISOLATION_MODE`、launcher、桌面沙箱等。
  - **最大二次开发缺口**：DSH ACP Runtime Adapter（本次明确禁止开发）。当前 runtime 类型只有 `nxs` 和 `claude`；主智能体固定 `nxs`；普通 Agent 的 runtime 类型是用户级全局偏好，不是按 Agent 配置。
  - 若未来以 DSH 替换主智能体 runtime，还需改 `runtimeselection`、主窗口/项目协调者的 nxs 假设、记忆/提示/工具收窄等，不能只加一个客户端。
- **尚未确认**
  - `nxs` 实际行为、Provider 兼容性、工具循环、取消语义、Sandbox、记忆/Compact、Subagent 实际能力均无法在本仓库验证。
  - DSH 与 Bridge 的兼容性未评估（且本次禁止开发适配器）。
- **状态判定**：**[已实现/已接线] + [外部依赖]**；真实执行 **[未运行验证]**。

### 2.7 Projects

- **源码位置**
  - 服务：`internal/service/project/`（`service.go`、`coordinator.go`、`workdir.go`、`files.go`、`context_item.go`、`state_dir.go`、`maintenance.go`）
  - 线程：`internal/service/thread/`（`service.go`、`thread.go`、`resident.go`、`session_home.go`）
  - 存储：`internal/storage/project/`、`internal/storage/thread/`
  - 协议：`internal/protocol/project.go`、`internal/protocol/thread.go`
  - HTTP：`internal/handler/project/`、`internal/handler/thread/`；路由 `internal/app/server/routes.go:193-228`、`:207-213`
  - 前端：`web/src/pages/projects/project-detail-page.tsx`、`web/src/features/projects/`、`web/src/pages/home/`（主窗口线程）
  - 迁移：`00175_projects.sql`、`00176_project_conversation.sql`、`00178_project_threads.sql`、`00179_project_thread_user_quotes.sql`、`00180_threads.sql`
  - 规范：`docs/specs/project-spec.md`
- **核心入口与调用关系**
  - HTTP：`/projects` CRUD、`/projects/{id}/context-items`、`/projects/{id}/threads`、`/projects/{id}/files/*`、`/projects/{id}/memory*`、`/projects/work-dir-candidates`、`/projects/{id}/deliverables`（`routes.go:193-228`、`:207-213`）
  - 创建：`project.Service.Create`（`internal/service/project/service.go:75-114`）→ 规范化工作目录、校验、建 `state/projects/<id>/`、落库、预建协调者会话
  - 协调者：`project.coordinatorSessionKey` 以主智能体 + `conversation_id` 生成 DM session key（`internal/service/project/coordinator.go:163-169`）；`prepareCoordinator` 通过 DM `PrepareResident` 预建；`projectResident` 设置 `cwd=work_dir`、项目记忆目录、附加上下文只读根（`coordinator.go:145-160`）
  - 线程：`thread.Service`（`internal/service/thread/service.go:117-141`）管理主窗口/项目线程；协调者通过 `start_thread`/`message_thread` 工具开线程；线程结果写入协调者 inbox
  - 生命周期：`applyLifecycle`（`coordinator.go:197-218`）在暂停/归档时中断协调者与线程、停用定时任务；恢复时唤醒；删除项目先清理任务/协调者/线程再删记录与状态目录
- **实际实现**
  - Project 记录、工作目录绑定/唯一性/失效探测、名称/指令（上限 16,000 字符）/状态（active/paused/archived）/revision CAS、附加上下文上传（单文件 20 MiB）、工作目录文件树/搜索/读写/上传/下载/预览/reveal、项目记忆、项目交付物、项目线程、项目定时任务、项目级 AutoDream。
  - 协调者与线程均以主智能体身份运行；线程有并发上限（默认 3）、24 小时新开上限 20、队列、用户原话引用、结果摘要、线程间消息、收尾（done/stopped）、实时刷新。
  - 项目设置 `ProjectSettings`：**当前只使用 `ThreadMaxConcurrency`**；`CoordinatorModel`、`ThreadExecutorAgentID`、`ThreadModel`、`ThreadEffort` 只存不用（`internal/protocol/project.go:28-35`）。`goal` 字段保留但前端不再写入（`docs/specs/project-spec.md:145`）。
- **相关测试（仅静态存在，未执行）**
  - `internal/service/project/files_test.go`、`maintenance_test.go`
  - `internal/service/thread/session_home_test.go`
  - `internal/storage/workspace/session_home_test.go`
  - 前端项目/线程相关测试（`web/src/features/projects/`、`web/src/features/conversation/room/resident-threads/`）
- **是否可被砚桥直接复用**
  - **可以直接复用**。Project 的工作目录绑定、协调者 DM、线程、项目记忆、文件面与生命周期较完整，适合砚桥“项目档案/长期工作目录”的基础。
- **配置或二次开发**
  - 配置工作目录根（桌面可任意本机目录；认证部署仅允许 `workspace/.projects/` 下已有目录）；配置项目记忆/线程并发。
  - 若砚桥需要“每个项目独立 Agent 团队/模型/执行者”，需要二次开发：当前线程固定主智能体，项目设置中模型/执行者字段未接线。
  - 项目协调者固定主智能体 + `nxs`，若 DSH 要接管项目协调者，需要改 runtime 假设。
  - 项目级 `goal` 字段是遗留字段，不要依赖。
- **尚未确认**
  - 项目协调者/线程真实运行、项目 AutoDream 写入、工作目录文件预览、项目定时任务绑定未运行验证。
  - 服务端认证部署的工作目录限制与桌面端差异未运行验证。
- **状态判定**：**[已实现/已接线]**；线程/记忆执行依赖 `nxs`，**[未运行验证]**；部分字段 **[仅数据/部分接线]**。

### 2.8 Automation、定时任务和触发器

- **源码位置**
  - 类型/调度：`internal/automation/`（`schedule.go`、`runtime.go`、`task_search.go`、`execution_sink.go`）与 `internal/automation/types/`（`automation.go`、`schedule.go`、`task.go`、`target.go`、`permission.go`、`task_session_binding.go`）
  - 服务：`internal/service/automation/`（`service.go`、`scheduler.go`、`execution.go`、`execution_dispatch.go`、`execution_attempt.go`、`task_crud.go`、`task_run.go`、`task_history.go`、`runtime_script.go`、`runtime_script_attempt.go`、`permission_*.go`、`delivery_*.go`、`im_notification.go`、`daily_report.go`、`observability_*.go`）
  - 存储：`internal/storage/automation/`（`repository.go`、`lease.go`、`task.go`、`run.go`、`runtime.go`、`permission.go`、`run_delivery.go` 等）
  - HTTP：`internal/handler/automation/`；路由 `internal/app/server/routes.go:464-498`（`/capability/scheduled/*` 与旧 `/scheduled/*` 双路径）
  - 前端：`web/src/features/capability/scheduled/`、`web/src/features/conversation/room/scheduled/`
  - Skill：`skills/automation/SKILL.md`
  - 迁移：`00011_automation_owner_runs_overlap.sql`、`00047_automation_scheduler_leases.sql`、`00048_automation_task_expiration.sql`、`00049_scheduled_task_naming.sql`、`00084_automation_configuration_versions.sql`、`00086_automation_permission_pipeline.sql`、`00093-00096_automation_*.sql`、`00110-00112_automation_*.sql`、`00122-00125_automation_*.sql`、`00169_retire_heartbeat.sql`
- **核心入口与调用关系**
  - HTTP：`/capability/scheduled/tasks` CRUD、`run`、`recover`、`status`、`runs`、`events`、`delivery/retry`、`permission-requests`、`daily` 报告；旧 `/scheduled/*` 兼容路径（`routes.go:464-498`）
  - 调度：`service.Start`（`internal/service/automation/service.go:281-320`）→ `bootstrapRuntime` → `schedulerLoop.Run(ctx, reconcileAutomationDeadline)`（`scheduler.go:369`）；`refreshSchedulerLease` 使用数据库租约选主（`scheduler.go:54-109`）
  - 执行：`startJobExecutionControlledAtVersionAndRequest`（`execution.go:50-110`）→ 根据 `execution_kind` 走 Agent 或 script；Agent 任务可写入主窗口/Project 协调者 inbox、隔离 session、bound/named session 或 Room；script 任务走 `startScriptJobExecution`（`runtime_script.go:26-173`）
  - 模型入口：`nexus.command` domain `automation`（`internal/mcp/command/tool.go:35`）；普通 Agent 仅能管理自身任务；后台 scheduled run 只有只读绑定权限；script 任务属于人工控制面（`skills/automation/SKILL.md:34-40`）
- **实际实现**
  - 触发器：**仅时间型** `every`（固定间隔）、`cron`（5 段 + Descriptor，带时区）、`at`（单次）；运行触发类型为 `scheduled`、`misfire`（错过的调度窗口）、`manual`（手动立即运行）（`internal/automation/types/schedule.go:10-14`、`types/automation.go:68-73`）。
  - 任务配置：Agent/script 执行类型、permission mode、session target（isolated/main/bound/named）、delivery target（none/last/explicit，可投递到 IM/Room/Agent session）、overlap policy（skip/allow）、过期时间、启用/停用、配置版本 CAS。
  - 调度可靠性：数据库租约、leader 调度、定时器/审计、misfire 策略（默认 `run_once`）、失败重试退避、运行超时恢复、删除中任务恢复、投递重试与死信、权限阻塞/恢复、每日报告与健康摘要。
  - `follow_up` 是 Agent 给自己设定的一次性 inbox 事件（`internal/storage/inbox/model.go:22-34`、`internal/service/dm/main_inbox_follow_up.go`），不是 Automation 任务；Echo 也是独立的 inbox 事件。
  - **没有通用事件触发器/Webhook 触发器**：未找到由文件变化、外部 webhook、消息事件直接触发 Automation 的源码路径。
- **相关测试（仅静态存在，未执行）**
  - `internal/automation/schedule_test.go`
  - `internal/service/automation/execution_test.go`、`delivery_test.go`、`permission_test.go`、`recovery_test.go`、`runtime_claim_test.go`、`helpers_test.go`
  - `internal/storage/automation/runtime_atomic_test.go`
  - `internal/handler/automation/failure_test.go`
  - `internal/automation/types/permission_test.go`
- **是否可被砚桥直接复用**
  - **时间型自动化可以直接复用**：cron/间隔/单次、手动运行、投递、权限、恢复、UI 均较完整。
- **配置或二次开发**
  - 配置 `AUTOMATION_RUN_TIMEOUT_SECONDS`、`AUTOMATION_SCHEDULER_LEASE_SECONDS`、`AUTOMATION_MAX_ENABLED_TASKS_PER_USER`、`AUTOMATION_MISFIRE_POLICY`、`AUTOMATION_MISFIRE_GRACE_SECONDS`、`AUTOMATION_RECURRING_JITTER_MAX_SECONDS`。
  - 若砚桥需要“文件变更/外部 webhook/事件触发”，需要新增触发器模型、持久化、调度入口与权限；当前没有可复用实现。
  - DSH runtime 需要能执行 Agent 任务；script 任务只允许人工创建/修改，不要开放给普通 Agent。
- **尚未确认**
  - 多实例租约、misfire、投递重试、权限恢复、script 进程树停止、实际定时触发未运行验证。
  - 外部 IM/Room 投递依赖 Channel/Connector 配置，未验证。
- **状态判定**：**[已实现/已接线]**；事件型触发器 **[未找到实现]**；真实调度 **[未运行验证]**。

### 2.9 Echo

- **源码位置**
  - 领域模型：`internal/echo/model.go`
  - 服务：`internal/service/echo/`（`service.go`、`gate.go`）
  - HTTP：`internal/handler/echo/handlers.go`；路由 `internal/app/server/routes.go:272-273`（`GET/PUT /settings/echo`）
  - DM 集成：`internal/service/dm/main_inbox.go:756-...`、`main_inbox_host.go`、`resident_target.go`、`internal/service/dm/round.go:160`
  - 存储：`internal/storage/inbox/`（复用 `agent_inbox_events`，不另建 Echo 表）
  - 迁移：`00117_echo.sql`、`00172_inbox_future_events.sql`（**`echo_attempts` 已退役并 DROP**，见 `00172_inbox_future_events.sql:2-3,27-30`）
  - 规范：`docs/specs/echo-spec.md`
  - 前端：`web/src/features/settings/`、`web/src/lib/api/settings/echo-api.ts`
- **核心入口与调用关系**
  - 设置：`GET/PUT /settings/echo` → `echo.Service.GetSettings/UpdateSettings`（`internal/service/echo/service.go:90-119`），持久化在 Preferences 的 `echo_enabled`。
  - 安排：主窗口可见用户轮成功结束后，`roundRunner.scheduleMainWindowEcho`（`internal/service/dm/main_inbox.go:756-766`）→ `echo.Service.ScheduleAfter`（`service.go:121-132`）→ 写 `agent_inbox_events` 的 `kind=echo`、`available_at`。
  - 到点：主窗口 inbox 定时器 → `startEchoGate`（`main_inbox.go:805-833`）→ `echo.Service.Decide`（`service.go:134-163`）→ 轻量模型 Gate（`gate.go:36-66`）→ 通过则起隐藏、无工具、延迟提交的 DM round；用户新输入会取消 pending/delivering Echo（`main_inbox.go:78`、`:798-803`）。
- **实际实现**
  - 仅主智能体主窗口生效；全局默认关闭（`docs/specs/echo-spec.md:58`）。
  - 默认策略：活跃时段 09:00–22:00、安静等待 6 小时、时区默认 `Asia/Shanghai`（`internal/echo/model.go:28-38`）。
  - Gate 严格 JSON：`follow_up`（原因 `awaiting_answer`/`promised_followup`/`unfinished_decision`/`requested_check_in`，必须给具体 focus）或 `skip`；解析失败/模型不可用一律沉默。
  - 最多一条待定 Echo；用户输入优先；Echo round 只发一条消息、不调用工具；不保存完整 gate prompt/思维链；无独立运行记录页面。
  - **范围限制**：不支持其他 Agent 的 DM、Room 群主、外部 IM、事件型 Signal、工具型主动工作（`docs/specs/echo-spec.md:6-7`）。
- **相关测试（仅静态存在，未执行）**
  - `internal/service/echo/service_test.go`
  - `internal/handler/echo/handlers_test.go`
  - `internal/service/dm/main_inbox_test.go`（含 `TestUserInputCancelsPendingEcho`）
- **是否可被砚桥直接复用**
  - **可以直接复用**（若只需要主窗口主动跟进）。
- **配置或二次开发**
  - 配置 Echo 开关、后台模型（`DefaultBackgroundModelSelection`）、时区；活跃时段/安静等待是代码内策略，不是用户 API 配置。
  - 若砚桥希望 Room/其他 Agent/IM 也有 Echo，需要二次开发；当前没有实现。
  - DSH 若替换主智能体 runtime，需要保证隐藏 round、无工具、延迟提交与 `<nexus_no_reply/>` 语义仍可用。
- **尚未确认**
  - Gate 模型的实际判断质量、活跃时段边界、真实主窗口投递未运行验证。
- **状态判定**：**[已实现/已接线]**；范围仅主窗口；**[未运行验证]**。

### 2.10 Memory

- **源码位置**
  - 文件式记忆投影/删除：`internal/service/workspace/memory.go`
  - 初始化模板：`internal/service/workspace/initializer_templates.go`（`USER.md`/`SOUL.md`/`TOOLS.md`/`AGENTS.md`）
  - Runtime 设置投影：`internal/service/agent/runtime_settings.go`（`memory.enabled`、`extractionEnabled`、`summary.enabled`、`dream.enabled`、`minHours`）
  - 宿主维护：`internal/service/memorymaintenance/`（`coordinator.go`、`runner.go`）
  - Runtime 调用：`internal/runtime/autodream.go`
  - 项目记忆：`internal/service/project/maintenance.go`、`internal/storage/workspace/dream_inputs.go`
  - 附件/消息：`internal/message/memory_attachment.go`
  - 前端：`web/src/features/memory/`（`memory-view.tsx`、`catalog/`、`document/`）
  - 规范/文档：`docs/specs/main-agent-spec.md`、`docs/specs/project-spec.md:167-176`、`README.md:176-180`
- **核心入口与调用关系**
  - Agent 记忆：`GET /agents/{id}/workspace/memory`、`DELETE .../memory?path=` → `workspace.Service.GetMemorySnapshot/DeleteMemoryDocument`（`internal/service/workspace/memory.go:62-116`）
  - 项目记忆：`GET/DELETE /projects/{id}/memory`、`GET/PUT /projects/{id}/memory/file` → `workspace.Files` + 项目状态目录 `state/projects/<id>/memory/`；`maintenance` 字段返回最近 AutoDream 状态。
  - 自动整理：`memorymaintenance.Coordinator.runOnce`（`coordinator.go:235-326`）扫描活跃 Agent/Project → `autoDreamSettings` 宿主预检 → `runtimeDreamRunner.tryAutoDream`（`runner.go:62-159`）或 `tryProjectAutoDream`（`runner.go:161-260`）→ `runtime.Manager.TryAutoDream`（`autodream.go:14-41`）→ Bridge `TryAutoDream` → **`nxs` 判断资格并写入记忆**。
  - 项目输入隔离：`PrepareDreamSessionsDir`（`internal/service/project/maintenance.go:120-214`）只复制本项目协调者 transcript 与线程结果摘要，排除其他项目/个人会话；主智能体个人整理也排除所有项目会话（`runner.go:77-88`、`project/maintenance.go:74-89`）。
- **实际实现**
  - 文件式记忆布局：`MEMORY.md` + `memory/`；宿主只读投影、正文删除与索引同步、项目记忆目录、AutoDream 输入隔离/预检/状态记录。
  - Preferences：`AutoMemoryEnabled`、`AutoDreamEnabled` 默认开启（按 nxs runtime 维度）；`memory.dream.minHours` 默认 1 小时；`minSessions` 默认 5（项目整理为 1）。
  - **核心记忆能力不在本仓库**：长期记忆的抽取、召回、摘要、主题文件写入、AutoDream 的最终资格判断与模型调用/落盘由闭源 `nxs` 负责（`README.md:176-180`、`docs/nexus-architecture-blueprint.md:117-129`）。
- **相关测试（仅静态存在，未执行）**
  - `internal/service/memorymaintenance/coordinator_test.go`、`runner_isolation_test.go`
  - `internal/service/project/maintenance_test.go`
  - `internal/storage/workspace/dream_inputs_test.go`
  - `internal/service/agent/runtime_settings_memory_test.go`
  - `internal/service/workspace/service_test.go`（初始化不创建 `MEMORY.md`）
- **是否可被砚桥直接复用**
  - **文件格式、UI、项目记忆隔离、宿主 AutoDream 编排可以直接复用**。
  - **记忆引擎本身不可直接从本仓库复用**：它属于 `nxs` 闭源运行时。
- **配置或二次开发**
  - 配置 AutoMemory/AutoDream 偏好、后台模型、`MEMORY_MAINTENANCE_*` 环境变量；项目需为 `active`。
  - 若砚桥以 DSH 作为主运行时，必须为 DSH 设计等价记忆能力或由适配层提供记忆读写；不能假设本仓库已有抽取/召回实现。
  - 不建议在砚桥重写一套与 `MEMORY.md` 冲突的记忆库；本地知识中心应与 Agent Memory 分开（符合架构基线）。
- **尚未确认**
  - `nxs` 的实际记忆抽取/召回、AutoDream 写入、跨项目隔离效果未运行验证。
  - 项目记忆 UI 的编辑/删除与 `maintenance` 状态未运行验证。
- **状态判定**：宿主投影/编排 **[已实现/已接线]**；记忆引擎 **[外部依赖，不在仓库]**；**[未运行验证]**。

### 2.11 Skills

- **源码位置**
  - 服务：`internal/service/skills/`（`service.go`、`model.go`、`catalog.go`、`catalog_mutation.go`、`catalog_publish.go`、`frontmatter.go`、`registry.go`、`workspace.go`、`file.go`、`references.go`、`marketplace_*.go`）
  - 存储：`internal/storage/skills/`（`repository.go`、`imported.go`、`source.go`、`model.go`、`mutation.go`）
  - 协议：`internal/protocol/skill.go`
  - HTTP：`internal/handler/skill/`；路由 `internal/app/server/routes.go:343-346`、`:397-413`
  - Workspace 投影：`internal/service/workspace/initializer_skill.go`、`host_skills*.go`、`user_skills.go`、`platform_skills.go`
  - 随包 Skill：`skills/` 下 20 个目录（含 `automation`、`goal-manager`、`execution-orchestrator`、`computer-use`、`nexus-configuration`、`nexus-manager`、`nexus-product-guide`、`visualize`、`imagegen`、Office 技能、Room 游戏技能等）
  - 迁移：`00044_imported_skill_update_available.sql`、`00050_agent_skill_ids.sql`、`00056_agent_disabled_skill_ids.sql`、`00059_agent_disabled_skill_ids_repair.sql`、`00071_private_skill_sources.sql`、`00081_skill_catalog_versions.sql`、`00107_default_visualize_skill.sql`、`00109_default_nexus_configuration_skill.sql`、`00110_default_automation_skill.sql`、`00115_managed_semantic_skills.sql`、`00120_default_nexus_product_guide_skill.sql`
  - 前端：`web/src/pages/skills/skills-page.tsx`、`web/src/features/agents/options/components/skills/`、`web/src/features/capability/`
  - 规范：`docs/specs/skill-spec.md`
- **核心入口与调用关系**
  - 全局目录：`GET /skills`、`GET /skills/{name}`、`GET /skills/{name}/agents`（`routes.go:397-399`）
  - Agent 绑定：`GET/POST/PATCH/DELETE /agents/{id}/skills*`（`routes.go:343-346`）→ `skills.Service` 更新 `Agent.options.skill_ids`/`disabled_skill_ids`（`internal/service/skills/service.go:52-105`）
  - 导入/来源：`POST /skills/import/local|git|skills-sh|source`、`GET/POST/PATCH/DELETE /skills/sources`、`POST /skills/check-updates|update-imported`、`POST /skills/{name}/update`、`DELETE /skills/{name}`（`routes.go:400-413`）
  - Runtime 装配：`workspace.RuntimeSkillNamesForAgent`/`RuntimeDisabledSkillNamesForAgent`（`initializer_skill.go:130-220`）→ `clientopts` → Runtime 的 Skill 白名单/拒绝列表；Room 通过 `Room.SkillNames` 选择 `scope: room` Skill。
- **实际实现**
  - 来源分层：系统内置、Nexus 平台、宿主全局（桌面 `~/.agents/skills`）、用户导入/市场、Agent workspace 私有；同名优先级与绑定语义见 `docs/specs/skill-spec.md:5-27`。
  - 功能：列表/详情/搜索、本地压缩包/本地路径（认证部署禁止本地路径）、Git、skills.sh、私有 Registry 导入、更新检查/更新、删除、Agent 启用矩阵、Agent 级启用/停用、Room 级 Skill、运行时投影。
  - 20 个随包 Skill 目录；`goal-manager`、`execution-orchestrator`、`computer-use` 是托管语义 Skill，Agent 创建时强制绑定且不可禁用（`internal/service/agent/managed_skills.go:17-75`）。
  - 目录/Agent 状态是文件与 `Agent.options` 的投影；全局 Skill 不复制到 workspace 作为绑定真相（`docs/specs/skill-spec.md:83-105`）。
- **相关测试（仅静态存在，未执行）**
  - `internal/service/skills/service_test.go`、`marketplace_test.go`
  - `internal/service/workspace/initializer_and_skills_test.go`
  - `internal/service/agent/agent_internal_test.go`（托管 Skill 绑定）
  - `internal/mcp/command/execution/operation/*_test.go`（Execution Skill 相关）
- **是否可被砚桥直接复用**
  - **可以直接复用**。Skill 目录、导入、绑定、Workspace 投影、Agent 设置页和内置 Skill 都较完整。
- **配置或二次开发**
  - 配置 `SKILLS_API_URL`、`SKILLS_SOURCE_URLS`、`SKILLS_PRIVATE_SOURCE_ALLOWED_HOSTS`、宿主 Skill 目录、外部来源凭据。
  - 需要 Runtime 能读取/执行 `SKILL.md`；`nxs`/Claude 已支持，DSH 需要适配。
  - 可新增自定义 Skill 或保存 WorkGraph 模板，不需要改核心 Skill 服务。
- **尚未确认**
  - 实际 Skill 执行、市场网络、Git/私有源导入、更新/删除回滚未运行验证。
  - 宿主全局 Skill watcher 的桌面端行为未运行验证。
- **状态判定**：**[已实现/已接线]**；Runtime 执行 **[外部依赖]**；**[未运行验证]**。

### 2.12 Connectors

- **源码位置**
  - 领域：`internal/connectors/`（`connection.go`、`providers/`、`feishudocx/`、`credentials/`、`appregistration/`）
  - 服务：`internal/service/connectors/`（`catalog.go`、`listing.go`、`connection.go`、`connection_refresh.go`、`oauth_flow.go`、`oauth_config.go`、`device_flow.go`、`custom_mcp.go`、`authorization_*.go`、`model.go`）
  - 存储：`internal/storage/connectors/`、`connector_connections`/`connector_oauth_states`/`connector_oauth_clients`/`connector_configuration_versions` 等迁移
  - HTTP：`internal/handler/connector/`（`handlers.go`、`custom_mcp.go`）；路由 `internal/app/server/routes.go:415-441`
  - MCP：`internal/mcp/connectorauthorization/`、`internal/mcp/feishudocx/`、`internal/app/runtime/connector_mcp.go`
  - 前端：`web/src/pages/connectors/`、`web/src/features/capability/connectors/`
  - 迁移：`00005_connector_oauth_states.sql`、`00006_connector_credentials_encryption.sql`、`00007_connector_oauth_clients.sql`、`00015_connector_oauth_redirect_kind.sql`、`00018_connector_owner_scope.sql`、`00029_connector_credentials_key_id.sql`、`00082_connector_authorization_flows.sql`、`00128_custom_mcp_enabled.sql`、`00129_connector_credentials_key_id.sql`
  - 规范：`docs/specs/connector-oauth-spec.md`
- **核心入口与调用关系**
  - 目录：`GET /connectors`、`GET /connectors/categories`、`GET /connectors/count`、`GET /connectors/{id}`（`routes.go:415-425`）
  - 授权：`GET /connectors/{id}/auth-url`、`POST /connectors/oauth/callback`、`POST /connectors/{id}/device/start|poll`、`POST /connectors/{id}/pairing/start|poll`、`POST /connectors/{id}/connect|disconnect`、`PUT/DELETE /connectors/{id}/oauth-client`（`routes.go:426-436`）
  - 自定义 MCP：`/custom-mcp-servers` CRUD、启用/停用、能力读取（`routes.go:418-424`）
  - 运行时：`NewConnectorBuilder`（`internal/app/runtime/connector_mcp.go:34-92`）按当前 Session/Agent 的 `connector_ids` 挂载：`feishu-docx` → 独立 `nexus_feishu_docx` MCP；`amap/didi/dingtalk-ai-table/tencent-docs/yuque/richmail/github` → 各自 HTTP/Stdio MCP；`custom-mcp:*` → 用户配置的 stdio/http MCP。
  - 授权控制：`internal/service/connectors/authorization_*.go` 支持 Agent 在主智能体私聊中发起 OAuth/Device Flow，绑定真人批准、round、配置版本；`internal/mcp/connectorauthorization` 暴露工具。
- **实际实现**
  - 内置 Connector 目录 8 个：`richmail`、`feishu-docx`、`amap`、`didi`、`dingtalk-ai-table`、`tencent-docs`、`yuque`、`github`（`internal/service/connectors/catalog.go:44-180`）。
  - 认证类型：OAuth2（飞书云文档、GitHub）、Device Flow（GitHub、飞书）、本地配对（RichMail）、API Key（高德、滴滴）、Token（钉钉 AI 表格、腾讯文档、语雀）。
  - 能力：owner-scoped 连接状态、凭据加密（32 字节 key）、OAuth state 一次性消费、PKCE（按 Provider）、Device Flow、RichMail 本机 loopback 配对、自定义 MCP（stdio/http、none/bearer/headers）、Session/Agent 显式选择、工具面按连接挂载。
  - `internal/connectors/providers/` 还包含 `gmail`、`linkedin`、`x-twitter`、`instagram`、`shopify` 等 Provider 实现/覆盖工厂，但**未出现在 `connectorCatalog`**，当前没有目录入口；属于未启用/遗留代码，不能当作已提供连接器。
- **相关测试（仅静态存在，未执行）**
  - `internal/service/connectors/connectors_test.go`、`oauth_and_device_test.go`、`authorization_control_test.go`
  - `internal/connectors/providers/provider_test.go`
  - `internal/connectors/feishudocx/client_test.go`
  - `internal/connectors/credentials/keyring_test.go`、`host_keys_test.go`
  - `internal/connectors/appregistration/client_test.go`
- **是否可被砚桥直接复用**
  - **可以直接复用**。连接器目录、OAuth/Device/配对、加密存储、自定义 MCP、运行时挂载与前端页面均存在。
- **配置或二次开发**
  - 配置 `CONNECTOR_CREDENTIALS_KEY`（或桌面 host key）、`CONNECTOR_OAUTH_REDIRECT_URI`、`CONNECTOR_OAUTH_ALLOWED_ORIGINS`、各 Provider Client ID/Secret；本地 RichMail 需客户端在 `127.0.0.1:3100` 提供 MCP。
  - 本地优先场景优先用“自定义 MCP”接入本地工具；外部 SaaS 连接器需要账号和网络。
  - 新增 Connector 需要实现 Provider + 目录项 + 运行时挂载分支；没有通用 REST 代理（这是有意的安全边界）。
- **尚未确认**
  - 所有外部 OAuth/MCP 端点、令牌刷新、飞书语义工具、RichMail 配对、加密 key 轮换未运行验证。
  - 未在目录中的 Provider 是否被其他内部路径使用未确认；静态看没有入口。
- **状态判定**：**[已实现/已接线] + [外部依赖]**；额外 Provider **[仅数据/部分接线]**；**[未运行验证]**。

### 2.13 Web 前端与工作台

- **源码位置**
  - 根：`web/package.json`、`web/vite.config.ts`、`web/tsconfig*.json`、`web/eslint.config.mjs`、`web/playwright*.config.ts`
  - 入口/路由：`web/src/entries/app.tsx`、`settings.tsx`、`oauth-callback.tsx`、`web/src/app/router/app-router.tsx`、`web/src/shared/navigation/route-paths.ts`
  - 页面：`web/src/pages/`（home、room、contacts、projects、skills、connectors、settings、login、setup、join-organization、operations、team）
  - 功能域：`web/src/features/`（conversation、agents、projects、memory、settings、capability、team、home、contacts、navigation、onboarding、provider-imports）
  - 共享：`web/src/shared/`（UI、i18n、Markdown、布局、导航）
  - 状态/API/WS：`web/src/store/`（`workbench.ts`、`sidebar.ts`、`conversation/`、`agent/`）、`web/src/lib/api/`、`web/src/lib/websocket/`
  - 桌面：`desktop/windows/Nexus.Desktop`（WPF/WebView2）、`desktop/macos/Sources/NexusDesktop`（AppKit/WKWebView）、`desktop/browser-extension/`
  - 规范：`web/AGENTS.md`、`docs/specs/frontend-engineering-spec.md`
- **核心入口与调用关系**
  - `web/src/entries/app.tsx` → `App` → `AppRouter`（`web/src/app/router/app-router.tsx:43-91`）
  - 路由：`/app`（主窗口）、`/rooms/:roomId`、`/rooms/:roomId/conversations/:conversationId`、`/contacts`、`/projects`、`/projects/:projectId`、`/capability/skills`、`/capability/connectors`、`/capability/scheduled-tasks`、`/capability/channels`、`/capability/pairings`、`/capability/workgraphs`、`/settings`、`/operations`、`/admin/members`、`/login`、`/setup`、`/join/:token`（`route-paths.ts:8-35`）
  - HTTP：`web/src/lib/api/` 按域封装（agent、conversation、project、capability、settings、account 等），统一走 `/nexus/v1`；开发代理见 `web/vite.config.ts:120-130`
  - WebSocket：`web/src/lib/websocket/` 连接 `/nexus/v1/chat/ws`，`shared-socket-channel` 管理重连/订阅；消息类型见 `internal/handler/websocket/dispatch.go:14-58`
  - 工作台：`useWorkbenchStore`（`web/src/store/workbench.ts:18-78`）按 Room/Project 维护多标签；`RoomWorkbenchPanel`（`web/src/features/conversation/room/surface/workbench/room-workbench-panel.tsx:103-186`）渲染 launcher/files/terminal/browser/workgraph/subagents/tasks/deliverables/scheduled。
- **实际实现**
  - React 19 + TypeScript + Vite + Tailwind 4 + Zustand；Markdown/GFM/KaTeX/Mermaid/CodeMirror、Office/PDF 预览依赖（`docx-preview`、`exceljs`、`xlsx` 等）见 `web/package.json:22-68`。
  - 页面功能：主窗口/DM/Room 聊天、Agent 管理、项目、知识/记忆视图、技能、连接器、定时任务、Channel/Pairing、WorkGraph 库、Goal/Execution 面板、设置、登录/初始化/组织加入、运营/成员。
  - 工作台标签：文件、终端（仅桌面）、浏览器（桌面/Agent 浏览器）、WorkGraph、Subagents、任务（主窗口/项目线程）、产出、定时任务、启动页。
  - 桌面壳：Windows WPF/WebView2、macOS AppKit/WKWebView、Chrome 扩展（`desktop/browser-extension/manifest.json`）；桌面本地免登录、侧车启动、更新、原生文件选择/浏览器/终端。
- **相关测试（仅静态存在，未执行）**
  - `web/src/` 下 462 个 `*.test.*`/`*.spec.*` 文件（静态统计）
  - `web/browser-tests/` 14 个文件（含 10 个 `*.spec.ts` + 辅助文件）
  - `web/smoke-tests/chat.spec.ts`
  - 前端脚本：`pnpm test`（Vitest）、`pnpm test:browser`（Playwright）、`pnpm run check`、`pnpm run build`（`web/package.json:9-20`）
- **是否可被砚桥直接复用**
  - **可以直接复用**，适合作为砚桥原生工作台基础。
- **配置或二次开发**
  - 需要构建 `web/dist` 或开发服务器，并配置 `VITE_API_URL`/`VITE_WS_URL` 或同源代理；后端静态托管见 `internal/app/server/routes_web.go:17-83`。
  - 终端/工作台浏览器仅在桌面宿主条件满足时挂载（`internal/app/server/routes.go:333-342`、`:606-622`）；纯 Web 部署不提供服务器 Shell。
  - 品牌、导航、页面定制属于 UI 二次开发；不建议重做核心聊天/工作台。
  - Web 登录/Team/订阅依赖 `nexus-control`；本地桌面走 LocalAuthority。
- **尚未确认**
  - 真实浏览器交互、Playwright、桌面 Windows/macOS 原生壳、WebView2/WKWebView、终端/浏览器保活未运行验证。
  - 462 个测试文件是否全部通过未验证。
- **状态判定**：**[已实现/已接线]**；桌面/浏览器能力 **[外部环境依赖]**；**[未运行验证]**。

### 2.14 后端 API、数据库及持久化

- **源码位置**
  - 入口：`cmd/nexus-server/main.go`（`runServer` `:128`、`runMigrations` `:57`）、`cmd/nexus-runtime-launcher/main.go`
  - 装配：`internal/app/app_services.go`、`internal/app/core_services.go`、`internal/app/server/`（`server.go`、`routes.go`、`routes_web.go`、`websocket.go`、`http_handlers.go`、`lifecycle.go`）
  - 配置：`internal/config/config.go`
  - 数据库：`internal/storage/database.go`、`internal/storage/dialect.go`、`db/migrations/sqlite/`、`db/migrations/postgres/`
  - 状态根/文件：`internal/infra/appfs/`、`internal/storage/workspace/`、`internal/migration/`、`internal/runtime/workspaceisolation/`
  - 认证：`internal/service/auth/`（`local_authority.go`、`control_client.go`、`control_binding.go`）
  - 部署：`deploy/docker-compose.yml`、`deploy/Dockerfile`、`web/Dockerfile`
  - 规范：`docs/nexus-architecture-blueprint.md:64-66`、`docs/specs/workspace-isolation-spec.md`、`docs/README.md:58-65`
- **核心入口与调用关系**
  - `main.runServer`：加载 `.env`/配置 → 获取桌面实例锁（桌面模式）→ 解析 Connector host keys → 运行 Goose 迁移 → 桌面状态根/workspace 文件迁移 → 构建 `server.New`（`app.NewAppServices`）→ 启动 HTTP/WS。
  - 路由组合根：`internal/app/server/routes.go:20-50` 挂载 core、team、provider、admin、shared workspace、project、agent、room、capability、goal、execution、web；静态前端托管在 `routes_web.go:17-83`。
  - 认证选择：`internal/app/app_services.go:294-299`：非桌面且 `NEXUS_CONTROL_URL` 非空 → `NewControlAuthority`；否则 `NewLocalAuthority`。桌面固定本地 owner，无密码/无浏览器 Session（`internal/service/auth/local_authority.go:23-69`）。
  - 数据库：`internal/storage/database.go:21-61` 支持 SQLite（默认，单连接、WAL、FULL、外键、busy_timeout、immediate tx）与 PostgreSQL（连接池）；`cmd/nexus-server` 启动自动 `goose.Up`。
  - 状态根：默认 `~/.nexus`（`NEXUS_STATE_ROOT` 可改）；`app/` 放宿主 DB/配置/日志/cache/shared，`users/<owner>/` 放 workspace/runtime/state；Room ledger、session overlay、input queue、transcript 分别落在文件系统（`docs/specs/workspace-isolation-spec.md:119-160`、`internal/storage/workspace/paths.go:33-98`）。
- **实际实现**
  - HTTP API：`/nexus/v1` 前缀，`routes.go` 中约 308 条路由注册（静态计数，含 `/capability/scheduled/*` 与旧 `/scheduled/*` 双路径）；WebSocket `/nexus/v1/chat/ws`。
  - 数据模型：SQLite/PostgreSQL 各有 161 个迁移文件；覆盖 Agent/Profile/Runtime、Room/Conversation/Session/Message/Round、Goal/GoalEvent/Usage、Execution/Plan/WorkItem/Assignment/Attempt/Submission/Acceptance/Outbox/RuntimeGraph、Project/Thread、Automation/SchedulerLease/Run/Delivery/Permission、Skill、Connector/OAuth、Channel/IM、Inbox/Queue、Usage/Subscription/Control projection 等。
  - 文件持久化：Agent workspace（`AGENTS.md`/`USER.md`/`SOUL.md`/`TOOLS.md`/`.nexus/settings.json`/`.agents/sessions`）、Room ledger（`state/rooms`）、Project state（`state/projects/<id>/memory|context|dream|sessions`）、Runtime transcript（`runtime/projects`）、Room 公共资产（`workspace/.rooms`）。
  - 迁移/兼容：Goose 迁移、桌面状态根迁移、历史 workspace 布局迁移、Agent/Room/Project 数据修复；`internal/migration` 有 17 个文件。
  - 认证/团队：桌面 LocalAuthority；Web/Team 依赖 `nexus-control`（账号、密码、Session、组织/订阅）与可选 Relay；Docker Compose 明确从 `../../nexus-control` 构建 Control。
- **相关测试（仅静态存在，未执行）**
  - `cmd/nexus-server/migration_upgrade_test.go`、`multicall*_test.go`
  - `internal/storage/database_test.go`、`integration_test.go`、`dialect_test.go`、`permission_mode_migration_test.go`、`workgraph_*_test.go`
  - `internal/app/server/routes_and_lifecycle_test.go`、`workgraph_test.go`
  - `internal/app/app_services_lifecycle_test.go`
  - `internal/service/auth/control_client_test.go`、`control_invalidation_coordinator_test.go`、`control_relay_token_test.go`
  - `internal/migration/` 下迁移测试（文件存在）
- **是否可被砚桥直接复用**
  - **可以直接复用代码、数据库 schema、状态根布局与迁移体系**。
  - **API 不是稳定第三方 API**：`docs/README.md:58-65` 明确 `/nexus/v1` 服务 Nexus 后端、Web、桌面宿主，不是稳定第三方 API；砚桥应复用代码/模型，而不是把 HTTP API 当长期外部契约。
- **配置或二次开发**
  - 配置 `DATABASE_DRIVER`（sqlite/postgres）、`DATABASE_URL`、`NEXUS_STATE_ROOT`、`WORKSPACE_PATH`、`NEXUS_APP_MODE`、`NEXUS_CONTROL_URL`、`NEXUS_CONTROL_SERVICE_TOKEN`、`CONNECTOR_CREDENTIALS_KEY`。
  - 本地单用户优先：桌面/LocalAuthority + SQLite + 本地状态根；Web 多用户/Team 需要 `nexus-control`（本仓库不含）。
  - 若砚桥增加本地知识中心，应按架构基线使用独立文件库/索引，不合并 Nexus 业务库；通过后续 API/MCP 关联。
  - 不建议修改迁移历史；新增字段/表应追加迁移并同步 SQLite/Postgres。
- **尚未确认**
  - 构建、迁移、SQLite/Postgres 集成测试、真实升级路径未运行验证。
  - `nexus-control`、Relay、订阅/团队、外部 IM 未验证。
  - 桌面状态根迁移、Windows/macOS 原生壳、沙箱/隔离未验证。
- **状态判定**：**[已实现/已接线] + [外部依赖]**；Web 多用户/Team 依赖兄弟仓库；**[未运行验证]**。

---

## 3. 核心模块之间的调用关系

### 3.1 总体调用链

```text
用户 / Web / Desktop / 外部 IM
        │
        ├─ HTTP /nexus/v1/*  ────────────────┐
        ├─ WebSocket /nexus/v1/chat/ws ──────┤
        │                                     ▼
        │                         internal/app/server
        │                    routes.go / websocket.go / middleware
        │                                     │
        │                     internal/app.AppServices（装配根）
        │        ┌────────────┬───────────────┼────────────────┬─────────────┐
        │        ▼            ▼               ▼                ▼             ▼
        │     Agent        Workspace       DM / Room       Goal/Execution   Project
        │        │            │               │                │             │
        │        ▼            ▼               ▼                ▼             ▼
        │   agentrepo    workspace files   runtimehost    orchestration   thread/DM
        │   SQL tables   JSONL/transcript  (共用宿主)     storage/outbox  SQL + state
        │                                     │
        │                                     ▼
        │                             internal/runtime.Manager
        │                                     │
        │                        nexus-agent-sdk-bridge（外部 Go 模块）
        │                                     │
        │                           ┌─────────┴─────────┐
        │                           ▼                   ▼
        │                         nxs（闭源）        Claude Code（外部）
        │
        ├─ Automation scheduler ──> DM/Room inbox / isolated runtime / script
        ├─ Echo policy ───────────> DM 主窗口 inbox -> Gate -> 隐藏 DM round
        ├─ Memory maintenance ────> runtime.Manager.TryAutoDream -> Bridge -> nxs
        ├─ Skills ────────────────> workspace/runtime options / Agent 绑定
        └─ Connectors ────────────> runtime MCP servers / 外部 OAuth/MCP
```

### 3.2 关键跨模块关系

1. **HTTP/WS → 服务 → 存储**：`internal/app/server` 只做路由和传输；业务规则在 `internal/service/*`；SQL 在 `internal/storage/*`；文件在 `internal/storage/workspace` 与 `internal/service/workspace`。
2. **DM/Room 共用 Runtime 宿主**：`internal/service/dm` 与 `internal/service/room/realtime` 都嵌入 `runtimehost.Host`，共享 round、runtime client、权限、MCP、usage、Goal/Execution 上下文；DM/Room 的拓扑与公私域策略保持独立（`docs/specs/internal-boundaries.md:11`）。
3. **Goal ↔ Execution**：`service/goalexecution` 是跨域协调器；`goal.Service` 负责目标生命周期，`service/orchestration` 负责 Plan/WorkGraph；只有 confirmed binding 才允许 Goal 参与 WorkGraph 完成/重试/续跑。
4. **Execution → DM/Room**：`service/orchestration` 不直接依赖 DM/Room 实现，通过 `internal/app/execution` 的 consumer 适配器（`scheduled_dispatch.go`、`recovery.go`、`cancellation.go`）把 outbox 投递给 DM/Room/runtime。
5. **Automation → DM/Room/Runtime**：`service/automation` 通过注入的 `dmRunner`/`roomRunner` 写主窗口/协调者 inbox 或起 runtime round；script 任务直接走宿主脚本进程（`runtime_script.go`）。
6. **Echo → DM**：Echo 不持有调度状态；`service/echo` 只提供 `ScheduleAfter`/`Decide`，事件写入、取消、到点、隐藏 round 全部由 `service/dm` 的 inbox 承担（`internal/service/echo/service.go:2-4`）。
7. **Memory → Runtime**：`memorymaintenance.Coordinator` 负责宿主时钟/并发/预检/输入隔离；实际 `TryAutoDream` 经 `runtime.Manager` → Bridge → `nxs`；`nxs` 是最终资格判断与记忆写入者。
8. **Skills/Connectors → Runtime**：Skill 通过 `clientopts` 投影为 runtime Skill 白名单/拒绝列表；Connector 通过 `app/runtime/connector_mcp.go` 构造独立 MCP server；宿主统一 `nexus` MCP 负责 Goal/Execution/Automation/Subagent 等控制面命令。
9. **Project → DM/Thread/Automation**：`service/project` 把协调者建模为主智能体的 DM 常驻会话，把项目线程交给 `service/thread`，把项目定时任务交给 `service/automation`；项目本身不直接调用模型。

---

## 4. 功能复用情况汇总

| 模块 | 静态状态 | 砚桥复用结论 | 配置/二次开发点 | 运行验证 |
| --- | --- | --- | --- | --- |
| Agent 创建、管理与配置 | 已实现/已接线 | **直接复用** | Provider/模型；runtime 类型为全局偏好；主智能体固定 `nxs`；不支持按 Agent 自定义 runtime/Workspace 路径 | 未运行 |
| Agent Workspace | 已实现/已接线 | **直接复用** | Workspace 根/隔离模式；DSH 需适配 `AGENTS.md`/Skill/settings 约定 | 未运行 |
| DM 和 Rooms | 已实现/已接线 | **直接复用** | 非主智能体入 Room；群主/技能配置；DSH 需 Runtime 适配；Team 需 Control/Relay | 未运行 |
| Goals | 已实现/已接线 | **直接复用** | Goal 开关/续跑上限/Provider；DSH 需支持 `nexus.command`/Goal Skill | 未运行 |
| WorkGraphs | 已实现/已接线 | **直接复用（高复杂度）** | 自定义优先用保存模板/Skill；DSH 需支持 Execution 命令与上下文协议 | 未运行 |
| Execution | 已实现/已接线 + 外部依赖 | **宿主复用；Runtime 需决策** | DSH ACP Adapter 是最大缺口；主智能体固定 `nxs`；普通 Agent runtime 为全局偏好 | 未运行 |
| Projects | 已实现/已接线；部分字段仅数据 | **直接复用** | 工作目录规则；线程固定主智能体；`CoordinatorModel`/`ThreadModel` 等未接线；`goal` 字段遗留 | 未运行 |
| Automation | 已实现/已接线 | **时间型直接复用** | 无事件/Webhook 触发器；`follow_up`/Echo 独立；script 仅人工控制面 | 未运行 |
| Echo | 已实现/已接线 | **直接复用（仅主窗口）** | 开关/后台模型/时区；活跃时段与 6h 安静等待为代码策略；Room/其他 Agent/IM 未实现 | 未运行 |
| Memory | 宿主投影/编排已实现；记忆引擎外部 | **文件/UI/编排复用；引擎需另解** | `nxs` 负责抽取/召回/AutoDream 写入；DSH 需等价记忆能力；不要重写 `MEMORY.md` 体系 | 未运行 |
| Skills | 已实现/已接线 | **直接复用** | 外部源配置；DSH 需支持 `SKILL.md` 执行；可新增 Skill | 未运行 |
| Connectors | 已实现/已接线 + 外部依赖 | **直接复用** | 凭据 key/OAuth 配置/外部账号；本地优先可用自定义 MCP；部分 Provider 未进目录 | 未运行 |
| Web 前端与工作台 | 已实现/已接线 | **直接复用** | 构建/代理/品牌定制；终端/浏览器仅桌面；Web 账号/Team 需 Control | 未运行 |
| 后端 API/DB/持久化 | 已实现/已接线 + 外部依赖 | **代码/DB/状态根复用** | API 非稳定第三方契约；Web 多用户需 `nexus-control`；SQLite/Postgres 迁移需验证 | 未运行 |

### 4.1 按“功能状态”分类

- **已经存在的功能（源码可证并已接线）**：Agent CRUD/配置/联系人、Workspace 文件与记忆投影、DM、Group Room 协作、Goal 状态机/预算/续跑、managed WorkGraph/Plan/Assignment/Attempt/Submission/Acceptance、Execution 宿主控制面、Project/Thread、Automation 时间调度、Echo 主窗口、Skill 目录/导入/绑定、Connector 目录/OAuth/自定义 MCP、Web 工作台、SQLite/Postgres 持久化。
- **只有接口或数据结构、未接线/未使用**：
  - `ProjectSettings` 的 `CoordinatorModel`、`ThreadExecutorAgentID`、`ThreadModel`、`ThreadEffort` 只存不用（`internal/protocol/project.go:28-35`）。
  - `projects.goal` 字段保留但前端不再写入（`docs/specs/project-spec.md:145`）。
  - `echo_attempts` 表在 `00117`/`00119` 出现，但在 `00172` 已 DROP，当前 Echo 使用 `agent_inbox_events`（`00172_inbox_future_events.sql:2-3,27-30`）。
  - `internal/connectors/providers` 中的 `gmail`、`linkedin`、`x-twitter`、`instagram`、`shopify` 等 Provider 未进入 `connectorCatalog`，当前没有目录入口。
- **只有文档描述、尚未找到实现**：
  - **未发现整个模块只有文档描述的情况**；14 个模块均能找到源码实现。
  - Echo 规范中提到的 Room 群主/其他 Agent/IM/事件型 Signal 属于明确“不支持/未来阶段”，当前源码没有实现（`docs/specs/echo-spec.md:6-7`）。
  - Automation 的“事件型触发器/Webhook 触发器”没有找到实现，只有时间型 `every`/`cron`/`at`、手动与 misfire。
- **已实现但尚未实际运行验证**：
  - 所有依赖 `nxs` 的 Agent round、模型调用、工具循环、Subagent、记忆抽取/召回/AutoDream 写入、Compact、Transcript 恢复。
  - 所有依赖外部服务的 Connector OAuth/MCP、Channel/IM、`nexus-control` 账号/Team/订阅。
  - 所有前端交互、Playwright、Windows/macOS 桌面壳、终端/浏览器保活。
  - 所有数据库迁移/升级、SQLite/Postgres 集成、多实例 Automation 租约与恢复。

---

## 5. 需要二次开发的缺口

以下均为**后续评估项**，本次不开发。

### 5.1 高优先级（影响 P1 闭环）

1. **Runtime 适配缺口（DSH ACP）**
   - Nexus 当前只有 `nxs`（闭源、默认）和 `claude`（外部 Claude Code）两种 runtime；仓库没有 DSH/ACP 适配器。
   - 宿主 Execution 控制面可复用，但真正 Agent loop 不在仓库；若 DSH 作为执行端，需要实现 Bridge 兼容的 Runtime/Adapter。
   - **主智能体固定 `nxs`**（`internal/service/runtimeselection/service.go:252-259`），普通 Agent runtime 类型是用户级全局偏好，不是按 Agent 配置。若砚桥要让 DSH 接管主智能体或实现“每 Agent 不同 Runtime”，需要改 runtime 选择与主智能体假设。
   - 最小改动路径（仅建议，需后续验证）：保留主智能体/项目协调者跑 `nxs`，DSH 先作为普通 Agent 的 Runtime；或接受所有普通 Agent 使用同一 runtime 偏好。更深入的“主智能体也跑 DSH”需要重新评估提示词、工具收窄、记忆、Skill/Workspace 约定。

2. **Memory 引擎缺口**
   - `MEMORY.md`/`memory/` 的抽取、召回、摘要、AutoDream 写入由 `nxs` 负责；本仓库只有投影、删除、宿主维护编排。
   - 若 DSH 替代 `nxs` 作为主运行时，需要 DSH 侧提供等价记忆能力，或在适配层实现记忆读写；否则砚桥会失去 Nexus 的长期记忆能力。
   - 不建议重写 Nexus 的 Agent Memory；本地知识中心应独立于 Agent Memory。

3. **Web 多用户/Team 的 Control 依赖**
   - 本仓库不含 `nexus-control`；`deploy/docker-compose.yml` 从 `../../nexus-control` 构建。
   - 本地单用户可走 `LocalAuthority`；Web 登录、组织/成员、订阅、Team/Relay 需要 Control 配套。若砚桥先做本地单用户，可暂不引入 Control；若要做多人/远程，需额外部署与验证。

### 5.2 中优先级（影响功能边界）

4. **事件型触发器**
   - Automation 仅支持 `every`/`cron`/`at` + `manual` + `misfire`；没有文件变化、Webhook、消息事件等通用触发器。
   - 若砚桥需要“文件落盘即触发”“外部 Webhook 触发 Agent”，需要新增触发器模型、调度入口、权限与审计；不要把它伪装成 cron。

5. **项目级 Agent/模型配置**
   - Project 线程固定由主智能体执行；`ThreadExecutorAgentID`、`ThreadModel`、`ThreadEffort`、`CoordinatorModel` 只存不用。
   - 若砚桥希望“每个项目绑定不同 Agent 团队/模型/执行者”，需要扩展 Project 运行时选择与线程执行者；当前应使用 Room/WorkGraph 做多 Agent 分工，而不是假设 Project 已支持。

6. **主智能体进入 Group Room**
   - Group Room 明确禁止主智能体作为成员（`internal/service/room/agent_resolution.go:72-108`）。
   - 若砚桥希望主智能体直接参与 Group Room，需要修改成员校验与主窗口/协调者关系；否则让主智能体通过 DM/Project 协调者/线程协调非主智能体 Room。

7. **Connector 扩展与验证**
   - 如需新的外部服务，需要新增 Provider + 目录项 + 运行时挂载分支；没有通用 REST 代理（安全设计）。
   - 现有 8 个 Connector 的外部 API/MCP 需要逐项用真实账号验证；`providers` 中未进入目录的 Provider 不应视为可用。

8. **DSH 对 Skill/Workspace/MCP 约定的适配**
   - Nexus 依赖 Runtime 读取 `AGENTS.md`、`.agents/skills`、`.nexus/settings.json`、workspace 根目录、MCP server 配置、`nexus.command` 等。
   - 若 DSH 不支持这些约定，需要适配层/DSH 侧改造；否则 Skill、Workspace 投影、Goal/Execution/Automation 命令无法完整工作。

### 5.3 低优先级/后续阶段

9. **本地知识中心与知识 MCP**：Nexus 没有“本地 Markdown 知识中心/全文检索/知识 MCP”模块；按砚桥基线属于 P3，独立建设，不合并 Nexus 业务库。
10. **Codex 适配、Sites、桌宠、公开博客等**：不属于本次调查范围，也不建议在 P1 提前做。
11. **品牌/界面定制**：Web 工作台可直接复用；如需砚桥品牌、导航或专用页面，属于 UI 二次开发，不是核心缺口。

---

## 6. 尚未验证的问题

### 6.1 本次调查的验证边界

- 本次**没有执行** `go test`、`go build`、`pnpm test`、`pnpm build`、`make check-go-full`、`make check-web-full`、Playwright、桌面壳构建或任何运行实例。
- 因此：
  - “测试文件存在”只代表有测试源码，**不代表测试通过**。
  - “源码已接线”只代表静态调用链存在，**不代表运行正确**。
  - 所有“已实现”均应理解为“静态源码可证”，不是“运行验收通过”。

### 6.2 需要运行才能确认的关键问题

1. **`nxs` 运行时**：Agent loop、模型请求、工具执行、权限、Subagent、Compact、Transcript/Fork、记忆抽取/召回、AutoDream 写入、Provider 兼容性。
2. **DSH 兼容性**：DSH 是否能满足 Bridge/`stream-json` 契约；是否能消费 `nexus.command`、MCP、Skill、Workspace 设置；是否能作为主智能体/项目协调者运行（当前固定 `nxs`）。
3. **多 Agent Room**：真实 `nxs`/Claude 多成员 round、`@` mention 解析、handoff、队列、取消、重连快照、恢复。
4. **Goal/WorkGraph**：模型是否按协议创建/推进 Plan、分配/提交/评审、完成 Goal；预算/续跑/审计是否按预期工作。
5. **Automation**：多实例租约、misfire、投递重试、权限阻塞/恢复、script 进程树停止、外部 IM/Room 投递。
6. **Echo**：Gate 模型输出质量、活跃时段/安静等待、用户输入取消、最终投递。
7. **Memory**：`nxs` 实际写入 `MEMORY.md`/`memory/`、项目 AutoDream 隔离、主智能体个人整理排除项目会话。
8. **Connectors**：8 个内置 Connector 的 OAuth/Device/Pairing、令牌刷新、外部 MCP 可达性、飞书语义工具、RichMail 本机配对、自定义 MCP。
9. **Web/Desktop**：462 个前端测试、10 个 Playwright spec、桌面 Windows/macOS 壳、WebView2/WKWebView、终端/浏览器保活。
10. **数据库/迁移**：SQLite/Postgres 集成、真实旧库升级、桌面状态根迁移、多实例并发。
11. **认证/Team**：`nexus-control` 账号/组织/订阅、Relay、在线 Team；本仓库不含 Control。
12. **隔离/沙箱**：Linux `enforce` UID/GID + Landlock launcher、桌面沙箱、owner 权限撤销；需要目标环境验收。

### 6.3 已发现的文档/源码差异或遗留点

| 点 | 证据 | 影响 |
| --- | --- | --- |
| Session 路由描述与代码不一致 | `docs/specs/session-key-spec.md:92` 称不提供 `/sessions/{session_key}/messages`，但 `internal/app/server/routes.go:353` 挂载了该路由，handler 也存在 | 可能是兼容保留或文档滞后；以代码为准，接入时需确认是否应使用该接口 |
| Project 设置字段只存不用 | `internal/protocol/project.go:28-35` 注释明确“其余只存不用” | 不能依赖 `CoordinatorModel`/`ThreadModel`/`ThreadEffort`/`ThreadExecutorAgentID` 控制运行 |
| Project `goal` 字段遗留 | `docs/specs/project-spec.md:145` 称前端不再写入 | 不要把 Project `goal` 当作 Goal 模块；Goal 是独立实体 |
| Echo 旧表退役 | `00117_echo.sql`/`00119_workgraph_workflow_drafts.sql` 建 `echo_attempts`，`00172_inbox_future_events.sql:2-3,27-30` DROP | 当前 Echo 状态在 `agent_inbox_events`；旧表不是现行设计 |
| Connector Provider 多于目录 | `internal/service/connectors/catalog.go:44-180` 仅 8 个；`internal/connectors/providers/registry.go:13-20` 含 `gmail`/`linkedin`/`x-twitter`/`instagram`/`shopify` 覆盖 | 这些 Provider 未找到目录/运行时入口，不能当作可用连接器 |
| WorkGraph 模板文档清单少一个 | 代码内置 13 个（`builtins.go:54` + `methodology_builtins.go:12`），方法论文档列 12 个 | 代码多 `decision-brief`；以代码为准 |
| Echo 文档明确范围限制 | `docs/specs/echo-spec.md:6-7` 仅主窗口；Room/其他 Agent/IM/事件 Signal 不支持 | 不要把 Echo 当作通用主动工作引擎 |

---

## 7. 对砚桥的复用建议

> 以下是建议，不在本次任务中执行；本次在提交报告后停止。

### 7.1 总体策略

1. **以 Nexus 产品宿主为主体，不重写核心域**。Agent/Workspace/DM/Room/Goal/WorkGraph/Execution 编排/Project/Automation/Echo/Skill/Connector/Web/DB 均已有较完整实现；砚桥应复用代码与数据模型，而不是在外部另建一套 Agent/Room/Goal/Project 系统。
2. **锁定上游基线**。建议以本次调查的 `v0.4.1`（`9e39f58`）作为评估基线，后续 P1 明确 fork/上游同步方式；所有改动保持可追踪，避免直接改历史迁移。
3. **把 Runtime 适配隔离为独立边界**。Nexus 的 Bridge 契约是天然接入点；DSH 适配不应侵入 Goal/Execution/Room 业务服务。保留 `nxs` 作为主智能体/协调者的默认运行时，先把 DSH 作为普通 Agent 运行时评估，风险最低。
4. **本地优先**。优先验证桌面/本地单用户 + SQLite + 本地状态根路径；`nexus-control` 仅在需要 Web 多用户/Team/订阅时引入。不要在 P1 把多人账号、Relay、订阅当作前置条件。

### 7.2 模块级建议

- **Agent / Workspace**：直接复用 CRUD、Workspace、文件面、Skill 绑定。若需要按 Agent 指定 Runtime/工作目录，作为独立扩展设计，不要改坏现有 `agents`/`runtimes` 语义。
- **DM / Room**：用 DM 做单 Agent 会话，用 Room 做多 Agent 协作；主智能体不进入 Group Room，让它通过主窗口/Project 协调者/线程协调。若需要主智能体入群，单独评估并修改明确约束。
- **Goal / WorkGraph / Execution**：优先复用 Goal-only 和 WorkGraph-only 两种模式；Goal+WorkGraph 的绑定、完成审计、续跑复杂，建议在 P2 真实任务中逐步验证，不要在 P1 就改状态机。WorkGraph 自定义优先用“保存模板”，不要改核心编排。
- **Project**：直接用 Project + 协调者 + 线程做长期工作目录；不要依赖未接线的模型/执行者设置。项目内多 Agent 分工建议通过 Room 或 WorkGraph，而不是期待 Project 线程自动多 Agent 化。
- **Automation**：用 `every/cron/at` 做提醒、日报、周期检查；`follow_up` 用于 Agent 自设一次性跟进；Echo 用于主窗口主动跟进。三者不要混用。事件触发器如确有必要，再单独扩展。
- **Echo**：如果砚桥只需要主窗口主动跟进，直接复用；默认关闭，按需在设置中开启。不要把 Echo 扩展到 Room/IM，除非有明确产品需求和二次开发计划。
- **Memory**：复用 `MEMORY.md`/`memory/` 文件格式、记忆 UI、项目记忆隔离和宿主 AutoDream 编排；**不要假设本仓库包含记忆引擎**。DSH 方案必须回答“长期记忆由谁抽取/召回/写入”。
- **Skills**：复用全局库、导入、Agent 绑定、Workspace 投影与内置 Skill；若 DSH 不支持 `SKILL.md` 执行，需先解决 Runtime 侧兼容。
- **Connectors**：本地优先用自定义 MCP 接本地工具；外部 SaaS 连接器按需配置并逐项验收；不要期待通用 REST 代理。新增连接器按 Provider/目录/挂载三处扩展。
- **Web**：直接复用原生工作台、聊天、文件/工作台标签、Goal/Execution/Project/Automation 页面；品牌/导航定制放到 UI 层。纯 Web 部署不提供终端/浏览器能力，桌面宿主才有。
- **API/DB**：复用 Go 服务、SQL 迁移、状态根与文件存储；不要依赖 `/nexus/v1` 作为对外稳定 API。若砚桥需要外部集成，优先加稳定的适配层/API，而不是让外部直接依赖内部路由。

### 7.3 建议的后续验证顺序（仅规划，不执行）

1. 在隔离环境按上游文档构建并运行 Nexus（先本地单用户 + SQLite），确认 Agent 创建、DM、双 Agent Room、Provider 调用。
2. 验证 Goal-only 与 WorkGraph-only 的最小闭环（Plan 创建、Assign、Submit、Review、Complete），再验证 Goal+WorkGraph。
3. 验证 Automation 定时/手动/投递/恢复，Echo 开关与主窗口 Gate，Project 协调者/线程/项目记忆。
4. 验证 `nxs` 运行时边界与 DSH 适配可行性：先只读评估 Bridge 协议/命令/MCP/Skill/Workspace 兼容性，再决定适配范围；本次不开发 Adapter。
5. 验证 Web/Desktop 壳、Connector 外部服务、SQLite/Postgres 升级与多实例 Automation 租约。
6. 在上述验证通过后，再进入砚桥 P1/P2 的正式整合与定制，避免把静态源码存在误当成运行可用。

---

## 8. 附：主要证据索引

### 8.1 架构与边界

- `docs/nexus-architecture-blueprint.md:14-24`：Product/Bridge/Runtime 边界，`nxs` 不进入本仓库。
- `docs/nexus-architecture-blueprint.md:64-66`：后端分层 Handler → Service → Storage/Repository。
- `docs/nexus-architecture-blueprint.md:117-129`：`nxs` 持有 Runtime 初始化、Provider 适配、工具、权限、Compact、Transcript、Summary/AutoMemory/AutoDream。
- `docs/nexus-architecture-blueprint.md:148-156`：Room、Goal、Execution 分流。
- `docs/nexus-architecture-blueprint.md:158-196`：状态权威与数据归属。
- `docs/specs/internal-boundaries.md:11`：DM/Room 共用 runtimehost。
- `README.md:65-79`：`nxs` 闭源、Claude 可选。
- `README.md:134-137`：`nexus-control` 同父目录部署。
- `docs/README.md:58-65`：`/nexus/v1` 不是稳定第三方 API。

### 8.2 入口与装配

- `cmd/nexus-server/main.go:57-76`：Goose 迁移。
- `cmd/nexus-server/main.go:128-...`：`runServer` 启动流程。
- `internal/app/app_services.go:188-625`：AppServices 装配根。
- `internal/app/app_services.go:294-299`：LocalAuthority vs ControlAuthority。
- `internal/app/server/routes.go:20-50`：路由组合根。
- `internal/app/server/routes.go:302-391`：Agent/Session/Room 路由。
- `internal/app/server/routes.go:394-500`：Skill/Connector/Channel/Automation 路由。
- `internal/app/server/routes.go:503-590`：Goal/Execution/WorkGraph 路由。
- `internal/app/server/routes_web.go:17-83`：Web 静态托管与 SPA fallback。
- `internal/app/server/websocket.go:18-75`：WebSocket 依赖装配与 runtime kind resolver。

### 8.3 关键模块实现

- Agent：`internal/service/agent/crud.go:215-305`、`ready.go:17-92`、`factory_record.go:26-140`、`deletion.go:14-72`；`internal/storage/agentrepo/sql.go:91-130`。
- Workspace：`internal/service/workspace/initializer.go:39-108,234-258`、`initializer_templates.go:13-83`、`memory.go:62-116`。
- DM/Room：`internal/service/dm/request.go:29-43`、`round.go:99-183`；`internal/service/room/realtime/chat.go:165-248`、`public_mentions.go:37-142`、`input_queue.go:114-241`；`internal/service/room/agent_resolution.go:72-108`。
- Goal：`internal/service/goal/service.go:77-207`、`transition.go:227-291`、`tool.go:17-46`、`continuation.go:95-114`；`internal/mcp/command/goal/operation/registry.go:13-21`。
- WorkGraph/Execution：`internal/protocol/execution.go:118-175,210-345`；`internal/service/orchestration/service.go:132-155,175-...`、`background_coordinator.go:75-196`；`internal/mcp/command/execution/operation/adapter.go:340-369`；`internal/service/workgraphworkflow/service.go:178-259,554-589`。
- Project：`internal/service/project/service.go:75-114,147-204`、`coordinator.go:54-56,145-218`；`internal/service/thread/service.go:117-141`。
- Automation：`internal/automation/types/schedule.go:10-14`、`types/automation.go:68-83`；`internal/service/automation/service.go:281-320`、`scheduler.go:54-109`、`execution.go:50-110`、`runtime_script.go:26-173`。
- Echo：`internal/service/echo/service.go:90-163`、`gate.go:36-66`；`internal/echo/model.go:28-38`；`internal/service/dm/main_inbox.go:756-833`。
- Memory：`internal/service/workspace/memory.go:62-116`；`internal/service/memorymaintenance/coordinator.go:235-326`、`runner.go:62-260`；`internal/runtime/autodream.go:14-41`；`internal/service/project/maintenance.go:120-214`。
- Skills：`internal/service/skills/model.go:56-69`、`service.go:52-105`；`internal/service/workspace/initializer_skill.go:130-220`。
- Connectors：`internal/service/connectors/catalog.go:44-180`、`listing.go:19-58`、`connection.go:88-144`、`oauth_flow.go:22-96`、`custom_mcp.go:113-139`；`internal/app/runtime/connector_mcp.go:34-92`。
- Web：`web/src/app/router/app-router.tsx:43-91`、`web/src/shared/navigation/route-paths.ts:8-35`、`web/src/store/workbench.ts:18-78`、`web/src/features/conversation/room/surface/workbench/room-workbench-panel.tsx:103-186`。
- DB：`internal/storage/database.go:21-61`、`internal/config/config.go:127-292`、`internal/storage/workspace/paths.go:33-98`。

### 8.4 测试文件分布（仅静态统计）

- Go：262 个 `*_test.go`；集中分布在 `internal/service/room`（11）、`internal/service/dm`（11）、`internal/storage/workspace`（10）、`internal/service/orchestration`（10）、`internal/mcp/command`（8）等。
- Web：462 个 `*.test.*`/`*.spec.*`；集中在 `web/src/features/conversation`（174）、`web/src/features/capability`（63）、`web/src/shared/ui`（42）等。
- Playwright：`web/browser-tests` 10 个 `*.spec.ts` + 辅助文件；`web/smoke-tests/chat.spec.ts` 1 个。
- 本次未执行上述任何测试。

---

**报告结束。** 本次仅完成 YQ-02A 源码调查与报告，不启动 YQ-02B，不开始 P1 或任何开发工作。

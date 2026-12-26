# 砚桥 YQ-02B｜Nexus 上游引入与复用方案

| 项目 | 内容 |
| --- | --- |
| 任务 | YQ-02B：Nexus 上游引入、功能复用、DSH 接入与成果知识中心扩展方案 |
| 输入依据 | `docs/00_项目宪章.md`、`docs/01_架构总览.md`、`docs/02_开发路线图.md`、`docs/references/history-index.md`、`docs/reports/YQ-02A_Nexus源码模块地图.md`、用户提供的 N01 实测结论 |
| 评估基线 | Nexus `v0.4.1`，commit `9e39f588830da92bc73dc8591e70935793d36bc8`（2026-12-24） |
| 当前工程状态 | `D:\32968\project\Yanqiao` 仅含 v0.3 基线文档、目录骨架和 YQ-02A 报告；无 Nexus 源码、无远端、无业务代码 |
| 本次范围 | 只制定方案；不修改代码、不引入 Nexus、不开发 Adapter、不开发知识中心、不重跑 N01、不修改宪章/架构总览/路线图 |
| 证据标记 | `[N01 实测]` 表示用户提供的已有实测结论；`[YQ-02A]` 表示已完成的源码调查；`[源码]` 表示 YQ-02A 中记录的具体源码路径；`[待验证]` 表示尚未实际运行确认 |

> 说明：本方案不重新做 Nexus 源码调查，源码结论引用 YQ-02A。N01 的结论仅覆盖 Nexus Go 服务启动、Agent 创建、Room 双 Agent 协作、模型调用和 Shell 写文件；**不能据此认为 DSH 已经接入 Nexus**。DSH ACP 目前只有 P0 最小闭环记录，DSH Runtime Adapter 尚未实现。

---

## 0. 结论摘要与推荐路线

### 0.1 一句话回答

**以 Nexus v0.4.1 的 Fork 作为正式工程主体，保留 `upstream` 远程并只做少量可追踪的 Yanqiao 扩展；P1 先用 `nxs` 把 Nexus 本体跑稳，P2 用“主智能体/协调者保留 nxs + 普通 Agent 使用 DSH”的混合方案接入 DSH，P3 再把独立的本地成果知识中心作为 Yanqiao 模块接入。**

### 0.2 推荐决策

| 决策点 | 推荐 | 理由 |
| --- | --- | --- |
| Nexus 上游引入 | **Git Fork + `upstream` remote** | Nexus 是主体代码库，不是普通依赖；需要长期二次开发、追踪自有修改、同步上游。 |
| 备选方案 | Submodule + Yanqiao fork | 仅在必须保留当前 `Yanqiao` 独立仓库历史、或要求严格隔离上游代码时采用；维护成本更高。 |
| 不推荐 | Git Subtree、直接复制 | Subtree 历史/合并复杂；直接复制丢失上游历史和同步能力，不符合要求。 |
| P1 Runtime | **保留 `nxs`** | N01 已实测 Nexus 本体可启动、Agent/Room/模型/Shell 可用；先把正式工程基线跑稳。 |
| P2 DSH 接入 | **混合方案**：主智能体/项目协调者/项目线程保留 `nxs`，普通 Agent 使用 DSH | 避开“主智能体固定 nxs”和记忆/提示/工具假设的高风险改动，最小化适配范围。 |
| 是否按 Agent 选 Runtime | **P2 先不做，作为 P2 验收后的决策项** | 当前普通 Agent Runtime 是用户级全局偏好；若只需“所有普通 Agent 用 DSH”，不需要改数据模型。 |
| 长期记忆 | 主智能体/协调者由 `nxs` 负责；DSH 普通 Agent 需单独定义文件式记忆契约，未实现前明确不承诺自动长期记忆 | Nexus 宿主只开源了记忆投影/维护编排，抽取/召回/AutoDream 写入在闭源 `nxs` 中。 |
| 知识中心 | **Yanqiao 独立本地模块**：Markdown 原始文件 + 独立 SQLite 索引 + 本地 API/MCP + 本地 UI | 不与 Nexus 数据库/Agent Memory 混用；满足本地优先、可迁移、可独立备份。 |
| 模型原则 | 按实际效果、成本和稳定性选择；不把已淘汰的 FeiyuAPI GPT-6.3 Astra 作为 DSH 推荐或默认模型 | 遵循 `docs/01_架构总览.md:45-48`。 |

### 0.3 与现有路线图的关系

`docs/02_开发路线图.md` 的 P1 包含“开发 DSH ACP Runtime Adapter”。本方案基于实际依赖建议调整为：

- **P1**：Nexus 正式引入及基础运行（不开发 DSH Adapter）。
- **P2**：DSH Runtime 接入与多 Agent 执行验证。
- **P3**：成果与知识中心。

这是**建议调整**，本次不修改 `docs/02_开发路线图.md`；待本方案验收后由用户确认是否更新路线图。

---

## 1. 最终架构图

```text
┌────────────────────────────────────────────────────────────────────────────┐
│                              用户 / 浏览器 / 桌面                           │
│                  Nexus 原生 Web 工作台 + Yanqiao 扩展入口                    │
└───────────────────────────────┬────────────────────────────────────────────┘
                                │ HTTP / WebSocket（本地优先）
┌───────────────────────────────▼────────────────────────────────────────────┐
│                         Nexus Go 产品宿主（主体）                           │
│  Agent 管理 │ Workspace │ DM / Room │ Goal / WorkGraph / Execution          │
│  Project │ Automation │ Echo │ Skills │ Connectors │ Web 静态托管           │
│  统一 nexus MCP（nexus.command） │ Connector MCP │ 本地 API/WS               │
└───────────────┬───────────────────────────────┬────────────────────────────┘
                │                               │
                │ Nexus Runtime Bridge          │ 本地 API / MCP / 引用 ID
                │（stream-json，外部 Go 模块）   │
                ▼                               ▼
┌───────────────────────────────┐   ┌────────────────────────────────────────┐
│        Runtime 边界            │   │      Yanqiao 成果与知识中心（独立模块）  │
│                               │   │  Markdown 原始文件 + 附件 + 版本        │
│  1) nxs（闭源，默认）          │   │  SQLite 元数据 / 全文索引               │
│     - 主智能体 / 项目协调者     │   │  本地 HTTP API + MCP Server             │
│     - 项目线程                 │   │  本地 Markdown 编辑/预览/检索/归档      │
│  2) yanqiao-dsh-runtime（P2）  │   │  （可选）Nexus 自定义 MCP Connector 挂载 │
│     - Bridge 兼容适配进程       │   └──────────────────┬─────────────────────┘
│     - Bridge stream-json       │                      │
│       ↔ DSH ACP JSON-RPC       │                      │ 原始文件独立备份
│  3) Claude Code（现有可选）     │                      ▼
│                               │            ~/.yanqiao/knowledge/
└───────────────┬───────────────┘            raw/ assets/ versions/ index/
                │
                ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                         DSH（P2 接入，外部执行端）                          │
│  ACP 会话/任务/流式事件/权限请求/取消；工具、模型、MCP/Skill 能力待逐项验证   │
└────────────────────────────────────────────────────────────────────────────┘

本地数据边界（不强行合并）：
  ~/.nexus/                         Nexus 原生状态根
    app/data/nexus.db               Nexus 业务库（SQLite/PostgreSQL）
    users/<owner>/workspace/        Agent 工作区
    users/<owner>/state/rooms/      Room ledger
    users/<owner>/state/projects/   Project memory/context/dream/sessions
    users/<owner>/runtime/          Runtime transcript/配置
  ~/.yanqiao/knowledge/             Yanqiao 知识中心原始文件与索引（独立）
  DSH 自身数据/日志                 DSH 拥有，不合并；只通过引用 ID 关联
```

### 1.1 架构要点

1. **Nexus 是产品宿主**：Agent、Room、Goal、WorkGraph、Execution、Project、Automation、Echo、Skill、Connector、Web、数据库都由 Nexus 持有，不重写。依据：[YQ-02A] 第 3、4 节；[源码] `internal/app/app_services.go:188-625`、`internal/app/server/routes.go:20-50`。
2. **Runtime 是可替换边界**：Nexus 只通过 `nexus-agent-sdk-bridge` 与 Runtime 通信；`nxs` 和 Claude Code 是现有实现，DSH 通过独立的 Bridge 兼容 Runtime 接入，而不是直接改 Goal/Execution/Room 业务服务。依据：[YQ-02A] 第 2.6、3.1 节；[源码] `internal/runtime/manager.go:52-74`、`internal/runtime/client.go:22-37`、`internal/runtime/provider/compatibility.go:5-10`。
3. **知识中心是 Yanqiao 模块，不是第二套 Nexus**：它不复制 Agent、Room、Goal、Project 等业务数据，只保存跨项目归档的 Markdown/附件/索引，并通过引用 ID 与 Nexus 关联。依据：[YQ-02A] 第 2.14、4.1 节；`docs/01_架构总览.md:50-67`。
4. **本地优先**：默认本地 SQLite、本地状态根、本地 MCP/API；不依赖域名、VPS 或公网部署。依据：`docs/00_项目宪章.md:45-50`、`docs/01_架构总览.md:69`。

---

## 2. Nexus 上游引入方案及 Git 管理策略

### 2.1 当前工程事实

- 当前正式工程 `D:\32968\project\Yanqiao` 只有 `main` 分支、一个初始化 commit `30ee073`、无远端；目录包含 `docs/`、`apps/`、`packages/`、`tests/`、`tools/`、`scripts/` 等骨架。
- 现有基线文档位于 `docs/00_项目宪章.md`、`docs/01_架构总览.md`、`docs/02_开发路线图.md`；YQ-02A 报告位于 `docs/reports/`。
- Nexus 上游已有自己的 `README.md`、`AGENTS.md`、`docs/README.md`、`go.mod`、`web/package.json` 等同名文件，不能简单与当前 `Yanqiao` 根目录直接混放。依据：[YQ-02A] 第 1 节；当前 `git status` 与目录检查。

### 2.2 四种引入方式比较

| 方案 | 工作方式 | 优点 | 缺点 | 适用判断 |
| --- | --- | --- | --- | --- |
| **Git Fork + upstream remote** | 在 GitHub/本地以 Nexus 为 fork；`origin` 指向 Yanqiao fork，`upstream` 指向官方；Yanqiao 修改提交在 fork 上 | 完整保留上游历史；分支/PR/代码审查自然；`git log upstream/main..main` 可追踪自有修改；上游同步就是 fetch + merge/rebase；适合长期二次开发 | 需要建立 fork；当前独立 `Yanqiao` 基线仓库需要迁移/归档；仓库较大 | **推荐主方案** |
| **Git Submodule** | `Yanqiao` 仓库内 `third_party/nexus` 指向一个 Nexus fork/commit | 正式仓库保持独立；Nexus 版本由 gitlink 固定；边界清楚；上游同步在 fork 完成 | 多仓库/子模块初始化成本；子模块 detached HEAD；直接修改需先改 fork；CI/构建要显式 init | **备选方案**（必须保留独立仓库历史时） |
| **Git Subtree** | 把 Nexus 源码及历史并入 `Yanqiao` 仓库的某个前缀目录 | 单仓库 checkout；Yanqiao 修改是普通 commit；无需第二个 fork | 上游历史合并进 Yanqiao；仓库/历史变大；`subtree pull` 冲突处理成本高；上游分支/tag 不是一等公民 | 不推荐作为主线 |
| **直接复制源码** | 把 Nexus 文件复制进正式工程 | 操作最快；无需额外 Git 结构 | 丢失上游历史/提交/tag；无法可靠同步上游；自有修改与上游版本无法审计；容易重复造轮子 | **不推荐** |

### 2.3 推荐：Git Fork + upstream remote

#### 推荐理由

1. **Nexus 是主体，不是普通依赖**：YQ-02A 表明 14 个模块的宿主代码都在 Nexus 仓库内，Yanqiao 会长期在其上做少量修改（Runtime 注册、可能按 Agent 选 Runtime、知识中心入口、配置/品牌等）。Fork 是最贴近这种“衍生工程”的 Git 模式。
2. **固定上游基线**：以 tag `v0.4.1` / commit `9e39f58` 为基线；fork 的 `main` 在基线之上只叠加 Yanqiao 提交。
3. **自有修改可追踪**：所有修改都在 `upstream/v0.4.1..main` 之间；可用 `git log`、`git diff`、PR 审查、`[yanqiao]` 提交前缀追踪。
4. **上游同步可控**：`upstream` 只用于 fetch；同步走独立分支，不直接在上游分支上开发。

#### 建议的仓库与目录布局

```text
D:\32968\project\Yanqiao\          # 正式工程 = Yanqiao fork of Nexus
├── cmd/ internal/ web/ db/ ...    # 上游 Nexus 源码（尽量不改）
├── yanqiao/                       # Yanqiao 自有覆盖层
│   ├── docs/                      # 项目宪章/架构/路线图/报告（原样迁移，不重写）
│   ├── reports/                   # YQ 系列报告
│   ├── upstream.json              # 上游仓库、tag、commit、同步记录（P1 建立）
│   ├── runtime-dsh/               # P2：Bridge 兼容 Runtime 适配器（独立 Go module）
│   ├── knowledge-center/          # P3：本地知识中心（独立 Go module + 本地 Web）
│   ├── configs/                   # Yanqiao 本地配置模板
│   ├── scripts/                   # 构建/验证/备份脚本
│   └── tests/                     # Yanqiao 验收脚本与集成测试
└── go.work / yanqiao/go.work      # 可选：多 module 本地开发工作区（P1 决定）
```

说明：

- Nexus 已有 `docs/README.md`、`AGENTS.md`、`README.md`，与现有 `Yanqiao` 同名文件冲突；因此 Yanqiao 文档进入 `yanqiao/docs/`，**内容不改写**，只迁移位置。
- 当前 `docs/reports/YQ-02A...`、本报告等基线资料，P1 迁移时原样迁入 `yanqiao/reports/` 或 `yanqiao/docs/reports/`；不修改内容。
- Yanqiao 自有代码尽量放在 `yanqiao/` 下的独立 Go module，不修改上游 `go.mod`/`web/package.json`；需要接入 Nexus 的少量代码改动用独立补丁提交。

#### 分支、Tag 与同步策略

| 项 | 策略 |
| --- | --- |
| `origin` | Yanqiao fork 仓库（私有或本地 Git 托管均可） |
| `upstream` | `https://github.com/nexus-research-lab/nexus.git`，只 fetch，不直接 push |
| 固定基线 | `upstream` tag `v0.4.1` / commit `9e39f58`；`yanqiao/upstream.json` 记录 repo/tag/commit/date |
| `main` | Yanqiao 集成分支，始终保持可构建；只合并已验收的改动 |
| 同步分支 | `sync/upstream-vX.Y.Z`：从 `main` 拉出，合并/变基上游 tag，解决冲突后再合并回 `main` |
| 功能分支 | `feat/*`、`fix/*`、`adapter/dsh-*`、`knowledge/*`；小步提交，避免大爆炸式修改 |
| 标签 | `upstream-v0.4.1`（记录基线）、`yanqiao-v0.x`（砚桥版本） |
| 上游同步频率 | 按需同步，不自动追 main；每次同步先读上游 CHANGELOG/变更，再在同步分支验证 |
| 合并策略 | 已发布分支优先 merge，不强制 rebase；个人功能分支可 rebase；禁止 force-push `main` |
| 补丁纪律 | 能放 `yanqiao/` 的不改上游；必须改上游时保持最小、隔离、可回滚，提交前缀 `[yanqiao]`，并在 `yanqiao/docs/patches.md` 登记（P1 建立） |
| 构建隔离 | 上游根 `go.mod`、`web/package.json` 尽量不动；Yanqiao 模块独立构建；可选 `go.work` 仅用于本地联调 |

#### 迁移步骤（P1 执行，本次不做）

1. 确认用户选择 Fork 方案；保留当前 `Yanqiao` 基线仓库的 `30ee073` 作为只读迁移源或 tag。
2. 创建 Yanqiao fork（`origin`），添加上游 `upstream`；检出 `v0.4.1`（`9e39f58`）作为基线提交。
3. 将当前基线文档**原样**迁入 `yanqiao/docs/`（校验内容哈希，不重写）；建立 `yanqiao/upstream.json`。
4. 确认上游根目录与 `yanqiao/` 覆盖层不冲突；执行上游构建/启动检查。
5. 建立 `main` 保护规则/提交约定（如使用远端托管）；后续所有修改走分支与验收。
6. 记录 P1 验收结果；不启动 DSH Adapter。

#### 备选：Git Submodule（仅当必须保留当前独立仓库历史）

- 正式 `Yanqiao` 仓库保持不变，新增 `third_party/nexus` 子模块，指向 Yanqiao fork 的 `v0.4.1` 基线。
- 上游同步在 fork 中完成；`Yanqiao` 只更新子模块指针。
- 优点：当前仓库历史不被 Nexus 历史替换；Yanqiao 文档/知识中心/Adapter 与 Nexus 源码物理隔离。
- 代价：开发者需 `git submodule update --init --recursive`；修改 Nexus 需在 fork 提交并更新指针；CI/脚本需处理子模块；容易出现“子模块未初始化/版本不一致”。
- 若选择此方案，**不要**再把 Nexus 源码复制到主仓库；子模块是唯一上游来源。

#### 明确不选

- **不选 Git Subtree**：对 4,577 个文件、完整上游历史的项目，subtree 合并冲突和审计成本高于收益；Yanqiao 需要的是“上游 + 自有覆盖层”，不是把所有历史塞进一个分支。
- **不选直接复制**：无法满足“保留未来同步上游更新能力”和“自有修改可追踪”，也会导致上游安全修复/迁移无法合并。

### 2.4 依据

- 上游版本/结构：[YQ-02A] 第 1 节、第 8 节；`makefile` 中 `TAG ?= 0.4.1`；当前克隆 tag `v0.4.1`、commit `9e39f58`。
- 当前工程状态：`git log` 仅 `30ee073`、无 remote；当前目录检查。
- 同名文件冲突：Nexus 根有 `README.md`、`AGENTS.md`、`docs/README.md`；当前 Yanqiao 也有同名文件。依据：[YQ-02A] 第 1 节与当前目录。
- 架构原则：`docs/00_项目宪章.md:34-43`、`docs/01_架构总览.md:32-33`、`docs/01_架构总览.md:66-67`。

---

## 3. 功能复用与修改清单

分类定义：

- **原样复用**：不修改 Nexus 代码，直接使用。
- **配置后复用**：代码不改或几乎不改，通过配置/数据/部署启用。
- **必须修改**：为满足砚桥目标，需要改 Nexus 代码或新增 Yanqiao 补丁。
- **后续扩展**：当前不做，按阶段推进；优先在 Yanqiao 覆盖层/MCP/独立模块实现。

### 3.1 九类模块分类表

| 模块 | 分类 | 直接复用内容 | 需要配置/修改 | 对多 Agent 管理/协作的影响 | 依据 |
| --- | --- | --- | --- | --- | --- |
| **Agent 管理** | **配置后复用**；P2 可能**必须修改** | Agent CRUD、身份、Profile、联系人、删除级联、Workspace 初始化、技能/Connector 绑定 | 配置 Provider/模型；P1 使用 `nxs`；P2 注册 `dsh` Runtime；若需按 Agent 选 Runtime，修改 `runtimeselection` 并新增 Yanqiao 自有表/字段 | 当前普通 Agent 的 Runtime 是用户级全局偏好，主智能体固定 `nxs`；这决定能否同时存在 nxs 与 DSH 普通 Agent | [YQ-02A] 2.1、2.6；[源码] `internal/service/runtimeselection/service.go:72-151,252-259` |
| **Workspace** | **原样复用** | 受限文件树、读写、上传、下载、文件预览、Skill 投影、记忆投影、实时事件 | 配置 `WORKSPACE_PATH`/`NEXUS_STATE_ROOT`；DSH 需遵守 `AGENTS.md`/`.agents/skills`/`.nexus/settings.json` 约定 | Agent 的工作目录与文件产物是协作基础；Room 成员各自有 Workspace，共享文件需显式路径/资产 | [YQ-02A] 2.2；[源码] `internal/service/workspace/` |
| **DM / Room** | **原样复用**（默认）；**必须修改**仅在主智能体入 Group Room 时 | DM、Group Room、成员/群主、`@` mention、handoff、私域 directed message、输入队列、话题/分叉、实时快照、Room Skill | 创建非主智能体作为 Room 成员；DSH 作为 Room 成员需 Runtime 适配 | **Group Room 禁止主智能体作为成员**；主智能体通过主窗口/Project 协调者/线程协调，不能直接作为 Room 成员或 Room host；这是多 Agent 拓扑的硬约束 | [YQ-02A] 2.3；[源码] `internal/service/room/agent_resolution.go:72-108`、`crud.go:57-64` |
| **Goal / WorkGraph / Execution** | **原样复用**（宿主控制面）；DSH 执行适配为**后续扩展** | Goal 状态机/预算/续跑/审计；Execution/Plan/WorkItem/Assignment/Attempt/Submission/Acceptance；Outbox/恢复/重试；WorkGraph 模板/草图；Runtime 宿主 | 配置 Goal/Execution 开关；DSH 需支持 `nexus.command`/MCP/Execution 上下文；否则只能复用状态模型，不能完成真实执行 | 多 Agent 分工的权威入口是 Room Assignment/WorkGraph，不是普通 `@`；DSH 若不能消费 `nexus.command`，多 Agent 只能停留在普通 Room 对话，不能进入受管 WorkGraph | [YQ-02A] 2.4、2.5、2.6；[源码] `internal/service/orchestration/`、`internal/service/goal/`、`internal/mcp/command/` |
| **Project** | **配置后复用**；项目级 Agent/模型配置为**后续扩展** | Project CRUD、工作目录、指令、附加上下文、协调者 DM、项目线程、项目记忆、文件面、交付物、定时任务 | 配置工作目录根；项目协调者/线程固定主智能体（当前 `nxs`）；`CoordinatorModel`/`ThreadModel`/`ThreadExecutorAgentID`/`ThreadEffort` 只存不用，不能依赖 | 项目线程固定主智能体执行；若需要“每个项目独立 Agent 团队/执行者”，必须扩展；当前多 Agent 分工应使用 Room/WorkGraph | [YQ-02A] 2.7；[源码] `internal/protocol/project.go:28-35`、`internal/service/project/coordinator.go:145-160` |
| **Automation / Echo** | **原样复用**（时间型/主窗口）；事件触发器为**后续扩展** | Automation `every/cron/at`、手动/misfire、投递/重试/权限/恢复；Echo 主窗口开关/Gate/隐藏轮；`follow_up` 独立 | 配置调度/超时/租约/投递/后台模型；Echo 默认关闭；不把 Echo 当通用主动工作引擎 | Automation 可把任务写入主窗口/协调者/隔离/绑定/命名/Room 目标；Echo 仅主窗口，不影响 Room 其他 Agent；多 Agent 定时任务应绑定明确目标 | [YQ-02A] 2.8、2.9；[源码] `internal/service/automation/`、`internal/service/echo/`、`internal/service/dm/main_inbox.go` |
| **Skills / Connectors** | **配置后复用**；DSH Skill 兼容/新 Connector 为**后续扩展** | 20 个随包 Skill、全局库/导入/绑定/Workspace 投影；8 个内置 Connector、OAuth/Device/配对/加密存储/自定义 MCP/运行时挂载 | 配置 Skill 源/Connector 凭据/OAuth/自定义 MCP；DSH 需支持 `SKILL.md` 与 MCP，否则 Skill/Connector 不能完整生效 | Skill/Connector 是 Agent 能力边界；DSH 若不支持 MCP/Skill，Goal/Execution/Automation 和外部工具都会受限 | [YQ-02A] 2.11、2.12；[源码] `internal/service/skills/`、`internal/service/connectors/`、`internal/app/runtime/connector_mcp.go:34-92` |
| **Web 工作台** | **配置后复用**；知识中心入口/品牌为**后续扩展** | React/Vite 工作台、DM/Room 聊天、文件/终端/浏览器/WorkGraph/任务/产出/定时标签、Agent/Project/Skill/Connector 页面、设置 | 构建 `web/dist`/配置代理/同源托管；终端/浏览器仅桌面；Web 多用户需 `nexus-control` | 原生工作台已覆盖多 Agent 协作和任务查看；不需要重做；知识中心后续作为 Yanqiao 扩展入口，不重做 Nexus 主工作台 | [YQ-02A] 2.13；[源码] `web/src/app/router/app-router.tsx:43-91`、`web/src/store/workbench.ts:18-78` |
| **数据库与持久化** | **原样复用**；Yanqiao 扩展数据为**后续扩展** | SQLite/PostgreSQL、161 个迁移/方言、Agent/Room/Goal/Execution/Project/Thread/Automation 等表、状态根、workspace/transcript/ledger | 配置 `DATABASE_DRIVER`/`DATABASE_URL`/`NEXUS_STATE_ROOT`；本地优先 SQLite + LocalAuthority；P2 如需按 Agent 选 Runtime，优先新增 Yanqiao 自有表/迁移，不改上游核心表 | Nexus 数据库是 Agent/Room/Goal 等唯一权威；知识中心不得复制/改写这些表；多 Agent 协作状态应继续由 Nexus 持久化 | [YQ-02A] 2.14、4.1；[源码] `internal/storage/database.go:21-61`、`db/migrations/` |

### 3.2 必须修改清单（P2/P3 才可能需要）

1. **Runtime 注册与选择**（P2）
   - 当前只有 `nxs`/`claude`；新增 `dsh` Runtime 类型需要改 `internal/runtime/provider/compatibility.go`、`internal/service/runtimeselection`、启动/配置路径（`clientopts`/Runtime 启动）。
   - 优先在 `yanqiao/` 的 Runtime 适配进程中实现协议；Nexus 侧只做最小注册/启动补丁。
2. **按 Agent 选择 Runtime**（P2 验收后决定）
   - 当前 `Agent.Options` 没有 runtime kind；`runtimeselection` 使用用户级 `AgentRuntimeKind`。
   - 若必须同时存在 nxs 普通 Agent 与 DSH 普通 Agent，需要新增按 Agent 的 Runtime 覆盖（建议 Yanqiao 自有表，如 `yanqiao_agent_runtime_preferences`，或扩展 `Agent.Options`；需迁移/UI/测试）。
   - 若“所有普通 Agent 都用 DSH、主智能体用 nxs”可接受，则**不需要**做按 Agent 选择，避免改数据模型。
3. **主智能体固定 `nxs` 的改动**（P2+，非最小方案）
   - 当前 `runtimeKindFor` 对 `IsMain` 直接返回 `nxs`；项目协调者/项目线程也是主智能体。
   - 若要让 DSH 接管主智能体/协调者，需要改 `runtimeselection`、主窗口/项目协调者的提示词、工具收窄、记忆、Echo/Project 假设；风险高，**不建议在 P1/P2 最小方案中做**。
4. **Group Room 主智能体成员限制**（仅当产品明确要求）
   - 当前明确禁止主智能体进入 Group Room。默认方案不修改；让主智能体通过 DM/Project 协调者/线程协调。若必须入群，再改 `normalizeGroupAgentIDs`/`ensureGroupMemberAgent` 并重新评估权限/拓扑。
5. **Project 级 Agent/模型配置**（P2/P3 可选）
   - `CoordinatorModel`、`ThreadModel`、`ThreadEffort`、`ThreadExecutorAgentID` 当前只存不用；若需要按项目配置模型/执行者，需扩展 Project 运行时与线程执行者。
6. **知识中心入口与 MCP 集成**（P3）
   - 优先不修改 Nexus 核心：知识中心作为独立本地 MCP Server，通过 Nexus 的 **Custom MCP Connector** 挂载；Web 入口作为 Yanqiao 扩展页面/面板。
   - 若要在 Nexus 原生 Web 内嵌“知识”导航/面板，才需要小范围改 `web/`（应作为 Yanqiao 补丁并记录）。
7. **事件型触发器**（P4+，仅确有需要）
   - 当前 Automation 只有时间型；若要文件变化/Webhook/消息事件触发，需要新增触发器和调度入口；不要在 P1/P2 提前做。

### 3.3 对多 Agent 管理和协作的重点影响

1. **主智能体是“前厅/协调者”，不是 Group Room 成员**：主智能体在主窗口、Project 协调者、项目线程中工作；多 Agent Room 由非主智能体组成。若砚桥产品希望主智能体在群里直接发言，必须改 Nexus 的明确约束；默认方案建议不改，用主窗口/Project 协调。
2. **Runtime 选择是全局的，不是按 Agent 的**：当前普通 Agent 共用用户级 `agent_runtime_kind`；因此“部分 Agent 用 nxs、部分用 DSH”不能开箱即用。最小混合方案是“主智能体/协调者 nxs + 全部普通 Agent DSH”；若需要混合普通 Agent，P2 再做按 Agent 覆盖。
3. **Goal/WorkGraph 依赖模型主动调用 `nexus.command`**：普通 Room `@` mention 只是通信，不会自动变成 WorkItem/Assignment。DSH 若不能调用宿主 MCP/`nexus.command`，只能做普通对话协作，不能完成受管 WorkGraph 的分工/提交/评审。依据：[YQ-02A] 2.5、2.6、3.2；[源码] `internal/mcp/command/tool.go:35-133`、`internal/mcp/command/execution/operation/adapter.go:340-369`。
4. **Agent 身份、Workspace、Skill、Connector 与 Runtime 分离**：Agent 身份/配置在 Nexus DB；Workspace/Skill/Connector 绑定在 Nexus；Runtime 只负责执行。只要 DSH 适配遵守这些契约，切换 Runtime 不应丢失 Agent 身份与历史资料；但 DSH 必须真正支持 Workspace/Skill/MCP，否则只是“能对话”，不是完整 Agent。
5. **长期记忆按 Runtime 分裂的风险**：主智能体/协调者的 `MEMORY.md`/AutoDream 由 `nxs` 维护；DSH 普通 Agent 若没有等价记忆能力，会出现“主智能体有长期记忆、执行 Agent 没有”的分裂。必须在 P2 明确记忆策略，不能默认假设 Nexus 宿主会自动为 DSH 维护记忆。

### 3.4 依据

- 模块现状、复用判断、源码路径：[YQ-02A] 第 2、3、4、5 节。
- 多 Agent 约束：[YQ-02A] 2.3、2.7、2.8、2.9；[源码] `internal/service/room/agent_resolution.go:72-108`、`internal/service/project/coordinator.go:145-160`、`internal/protocol/project.go:28-35`。
- N01 已实测范围：[N01 实测] 仅 Nexus 本体；不含 DSH 接入。
- 架构原则：`docs/01_架构总览.md:32-33`、`:50-67`；`docs/00_项目宪章.md:7-24`。

---

## 4. DSH Runtime 接入方案及限制

### 4.1 当前已知边界

- Nexus 宿主通过 `nexus-agent-sdk-bridge`（`go.mod` 中 `v0.3.2`）与 Runtime 子进程通信；默认 `nxs` 是闭源运行时，另支持 Claude Code。依据：[YQ-02A] 0、2.6；[源码] `go.mod:17`、`internal/runtime/client.go:22-37`。
- 当前 Runtime 类型只有 `nxs` 和 `claude`；主智能体固定 `nxs`；普通 Agent 的 Runtime 类型是用户级全局偏好。依据：[YQ-02A] 2.1；[源码] `internal/runtime/provider/compatibility.go:5-10`、`internal/service/runtimeselection/service.go:72-151,252-259`。
- N01 已实测 Nexus Go 服务可启动、Agent 创建、Room 双 Agent 协作、模型调用、Shell 写文件；**DSH ACP Runtime Adapter 尚未实现**。DSH 目前只有 P0 ACP 最小闭环记录（`docs/02_开发路线图.md:3-8`）。
- **不能把 N01 的 Nexus/nxs 实测结果当成 DSH 已接入的证据**。

### 4.2 Bridge 与 ACP 的协议适配范围

这不是“把 JSON 字段改名”即可完成的转换；至少需要覆盖以下契约。具体字段/方法以 P2 的协议对照清单为准，以下为能力面：

| 能力面 | Nexus/Bridge 侧期望 | DSH/Adapter 必须回答 | 不支持时的后果 |
| --- | --- | --- | --- |
| 初始化/能力协商 | 启动 Runtime、初始化、声明 capability | DSH ACP 初始化如何映射；是否支持会话/流式/权限/取消/MCP/子代理等 | 不能假装支持；Nexus 应按真实 capability 降级 |
| 会话/轮次 | `session_key`、round、agent round、持久 Session | ACP session/prompt 与 Nexus session/round 如何稳定映射；恢复/续用 | 无法恢复会话/轮次，历史错乱 |
| 流式事件 | assistant 文本、工具调用/结果、错误、usage、状态 | ACP 事件如何映射为 Nexus 消息投影；去重与顺序 | 前端无流式/重复消息/统计错误 |
| 权限 | 工具调用前权限请求/回调、权限模式 | ACP permission request/response 如何映射；是否 fail-closed | 权限绕过或工具不可用 |
| 取消/中断 | 精确 round 取消、用户停止 | ACP cancel 如何映射；取消后终态/副作用 | 任务无法停止或重复执行 |
| MCP | 宿主 `nexus` MCP、Connector MCP、自定义 MCP | DSH 是否能连接 MCP；若不能，Adapter 是否能桥接工具 | Goal/Execution/Automation/Connector 不可用 |
| Skill | `SKILL.md` 目录、Agent `skill_ids`/disabled | DSH 是否能发现/执行 Skill；是否需注入提示/工具 | 内置 `goal-manager`/`execution-orchestrator`/`automation` 不生效 |
| Workspace | `cwd`、`AGENTS.md`、`.nexus/settings.json`、受限文件边界 | DSH 是否遵守 cwd/文件边界/工作区指令 | 写错目录、越界、提示词丢失 |
| 长期记忆 | `MEMORY.md`/`memory/`、AutoDream | 谁抽取/召回/写入；DSH 是否支持文件式记忆 | 无长期记忆，或与 nxs 记忆分裂 |
| 子代理/任务 | Subagent task、Execution/WorkGraph 子任务 | DSH 是否支持子会话/子任务；Adapter 是否映射 | 只能单 Agent，WorkGraph 部分能力不可用 |
| 用量/Goal | token usage、cache、运行时间、结果状态 | DSH 是否返回 usage；如何映射预算/实际 token | Goal 预算/用量不准确 |
| 工具执行/沙箱 | Shell/文件/Web/Connector 工具及权限 | DSH 工具体系与 Nexus 工具/MCP 如何共存；沙箱/权限边界 | 工具面不一致或安全边界失效 |
| 错误/重连 | 进程退出、断流、取消、超时 | ACP 错误如何映射；是否可重试；幂等边界 | 卡死、重复副作用、状态不一致 |

### 4.3 三种接入方案比较

| 方案 | 做法 | 优点 | 主要风险/限制 | 结论 |
| --- | --- | --- | --- | --- |
| **A. 保留 nxs** | P1 只用 Nexus 自带 `nxs`（和可选 Claude），不做 DSH 接入 | 风险最低；N01 已验证 Nexus 本体；可先完成正式工程、Agent/Room/Goal/WorkGraph 基线 | DSH 不接入；长期依赖闭源 `nxs`；DSH 能力无法使用 | **P1 基线方案** |
| **B. DSH 接管执行** | 所有 Agent（含主智能体/项目协调者/线程）改用 DSH | 统一 Runtime；理论上减少 nxs 依赖 | 主智能体固定 nxs 需改；记忆/AutoDream/Skill/MCP/权限/Subagent/Echo/Project 假设多；风险最高 | **不作为 P1/P2 首选** |
| **C. 混合（推荐）** | 主智能体/项目协调者/项目线程保留 `nxs`；普通 Agent 使用 DSH | 避开主智能体高风险改动；可复用 Nexus 的 Goal/WorkGraph/Room 控制面；DSH 可先作为执行端 | 普通 Agent 全局 Runtime 偏好需切到 DSH；若部分普通 Agent 要 nxs，需按 Agent 选择；DSH 的 MCP/Skill/记忆仍需验证 | **P2 最小可行方案** |

### 4.4 最小可行方案（P2 推荐）

**目标**：在不改主智能体/协调者/记忆核心假设的前提下，让 DSH 作为普通 Agent 的 Runtime，完成“两个 DSH Agent 在 Room 协作、调用工具写文件、结果可查”的闭环。

#### 步骤

1. **协议对照清单（只读评估）**：以 N01 的 ACP 最小闭环为基础，列出 DSH ACP 的方法/事件/权限/取消/usage/MCP/Skill/Workspace 能力，与 Bridge 契约逐项对照；标记“支持/部分/不支持/待验证”。
2. **实现 `yanqiao-dsh-runtime`（P2 才开发）**：
   - 作为 Nexus 可启动的 Runtime 子进程，对 Nexus 暴露 Bridge stream-json 契约；对 DSH 使用 ACP JSON-RPC。
   - 负责会话/轮次映射、流式事件转换、权限请求/响应、取消、错误/退出、usage（如 DSH 提供）。
   - 不把 Nexus 业务状态塞进适配器；不直接写 Nexus DB；不绕过宿主权限。
3. **Nexus 最小注册补丁**：
   - 增加 `dsh` Runtime 类型/启动配置；`runtimeselection` 能选择 `dsh`；普通 Agent 全局偏好可设为 `dsh`。
   - 主智能体继续固定 `nxs`（P2 最小方案不改 `IsMain` 分支）。
4. **MCP/Skill/Workspace 兼容**：
   - 若 DSH 原生支持 MCP：把宿主 `nexus` MCP、Connector MCP、自定义 MCP 配置传入 DSH。
   - 若 DSH 不支持 MCP：Adapter 需把宿主 MCP 工具桥接为 DSH 可调用工具；否则必须明确 DSH Agent 不能使用 Goal/Execution/Automation/Connector 工具，不能宣称完整能力。
   - Skill：DSH 若不能读取 `SKILL.md`，Adapter 需把当前 Agent 启用的 Skill 投影为提示/工具；否则 `goal-manager`/`execution-orchestrator`/`automation` 不生效。
   - Workspace：DSH 必须遵守 cwd/`AGENTS.md`/文件边界；Adapter 负责传递 workspace 路径和必要设置。
5. **验证**：
   - 主智能体（nxs）创建/管理 Agent；两个 DSH 普通 Agent 加入 Room；模型调用；Shell 写文件；结果/会话记录可查；权限请求/取消/错误路径；无重复副作用。
   - 记录“已验证/未验证/不支持”的能力清单；不把未验证写成完成。
6. **记忆决策**：
   - 主智能体/协调者：继续由 `nxs` 维护 `MEMORY.md`/AutoDream。
   - DSH 普通 Agent：P2 先明确“DSH 自有记忆或显式文件式记忆契约”；若 DSH 没有自动记忆，则明确“不提供自动长期记忆”，共享知识通过 Project 上下文/知识中心；**不要静默写入 nxs 记忆**，也不要声称与 nxs 记忆等价。
   - 若后续需要 DSH 自动记忆，单独立项设计宿主/DSH 记忆适配，不塞进最小闭环。
7. **按 Agent 选择 Runtime 的决策门**：
   - 若产品接受“所有普通 Agent 都用 DSH”，不做按 Agent 选择；
   - 若必须同时存在 nxs 普通 Agent 与 DSH 普通 Agent，再做按 Agent 覆盖（Yanqiao 自有表/迁移 + UI + 测试），不把它提前塞进 P2 最小闭环。

#### 为什么不能只写协议转换器

- Nexus 的 Goal/Execution/Automation 依赖模型调用 `nexus.command`；这要求 DSH 能使用宿主 MCP/工具。若只有文本流转换，没有工具/MCP 能力，Agent 只能聊天，无法完成受管协作。依据：[YQ-02A] 2.5、2.6、3.2；[源码] `internal/mcp/command/tool.go:35-133`。
- Nexus 的 Skill 是运行时投影；DSH 不读取 `SKILL.md` 就不会有 `goal-manager`/`execution-orchestrator` 等行为。依据：[YQ-02A] 2.11；[源码] `internal/service/workspace/initializer_skill.go:130-220`。
- Nexus 的权限/取消/usage/Goal 记账依赖 Runtime 事件；缺一项就会导致权限、停止、预算或状态错误。依据：[YQ-02A] 2.4、2.6、4.1。
- Nexus 的记忆抽取/召回/AutoDream 写入在 `nxs`，不是协议层；DSH 不会因为协议通了就自动获得记忆。依据：[YQ-02A] 2.10；[源码] `internal/service/memorymaintenance/runner.go:62-260`、`internal/runtime/autodream.go:14-41`。

### 4.5 主智能体固定 nxs 与普通 Agent 全局选择的影响

| 现状 | 影响 | 最小方案 | 何时才改 |
| --- | --- | --- | --- |
| 主智能体固定 `nxs` | DSH 不能直接接管主窗口/项目协调者/项目线程 | 保留 nxs；DSH 只做普通 Agent | 只有在明确要“DSH 接管主智能体”且完成提示/工具/记忆/Project/Echo 评估后 |
| 普通 Agent Runtime 是用户级全局偏好 | 不能开箱即用实现“部分普通 Agent nxs、部分 DSH” | P2 先让所有普通 Agent 用 DSH；主智能体保留 nxs | 当确实需要混合普通 Agent 时，再做按 Agent 覆盖 |
| Group Room 禁止主智能体 | 主智能体不能作为 Room 成员/群主 | 主智能体通过主窗口/Project 协调者/线程协调非主智能体 Room | 只有产品明确要求主智能体入群时 |

### 4.6 模型原则

- 模型按实际效果、成本和稳定性选择，不把模型供应商与 Agent 身份绑定（`docs/01_架构总览.md:45-48`）。
- 不采用已淘汰的 FeiyuAPI GPT-6.3 Astra 作为 DSH 推荐或默认模型；P2 需另行记录实际选用的模型、Provider、成本和验证结果。
- 模型选择与 Runtime 选择分开：同一 DSH Runtime 可配置不同模型；Agent 身份/记忆/知识不因模型更换丢失。

### 4.7 依据

- Bridge/Runtime 边界、nxs/Claude、主智能体固定：[YQ-02A] 0、2.1、2.6、4.1；[源码] `internal/runtime/client.go:22-37`、`internal/runtime/provider/compatibility.go:5-10`、`internal/service/runtimeselection/service.go:252-259`。
- 记忆/技能/工具/MCP 边界：[YQ-02A] 2.10、2.11、2.12、3.2；[源码] `internal/service/memorymaintenance/runner.go`、`internal/service/workspace/initializer_skill.go`、`internal/app/runtime/connector_mcp.go`。
- N01/DSH 现状：[N01 实测] 与 `docs/02_开发路线图.md:3-8`；DSH Adapter 未实现。

---

## 5. 成果知识中心设计

> 本节为 P3 设计建议，尚未实现、尚未验证；具体接口/字段/检索实现需在 P3 立项后确认。

### 5.1 Nexus 原有 Project / Workspace / Memory 的职责

| Nexus 能力 | 负责什么 | 不负责什么 | 依据 |
| --- | --- | --- | --- |
| **Project** | 一个长期工作目录的上下文：工作目录、项目指令、附加上下文文件、项目协调者 DM、项目线程、项目交付物、项目级定时任务、项目记忆 | 不是跨项目知识库；不是文档 CMS；项目线程固定主智能体，不是通用 Agent 团队 | [YQ-02A] 2.7；`docs/specs/project-spec.md`（YQ-02A 引用） |
| **Workspace** | 每个 Agent 的隔离工作目录、文件树/读写/上传、`.agents/sessions`、Skill、`.nexus/settings.json`、工作文件 | 不是精选知识库；不负责跨项目分类/检索/展示；文件是工作态，不等于已归档成果 | [YQ-02A] 2.2；`internal/service/workspace/` |
| **Memory** | Agent/Project 长期记忆 `MEMORY.md` + `memory/`，由 Runtime（当前 `nxs`）抽取/召回/维护；宿主提供投影/删除/AutoDream 编排 | 不是公共文档库；不是跨项目成果归档；DSH 是否维护待验证 | [YQ-02A] 2.10；`README.md:176-180`、`docs/specs/project-spec.md:167-176` |

**结论**：知识中心不应复制 Project/Workspace/Memory 的职责，而是负责“跨项目、可检索、可展示、可归档的成果与知识”。

### 5.2 知识中心负责什么

1. **成果归档**：Agent 工作报告、项目成果、技术方案、决策记录、经验总结、验收记录、精选日志、图片/附件。
2. **Markdown 原始资料**：以本地 Markdown 文件为原始真相源；可读、可导出、可独立备份。
3. **组织与检索**：分类、标签、项目/Agent/来源关联、状态、全文搜索、筛选、摘要/高亮、版本记录。
4. **展示与编辑**：本地 Markdown 编辑/实时预览、目录/卡片/项目档案视图、附件预览；后续可做可配置展示组件，但不做公开博客系统。
5. **Agent 协作**：通过本地 MCP/API 让 Agent 搜索、读取、提交报告/日志、挂附件；按权限和审核流写入。
6. **跨项目复用**：后续项目和 Agent 可以检索/引用历史成果，而不依赖某个 Agent 的私有 Workspace 或 Memory。

**不负责**：不保存 Nexus 业务实体（Agent/Room/Goal/Execution/Project 等）的权威数据；不替代 Agent Memory；不替代 Project 工作目录；不做公网博客、域名、VPS、多租户 CMS。

### 5.3 数据模型与文件布局

#### 本地数据根

建议独立于 Nexus 状态根，默认：

```text
YANQIAO_DATA_ROOT = ~/.yanqiao        # 可配置；不放在代码仓库内
~/.yanqiao/
├── knowledge/
│   ├── raw/                          # 原始 Markdown 文件（按空间/分类/项目组织）
│   │   ├── library/<category>/<doc_id>-<slug>.md
│   │   └── projects/<project_id>/<doc_id>-<slug>.md
│   ├── assets/                       # 图片/附件，按内容哈希分桶
│   │   └── <sha256前2位>/<sha256>.<ext>
│   ├── versions/                     # 历史版本（不可变）
│   │   └── <doc_id>/<version>-<timestamp>.md
│   ├── index/
│   │   └── knowledge.db              # SQLite：元数据 + FTS5 索引（可重建）
│   └── exports/                      # 可选导出目录
├── logs/                             # 知识中心/归档任务日志
└── backups/                          # 独立备份清单/包
```

- 与 `~/.nexus` 分离：Nexus 数据库、Agent Workspace、Room ledger、Project state、Runtime transcript 保持原状，不合并。
- 原始 Markdown 是权威；`knowledge.db` 是索引/元数据，可删除后从 raw + frontmatter 重建。
- 文件路径可读、可迁移；文档 ID 稳定；不依赖数据库才能理解文件。

#### Markdown 约定（建议）

```yaml
---
doc_id: kd_...
title: "..."
doc_type: report | decision | tech | experience | log | archive | note
status: draft | submitted | reviewed | archived
category: "项目/架构"
tags: ["Nexus", "DSH", "多Agent"]
project_id: "proj_..."       # 可选，仅引用 Nexus ID，不做外键
agent_id: "agent_..."       # 可选
session_key: "..."          # 可选
execution_id: "..."         # 可选
thread_id: "..."            # 可选
source_refs: ["file_delivery:...", "workspace:..."]
created_by: "user | agent"
created_at: "..."
updated_at: "..."
content_hash: "sha256:..."
version: 1
visibility: private | project | shareable
---
正文 Markdown...
```

- `source_refs` 只保存引用标识/路径/哈希，不复制 Nexus 业务表。
- 图片/附件在正文中用相对/资产 ID 引用，如 `![图](asset://sha256:...)` 或相对路径；由知识中心解析到 `assets/`。
- 日志类资料保存“精选/摘要/工作日志”，不默认搬运 Runtime 原始大日志；原始日志仍由 Runtime/Nexus 管理。

#### SQLite 索引表（建议，P3 实现）

- `documents`：doc_id、title、slug、doc_type、status、category、project_id、agent_id、path、content_hash、version、visibility、created_at、updated_at。
- `doc_tags`：doc_id、tag；索引 `tag`。
- `document_versions`：doc_id、version、path、content_hash、created_at。
- `assets` / `document_assets`：sha256、path、mime、size、doc_id。
- `source_links`：doc_id、source_kind、source_id、source_path、source_hash。
- `documents_fts`：FTS5 虚表（title、summary、body、tags、project_name、agent_name）。
- `ingest_log` / `audit_log`：来源、操作者、Agent/Session/Round、时间、结果。
- 不建立 `agents`/`rooms`/`projects`/`goals` 等 Nexus 表的副本。

### 5.4 分类、标签与全文搜索

- **分类**：一个主分类路径（如 `项目/架构`、`技术/方案`、`经验/复盘`、`日志/工作`、`资料/外部`）；支持多级路径；可配置展示。
- **标签**：多标签（技术、项目、Agent、主题、状态），与分类正交；标签可重命名/合并。
- **状态**：`draft`（用户草稿）、`submitted`（Agent 提交待审）、`reviewed`（人工确认）、`archived`（归档）。
- **搜索**：
  - MVP 用 SQLite FTS5；中文使用 `trigram` tokenizer（或 trigram + unicode61 组合）解决中文子串/短词检索；标题/标签精确匹配辅助。
  - 过滤：项目、分类、标签、类型、状态、Agent、时间范围、来源。
  - 结果：标题/摘要/高亮片段/文档 ID；支持按更新时间/相关度排序。
  - 附件：按文件名/类型/所属文档检索；图片可后续做 OCR/描述（非 MVP）。
  - 后续可选：本地 embedding/向量检索（如 `sqlite-vec`），但不得成为 MVP 前置；不得依赖云端搜索服务。
- **版本**：每次保存写入不可变版本文件并更新当前 raw 文件；DB 记录版本/哈希；支持查看历史/回滚（P3 可先做查看+恢复，不做复杂 diff）。

### 5.5 Agent 通过 MCP/API 搜索、读取与写入

#### 本地 API（示例，P3 实现）

```text
GET  /knowledge/docs?project_id=&category=&tag=&status=&q=&limit=
GET  /knowledge/docs/{doc_id}
POST /knowledge/docs
PUT  /knowledge/docs/{doc_id}
POST /knowledge/search
POST /knowledge/assets
GET  /knowledge/projects/{project_id}/archive
GET  /knowledge/health
```

#### MCP Server 工具（建议）

| 工具 | 用途 | 权限/约束 |
| --- | --- | --- |
| `knowledge_search` | 按关键词/过滤条件搜索文档，返回 ID/摘要/片段 | 只读；按项目/可见性过滤 |
| `knowledge_read` | 读取文档 Markdown、元数据、附件列表 | 只读；按权限 |
| `knowledge_list` | 列出分类/项目/标签/文档 | 只读 |
| `knowledge_submit_report` | Agent 提交报告/技术文档/经验，写入 `raw/` 与索引 | 写入 `submitted` 状态；绑定 agent/session/round；待人工审核 |
| `knowledge_append_log` | 追加工作日志/记录 | 限定日志分类；可配置是否需审核 |
| `knowledge_attach_asset` | 上传图片/附件并关联文档 | 大小/类型限制；内容哈希去重 |
| `knowledge_project_archive` | 读取项目关联的归档文档/成果 | 只读；按 project_id 过滤 |

- **集成方式（推荐）**：知识中心作为独立本地 MCP Server（stdio 或 loopback HTTP），在 Nexus 中通过 **Custom MCP Connector** 挂载到需要访问的 Agent/Session。这样不需要修改 Nexus 核心；符合 Nexus 现有 Connector 机制。依据：[YQ-02A] 2.12；[源码] `internal/service/connectors/custom_mcp.go:113-139`、`internal/app/runtime/connector_mcp.go:34-92`。
- 若后续希望所有 Agent 默认可用，可在 P3 增加“默认挂载知识中心 MCP”的 Yanqiao 配置/补丁；仍不把知识中心数据写入 Nexus DB。
- **权限**：本地单用户默认 owner；Agent 只能写允许的分类/项目；Agent 写入默认进入 `submitted`/`inbox`，由用户审核后转 `reviewed`；`visibility=shareable` 仅表示本地可展示，不代表公网公开。
- **审计**：记录 `agent_id`、`session_key`、`round_id`、`request_id`、工具名、目标 doc_id、时间；不记录模型私密思维链。

### 5.6 归档流程

1. **Agent 主动提交**：Agent 在任务结束/阶段完成时调用 `knowledge_submit_report`，写入 Markdown + 元数据 + 来源引用；状态 `submitted`；返回 `doc_id`。
2. **用户从 Nexus 归档**：用户在 Project 交付物/Agent Workspace 选择文件 → 知识中心复制到 `raw/` 或 `assets/`，记录 `source_refs`（project_id/agent_id/session_key/execution_id/file_delivery_id/source_path/source_hash）；原文件保留在 Nexus/Workspace，不移动、不删除。
3. **人工整理**：用户在知识中心编辑标题/分类/标签/摘要，合并重复文档，审核 Agent 提交，必要时回滚版本。
4. **项目档案**：按 `project_id` 聚合项目相关报告、决策、验收、交付物、日志；只存引用与归档副本，不复制 Project 表。
5. **不自动搬运**：不自动把 `MEMORY.md`/`memory/`、全部 Workspace 文件、Runtime 原始日志复制进知识中心；避免重复和隐私泄露。

### 5.7 本地 UI 与“不是独立博客”的边界

- 知识中心是 **Yanqiao 模块**，与 Nexus 同一本地发行/启动体系，不是另建博客项目：
  - 后端：`yanqiao/knowledge-center/` 独立 Go module + SQLite + 文件库；
  - 前端：本地 Markdown 编辑/预览、文档列表、分类/标签、搜索、项目档案、版本/附件；
  - 入口：P3 先提供本地页面（同一本地服务/端口或 Yanqiao 扩展入口），P3 后期可嵌入 Nexus 工作台的 Yanqiao 面板；不重做 Nexus 主工作台。
- 不要求域名、VPS、公网部署；不做公开博客、评论、SEO、多租户。
- 借鉴“内容与展示分离、可配置展示组件、Markdown 编辑体验”，但不复制博客系统；展示组件后续按需做，不进入 P3 MVP。
- 设计语言可复用 Nexus Web 的 tokens/组件风格，但知识中心独立存储、独立索引、独立构建，避免污染上游 `web/`。

### 5.8 避免与 Nexus 重复建设

| 风险 | 约束/做法 |
| --- | --- |
| 复制 Agent/Room/Goal/Project 表 | 知识中心不建这些表；只存 `source_refs`（ID/路径/哈希）；不直接读写 Nexus DB |
| 复制 Agent Memory | 不自动复制 `MEMORY.md`/`memory/`；知识中心是“精选成果”，Memory 是“Agent 长期记忆” |
| 复制 Project 数据 | Project 仍是工作目录/指令/线程/项目记忆的权威；知识中心只存项目归档副本/引用 |
| 复制 Runtime 日志 | 原始日志留在 Runtime/Nexus；知识中心只存精选工作日志/摘要 |
| 索引成为第二真相源 | Markdown 原始文件为真相源；SQLite 索引可重建；备份以 raw/assets/versions 为主 |
| 数据库强耦合 | 不做跨库外键/事务；通过 ID/API 关联；Nexus 升级不影响知识中心数据 |

### 5.9 依据

- 知识中心职责/数据边界：`docs/01_架构总览.md:50-67`；`docs/00_项目宪章.md:14-20`、`:45-50`。
- Nexus Project/Workspace/Memory 边界：[YQ-02A] 2.2、2.7、2.10、2.14；[源码] `internal/service/workspace/memory.go`、`internal/service/project/`、`internal/service/memorymaintenance/`。
- Custom MCP/Connector 机制：[YQ-02A] 2.12；[源码] `internal/service/connectors/custom_mcp.go:113-139`、`internal/app/runtime/connector_mcp.go:34-92`。
- 本地优先/无公网：[N01 实测] 的本地验证背景；`docs/00_项目宪章.md:45-50`、`docs/01_架构总览.md:69`。

---

## 6. 数据存储与模块边界

### 6.1 存储归属表

| 存储 | 默认位置 | 归属 | 内容 | 写入方 | 备份/迁移 |
| --- | --- | --- | --- | --- | --- |
| Nexus 业务库 | `~/.nexus/app/data/nexus.db`（SQLite 默认）或 PostgreSQL | Nexus | Agent、Room、Goal、Execution、Project、Thread、Automation、Skill、Connector 等业务实体 | Nexus 服务 | 按 SQLite/Postgres 方式备份；迁移随上游 |
| Agent Workspace | `~/.nexus/users/<owner>/workspace/<agent_id>/` | Nexus/Agent | 工作文件、`.agents/sessions`、Skill、`.nexus/settings.json`、`AGENTS.md` 等 | Runtime + Nexus Workspace 服务 | 备份用户数据根；不要放进代码仓库 |
| Room / Project state | `~/.nexus/users/<owner>/state/rooms/`、`state/projects/<project_id>/` | Nexus | Room ledger、Project memory/context/dream/sessions | Nexus 服务/Runtime | 随状态根备份；Project 删除时按 Nexus 逻辑清理 |
| Runtime transcript | `~/.nexus/users/<owner>/runtime/projects/`（`nxs`/Claude） | Runtime | 会话 transcript、恢复/Fork/Compact 数据 | `nxs`/Claude（DSH 待定） | Runtime 管理；不手工改 |
| DSH 数据/日志 | DSH 自身配置/数据目录（待验证） | DSH | DSH 会话/日志/状态 | DSH | 单独备份；不与 Nexus 合并 |
| 知识中心原始文件 | `~/.yanqiao/knowledge/raw/`、`assets/`、`versions/` | Yanqiao | Markdown 原始文档、图片/附件、历史版本 | 知识中心服务/用户/Agent（经 API/MCP） | 独立备份/导出；可迁移 |
| 知识中心索引 | `~/.yanqiao/knowledge/index/knowledge.db` | Yanqiao | 元数据、标签、FTS5 索引、审计 | 知识中心服务 | 可从 raw 重建；可不纳入关键备份 |
| Yanqiao 日志/备份 | `~/.yanqiao/logs/`、`backups/` | Yanqiao | 归档/检索/备份日志与清单 | Yanqiao 服务/脚本 | 单独管理 |

### 6.2 关联规则

- 知识中心保存 `project_id`、`agent_id`、`session_key`、`execution_id`、`goal_id`、`thread_id`、`file_delivery_id`、`source_path`、`source_hash` 等引用；**不建立跨库外键**，不直接写 Nexus DB。
- Nexus 不依赖知识中心表；知识中心不可用时，Nexus 的 Agent/Room/Goal/WorkGraph 仍正常运行。
- 知识中心不可直接读取任意 Agent Workspace；归档由用户显式选择或 Agent 经 MCP 提交，读取范围受权限控制。
- 备份顺序建议：先备份 raw/assets/versions，再备份索引（或重建）；Nexus 状态根与 Yanqiao 数据根分别备份，恢复时按引用重新关联。

### 6.3 模块边界（建议目录）

```text
nexus/（上游 Fork）
├── cmd/ internal/ web/ db/ ...      上游代码，尽量不改
└── yanqiao/
    ├── docs/                        基线文档（原样迁移）
    ├── reports/                     YQ 报告
    ├── upstream.json                上游基线/同步记录
    ├── runtime-dsh/                 P2：Bridge 兼容 Runtime（独立 Go module）
    │   ├── cmd/yanqiao-dsh-runtime/
    │   └── internal/{bridge,acp,translate,permission,capability}/
    ├── knowledge-center/            P3：本地知识中心（独立 Go module）
    │   ├── cmd/knowledge-center/
    │   ├── internal/{store,index,search,mcp,http,ingest,backup}/
    │   └── web/                     本地 UI（可复用设计 tokens）
    ├── configs/
    ├── scripts/
    └── tests/
```

- `runtime-dsh` 与 `knowledge-center` 独立 Go module，避免修改上游 `go.mod`；通过 `go.work`（可选）或构建脚本联调。
- 知识中心 UI 不直接改上游 `web/`；P3 可作为本地页面/面板，后续如需嵌入 Nexus 工作台再做小范围补丁。

### 6.4 依据

- Nexus 状态根/数据归属：[YQ-02A] 2.14、3.2；[源码] `internal/storage/database.go:21-61`、`internal/storage/workspace/paths.go:33-98`；`docs/specs/workspace-isolation-spec.md`（YQ-02A 引用）。
- 知识中心独立数据根：`docs/01_架构总览.md:55-67`。
- 本地优先：`docs/00_项目宪章.md:45-50`。

---

## 7. 分阶段开发路线

> 本路线按依赖调整：先让 Nexus 本体在正式工程稳定运行，再接入 DSH，再做知识中心。每个阶段完成即停止并验收，不提前扩大范围。

### 7.1 阶段总览

| 阶段 | 目标 | 主要交付 | 不做什么 |
| --- | --- | --- | --- |
| **P1** | Nexus 正式引入及基础运行 | Fork/upstream、Yanqiao 覆盖层、本地可运行 Nexus、Nexus 本体关键路径验证 | 不开发 DSH Adapter、不做知识中心、不做事件触发器 |
| **P2** | DSH Runtime 接入与多 Agent 执行验证 | Bridge 兼容 `yanqiao-dsh-runtime`、混合方案、DSH 普通 Agent Room 协作、能力/限制清单 | 不强行让 DSH 接管主智能体、不默认做按 Agent Runtime、不重写 Goal/WorkGraph |
| **P3** | 成果与知识中心 | 本地 Markdown 库、SQLite 索引、本地 API/MCP、本地 UI、归档/检索/备份 | 不做公网博客、不做多租户 CMS、不复制 Nexus 数据 |
| **P4+** | 确有必要的扩展 | 事件触发器、更多 Connector、按 Agent Runtime（若确需）、Sites、备份/迁移、本地化等 | 不提前做 Codex 深度适配、Live2D、公开博客等 |

### 7.2 P1：Nexus 正式引入及基础运行

#### 任务

1. 确认 Fork 方案；创建 Yanqiao fork；配置 `upstream`；固定 `v0.4.1` / `9e39f58`；建立 `yanqiao/upstream.json`。
2. 建立 `yanqiao/` 覆盖层；将现有基线文档**原样**迁入 `yanqiao/docs/`（内容不改写）；保留旧基线 commit/tag。
3. 按上游文档在本地构建并运行 Nexus：SQLite、LocalAuthority（本地单用户）、配置 Provider；执行迁移、健康检查。
4. 复用 N01 结论，不重复 N01 实验；在正式工程基线上做最小回归：Agent 创建/管理、DM、Room 双 Agent、模型调用、Shell 写文件、Web 工作台访问。
5. 记录 P1 运行手册、已知限制、上游同步流程；不写 DSH 接入结论。

#### 验收条件

- [ ] 正式工程为 Nexus fork，`origin`/`upstream` 正确；`v0.4.1` / `9e39f58` 已固定并记录在 `yanqiao/upstream.json`。
- [ ] `yanqiao/` 覆盖层与上游根不冲突；基线文档内容未改写、可读。
- [ ] 本地可构建/启动 Nexus；SQLite 迁移成功；健康检查通过。
- [ ] Agent 创建/列表/编辑可用；主智能体存在；DM 可用；Room 双 Agent 可协作；模型调用和 Shell 写文件通过（引用 N01 已有结论 + P1 基线验证）。
- [ ] Nexus 原生 Web 工作台可访问；未引入 DSH Adapter；未把 nxs 实测写成 DSH 已接入。
- [ ] 形成 P1 验收记录与上游同步/补丁说明。

#### 依据

- N01 已实测 Nexus Go 服务、Agent 创建、Room 双 Agent、模型调用、Shell 写文件：[N01 实测]。
- Nexus 本地单用户 LocalAuthority、SQLite：[YQ-02A] 2.14；[源码] `internal/app/app_services.go:294-299`、`internal/storage/database.go:21-61`。
- 上游基线 `v0.4.1`/`9e39f58`：[YQ-02A] 报告头、第 1 节。

### 7.3 P2：DSH Runtime 接入与多 Agent 执行验证

#### 任务

1. 完成 Bridge ↔ ACP 协议/能力对照清单：会话、流式、权限、取消、MCP、Skill、Workspace、记忆、usage、子代理、错误/重连。
2. 实现 `yanqiao-dsh-runtime`（Bridge 兼容适配进程）；Nexus 侧最小注册 `dsh` Runtime；保留主智能体/协调者/线程 `nxs`。
3. 普通 Agent 全局 Runtime 切到 DSH；验证 DM、Room 双 DSH Agent、模型调用、Shell 写文件、权限请求、取消、会话记录。
4. 验证 MCP/`nexus.command`/Skill/Connector 兼容性；不支持的项明确禁用/降级，不伪装完成。
5. 明确 DSH 记忆策略（文件式记忆契约或“不提供自动长期记忆”）；不静默写 nxs 记忆。
6. 记录“是否需要按 Agent 选 Runtime”的决策；若需要，再单独设计 Yanqiao 自有表/迁移/UI；不默认提前做。
7. 不尝试 DSH 接管主智能体；若未来要做，另立评估。

#### 验收条件

- [ ] DSH 适配进程可被 Nexus 启动；Bridge 握手/能力协商真实；不支持能力显式降级。
- [ ] 主智能体/项目协调者/线程仍由 `nxs` 正常运行；普通 Agent 可由 DSH 运行。
- [ ] 两个 DSH 普通 Agent 在 Room 完成一个真实小任务；模型调用、Shell 写文件、结果/会话记录可查。
- [ ] 权限请求、取消/中断、错误退出路径有验证记录；无重复副作用。
- [ ] MCP/`nexus.command`/Skill/Connector 兼容性逐项有“支持/部分/不支持/待验证”记录；未验证项不写成已完成。
- [ ] 记忆归属清晰：主智能体 nxs 记忆、DSH 普通 Agent 记忆策略明确；不存在静默双写。
- [ ] 按 Agent Runtime 的决策记录完成（做或不做均有理由）；不把未实现能力写成默认。

#### 依据

- Bridge/Runtime、主智能体固定 nxs、全局 Runtime 偏好：[YQ-02A] 2.1、2.6；[源码] `internal/service/runtimeselection/service.go:72-151,252-259`、`internal/runtime/client.go:22-37`。
- DSH ACP 最小闭环已有 P0 记录，但 Adapter 未实现：`docs/02_开发路线图.md:3-8`、[N01 实测]。
- Goal/Execution 依赖 `nexus.command`/MCP：[YQ-02A] 2.5、2.6、3.2；[源码] `internal/mcp/command/tool.go:35-133`。

### 7.4 P3：成果与知识中心

#### 任务

1. 建立 `~/.yanqiao/knowledge/` 文件布局：raw Markdown、assets、versions、index。
2. 实现独立 Go 模块：文档 CRUD、Markdown 保存/版本、分类/标签、SQLite FTS5 索引、附件、项目归档。
3. 实现本地 HTTP API + MCP Server（`knowledge_search`、`knowledge_read`、`knowledge_submit_report`、`knowledge_attach_asset`、`knowledge_project_archive` 等）。
4. 在 Nexus 中以 Custom MCP Connector 挂载知识中心 MCP；Agent 可提交/读取；默认 `submitted` 待人工审核。
5. 实现本地知识 UI：列表、搜索、分类/标签、Markdown 编辑/预览、版本、附件、项目档案；不做公网博客。
6. 实现独立备份/导出/索引重建；验证重启不丢、raw 可迁移。
7. 不复制 Nexus DB/Agent Memory；只保存 source_refs。

#### 验收条件

- [ ] Agent 可通过 MCP 提交 Markdown 报告/日志；用户可在本地 UI 查看、编辑、预览、审核。
- [ ] 分类、标签、全文搜索（含中文）可用；支持按项目/类型/状态/Agent 过滤。
- [ ] 图片/附件可上传、关联、预览；原始 Markdown 与附件在本地文件系统可独立读取。
- [ ] 重启后资料不丢；删除索引后可从 raw 重建；raw/assets/versions 可独立备份迁移。
- [ ] Nexus 项目/Agent 只以引用 ID 关联；未复制 Nexus 业务表、未自动复制 Agent Memory。
- [ ] 本地运行，无域名/VPS/公网依赖；未做成独立博客系统。

#### 依据

- 知识中心职责/本地优先/数据边界：`docs/01_架构总览.md:50-67`；`docs/00_项目宪章.md:14-20`、`:45-50`。
- Custom MCP Connector 可复用：[YQ-02A] 2.12；[源码] `internal/service/connectors/custom_mcp.go:113-139`。
- Nexus Project/Workspace/Memory 边界：[YQ-02A] 2.2、2.7、2.10、2.14。

### 7.5 P4+：后续扩展（按需，不提前）

- 事件型触发器（文件变化/Webhook/消息事件）——仅当实际工作流需要。
- 按 Agent 选择 Runtime、DSH 记忆/子代理/主智能体接管——仅在 P2 验证后确有必要时单独立项。
- 更多 Connector、Sites 辅助页面、备份/恢复/迁移、界面本地化。
- Codex 桌面端、其他模型/执行端后续评估；不做 Live2D、桌宠、公开博客、完整远程服务。
- 不把 P4+ 塞进 P1–P3。

### 7.6 P4+ 验收原则

- [ ] P4+ 的每一项扩展必须单独立项，说明用户价值、依赖、数据边界和回退方式；不得与 P1–P3 捆绑验收。
- [ ] 只有 P2 已验证 DSH 能力、P3 已验证知识中心数据边界后，才允许评估事件触发器、按 Agent Runtime、DSH 记忆/子代理/主智能体接管等高风险扩展。
- [ ] 任何 P4+ 扩展不得破坏 Nexus 原生数据权威、不得复制 Agent Memory/Project 数据、不得引入公网部署前置条件。
- [ ] 未验证的能力不得标记为已完成；每项扩展单独输出验收记录。

---

## 8. 风险、成本与尚未确定的问题

### 8.1 风险清单

| 风险 | 影响 | 应对 | 状态 |
| --- | --- | --- | --- |
| 上游同步冲突/漂移 | Fork 与上游差异变大，合并困难 | `yanqiao/` 覆盖层优先；最小补丁；定期同步分支；记录 patches；CI 验证 | 待 P1 建立流程 |
| `nxs` 闭源依赖 | 无法修改/排查 Runtime；分发/使用条款需确认；上游更新受制 | P1 固定版本；P2 验证 DSH 备选；P1 前确认 nxs 使用/分发条款（非安全审计） | 待确认 |
| DSH 协议/能力不匹配 | 只完成文本对话，无法权限/取消/MCP/Skill/记忆/usage | P2 先做能力矩阵；不支持的显式降级；不把协议转换当全部 | 待 P2 验证 |
| 主智能体固定 nxs | DSH 无法接管主窗口/Project 协调者/线程 | P2 混合方案保留 nxs；不强行接管；如必须，单独立项 | 已识别 |
| 普通 Agent Runtime 全局选择 | 无法同时混用 nxs/DSH 普通 Agent | P2 先全普通 Agent DSH；确需混合再做按 Agent 覆盖 | 待 P2 决策 |
| 记忆分裂 | 主智能体有长期记忆，DSH Agent 没有 | 明确 DSH 记忆契约/不承诺自动记忆；知识中心独立；不静默双写 | 待 P2 决策 |
| 知识中心与 Nexus 重复 | 数据双写/索引漂移/权限混乱 | 独立 raw/index；只存 source_refs；不复制 Nexus 表/Memory；备份分离 | 设计已约束 |
| 中文全文检索效果 | FTS5 默认分词对中文不佳 | MVP 用 trigram/组合 tokenizer；测试真实中文语料；后续可加分词/向量 | 待 P3 验证 |
| 本地数据丢失/迁移 | 成果不可恢复 | raw/assets/versions 独立备份；索引可重建；恢复演练 | 待 P3 验收 |
| Windows/DSH 环境差异 | 路径/Shell/ACP 子进程行为差异 | P2 在目标 Windows 环境验证；记录限制；不假设 Linux 行为 | 待验证 |
| 范围膨胀 | P1/P2/P3 被提前塞入事件触发、主智能体接管、博客等 | 阶段门禁；每阶段验收后停止；P4+ 单独立项 | 已约束 |

### 8.2 成本维度（不给出时间估算）

| 成本维度 | 评估 | 说明 |
| --- | --- | --- |
| 上游同步/维护 | 中 | Fork + overlay 可降低冲突，但需持续维护补丁和同步分支 |
| Runtime 适配 | 高 | Bridge ↔ ACP + 权限/取消/MCP/Skill/Workspace/记忆/usage/子代理，不是单文件转换 |
| 知识中心 | 中 | 文件库/索引/API/MCP/UI/版本/备份，独立模块，边界清晰 |
| 测试/验收 | 中高 | 需要两套 Runtime、多个 Agent、权限/取消/恢复、重启/备份等验证 |
| 运维/备份 | 中 | Nexus 状态根与 Yanqiao 知识根分离，需两套备份/恢复流程 |
| 合规/分发 | 待确认 | `nxs` 闭源发行物、第三方 Connector/Skill 许可证/使用条款需确认 |

### 8.3 尚未确定的问题

1. **Fork vs Submodule 最终选择**：本方案推荐 Fork；若用户要求保留当前 `Yanqiao` 独立仓库历史，则改用 Submodule + fork。需在 P1 启动前确认。
2. **DSH 主智能体接管**：是否需要？本方案建议 P1/P2 不做；如未来要做，需单独评估提示/工具/记忆/Project/Echo 影响。
3. **按 Agent 选 Runtime**：是否真的需要“部分普通 Agent nxs、部分 DSH”？P2 验证后再决定；不做也可用“主 nxs + 普通 DSH”混合。
4. **DSH 长期记忆**：DSH 是否支持文件式 `MEMORY.md`/`memory/`？AutoDream 由谁做？在 P2 协议/能力清单中确认；未确认前不承诺记忆等价。
5. **DSH MCP/Skill/工具支持**：DSH 是否能作为 MCP client、是否支持 `SKILL.md`、是否能暴露/桥接工具；决定 Goal/Execution/Automation/Connector 能否在 DSH Agent 上工作。
6. **知识中心 UI 形态**：P3 先做本地独立页面还是嵌入 Nexus 工作台面板？建议先独立本地模块/入口，后续再嵌入；需确认。
7. **知识中心数据根**：默认 `~/.yanqiao` 是否可接受？是否需要放在用户指定本地目录？需确认。
8. **中文检索/规模**：文档量、附件大小、是否需要 OCR/向量检索；P3 先 FTS5，后续按需。
9. **`nexus-control` 是否引入**：本地单用户不需要；Web 多用户/Team 才需要；P1 不引入。
10. **`nxs` 分发/使用条款**：闭源 Runtime 的打包、分发、更新策略需确认；P1 前完成合规确认。
11. **Windows 目标环境**：DSH ACP/子进程/路径/Shell 在目标 Windows 上的实际行为需 P2 验证；N01 结论不足以覆盖全部。

---

## 9. 下一步任务建议

建议下一步只做 **YQ-03（P1 启动前确认）** 或 **P1 正式引入**，但必须由用户明确确认后开始：

1. 确认 Fork（推荐）或 Submodule（备选）方案。
2. 确认 `yanqiao/` 覆盖层目录与基线文档迁移方式（内容不改写）。
3. 确认 P1 只做 Nexus 正式引入与基础运行，DSH Adapter 后移到 P2。
4. 确认本地数据根与备份位置。
5. 开始 P1 时再引入 Nexus v0.4.1；本次不引入、不改代码。

**本次完成方案后立即停止，不启动 P1、不开发 Adapter、不开发知识中心。**

---

## 10. 依据索引

### 10.1 已有实测依据

- `[N01 实测]`（用户提供）：Nexus Go 服务可启动；Agent 创建、Room 双 Agent 协作、模型调用、Shell 写文件已实测；DSH ACP Runtime Adapter 尚未实现。
- `docs/02_开发路线图.md:3-8`：P0 已完成项（Sites、DSH ACP 最小闭环、Nexus 源码构建/Agent/Room 成功）；FeiyuAPI GPT-6.3 Astra 不再作为 DSH 推荐资源。
- 注意：N01 的 Nexus/nxs 实测不等于 DSH 已接入。

### 10.2 YQ-02A 源码调查依据

- 上游版本/结构：[YQ-02A] 报告头、第 1 节、第 8 节。
- 14 模块源码/复用判断：[YQ-02A] 第 2、3、4 节。
- Runtime 边界/主智能体固定 nxs/全局 Runtime 偏好：[YQ-02A] 2.1、2.6、4.1、5.1；[源码] `internal/service/runtimeselection/service.go:72-151,252-259`、`internal/runtime/provider/compatibility.go:5-10`、`internal/runtime/client.go:22-37`。
- Room 主智能体约束：[YQ-02A] 2.3；[源码] `internal/service/room/agent_resolution.go:72-108`。
- Goal/WorkGraph/Execution 与 `nexus.command`：[YQ-02A] 2.4、2.5、2.6、3.2；[源码] `internal/mcp/command/tool.go:35-133`、`internal/mcp/command/execution/operation/adapter.go:340-369`。
- Project/Workspace/Memory 边界：[YQ-02A] 2.2、2.7、2.10、2.14；[源码] `internal/protocol/project.go:28-35`、`internal/service/workspace/memory.go`、`internal/service/memorymaintenance/`。
- Skill/Connector/自定义 MCP：[YQ-02A] 2.11、2.12；[源码] `internal/service/skills/`、`internal/service/connectors/custom_mcp.go:113-139`、`internal/app/runtime/connector_mcp.go:34-92`。
- DB/状态根/持久化：[YQ-02A] 2.14、3.2；[源码] `internal/storage/database.go:21-61`、`internal/storage/workspace/paths.go:33-98`。

### 10.3 基线文档依据

- 项目定位/原则/边界：`docs/00_项目宪章.md:3-43`。
- 主体复用/Runtime/知识中心/数据边界：`docs/01_架构总览.md:32-67`。
- 阶段路线/执行规则：`docs/02_开发路线图.md:10-63`。
- 历史实验只读约束：`docs/references/history-index.md`。

### 10.4 当前工程状态依据

- `git log --oneline --decorate -5`：仅 `30ee073 chore: initialize Yanqiao formal project baseline (v0.3)`。
- `git remote -v`：无远端。
- 目录检查：`docs/`、`apps/`、`packages/`、`tests/`、`tools/`、`scripts/` 等骨架；`docs/reports/` 含 YQ-02A 报告。

---

**报告结束。** 本次只完成 YQ-02B 方案，不修改代码、不引入 Nexus、不开发 Adapter、不开发知识中心、不启动 P1。

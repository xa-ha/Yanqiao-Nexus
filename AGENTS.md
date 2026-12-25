# 砚桥工程工作规则（项目级）

## 项目基线

- 砚桥以 Nexus 为主体，优先复用 Nexus 原生能力。
- 当前只做初始化和基线落地；未经明确确认不得启动 P1。
- 正式工程只在 `D:\32968\project\Yanqiao` 内修改。
- 历史实验目录只读，不修改、不迁移、不覆盖、不删除、不重跑。
- 不修改 DSH 用户级 profile。
- GPT-6.3 Astra 不再作为 DSH 推荐模型。
- 不擅自扩大审计范围或重新设计已确认基线。
- 汇报用通俗语言说明完成内容、未完成内容和下一步。

## 基线文档

- `docs/00_项目宪章.md`
- `docs/01_架构总览.md`
- `docs/02_开发路线图.md`

## 历史实验（只读）

- `D:\32968\ai\dsh工作区\项目相关\yanqiao-demo`
- `D:\32968\ai\dsh工作区\项目相关\yanqiao-acp-test`
- `D:\32968\ai\dsh工作区\项目相关\yanqiao-shots`

索引见 `docs/references/history-index.md`。

## 当前禁止

- 不开发 DSH ACP Runtime Adapter。
- 不开发知识中心、Markdown 编辑器或知识 MCP 接口。
- 不开发 Codex 适配器。
- 不开发 Live2D、桌宠或公开博客。
- 不重写 Nexus 已有的 Agent、Room、Goal、WorkGraph、Automation 等能力。
- 不修改 ImageAssetHub、鲸坞及其他项目。
- 不执行无关安全审计。
- 不把计划功能标记为已完成。

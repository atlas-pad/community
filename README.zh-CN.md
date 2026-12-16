# AtlasPad 社区中心

[English](./README.md) | **简体中文**

欢迎来到 **AtlasPad（与 Agent 协作的 Live 草稿纸）** 的公开社区与反馈中心。

- **产品首页与交互演示**：[atlaspad.ai](https://atlaspad.ai)
- **Discord 实时社区**：[discord.gg/yRRkJKAUc](https://discord.gg/yRRkJKAUc)
- **模板市场（Marketplace）**：[atlaspad.ai/marketplace](https://atlaspad.ai/marketplace)
- **开源交互演示壳**：[atlas-pad/codex-shell](https://github.com/atlas-pad/codex-shell)

## Discord 与 GitHub 分工

- **[Discord 社区](https://discord.gg/yRRkJKAUc)**：适合**即时互动**——本地/MCP 安装求助（`#install-and-feedback`）、日常交流与版本公告（`#announcements`）。
- **GitHub（本仓库）**：适合**结构化沉淀**——可追踪的 Bug Issue、功能与模板许愿、公开 Roadmap 与可搜索排错记录。

## 这个仓库用来做什么

- **[Discussions（安装排错 & 交流讨论）](https://github.com/atlas-pad/community/discussions)**：提交本地与 MCP 安装排错问题、交流 Agent 协作工作流或分享使用反馈（中英文均可）。
- **[Issues & 模板许愿池](https://github.com/atlas-pad/community/issues/new/choose)**：报告 Bug、提功能建议，或许愿一张你最常用的「印好格子的活草稿纸」模板。
- **[Roadmap](./ROADMAP.md)**：渐进式开源路线图与近期里程碑。
- **[Changelog](./CHANGELOG.md)**：产品与开源生态的关键更新记录。

## 精选 Live 草稿纸模板

所有模板均直接在 **[AtlasPad Marketplace](https://atlaspad.ai/marketplace)** 维护，支持先看真实完成的示例快照，再一键创建自己的可编辑白板：

- **[UI 配色体系拆解](https://atlaspad.ai/marketplace/templates/metadata%3Ab7e818af-e713-470a-8697-893919288bf6)** — 5 维客观配色审计与 WCAG 对比度实测，附带多套真实产品拆解与改造前后复测。
- **[UX 分析](https://atlaspad.ai/marketplace/templates/metadata%3Ab20c2558-5e80-4bc0-bb91-f82e9bd085c2)** — 在实拍页面截图上直接锚定区域决策评论，追踪已采纳改动并留存改后复验截图。
- **[产品用户路径梳理](https://atlaspad.ai/marketplace/templates/metadata%3Ab042f400-530b-48d5-a1ee-30f4b84ebc8d)** — 端到端真实用户视角走查，记录意外分支、卡点恢复与回归测试闭环。
- **[7-Layer Engineering Guardrails Audit](https://atlaspad.ai/marketplace/templates/metadata%3Ae0388406-95c6-417e-b366-607c9f053206)** — 工程确定性护栏 7 层体检，按 ROI 排序整改提案并自动刷新改前/改后评分曲线。

## 渐进式开源进度

我们正在按模块边界逐步整理并开源 AtlasPad：

1. **P0 — 组织门面与社区**（`atlas-pad/.github`、`atlas-pad/community`）— 已上线
2. **P1 — 生态与引流组件**（`atlas-pad/codex-shell` 已上线；`atlas-pad/skills` 准备中）
3. **P2 — 独立子模块剥离**（`agent-workers`、`canvas-dsl`、`app-sdk`）
4. **P3 — 核心主仓开源**（`atlas-pad/atlas`，Apache-2.0 / MIT 宽松协议）

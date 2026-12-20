# AtlasPad 社区中心

[English](./README.md) | **简体中文**

欢迎来到 **AtlasPad（和 AI 共用的草稿纸）** 的公开社区与反馈中心。

> *AI 可能用不着草稿纸，但是我需要。*

- **产品首页与交互演示**：[atlaspad.ai](https://atlaspad.ai)
- **Discord 实时社区**：[discord.gg/yRRkJKAUc](https://discord.gg/yRRkJKAUc)
- **广场（Marketplace）**：[atlaspad.ai/marketplace](https://atlaspad.ai/marketplace)
- **DeepSeek Harness 插件**：[atlas-pad/dsh-plugin](https://github.com/atlas-pad/dsh-plugin)
- **开源交互演示壳**：[atlas-pad/codex-shell](https://github.com/atlas-pad/codex-shell)

## 通过 MCP 接入 AtlasPad

AtlasPad 提供本地优先（也支持云端 OAuth）的 **MCP Server 与 MCP App**（`ui://atlas/board-view`），原生支持 Codex、Antigravity、DeepSeek Harness（`dsh`）、WorkBuddy 及任意 MCP 兼容 Agent。

### 方式一：本地优先（零账号门槛）

一行命令安装本地引擎、MCP Server 与 `$atlas` Skill：

```bash
npx -y atlaspad@latest setup
```

或在 MCP 客户端配置中直接注册 stdio MCP Server：

```json
{
  "mcpServers": {
    "atlas": {
      "command": "npx",
      "args": ["-y", "atlaspad@latest", "mcp"]
    }
  }
}
```

### 方式二：线上云端 MCP（标准 OAuth）

```json
{
  "mcpServers": {
    "atlas": {
      "type": "http",
      "url": "https://atlaspad.ai/mcp"
    }
  }
}
```

### 核心 MCP 工具与资源

- **白板与侧边栏 MCP App**：`board_create`、`board_create_from_template`、`atlas_open_board`（在宿主侧边栏拉起 `ui://atlas/board-view`）
- **画布编排（Canvas Composer SVG DSL）**：`canvas_search`、`canvas_read_as_svg`、`canvas_create_from_svg`、`canvas_update_from_svg`（支持 Frame、Mermaid 图、表格/看板/时间线、富文本文档、HTML 原型与 Slides）
- **围绕决策的评论系统**：`comment_create`（直接挂在组件、表格行或截图区域上的交互选项卡片）、`comment_list_comments`、`comment_reply`、`comment_update`
- **截图留证与实时图表**：`image_get_upload_url`、`image_create`、`component_write_chart`、`component_query_table`
- **可复用 Flow 与画布讲解**：`flow_read`、`flow_prepare`、`flow_submit`、`stage_focus`、`stage_annotate`

## Discord 与 GitHub 分工

- **[Discord 社区](https://discord.gg/yRRkJKAUc)**：适合**即时互动**——本地/MCP 安装求助（`#install-and-feedback`）、日常交流与版本公告（`#announcements`）。
- **GitHub（本仓库）**：适合**结构化沉淀**——可追踪的 Bug Issue、功能与模板许愿、公开 Roadmap 与可搜索排错记录。

## 这个仓库用来做什么

- **[Discussions（安装排错 & 交流讨论）](https://github.com/atlas-pad/community/discussions)**：提交本地与 MCP 安装排错问题、交流 Agent 协作工作流或分享使用反馈（中英文均可）。
- **[Issues & 模板许愿池](https://github.com/atlas-pad/community/issues/new/choose)**：报告 Bug、提功能建议，或许愿一张你常用的参考草稿纸模板。
- **[Roadmap](./ROADMAP.md)**：渐进式开源路线图与近期里程碑。
- **[Changelog](./CHANGELOG.md)**：产品与开源生态的关键更新记录。

## 精选参考草稿纸

在 **[AtlasPad 广场](https://atlaspad.ai/marketplace)** 借用别人验证过的好经验——先看真实完成的示例快照，再一键创建自己的可编辑白板：

- **[UI 配色体系拆解](https://atlaspad.ai/marketplace/templates/metadata%3Ab7e818af-e713-470a-8697-893919288bf6)** — 5 维客观配色审计与 WCAG 对比度实测，附带多套真实产品拆解与改造前后复测。
- **[UX 分析](https://atlaspad.ai/marketplace/templates/metadata%3Ab20c2558-5e80-4bc0-bb91-f82e9bd085c2)** — 在实拍页面截图上直接锚定区域决策评论，追踪已采纳改动并留存改后复验截图。
- **[产品用户路径梳理](https://atlaspad.ai/marketplace/templates/metadata%3Ab042f400-530b-48d5-a1ee-30f4b84ebc8d)** — 端到端真实用户视角走查，记录意外分支、卡点恢复与回归测试闭环。
- **[7-Layer Engineering Guardrails Audit](https://atlaspad.ai/marketplace/templates/metadata%3Ae0388406-95c6-417e-b366-607c9f053206)** — 工程确定性护栏 7 层体检，按 ROI 排序整改提案并自动刷新改前/改后评分曲线。

## 渐进式开源进度

我们正在按模块边界逐步整理并开源 AtlasPad：

1. **P0 — 组织门面与社区**（`atlas-pad/.github`、`atlas-pad/community`）— 已上线
2. **P1 — 生态、插件与组件**（`atlas-pad/codex-shell`、`atlas-pad/dsh-plugin` 已上线；`atlas-pad/skills` 准备中）
3. **P2 — 独立子模块剥离**（`agent-workers`、`canvas-dsl`、`app-sdk`）
4. **P3 — 核心主仓开源**（`atlas-pad/atlas`，Apache-2.0 / MIT 宽松协议）

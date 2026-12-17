# Roadmap / 渐进式开源路线图

[English](#english) | [简体中文](#简体中文)

---

## English

AtlasPad is moving into open source in clean, decoupled phases:

- **P0 — Organization & Community Hub (Done)**
  - `atlas-pad/.github`: Bilingual organization profile and shared issue/PR templates
  - `atlas-pad/community`: Public feedback, roadmap, changelog, and Marketplace showcase
- **P1 — Ecosystem, Plugins & Skills (In Progress)**
  - `atlas-pad/codex-shell`: Standalone React Codex-style demo shell and action playback engine (live)
  - `atlas-pad/dsh-plugin`: Official DeepSeek Harness (`dsh`) plugin for live local MCP App whiteboard in the right sidebar (live)
  - `atlas-pad/skills`: `$atlas` skill, Codex/Antigravity/DeepSeek Harness/MCP connection guides, and Canvas Composer workflow guides
- **P2 — Extracted Packages (Planned)**
  - `atlas-pad/agent-workers`: Standalone worker bridge and runtimes (`worker-core`, Codex/Antigravity/ACP)
  - `atlas-pad/canvas-dsl`: Canvas Composer SVG DSL specification, schema, and validator
  - `atlas-pad/app-sdk`: External App widget runtime contract and starter examples
- **P3 — Core Application (Planned)**
  - `atlas-pad/atlas`: Clean, audited open-source release of the AtlasPad application under a permissive license (Apache-2.0 / MIT)

---

## 简体中文

AtlasPad 采用按模块解耦、分阶段发布的渐进式开源路线：

- **P0 — 组织门面与社区中心（已完成）**
  - `atlas-pad/.github`：中英双语组织主页与通用 Issue / PR 模板
  - `atlas-pad/community`：公开问题反馈、路线图、更新日志与 Marketplace 案例展示
- **P1 — 生态资产、插件与引流组件（进行中）**
  - `atlas-pad/codex-shell`：独立 React Codex 交互演示壳与动作回放引擎（已上线）
  - `atlas-pad/dsh-plugin`：DeepSeek Harness（`dsh`）官方插件，支持在右侧边栏直接打开本地 MCP App 白板（已上线）
  - `atlas-pad/skills`：`$atlas` Skill、Codex / Antigravity / DeepSeek Harness / MCP 接入与 Canvas Composer 指南
- **P2 — 独立子模块剥离（规划中）**
  - `atlas-pad/agent-workers`：独立 Agent Worker 桥接与运行时（`worker-core` 等）
  - `atlas-pad/canvas-dsl`：Canvas Composer SVG DSL 规范、Schema 与校验器
  - `atlas-pad/app-sdk`：外部 App Widget 协议契约与示例脚手架
- **P3 — 核心主仓开源（规划中）**
  - `atlas-pad/atlas`：完成脱敏与边界整理后，以 Apache-2.0 / MIT 宽松协议开源主应用

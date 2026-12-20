# AtlasPad Community

**English** | [简体中文](./README.zh-CN.md)

Welcome to the public community hub for **AtlasPad — a shared scratchpad for you and your AI**.

> *AI might not need a scratchpad, but I do.*

- **Homepage & Live Demo**: [atlaspad.ai](https://atlaspad.ai)
- **Discord (Real-time Chat & Setup Help)**: [discord.gg/yRRkJKAUc](https://discord.gg/yRRkJKAUc)
- **Marketplace**: [atlaspad.ai/marketplace](https://atlaspad.ai/marketplace)
- **DeepSeek Harness Plugin**: [atlas-pad/dsh-plugin](https://github.com/atlas-pad/dsh-plugin)
- **Open-Source Demo Shell**: [atlas-pad/codex-shell](https://github.com/atlas-pad/codex-shell)

## Connect via MCP

AtlasPad is a local-first and cloud-optional **MCP Server + MCP App** (`ui://atlas/board-view`) that gives Codex, Antigravity, DeepSeek Harness (`dsh`), WorkBuddy, and any MCP-compatible agent a shared live whiteboard.

### Option 1: Local-First (Zero Account)

Run the one-line setup to install the local engine, MCP server, and `$atlas` skill:

```bash
npx -y atlaspad@latest setup
```

Or register it directly as a stdio MCP server in your MCP client config:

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

### Option 2: Hosted Cloud MCP (Standard OAuth)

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

### Core MCP Tools & Resources

- **Boards & MCP App**: `board_create`, `board_create_from_template`, `atlas_open_board` (renders `ui://atlas/board-view` in the host side panel)
- **Canvas Authoring (SVG DSL)**: `canvas_search`, `canvas_read_as_svg`, `canvas_create_from_svg`, `canvas_update_from_svg` (frames, Mermaid diagrams, tables/kanban/timelines, rich docs, HTML prototypes, slide decks)
- **Decision-First Comments**: `comment_create` (interactive option cards anchored on widgets, table rows, or image areas), `comment_list_comments`, `comment_reply`, `comment_update`
- **Visual Evidence & Charts**: `image_get_upload_url`, `image_create`, `component_write_chart`, `component_query_table`
- **Flows & Live Walkthroughs**: `flow_read`, `flow_prepare`, `flow_submit`, `stage_focus`, `stage_annotate`

## Where to Reach Us

- **[Discord](https://discord.gg/yRRkJKAUc)**: Best for quick setup help (`#install-and-feedback`), live chat, and release announcements (`#announcements`).
- **GitHub (this repo)**: Best for trackable bug reports, feature & template requests, roadmap, and searchable Q&A.

## What Lives Here

- **[Discussions (Setup Help & Q&A)](https://github.com/atlas-pad/community/discussions)**: Ask local/MCP setup questions, share feedback, and swap agent workflows (English & 中文).
- **[Issues & Template Wishlist](https://github.com/atlas-pad/community/issues/new/choose)**: Report bugs, request features, or wish for a new reference scratchpad template.
- **[Roadmap](./ROADMAP.md)**: Our rolling open-source plan and upcoming milestones.
- **[Changelog](./CHANGELOG.md)**: Notable product and ecosystem updates.

## Featured Reference Scratchpads

Start from proven experience in the **[AtlasPad Marketplace](https://atlaspad.ai/marketplace)** — preview real completed examples and create an editable board in one click:

- **[UI Color System Audit (UI 配色体系拆解)](https://atlaspad.ai/marketplace/templates/metadata%3Ab7e818af-e713-470a-8697-893919288bf6)** — Objective 5-dimension UI color & WCAG contrast audit with real before/after benchmarks.
- **[UX Walkthrough (UX 分析)](https://atlaspad.ai/marketplace/templates/metadata%3Ab20c2558-5e80-4bc0-bb91-f82e9bd085c2)** — Screenshot-anchored UX review with decision pins and post-fix verification.
- **[Product User Journey Mapping (产品用户路径梳理)](https://atlaspad.ai/marketplace/templates/metadata%3Ab042f400-530b-48d5-a1ee-30f4b84ebc8d)** — End-to-end user path walkthrough with branch/recovery capture and regression tracking.
- **[7-Layer Engineering Guardrails Audit](https://atlaspad.ai/marketplace/templates/metadata%3Ae0388406-95c6-417e-b366-607c9f053206)** — Deterministic engineering stack audit with ROI-ranked upgrades and score trajectory.

## Rolling Open-Source Status

We are cleaning up module boundaries and open-sourcing AtlasPad step by step:

1. **P0 — Organization & Community** (`atlas-pad/.github`, `atlas-pad/community`) — Live
2. **P1 — Ecosystem, Plugins & Skills** (`atlas-pad/codex-shell` & `atlas-pad/dsh-plugin` live; `atlas-pad/skills` next)
3. **P2 — Extracted Modules** (`agent-workers`, `canvas-dsl`, `app-sdk`)
4. **P3 — Core Open Source** (`atlas-pad/atlas`, Apache-2.0 / MIT)

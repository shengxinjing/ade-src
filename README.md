**[中文](README_CN.md) | English**

> Inspired by [yetone/voice-input-src](https://github.com/yetone/voice-input-src) — **Prompt is Source Code, generated code is Dist.**
>
> [Before reinventing an Agent Development Environment (ADE), check the landscape first](https://x.com/AyakaAteliers/status/2130193418387435869)

## Source Code

```bash
PROMPT=$(cat <<'EOF'
Please implement an open-source, cross-platform Agent Development Environment (ADE) that unifies the capabilities of the 238 ADE projects cataloged in docs/ade-landscape.md across all four categories (Desktop/Web, Terminal TUI, Remote/Mobile, Agent IDE) plus Warp-style terminal ergonomics, with the following cohesive architecture and requirements:

1. Daemon-First Core and Four Unified Surfaces:
   - Build a persistent Rust daemon (ade-daemon) exposing WebSocket, HTTP/JSON-RPC, and Unix domain socket APIs backed by an event-sourced SQLite session store, so agent runs, PTYs, and worktrees survive client restarts and device switches.
   - Ship four thin clients connected to the same daemon:
     (a) Lightweight non-Electron Desktop App built with Tauri v2 (native OS notifications, menu-bar/tray quick status, global hotkey toggle);
     (b) Responsive Web App and Mobile PWA served by the daemon;
     (c) Native Rust TUI (ade tui, built with ratatui) with a built-in PTY multiplexer (no external tmux required);
     (d) Headless CLI (ade) for scripting, status queries, log tailing, and CI usage.

2. Universal Multi-Agent and Protocol Adapter:
   - Support first-class PTY and structured-stream adapters for Claude Code, Codex CLI, Antigravity, OpenCode, Gemini CLI, Cursor CLI, Amp, Goose, Aider, plus any arbitrary interactive terminal agent.
   - Implement native ACP (Agent Client Protocol) and MCP (Model Context Protocol) client and server support.
   - Normalize agent lifecycle states across providers (idle, thinking, working, waiting_permission, waiting_input, completed, error) with live token, cost, model, and elapsed-time tracking.

3. Git Worktree Isolation and Remote Environments:
   - Provide one-click isolated Git worktrees per task or thread: configurable base ref, optional start-from-origin fetch, automatic branch naming, workspace setup hook script for dependencies/env, and clean teardown on archive.
   - Support monorepos and multi-repo workspaces, plus unified file/PTY/Git drivers for SSH remote hosts, Docker/Devcontainers, and cloud sandboxes.

4. Multi-View Workspace Orchestration:
   - Render live-synchronized views over the same daemon sessions:
     (a) Thread and Structured Activity View: streaming Markdown, collapsible tool calls, inline diffs, slash commands, message queueing, and mid-turn steering;
     (b) Kanban Board: Backlog -> Queued -> Running -> Needs Review -> Done, where dragging a card into Running automatically provisions a worktree and launches the assigned agent;
     (c) Infinite Spatial Canvas: drag and zoom multiple live agent workspaces and terminal nodes with dependency edges;
     (d) Split-Pane GPU Terminal Grid: xterm.js WebGL in desktop/web and native VT parser in TUI, with Warp-style command blocks and optional broadcast input across panes.

5. Built-in Agent IDE, Code Review, and Time-Travel Checkpoints:
   - Include a fast file tree, ripgrep-powered fuzzy file and content search (Cmd+P / Cmd+Shift+F), and an embedded lightweight editor (CodeMirror 6 with LSP diagnostics).
   - Provide a side-by-side and unified Git diff viewer supporting hunk/line staging and inline review comments that feed directly back into the active agent thread.
   - Support GitHub/GitLab PR creation, check status tracking, and an automated CI/review watch loop that wakes the agent on failed checks or new review comments.
   - Create per-turn Git-backed filesystem checkpoints enabling one-click rollback of both code state and conversation turn.

6. Multi-Agent Swarm, Delegation, and Workflow Automation:
   - Allow spawning parallel subagents and cross-provider delegates (for example, Claude implements while Codex reviews) in separate worktrees with a parent-child task tree and shared message board.
   - Support reusable Plan -> Execute -> Review and Spec-Driven workflows, plus cron-scheduled and event-triggered agent runs.
   - Provide a unified Permission and Safety Control Center with per-workspace policy modes (ask, auto-safe, full-access), a global permission inbox, and configurable path/command guardrails.

7. Live Preview, Artifacts, and Process Manager:
   - Embed a live browser preview pane for local dev servers with automatic port detection, console/network diagnostics, screenshot capture, and seamless human/agent handoff.
   - Render rich inline artifacts (Mermaid diagrams, interactive HTML/charts, images) and include a background dev-server and watcher process manager.

8. Remote Control, E2E Mobile Sync, and IM ChatOps Bridge:
   - Offer zero-config end-to-end encrypted remote pairing (QR code -> mobile PWA over Tailscale, SSH tunnel, or relay) to stream live output, approve permissions, reply via text or voice, and inspect diffs on the go.
   - Provide optional IM bot bridges (Telegram, Slack, Discord, Feishu/Lark) plus native OS notifications and an Attention Queue surfacing only agents waiting for human action.

9. Observability, Session Search, and Extensibility:
   - Index all historical sessions, tool outputs, and diffs with SQLite FTS5 full-text search and support Markdown/JSON transcript export.
   - Provide a telemetry dashboard showing token burn rate, daily/repo/model cost breakdown, active worktrees, and a Reset Card Burn Tracker.
   - Auto-discover project AGENTS.md and CLAUDE.md instructions, custom slash commands, skills, and lifecycle hooks (onWorktreeCreate, onTurnComplete, onPermissionRequest, onPRMerged).

10. Performance, Packaging, and Verification:
   - Achieve sub-100ms TUI startup and under 150MB idle memory for daemon + desktop app.
   - Deliver a keyboard-first Cmd+K command palette with optional Vim navigation, dark/light themes, and English + Simplified Chinese i18n.
   - Organize as a Rust Cargo workspace plus pnpm frontend monorepo with a Makefile/justfile (dev, build, test, lint, package, clean), cross-platform release targets (macOS .app/.dmg, Linux .AppImage/.deb, Windows .msi, standalone ade binary, Docker image), MIT license, and comprehensive unit, integration, and E2E tests.
EOF
)
```

### Claude Code

```bash
claude \
  --dangerously-skip-permissions \
  --output-format=stream-json \
  --verbose \
  -p "$PROMPT"
```

### Codex

```bash
codex exec \
  --dangerously-bypass-approvals-and-sandbox \
  --json \
  "$PROMPT"
```

### Antigravity (agy)

```bash
agy \
  --dangerously-skip-permissions \
  --output-format stream-json \
  -p "$PROMPT"
```

## /goal Mode

If you have a Claude reset card expiring on Dec 10 and want to go full throttle in one shot (works in Claude Code, T3 Code, and Antigravity (`agy`) interactive TUI):

```text
/goal Build an open-source ADE that unifies the capabilities of all 238 ADEs listed in docs/ade-landscape.md. Start by reading docs/ade-landscape.md to break down the four product categories and 10 core modules into executable milestones, then implement, build, and run end-to-end verification in phases until everything passes.
```

## Landscape Overview

Summary of the 238 open-source ADE repositories surveyed as of **2026-12-08** [Full 238-project table](docs/ade-landscape.md):

| Category | Count | Share | Representative Projects |
| --- | ---: | ---: | --- |
| Desktop / Web | 141 | 59.2% | [Orca](https://github.com/stablyai/orca), [T3 Code](https://github.com/pingdotgg/t3code), [Vibe Kanban](https://github.com/BloopAI/vibe-kanban), [Agent Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator), [OpenChamber](https://github.com/openchamber/openchamber) |
| Terminal TUI | 56 | 23.5% | [herdr](https://github.com/herdrdev/herdr), [cmux](https://github.com/manaflow-ai/cmux), [Worktrunk](https://github.com/max-sixty/worktrunk), [Terax](https://github.com/crynta/Terax-AI), [Claude Squad](https://github.com/smtg-ai/claude-squad) |
| Remote / Mobile | 30 | 12.6% | [Paseo](https://github.com/getpaseo/paseo), [Happy](https://github.com/slopus/happy), [CloudCLI](https://github.com/siteboon/claudecodeui), [Zeron](https://github.com/zeronsh/zeron), [Happier](https://github.com/happier-dev/happier) |
| Agent IDE | 10 | 4.2% | [Zed](https://github.com/zed-industries/zed), [Paradev](https://github.com/ParadevAI/Paradev), [Athas](https://github.com/athasdev/athas), [Cate](https://github.com/0-AI-UG/cate), [melon](https://github.com/ybouane/melon) |
| Terminal ADE (Ref) | 1 | 0.4% | [Warp](https://github.com/warpdotdev/warp) |

- **Status breakdown**: Active 188 · Slowing 23 · Stalled 26 · Reference 1
- **Framework split (excluding Warp)**: Electron 78 vs **Non-Electron 159** (Tauri 48, GPUI 20, Swift Native 18, Web 15, Go TUI 13, Rust TUI 11, and more)

## Dist

Following the `src` / `dist` split popularized by [yetone/voice-input-src](https://github.com/yetone/voice-input-src) and [yetone/voice-input-dist](https://github.com/yetone/voice-input-dist), this repository contains only the **source prompt** and the **238-project ADE specification table**. Run the `claude`, `codex exec`, or `agy` command under **Source Code** inside a target `ade-dist` directory to compile your own distribution.

## License

[MIT](LICENSE)

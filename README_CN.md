**中文 | [English](README.md)**

> 致敬 [yetone/voice-input-src](https://github.com/yetone/voice-input-src) —— **Prompt 即源码（Source Code），生成的代码即发行版（Dist）。**
> 
> [以防你们不知道 GitHub 上 ADE（Agent Development Environment）的开源项目有多少](https://x.com/AyakaAteliers/status/2130193418387435869)

## Source Code

```bash
PROMPT=$(cat <<'EOF'
请参考 docs/ade-landscape.md 中收录的全部 238 个开源 ADE 项目，设计并实现一个融合四大类别（桌面/Web、终端 TUI、远程/移动、Agent IDE）与 Warp 终端体验的开源跨平台 Agent 开发环境（ADE），具体要求如下：

1. Daemon-First 核心与四端统一入口：
   - 使用 Rust 构建常驻守护进程（ade-daemon），提供 WebSocket、HTTP/JSON-RPC 与 Unix Domain Socket 接口，并以事件溯源的 SQLite 存储会话状态，确保 Agent 进程、PTY 终端与 worktree 在客户端重启或切换设备后持续运行。
   - 基于同一套 daemon 提供四个轻量客户端：
     （a）非 Electron 轻量桌面端（Tauri v2）：支持原生系统通知、菜单栏/托盘状态指示与全局快捷键呼出；
     （b）响应式 Web 端与移动端 PWA；
     （c）原生 Rust TUI（ade tui，基于 ratatui），内置 PTY 多路复用器，无需依赖外部 tmux；
     （d）无头 CLI（ade），用于脚本编排、状态查询、日志追踪与 CI 集成。

2. 多 Agent 与开放协议统一适配层：
   - 原生提供 PTY 与结构化流式适配器，支持 Claude Code、Codex CLI、Antigravity、OpenCode、Gemini CLI、Cursor CLI、Amp、Goose、Aider 以及任意交互式终端 Agent。
   - 完整实现 ACP（Agent Client Protocol）与 MCP（Model Context Protocol）客户端和服务端支持。
   - 统一归一化各家 Agent 状态（idle、thinking、working、waiting_permission、waiting_input、completed、error），实时统计 token 消耗、费用、模型与耗时。

3. Git Worktree 隔离与远程环境驱动：
   - 为每个任务/对话线程提供一键隔离的 Git Worktree：支持自定义基准分支（base ref）、可选先从 origin 拉取最新提交、自动生成分支名、环境初始化 setup 脚本以及归档时自动清理。
   - 支持 Monorepo 与多仓库工作区，并为 SSH 远程主机、Docker/Devcontainer 与云端沙箱提供统一的文件、PTY 与 Git 操作驱动。

4. 多视图工作区协同编排：
   - 同一批 daemon 会话实时同步至四种视图：
     （a）对话线程与结构化活动视图：流式 Markdown、可折叠工具调用、实时代码 diff、斜杠命令、消息队列与执行中插话纠偏（mid-turn steering）；
     （b）看板视图（Backlog -> Queued -> Running -> Needs Review -> Done）：将任务卡片拖入 Running 自动创建 worktree 并启动指定 Agent；
     （c）无限空间画布：自由拖拽与缩放多个实时工作区和终端节点，并支持任务依赖连线；
     （d）分屏 GPU 终端网格：桌面/Web 端基于 xterm.js WebGL、TUI 端基于原生 VT 解析器，支持 Warp 风格命令块与多窗格广播输入。

5. 内置 Agent IDE、代码审查与时间旅行检查点：
   - 内置高速文件树、基于 ripgrep 的模糊文件与全文检索（Cmd+P / Cmd+Shift+F），以及轻量嵌入式编辑器（CodeMirror 6 + LSP 诊断信息）。
   - 提供并排与统一视图的 Git Diff 审查器，支持按 hunk/行暂存，并可在任意代码行直接发表审阅评论，自动回传给对应 Agent 线程修复。
   - 支持创建 GitHub/GitLab PR、跟踪检查状态，并提供 CI/审阅自动巡检（watch loop），CI 失败或出现新审阅意见时自动唤醒 Agent。
   - 为每轮对话自动生成基于 Git 的文件系统检查点（Checkpoint），支持一键回滚代码与对话状态。

6. 多 Agent 蜂群协作（Swarm）、委派与自动化工作流：
   - 支持在独立 worktree 中拉起并行子 Agent 与跨模型委派任务（例如 Claude 负责实现、Codex 负责审查），提供父子任务树与共享消息看板。
   - 支持可复用的 Plan -> Execute -> Review 与 Spec 驱动工作流，以及定时（Cron）与事件触发的自动化任务。
   - 提供统一的权限与安全控制中心：支持按工作区设置策略（ask、auto-safe、full-access）、全局待审批收件箱以及路径/危险命令护栏。

7. 实时预览、产物渲染与后台进程管理：
   - 内嵌本地开发服务器浏览器预览面板，支持端口自动探测、控制台与网络日志诊断、截图以及人工/Agent 无缝接管。
   - 支持对话内富媒体产物渲染（Mermaid 图表、交互式 HTML/统计图、图片），并内置后台 dev server 与文件监听进程管理器。

8. 远程操控、端到端加密移动同步与 IM ChatOps 桥接：
   - 提供零配置端到端加密远程配对（扫码通过手机 PWA 经 Tailscale、SSH 隧道或中继连接），随时查看实时输出、审批权限、文字或语音回复以及审查 Diff。
   - 可选接入 IM 机器人桥接（Telegram、Slack、Discord、飞书），配合原生系统通知与 Attention Queue，仅提醒真正需要人工介入的 Agent。

9. 可观测性、历史检索与可扩展能力：
   - 基于 SQLite FTS5 为全部历史会话、工具输出与代码 Diff 建立全文索引，支持导出 Markdown/JSON 对话记录。
   - 提供可观测性仪表盘：实时展示 token 消耗速率、按日/仓库/模型拆分的费用统计、活跃 worktree 数量以及 Reset Card 烧卡进度追踪。
   - 自动发现项目中的 AGENTS.md 与 CLAUDE.md 规范，支持自定义斜杠命令、Skills 以及生命周期钩子（onWorktreeCreate、onTurnComplete、onPermissionRequest、onPRMerged）。

10. 性能指标、构建打包与质量验证：
   - TUI 启动耗时低于 100ms，daemon + 桌面端常驻空闲内存控制在 150MB 以内。
   - 键盘优先的 Cmd+K 命令面板，支持可选 Vim 导航、深色/浅色主题与中英文双语切换。
   - 采用 Rust Cargo Workspace + pnpm 前端 Monorepo 工程结构，提供 Makefile/justfile（dev、build、test、lint、package、clean），输出跨平台安装包（macOS .app/.dmg、Linux .AppImage/.deb、Windows .msi、独立 ade 二进制与 Docker 镜像），采用 MIT 许可证并附带完整的单元测试、集成测试与端到端测试。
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

## /goal 模式（烧卡专用）

如果恰好赶上 12 月 10 号 Claude reset 卡到期，可以直接在 Claude Code / T3 Code / Antigravity（`agy`）交互式终端里丢出这句 `/goal`：

```text
/goal 帮我开发一个 ADE，要求有 docs/ade-landscape.md 下表所有 238 个 ADE 的功能，先读取 docs/ade-landscape.md 梳理四大类型与 10 大核心模块，拆解可执行里程碑并逐一实现、编译、跑通端到端测试。
```

## 2026 开源 ADE 全景速览

截至 **2026-12-08**，共收录 **238** 个开源 ADE 项目[完整 238 项对比总表](docs/ade-landscape.md)

| 类型 | 数量 | 占比 | 代表项目 |
| --- | ---: | ---: | --- |
| 桌面/Web | 141 | 59.2% | [Orca](https://github.com/stablyai/orca)、[T3 Code](https://github.com/pingdotgg/t3code)、[Vibe Kanban](https://github.com/BloopAI/vibe-kanban)、[Agent Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator)、[OpenChamber](https://github.com/openchamber/openchamber) |
| 终端 TUI | 56 | 23.5% | [herdr](https://github.com/herdrdev/herdr)、[cmux](https://github.com/manaflow-ai/cmux)、[Worktrunk](https://github.com/max-sixty/worktrunk)、[Terax](https://github.com/crynta/Terax-AI)、[Claude Squad](https://github.com/smtg-ai/claude-squad) |
| 远程/移动 | 30 | 12.6% | [Paseo](https://github.com/getpaseo/paseo)、[Happy](https://github.com/slopus/happy)、[CloudCLI](https://github.com/siteboon/claudecodeui)、[Zeron](https://github.com/zeronsh/zeron)、[Happier](https://github.com/happier-dev/happier) |
| Agent IDE | 10 | 4.2% | [Zed](https://github.com/zed-industries/zed)、[Paradev](https://github.com/ParadevAI/Paradev)、[Athas](https://github.com/athasdev/athas)、[Cate](https://github.com/0-AI-UG/cate)、[melon](https://github.com/ybouane/melon) |
| 终端 ADE（参照） | 1 | 0.4% | [Warp](https://github.com/warpdotdev/warp) |

- **活跃度分布**：活跃 188 · 放缓 23 · 停更 26 · 参照 1
- **技术栈分布（不含参照 Warp）**：Electron 78 vs **非 Electron 159**（Tauri 48、GPUI 20、Swift 原生 18、Web 应用 15、Go TUI 13、Rust TUI 11 等）

## Dist

沿用 [yetone/voice-input-src](https://github.com/yetone/voice-input-src) → [yetone/voice-input-dist](https://github.com/yetone/voice-input-dist) 的 `src` / `dist` 分离理念：本仓库只存放**源码级 Prompt** 与 **238 个 ADE 的基准对照表**。在目标 `ade-dist` 目录中运行上方 **Source Code** 里的 `claude`、`codex exec` 或 `agy` 命令，即可「编译」出属于你自己的发行版。

## License

[MIT](LICENSE)

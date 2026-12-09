# 2026 Agent 开发环境（ADE）开源项目对比总表

> 数据截至 **2026-12-08**。收录所有符合四类定义的开源项目，不设 Star 门槛；Star 为当日实时值（`≈` 为约数），亮相取首次提交月份，状态按最后一次提交计：活跃 $\le$ 30 天，放缓 30–120 天，停更 $>$ 120 天。许可证中*斜体*为源码可见（FSL / BSL）、自定义或未声明许可证。Star $<$ 500 的项目，其平台与支持的 agent 两列由项目简介和 README 自动归纳。框架列中，**加粗**为非 Electron（共 159 个，不含参照）；依据仓库中的 `package.json`、`Cargo.toml`、`src-tauri`、Xcode 工程等文件判断。

## 统计摘要

- **总计**：**238** 个项目（参照 1、活跃 188、放缓 23、停更 26）
- **类型分布**：桌面/Web 141、终端 TUI 56、远程/移动 30、Agent IDE 10、终端 ADE（参照） 1
- **框架对比（不含参照）**：Electron 78 vs **非 Electron 159**
- **框架分布**：Electron 78、Tauri 48、GPUI（Rust） 20、Swift 原生 18、Web 应用 15、Go TUI 13、Rust TUI 11、Node TUI 5、Node CLI 5、Python 4、Rust CLI 3、Flutter 3、Electrobun 3、Wails（Go） 2、Swift / Kotlin 原生 1、Rust + Swift 1、Rust + WebView 1、未确定 1、.NET 1、Elixir Phoenix 1、Zig 原生 1、Shell 脚本 1、egui（Rust） 1。

## 参照（1）

| # | 项目 | 类型 | 框架 | Star | 许可证 | 亮相 | 平台 / 形态 | 支持的 agent | 最后更新 | 提交数 | 状态 |
| ---: | --- | --- | --- | ---: | --- | --- | --- | --- | --- | ---: | --- |
| 1 | [Warp](https://github.com/warpdotdev/warp) | 终端 ADE | **Rust 自研 UI** | 66231 | AGPL-3.0 | 2021-07 | 终端（Mac、Win、Linux） | 自带 agent + 外接 CLI | 2026-12-06 | 2773 | 活跃 |

## 活跃（188）

| # | 项目 | 类型 | 框架 | Star | 许可证 | 亮相 | 平台 / 形态 | 支持的 agent | 最后更新 | 提交数 | 状态 |
| ---: | --- | --- | --- | ---: | --- | --- | --- | --- | --- | ---: | --- |
| 1 | [Orca](https://github.com/stablyai/orca) | 桌面/Web | Electron | 162772 | MIT | 2026-03 | 桌面 + 移动 | 多家 CLI agent | 2026-12-07 | 29159 | 活跃 |
| 2 | [Zed](https://github.com/zed-industries/zed) | Agent IDE | **GPUI（Rust）** | 96512 | Apache-2.0 | 2021-02 | 桌面编辑器 | 自带 agent + ACP 外接 | 2026-12-07 | 41241 | 活跃 |
| 3 | [T3 Code](https://github.com/pingdotgg/t3code) | 桌面/Web | Electron | 92118 | MIT | 2026-02 | 桌面 + Web + 移动 | 多家 CLI agent | 2026-12-07 | 17304 | 活跃 |
| 4 | [herdr](https://github.com/herdrdev/herdr) | 终端 TUI | **Rust TUI** | 54645 | Apache-2.0 | 2026-03 | 终端运行时 + TUI | 多家 CLI agent | 2026-12-05 | 1889 | 活跃 |
| 5 | [cmux](https://github.com/manaflow-ai/cmux) | 终端 TUI | **Swift 原生** | 29105 | GPL-3.0 | 2026-01 | macOS 终端 | 多家 CLI agent | 2026-12-07 | 22200 | 活跃 |
| 6 | [Vibe Kanban](https://github.com/BloopAI/vibe-kanban) | 桌面/Web | **Tauri** | 28933 | Apache-2.0 | 2025-06 | 本地 Web 看板 | 多家 CLI agent | 2026-12-05 | 2113 | 活跃 |
| 7 | [Paseo](https://github.com/getpaseo/paseo) | 远程/移动 | Electron | 27398 | Apache-2.0 | 2025-10 | 守护进程 + 手机/Web/桌面 | 多家 CLI agent | 2026-12-07 | 7425 | 活跃 |
| 8 | [Happy](https://github.com/slopus/happy) | 远程/移动 | **Swift / Kotlin 原生** | 24999 | MIT | 2025-07 | 手机 + 桌面 + CLI | 多家 CLI agent | 2026-12-07 | 5488 | 活跃 |
| 9 | [Paradev（原 Superset）](https://github.com/ParadevAI/Paradev) | Agent IDE | Electron | 17247 | MIT | 2025-10 | 桌面编辑器 | 多家 CLI agent | 2026-12-07 | 6330 | 活跃 |
| 10 | [Agent Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) | 桌面/Web | Electron | 15552 | Apache-2.0 | 2026-02 | 桌面 + Web | 多家 CLI agent | 2026-12-07 | 5141 | 活跃 |
| 11 | [CloudCLI（Claude Code UI）](https://github.com/siteboon/claudecodeui) | 远程/移动 | Electron | 14939 | AGPL-3.0 | 2025-06 | Web / 手机 | Claude Code / Codex / Cursor | 2026-12-04 | 952 | 活跃 |
| 12 | [OpenChamber](https://github.com/openchamber/openchamber) | 桌面/Web | Electron | 13583 | MIT | 2025-12 | 桌面 + Web + 移动 | OpenCode | 2026-12-07 | 8658 | 活跃 |
| 13 | [Worktrunk](https://github.com/max-sixty/worktrunk) | 终端 TUI | **Rust CLI** | 12967 | Apache-2.0 | 2025-10 | 终端 / TUI | Claude Code / Codex | 2026-12-08 | 5748 | 活跃 |
| 14 | [Terax](https://github.com/crynta/Terax-AI) | 终端 TUI | **Tauri** | 9508 | Apache-2.0 | 2026-04 | 桌面终端 | 多家 CLI agent | 2026-12-08 | 896 | 活跃 |
| 15 | [Claude Squad](https://github.com/smtg-ai/claude-squad) | 终端 TUI | **Go TUI** | 8939 | AGPL-3.0 | 2025-03 | TUI（tmux） | 多家 CLI agent | 2026-11-13 | 223 | 活跃 |
| 16 | [tuios](https://github.com/Gaurav-Gosain/tuios) | 终端 TUI | **Go TUI** | 6924 | MIT | 2025-09 | 终端窗口管理器 | 多家 CLI agent | 2026-12-07 | 8541 | 活跃 |
| 17 | [bb](https://github.com/get-bb/bb) | 桌面/Web | Electron | 6514 | MIT | 2026-02 | 桌面 + Web + CLI | 多家 CLI agent | 2026-12-07 | 8409 | 活跃 |
| 18 | [Emdash](https://github.com/generalaction/emdash) | 桌面/Web | Electron | 6358 | Apache-2.0 | 2025-09 | 桌面（含 SSH 远程） | 多家 CLI agent | 2026-12-07 | 11782 | 活跃 |
| 19 | [Agent of Empires](https://github.com/agent-of-empires/agent-of-empires) | 终端 TUI | **Rust TUI** | 5276 | MIT | 2026-01 | TUI + Web | 多家 CLI agent | 2026-12-07 | 3727 | 活跃 |
| 20 | [MonoCode](https://github.com/hardbeat920/monocode) | 桌面/Web | **Tauri** | 4319 | MIT | 2026-08 | 桌面 | 多家 CLI agent | 2026-11-12 | 1558 | 活跃 |
| 21 | [Pebrel](https://github.com/Kuddev/pebrel) | 终端 TUI | **GPUI（Rust）** | 4061 | GPL-3.0 | 2026-07 | 桌面终端 | 多家 CLI agent | 2026-12-06 | 3131 | 活跃 |
| 22 | [Herdr App](https://github.com/herdrdev/herdr-app) | 桌面/Web | **GPUI（Rust）** | 3988 | Apache-2.0 | 2026-10 | 桌面 | 多家 CLI agent | 2026-12-04 | 725 | 活跃 |
| 23 | [Zeron](https://github.com/zeronsh/zeron) | 远程/移动 | **Rust + Swift** | 3889 | MIT | 2026-07 | 多端同步 + 守护进程 | 多家 CLI agent | 2026-12-07 | 3495 | 活跃 |
| 24 | [Maestro](https://github.com/RunMaestro/Maestro) | 桌面/Web | Electron | 3665 | AGPL-3.0 | 2025-11 | 桌面 | 多家 CLI agent | 2026-12-07 | 8887 | 活跃 |
| 25 | [Athas](https://github.com/athasdev/athas) | Agent IDE | **Tauri** | 3319 | AGPL-3.0 | 2025-07 | 桌面编辑器 | ACP 外接多家 | 2026-12-07 | 3396 | 活跃 |
| 26 | [workmux](https://github.com/raine/workmux) | 终端 TUI | **Rust TUI** | 3125 | MIT | 2025-11 | 终端 / TUI | 多家 CLI agent | 2026-12-01 | 2578 | 活跃 |
| 27 | [RMUX](https://github.com/Helvesec/rmux) | 终端 TUI | **Rust TUI** | 2716 | MIT | 2026-04 | 终端 / TUI | Claude Code / Amp | 2026-12-05 | 1404 | 活跃 |
| 28 | [CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad) | 桌面/Web | **Rust + WebView** | 2686 | MIT | 2025-10 | 桌面 + Web | OpenCode | 2026-12-07 | 5658 | 活跃 |
| 29 | [Happier（Happy 分支）](https://github.com/happier-dev/happier) | 远程/移动 | **Tauri** | 2624 | MIT | 2025-07 | 手机 + 桌面 + Web | 多家 CLI agent | 2026-12-07 | 13410 | 活跃 |
| 30 | [Agent Teams AI](https://github.com/777genius/agent-teams-ai) | 桌面/Web | Electron | 2620 | AGPL-3.0 | 2026-02 | 桌面 | 多家 CLI agent | 2026-12-07 | 7824 | 活跃 |
| 31 | [Synara](https://github.com/Emanuele-web04/synara) | 桌面/Web | Electron | 2428 | MIT | 2026-02 | 桌面 | 多家 CLI agent | 2026-12-07 | 5757 | 活跃 |
| 32 | [Sheprd](https://github.com/sheprd-labs/sheprd) | 桌面/Web | **GPUI（Rust）** | 2415 | Apache-2.0 | 2026-09 | 桌面（Herdr 客户端） | 多家 CLI agent | 2026-12-07 | 8165 | 活跃 |
| 33 | [Supacode](https://github.com/supabitapp/supacode) | 桌面/Web | **Swift 原生** | 2404 | *FSL* | 2026-01 | macOS | 多家 CLI agent | 2026-12-07 | 2106 | 活跃 |
| 34 | [herdr-gpui](https://github.com/penso/herdr-gpui) | 桌面/Web | **GPUI（Rust）** | ≈2.4k | Apache-2.0 | 2026-09 | 桌面 | 多家 CLI agent | 2026-12-07 | 8174 | 活跃 |
| 35 | [Cate](https://github.com/0-AI-UG/cate) | Agent IDE | Electron | 2271 | MIT | 2026-03 | 桌面画布 IDE | 多家 CLI agent | 2026-12-05 | 1506 | 活跃 |
| 36 | [Cloudroom](https://github.com/davidondrej/cloudroom) | 桌面/Web | Electron | 2202 | Apache-2.0 | 2026-09 | 桌面 + 云沙箱 | 多家 CLI agent | 2026-12-07 | 248 | 活跃 |
| 37 | [Nimbalyst](https://github.com/nimbalyst/nimbalyst) | 桌面/Web | Electron | 2153 | MIT | 2025-07 | 桌面 + iOS | 多家 CLI agent | 2026-12-06 | 7133 | 活跃 |
| 38 | [Xum（原 Mux）](https://github.com/coder/xum) | 桌面/Web | Electron | 2085 | AGPL-3.0 | 2025-09 | 桌面（Mac/Linux） | 自带 agent | 2026-12-07 | 6295 | 活跃 |
| 39 | [Traycer](https://github.com/traycerai/traycer) | 桌面/Web | Electron | 1885 | MIT | 2026-06 | 桌面 + 移动 | 多家 CLI agent | 2026-12-07 | 3154 | 活跃 |
| 40 | [Ghostex](https://github.com/maddada/Ghostex) | 桌面/Web | **GPUI（Rust）** | 1835 | MIT | 2026-04 | 桌面 + 移动 | 多家 CLI agent | 2026-12-07 | 13325 | 活跃 |
| 41 | [AI DevKit](https://github.com/codeaholicguy/ai-devkit) | 终端 TUI | **Node TUI** | 1675 | Apache-2.0 | 2025-10 | CLI + TUI（tmux） | 多家 CLI agent | 2026-12-06 | 1037 | 活跃 |
| 42 | [PandaCode](https://github.com/aicodeking/pandacode) | 桌面/Web | **Tauri** | 1609 | MIT | 2026-10 | 桌面 | 多家 CLI agent | 2026-12-06 | 1269 | 活跃 |
| 43 | [tty7](https://github.com/l0ng-ai/tty7) | 终端 TUI | **GPUI（Rust）** | 1586 | Apache-2.0 | 2026-07 | 桌面终端 | 多家 CLI agent | 2026-11-21 | 1678 | 活跃 |
| 44 | [Harness](https://github.com/autonomous-ai/openharness) | 远程/移动 | **Flutter** | 1576 | MIT | 2026-08 | 桌面 + 手机 | 多家 CLI agent | 2026-12-07 | 5788 | 活跃 |
| 45 | [Jean](https://github.com/coollabsio/jean) | 桌面/Web | **Tauri** | 1459 | Apache-2.0 | 2026-01 | 桌面 + Web | 多家 CLI agent | 2026-12-05 | 2661 | 活跃 |
| 46 | [Agent Deck](https://github.com/asheshgoplani/agent-deck) | 终端 TUI | **Go TUI** | 1370 | MIT | 2025-12 | TUI | 多家 CLI agent | 2026-12-07 | 4840 | 活跃 |
| 47 | [Alethe](https://github.com/Kc1t/alethe-agents) | 桌面/Web | **Tauri** | 1264 | AGPL-3.0 | 2026-06 | 桌面 | 多家 CLI agent | 2026-12-07 | 796 | 活跃 |
| 48 | [Kandev](https://github.com/kdlbs/kandev) | 桌面/Web | **Tauri** | 1244 | AGPL-3.0 | 2026-01 | 本地 Web 看板 | 多家 CLI agent | 2026-12-07 | 4784 | 活跃 |
| 49 | [Cezar](https://github.com/open-mercato/cezar) | 桌面/Web | **Tauri** | 1226 | MIT | 2026-02 | 桌面 + 服务器 | 多家 CLI agent | 2026-12-07 | 2128 | 活跃 |
| 50 | [Sozoro（原 CC Pocket）](https://github.com/K9i-0/sozoro) | 远程/移动 | **Flutter** | 1129 | MIT | 2026-01 | 手机 + Mac | Claude Code / Codex / Antigravity | 2026-12-07 | 3434 | 活跃 |
| 51 | [Parallel Code](https://github.com/johannesjo/parallel-code) | 桌面/Web | Electron | 1119 | MIT | 2026-02 | 桌面（Mac/Linux） | 多家 CLI agent | 2026-12-06 | 2321 | 活跃 |
| 52 | [Berd](https://github.com/block/berd) | 桌面/Web | **Tauri** | 1086 | Apache-2.0 | 2026-08 | 桌面 | Goose | 2026-11-11 | 274 | 活跃 |
| 53 | [Antumi](https://github.com/flyhero/antumi) | 桌面/Web | Electron | 1030 | Apache-2.0 | 2026-09 | 桌面 | 多家 CLI agent | 2026-12-07 | 2425 | 活跃 |
| 54 | [Luvus](https://github.com/RizRiyz/luvus) | 终端 TUI | **Rust TUI** | 1025 | Apache-2.0 | 2026-06 | 终端 / TUI | 多家 CLI agent | 2026-12-08 | 618 | 活跃 |
| 55 | [IM.codes](https://github.com/im4codes/imcodes) | 远程/移动 | Electron | 966 | *BSL* | 2026-03 | 手机 + Web | 多家 CLI agent | 2026-11-26 | 2229 | 活跃 |
| 56 | [Nuphos](https://github.com/nuphos/nuphos) | 桌面/Web | Electron | 880 | Apache-2.0 | 2026-10 | 桌面 + Web | Claude Code / Codex | 2026-12-07 | 3963 | 活跃 |
| 57 | [AI Maestro](https://github.com/23blocks-OS/ai-maestro) | 桌面/Web | **Web 应用** | 869 | MIT | 2025-10 | Web 仪表盘 | 多家 CLI agent | 2026-12-06 | 2044 | 活跃 |
| 58 | [Codeman](https://github.com/Ark0N/Codeman) | 远程/移动 | **Web 应用** | 864 | MIT | 2026-01 | Web 仪表盘 | 多家 CLI agent | 2026-12-03 | 4224 | 活跃 |
| 59 | [agterm](https://github.com/umputun/agterm) | 终端 TUI | **Swift 原生** | 800 | MIT | 2026-06 | macOS 终端 | 多家 CLI agent | 2026-12-07 | 1591 | 活跃 |
| 60 | [openagent](https://github.com/Th0rgal/openagent) | 桌面/Web | **Web 应用** | 736 | *未声明* | 2025-12 | 桌面 + Web | 多家 CLI agent | 2026-12-08 | 6242 | 活跃 |
| 61 | [Termio](https://github.com/termio-sh/termio) | 终端 TUI | **Swift 原生** | 732 | MIT | 2026-06 | 终端 + 守护进程 | 多家 CLI agent | 2026-12-07 | 2869 | 活跃 |
| 62 | [agent-manager](https://github.com/wainmann/agent-manager) | 终端 TUI | **Go TUI** | 724 | Apache-2.0 | 2026-07 | TUI（tmux） | 多家 CLI agent | 2026-12-06 | 1658 | 活跃 |
| 63 | [Pane](https://github.com/dcouple/Pane) | 桌面/Web | Electron | 717 | AGPL-3.0 | 2026-02 | 桌面 | 多家 CLI agent | 2026-12-08 | 4526 | 活跃 |
| 64 | [Prowl](https://github.com/onevcat/Prowl) | 桌面/Web | **Swift 原生** | 692 | *FSL* | 2026-01 | macOS | 多家 CLI agent | 2026-12-07 | 5817 | 活跃 |
| 65 | [Runner](https://github.com/yicheng47/runner) | 桌面/Web | **GPUI（Rust）** | 602 | MIT | 2026-04 | 桌面（Mac/Win） | 多家 CLI agent | 2026-12-07 | 2948 | 活跃 |
| 66 | [amux（mixpeek）](https://github.com/mixpeek/amux) | 远程/移动 | **Web 应用** | 588 | MIT | 2026-02 | Web + iOS | 多家 CLI agent | 2026-12-07 | 10434 | 活跃 |
| 67 | [tmux-ide](https://github.com/wavyrai/tmux-ide) | 终端 TUI | **GPUI（Rust）** | 579 | MIT | 2026-03 | tmux 布局 | 多家 CLI agent | 2026-12-07 | 5231 | 活跃 |
| 68 | [Vicoa](https://github.com/vicoa-ai/vicoa) | 桌面/Web | Electron | 562 | AGPL-3.0 | 2026-08 | 桌面 + Web + 移动 | 多家 CLI agent | 2026-12-07 | 393 | 活跃 |
| 69 | [omg.dev](https://github.com/BennyKok/omg.dev) | 远程/移动 | **Electrobun** | 561 | MIT | 2026-06 | Web + 手机 | 多家 CLI agent | 2026-12-06 | 3595 | 活跃 |
| 70 | [termany](https://github.com/thinkany-ai/termany) | 终端 TUI | **Tauri** | 527 | AGPL-3.0 | 2026-06 | 终端 | 多家 CLI agent | 2026-11-27 | 292 | 活跃 |
| 71 | [trina-ax](https://github.com/trina-app/trina-ax) | 桌面/Web | Electron | 517 | AGPL-3.0 | 2026-10 | 桌面 + Web | Claude Code / Codex | 2026-12-07 | 14089 | 活跃 |
| 72 | [diri](https://github.com/cristicretu/diri) | 桌面/Web | **GPUI（Rust）** | 509 | AGPL-3.0 | 2026-08 | macOS | 多家 CLI agent | 2026-11-23 | 946 | 活跃 |
| 73 | [intent](https://github.com/intent-hq/intent) | 桌面/Web | **未确定** | 494 | Apache-2.0 | 2026-06 | 桌面 + 移动 | 多家 CLI agent | 2026-12-07 | 8499 | 活跃 |
| 74 | [agentbox](https://github.com/savannahfeder/agentbox) | 桌面/Web | Electron | 486 | GPL-3.0 | 2026-09 | 桌面 | Claude Code / Codex | 2026-12-07 | 6593 | 活跃 |
| 75 | [wmux](https://github.com/openwong2kim/wmux) | 终端 TUI | Electron | 473 | MIT | 2026-03 | 终端 / TUI | 多家 CLI agent | 2026-12-07 | 3591 | 活跃 |
| 76 | [opensession](https://github.com/tellahq/opensession) | 桌面/Web | Electron | 429 | MIT | 2026-08 | 桌面 + Web | 多家 CLI agent | 2026-12-07 | 9745 | 活跃 |
| 77 | [Calyx](https://github.com/yuuichieguchi/Calyx) | 终端 TUI | **Swift 原生** | 370 | MIT | 2026-03 | macOS 终端 | 多家 CLI agent | 2026-12-07 | 1017 | 活跃 |
| 78 | [upcomputer](https://github.com/krl-gr/upcomputer) | 桌面/Web | Electron | 369 | MIT | 2026-02 | 桌面 + Web | 多家 CLI agent | 2026-11-25 | 14683 | 活跃 |
| 79 | [agentglass](https://github.com/SirAllap/agentglass) | 桌面/Web | Electron | 350 | MIT | 2026-07 | 桌面 + Web | 多家 CLI agent | 2026-11-18 | 3024 | 活跃 |
| 80 | [kander](https://github.com/dualface/kander) | 桌面/Web | **Go TUI** | 345 | MIT | 2026-09 | 桌面 | 多家 CLI agent | 2026-12-07 | 1070 | 活跃 |
| 81 | [termic](https://github.com/simion/termic) | 桌面/Web | **Tauri** | 344 | AGPL-3.0 | 2026-05 | 桌面 | 多家 CLI agent | 2026-12-07 | 2069 | 活跃 |
| 82 | [dev-3.0](https://github.com/h0x91b/dev-3.0) | 桌面/Web | **Electrobun** | 339 | Apache-2.0 | 2026-02 | 桌面 | 多家 CLI agent | 2026-12-07 | 2688 | 活跃 |
| 83 | [roamgate](https://github.com/powerfooI/roamgate) | 远程/移动 | **Web 应用** | 328 | MIT | 2026-08 | 手机 + Web | 未注明 | 2026-12-07 | 511 | 活跃 |
| 84 | [sculptor](https://github.com/imbue-ai/sculptor) | 桌面/Web | Electron | 289 | MIT | 2026-06 | 桌面 | Claude Code / Pi | 2026-12-06 | 2654 | 活跃 |
| 85 | [mulmoterminal](https://github.com/receptron/mulmoterminal) | 桌面/Web | **Web 应用** | 288 | MIT | 2026-06 | 桌面 + Web | 多家 CLI agent | 2026-12-07 | 9704 | 活跃 |
| 86 | [zuse](https://github.com/swarajbachu/zuse) | 桌面/Web | Electron | 252 | AGPL-3.0 | 2026-05 | 桌面 | 多家 CLI agent | 2026-11-23 | 891 | 活跃 |
| 87 | [threadbear](https://github.com/mikecann/threadbear) | 桌面/Web | **GPUI（Rust）** | 233 | MIT | 2026-10 | 桌面 | 多家 CLI agent | 2026-12-07 | 5177 | 活跃 |
| 88 | [claude-command-center](https://github.com/amirfish1/claude-command-center) | 桌面/Web | **Web 应用** | 228 | *FSL* | 2026-04 | 桌面 | 多家 CLI agent | 2026-12-07 | 8765 | 活跃 |
| 89 | [rove](https://github.com/Sma1lboy/rove) | 终端 TUI | Electron | 195 | MIT | 2026-05 | 终端 / TUI | 多家 CLI agent | 2026-12-07 | 5275 | 活跃 |
| 90 | [ouijit](https://github.com/ouijit/ouijit) | 桌面/Web | Electron | 185 | AGPL-3.0 | 2026-01 | 桌面 | 多家 CLI agent | 2026-12-03 | 599 | 活跃 |
| 91 | [dray](https://github.com/monorepo-labs/dray) | 桌面/Web | **Tauri** | 172 | Apache-2.0 | 2026-07 | 桌面 | 多家 CLI agent | 2026-12-07 | 1416 | 活跃 |
| 92 | [amux](https://github.com/andyrewlee/amux) | 终端 TUI | **Go TUI** | 170 | MIT | 2025-12 | 终端 / TUI | 多家 CLI agent | 2026-11-26 | 1129 | 活跃 |
| 93 | [GraphCode](https://github.com/scgopi/GraphCode) | 桌面/Web | **Swift 原生** | 167 | *FSL* | 2026-07 | macOS | 多家 CLI agent | 2026-11-29 | 2565 | 活跃 |
| 94 | [clideck](https://github.com/rustykuntz/clideck) | 远程/移动 | Electron | 161 | MIT | 2026-03 | 手机 | 多家 CLI agent | 2026-11-25 | 228 | 活跃 |
| 95 | [kangentic](https://github.com/Kangentic/kangentic) | 桌面/Web | Electron | 159 | AGPL-3.0 | 2026-02 | 桌面 | 多家 CLI agent | 2026-12-07 | 4941 | 活跃 |
| 96 | [friday-code](https://github.com/splashxmoon/friday-code) | 桌面/Web | Electron | 155 | MIT | 2026-10 | 桌面 | 多家 CLI agent | 2026-12-05 | 146 | 活跃 |
| 97 | [lpm](https://github.com/gug007/lpm) | 桌面/Web | **Tauri** | 154 | MIT | 2026-03 | 桌面 | Claude Code / Codex | 2026-12-07 | 2504 | 活跃 |
| 98 | [kanvibe](https://github.com/rookedsysc/kanvibe) | 桌面/Web | Electron | 152 | AGPL-3.0 | 2026-02 | 桌面 | 多家 CLI agent | 2026-12-07 | 1352 | 活跃 |
| 99 | [DAEX（原 ADE）](https://github.com/arul28/DAEX) | 桌面/Web | Electron | 148 | AGPL-3.0 | 2026-03 | 桌面 | 多家 CLI agent | 2026-12-07 | 4792 | 活跃 |
| 100 | [Sesori](https://github.com/sesori-ai/sesori_apps_monorepo) | 远程/移动 | **Flutter** | 147 | *FSL* | 2026-03 | 手机 | 多家 CLI agent | 2026-12-07 | 2902 | 活跃 |
| 101 | [Coral](https://github.com/cdknorow/coral) | 桌面/Web | **Web 应用** | 145 | Apache-2.0 | 2026-02 | 桌面 + Web | 多家 CLI agent | 2026-12-07 | 20980 | 活跃 |
| 102 | [agetor](https://github.com/alamops/agetor) | 桌面/Web | **Electrobun** | 144 | MIT | 2026-05 | 桌面 | 多家 CLI agent | 2026-12-04 | 561 | 活跃 |
| 103 | [open-walnut](https://github.com/EvanZhang008/open-walnut) | 远程/移动 | Electron | 143 | MIT | 2026-02 | Web | 多家 CLI agent | 2026-12-07 | 11501 | 活跃 |
| 104 | [muxflow](https://github.com/gal064/muxflow) | 远程/移动 | **GPUI（Rust）** | 125 | MIT | 2026-08 | 手机 | 多家 CLI agent | 2026-12-07 | 1765 | 活跃 |
| 105 | [Termexo](https://github.com/gemron/Termexo) | 终端 TUI | **Tauri** | 125 | MIT | 2026-07 | 终端 / TUI | 多家 CLI agent | 2026-12-07 | 333 | 活跃 |
| 106 | [goodboy](https://github.com/akhayam99/goodboy) | 桌面/Web | **Tauri** | 124 | *FSL* | 2026-05 | 桌面 | Claude Code / Codex | 2026-12-07 | 5203 | 活跃 |
| 107 | [helicon](https://github.com/HarjjotSinghh/helicon) | 桌面/Web | **Tauri** | 122 | MIT | 2026-09 | 桌面 + Web | 多家 CLI agent | 2026-12-01 | 488 | 活跃 |
| 108 | [thurbox](https://github.com/Thurbeen/thurbox) | 终端 TUI | **Rust TUI** | 122 | MIT | 2026-02 | 终端 / TUI | 多家 CLI agent | 2026-12-07 | 2104 | 活跃 |
| 109 | [tlbx](https://github.com/tlbx-ai/tlbx) | 远程/移动 | **.NET** | 121 | AGPL-3.0 | 2025-12 | 手机 + Web | 多家 CLI agent | 2026-12-07 | 5458 | 活跃 |
| 110 | [hub](https://github.com/icons8/hub) | 远程/移动 | **Python** | 118 | Apache-2.0 | 2026-11 | Web | 多家 CLI agent | 2026-12-07 | 313 | 活跃 |
| 111 | [reevesagents](https://github.com/mertkayacs/reevesagents) | 终端 TUI | **Node TUI** | 115 | Apache-2.0 | 2026-05 | 终端 / TUI | 多家 CLI agent | 2026-12-07 | 507 | 活跃 |
| 112 | [garcon](https://github.com/cfal/garcon) | 远程/移动 | **Tauri** | 111 | GPL-3.0 | 2026-03 | 手机 + Web | 多家 CLI agent | 2026-12-07 | 1358 | 活跃 |
| 113 | [Paneflow](https://github.com/ArthurDEV44/paneflow) | 终端 TUI | **GPUI（Rust）** | 109 | GPL-3.0 | 2026-04 | 桌面终端 | 多家 CLI agent | 2026-12-08 | 3013 | 活跃 |
| 114 | [intentic](https://github.com/intentic/intentic) | 远程/移动 | **Tauri** | 104 | MIT | 2026-07 | 手机 + Web | 多家 CLI agent | 2026-12-07 | 6397 | 活跃 |
| 115 | [tortie](https://github.com/gregce/tortie) | 桌面/Web | Electron | 97 | Apache-2.0 | 2026-08 | macOS | 多家 CLI agent | 2026-12-07 | 2196 | 活跃 |
| 116 | [claudette](https://github.com/utensils/claudette) | 桌面/Web | **Tauri** | 94 | MIT | 2026-03 | 桌面 | Claude Code / Codex | 2026-12-07 | 826 | 活跃 |
| 117 | [melon](https://github.com/ybouane/melon) | Agent IDE | **Swift 原生** | 93 | Apache-2.0 | 2026-06 | 桌面编辑器 | Claude Code / Codex | 2026-12-07 | 1767 | 活跃 |
| 118 | [daintree](https://github.com/daintreehq/daintree) | 桌面/Web | Electron | 91 | Apache-2.0 | 2025-11 | 桌面 | 多家 CLI agent | 2026-12-07 | 39681 | 活跃 |
| 119 | [loopyard](https://github.com/loopyard/loopyard) | 远程/移动 | **Elixir Phoenix** | 86 | AGPL-3.0 | 2026-03 | 手机 + Web | Claude Code | 2026-12-07 | 2198 | 活跃 |
| 120 | [novadeck](https://github.com/novadeck-org/novadeck) | 终端 TUI | Electron | 86 | GPL-3.0 | 2026-09 | 终端 / TUI | 多家 CLI agent | 2026-12-07 | 1374 | 活跃 |
| 121 | [codeany](https://github.com/codeany-ai/codeany) | 桌面/Web | **GPUI（Rust）** | 84 | MIT | 2026-11 | 桌面 | 多家 CLI agent | 2026-12-07 | 139 | 活跃 |
| 122 | [Agent Sessions](https://github.com/ozankasikci/agent-sessions) | 桌面/Web | **Tauri** | 82 | MIT | 2025-12 | macOS | 多家 CLI agent | 2026-11-23 | 149 | 活跃 |
| 123 | [codealong](https://github.com/codealong/codealong) | 桌面/Web | **Tauri** | 79 | Apache-2.0 | 2026-09 | 桌面 | 多家 CLI agent | 2026-12-07 | 3314 | 活跃 |
| 124 | [sillage](https://github.com/MarlBurroW/sillage) | 远程/移动 | Electron | 67 | MIT | 2026-07 | 手机 + Web | 多家 CLI agent | 2026-12-07 | 991 | 活跃 |
| 125 | [prometeu](https://github.com/prometeucorp/prometeu) | 桌面/Web | **Tauri** | 66 | MIT | 2026-08 | 桌面 | 多家 CLI agent | 2026-12-03 | 1304 | 活跃 |
| 126 | [summon](https://github.com/juan294/summon) | 终端 TUI | **Node CLI** | 65 | MIT | 2026-03 | 终端 / TUI | 未注明 | 2026-12-06 | 982 | 活跃 |
| 127 | [caprock](https://github.com/dspv/caprock) | 桌面/Web | **Tauri** | 63 | Apache-2.0 | 2026-08 | 桌面 + 移动 | 多家 CLI agent | 2026-12-07 | 2280 | 活跃 |
| 128 | [sikemux](https://github.com/nodelike/sikemux) | 桌面/Web | **GPUI（Rust）** | 62 | MIT | 2026-05 | 桌面 | 多家 CLI agent | 2026-12-07 | 11964 | 活跃 |
| 129 | [pockode](https://github.com/sijiaoh/pockode) | 远程/移动 | **Web 应用** | 57 | MIT | 2025-12 | Web | Claude Code / Codex | 2026-12-07 | 2092 | 活跃 |
| 130 | [podium](https://github.com/madeinorbit/podium) | 桌面/Web | **Tauri** | 55 | Apache-2.0 | 2026-06 | 桌面 | 多家 CLI agent | 2026-12-06 | 24633 | 活跃 |
| 131 | [threadlines](https://github.com/Threadlines/threadlines) | 桌面/Web | Electron | 54 | MIT | 2026-02 | 桌面 + Web | 多家 CLI agent | 2026-12-07 | 3287 | 活跃 |
| 132 | [clave](https://github.com/antasphere/clave) | 桌面/Web | Electron | 53 | MIT | 2026-02 | macOS | 多家 CLI agent | 2026-11-19 | 1876 | 活跃 |
| 133 | [ai4kanban](https://github.com/ai4kanban/ai4kanban) | 桌面/Web | **Node CLI** | 52 | Apache-2.0 | 2026-11 | 桌面 | 多家 CLI agent | 2026-12-07 | 112 | 活跃 |
| 134 | [muxel](https://github.com/ProjectHax/muxel) | 桌面/Web | **GPUI（Rust）** | 51 | GPL-3.0 | 2026-06 | 桌面 | 多家 CLI agent | 2026-12-07 | 1024 | 活跃 |
| 135 | [yardlet](https://github.com/zzunkie/yardlet) | 桌面/Web | **Swift 原生** | 49 | MIT | 2026-10 | macOS | 多家 CLI agent | 2026-12-07 | 1336 | 活跃 |
| 136 | [perch](https://github.com/asafofer/perch) | 桌面/Web | **Swift 原生** | 47 | MIT | 2026-10 | macOS | 多家 CLI agent | 2026-11-16 | 1123 | 活跃 |
| 137 | [TermLoop](https://github.com/feritzcan2/termloop) | 终端 TUI | **Swift 原生** | 46 | GPL-3.0 | 2026-08 | macOS 终端 | Claude Code / Codex | 2026-12-02 | 1007 | 活跃 |
| 138 | [flow](https://github.com/AixleHQ/flow) | 桌面/Web | **Web 应用** | 45 | Apache-2.0 | 2026-01 | 桌面 | 多家 CLI agent | 2026-12-07 | 2387 | 活跃 |
| 139 | [Navide](https://github.com/Navide-dev/Navide) | 桌面/Web | Electron | 45 | MIT | 2026-06 | 桌面 | 多家 CLI agent | 2026-12-07 | 6659 | 活跃 |
| 140 | [delegatus](https://github.com/Latand/delegatus) | 桌面/Web | **Web 应用** | 44 | MIT | 2026-07 | 桌面 + Web | 多家 CLI agent | 2026-12-07 | 5718 | 活跃 |
| 141 | [agent-console](https://github.com/buhuipao/agent-console) | 终端 TUI | **Rust TUI** | 42 | Apache-2.0 | 2026-07 | 终端 / TUI | 多家 CLI agent | 2026-12-03 | 69 | 活跃 |
| 142 | [warpforge](https://github.com/warpforgehq/warpforge) | 桌面/Web | **Tauri** | 42 | MIT | 2026-03 | 桌面 | 多家 CLI agent | 2026-12-07 | 1182 | 活跃 |
| 143 | [superagent-desktop](https://github.com/pungme/superagent-desktop) | 桌面/Web | Electron | 40 | MIT | 2026-07 | macOS | 多家 CLI agent | 2026-12-07 | 1859 | 活跃 |
| 144 | [Zoes](https://github.com/mingo023/zoes) | 桌面/Web | **GPUI（Rust）** | 40 | MIT | 2026-09 | 桌面 + 移动 | 多家 CLI agent | 2026-12-08 | 999 | 活跃 |
| 145 | [verde](https://github.com/JonathanRiche/verde) | 桌面/Web | **Zig 原生** | 39 | MIT | 2026-03 | 桌面 + Web | 多家 CLI agent | 2026-12-07 | 2376 | 活跃 |
| 146 | [volt](https://github.com/LeulAria/volt) | Agent IDE | Electron | 38 | MIT | 2025-10 | 桌面编辑器 | 多家 CLI agent | 2026-11-28 | 1689 | 活跃 |
| 147 | [fletch](https://github.com/fwdai/fletch) | Agent IDE | **Tauri** | 37 | AGPL-3.0 | 2026-05 | 桌面编辑器 | 多家 CLI agent | 2026-12-05 | 3672 | 活跃 |
| 148 | [reemoat](https://github.com/rends-east/reemoat) | 远程/移动 | **Tauri** | 33 | AGPL-3.0 | 2026-08 | Web | 多家 CLI agent | 2026-12-01 | 158 | 活跃 |
| 149 | [Trek](https://github.com/dokyit/Trek) | 桌面/Web | **GPUI（Rust）** | 31 | Apache-2.0 | 2026-10 | 桌面 | 多家 CLI agent | 2026-12-07 | 1935 | 活跃 |
| 150 | [specwithcode](https://github.com/anton-abyzov/specwithcode) | 桌面/Web | Electron | 30 | MIT | 2026-10 | 桌面 | 多家 CLI agent | 2026-12-07 | 3182 | 活跃 |
| 151 | [agent-session-manager-desktop](https://github.com/izll/agent-session-manager-desktop) | 桌面/Web | **Wails（Go）** | 30 | MIT | 2026-02 | 桌面 | 多家 CLI agent | 2026-12-03 | 727 | 活跃 |
| 152 | [spaceapp](https://github.com/oll4com/spaceapp) | 远程/移动 | **Web 应用** | 30 | MIT | 2026-07 | 手机 + Web | 多家 CLI agent | 2026-12-07 | 538 | 活跃 |
| 153 | [alas](https://github.com/mrmans0n/alas) | 桌面/Web | **Swift 原生** | 29 | MIT | 2026-04 | macOS | 多家 CLI agent | 2026-12-07 | 3255 | 活跃 |
| 154 | [pragma](https://github.com/pragma-sh/pragma) | 桌面/Web | **Tauri** | 29 | AGPL-3.0 | 2026-06 | 桌面 | 多家 CLI agent | 2026-11-29 | 1522 | 活跃 |
| 155 | [althar](https://github.com/AltharIDE/althar) | 桌面/Web | Electron | 28 | Apache-2.0 | 2026-09 | 桌面 | 多家 CLI agent | 2026-12-07 | 1097 | 活跃 |
| 156 | [vigil](https://github.com/butterlatte-zhang/vigil) | 终端 TUI | **Swift 原生** | 26 | GPL-3.0 | 2026-07 | macOS 终端 | 多家 CLI agent | 2026-11-23 | 16 | 活跃 |
| 157 | [pitwall](https://github.com/quanticstudios/pitwall) | 终端 TUI | **Go TUI** | 24 | MIT | 2026-10 | 终端 / TUI | 多家 CLI agent | 2026-12-06 | 842 | 活跃 |
| 158 | [Ferryx](https://github.com/Indosaram/ferryx) | 桌面/Web | **Tauri** | 23 | *自定义* | 2026-08 | 桌面 + Web | 多家 CLI agent | 2026-12-08 | 4693 | 活跃 |
| 159 | [skiff](https://github.com/solutionscay/skiff) | 桌面/Web | **Tauri** | 22 | MIT | 2026-09 | 桌面 | Claude Code / Codex | 2026-12-06 | 1939 | 活跃 |
| 160 | [squid](https://github.com/agent-squid/squid) | 桌面/Web | **Python** | 20 | MIT | 2026-05 | 桌面 + Web | 多家 CLI agent | 2026-12-07 | 1101 | 活跃 |
| 161 | [ateam](https://github.com/clawnify/ateam) | 桌面/Web | Electron | 20 | GPL-3.0 | 2026-06 | macOS | 多家 CLI agent | 2026-12-07 | 635 | 活跃 |
| 162 | [solenta](https://github.com/currentbits/solenta) | 桌面/Web | Electron | 20 | MIT | 2026-08 | 桌面 | 多家 CLI agent | 2026-11-28 | 2187 | 活跃 |
| 163 | [olympus-coder](https://github.com/martianacademy/olympus-coder) | 桌面/Web | Electron | 18 | Apache-2.0 | 2026-11 | 桌面 | 多家 CLI agent | 2026-12-05 | 106 | 活跃 |
| 164 | [pappardelle](https://github.com/chardigio/pappardelle) | 终端 TUI | **Node TUI** | 17 | MIT | 2026-01 | 终端 / TUI | 多家 CLI agent | 2026-12-04 | 486 | 活跃 |
| 165 | [evo-harness](https://github.com/evoelsewhere/evo-harness) | 桌面/Web | **Tauri** | 17 | Apache-2.0 | 2026-06 | 桌面 + Web | Cursor | 2026-12-07 | 2301 | 活跃 |
| 166 | [herduck](https://github.com/wenhanweime/herduck) | 终端 TUI | **Rust TUI** | 17 | AGPL-3.0 | 2026-08 | 终端 / TUI | 多家 CLI agent | 2026-11-10 | 75 | 活跃 |
| 167 | [MultiCC](https://github.com/lsjwzh/MultiCC) | 桌面/Web | Electron | 16 | MIT | 2026-02 | 桌面 | 多家 CLI agent | 2026-12-07 | 10505 | 活跃 |
| 168 | [agentworks](https://github.com/manishiitg/agentworks) | 桌面/Web | Electron | 16 | MIT | 2025-10 | 桌面 | 多家 CLI agent | 2026-12-07 | 18028 | 活跃 |
| 169 | [yardsort](https://github.com/joaoh82/yardsort) | 桌面/Web | **Tauri** | 15 | GPL-3.0 | 2026-09 | 桌面 | 多家 CLI agent | 2026-12-07 | 463 | 活跃 |
| 170 | [brow](https://github.com/efim0v/brow) | 桌面/Web | **Swift 原生** | 14 | GPL-3.0 | 2026-06 | macOS | Claude Code | 2026-11-29 | 538 | 活跃 |
| 171 | [task-handoff](https://github.com/edgestorage/task-handoff) | 桌面/Web | Electron | 13 | Apache-2.0 | 2026-07 | 桌面 + Web | 多家 CLI agent | 2026-12-07 | 476 | 活跃 |
| 172 | [hive](https://github.com/lucascaro/hive) | 终端 TUI | **Wails（Go）** | 11 | GPL-3.0 | 2026-03 | 终端 / TUI | 多家 CLI agent | 2026-12-03 | 850 | 活跃 |
| 173 | [infantry-ai](https://github.com/SuperiorSoft-LLC/infantry-ai) | 桌面/Web | **Tauri** | 11 | Apache-2.0 | 2026-10 | 桌面 | 多家 CLI agent | 2026-12-02 | 3597 | 活跃 |
| 174 | [agent-console](https://github.com/cyl-castillo/agent-console) | 桌面/Web | **Tauri** | 10 | AGPL-3.0 | 2026-05 | 桌面 | 多家 CLI agent | 2026-12-07 | 1147 | 活跃 |
| 175 | [gerdr](https://github.com/gerdr-dev/gerdr) | 桌面/Web | Electron | 10 | MIT | 2026-10 | 桌面 + Web + 移动 | 多家 CLI agent | 2026-12-07 | 1463 | 活跃 |
| 176 | [pando](https://github.com/xseman/pando) | 终端 TUI | **Go TUI** | 10 | Apache-2.0 | 2026-09 | 终端 / TUI | 多家 CLI agent | 2026-12-07 | 603 | 活跃 |
| 177 | [pohunek](https://github.com/zajca/pohunek) | 终端 TUI | **Rust CLI** | 10 | MIT | 2026-06 | 终端 / TUI | 多家 CLI agent | 2026-12-07 | 5361 | 活跃 |
| 178 | [craig](https://github.com/hallsamuel90/craig) | 终端 TUI | **Node CLI** | 8 | MIT | 2026-04 | 终端 / TUI | 多家 CLI agent | 2026-12-07 | 326 | 活跃 |
| 179 | [Abundio](https://github.com/emullernl/abundio) | 桌面/Web | **Tauri** | 8 | Apache-2.0 | 2026-03 | 桌面 | 多家 CLI agent | 2026-12-07 | 394 | 活跃 |
| 180 | [Vyb](https://github.com/FreHilm/Vyb) | 桌面/Web | Electron | 6 | MIT | 2026-04 | 桌面 | 多家 CLI agent | 2026-12-05 | 302 | 活跃 |
| 181 | [agent-feed](https://github.com/ryanlanciaux/agent-feed) | 桌面/Web | **Web 应用** | 6 | MIT | 2026-12 | 桌面 | 多家 CLI agent | 2026-12-03 | 2 | 活跃 |
| 182 | [Moonfold](https://github.com/Mr-Dark-debug/Moonfold) | 桌面/Web | Electron | 5 | MIT | 2026-02 | 桌面 + Web + 移动 | 多家 CLI agent | 2026-11-27 | 9984 | 活跃 |
| 183 | [shux](https://github.com/indrasvat/shux) | 终端 TUI | **Rust TUI** | 4 | MIT | 2026-02 | 终端 / TUI | Cursor | 2026-12-01 | 353 | 活跃 |
| 184 | [hmux](https://github.com/blmarket/hmux) | 终端 TUI | **Rust TUI** | 3 | ISC | 2026-09 | 终端 / TUI | 未注明 | 2026-12-05 | 2100 | 活跃 |
| 185 | [aiworks](https://github.com/netbka/aiworks) | 桌面/Web | **Node CLI** | 1 | MIT | 2026-10 | 桌面 | 多家 CLI agent | 2026-12-06 | 894 | 活跃 |
| 186 | [Reverie](https://github.com/craigtut/reverie) | 桌面/Web | **Tauri** | 1 | MIT | 2026-05 | macOS | Claude Code / Codex | 2026-12-06 | 447 | 活跃 |
| 187 | [loom](https://github.com/aidan-bailey/loom) | 终端 TUI | **Go TUI** | 0 | AGPL-3.0 | 2025-03 | 终端 / TUI | 多家 CLI agent | 2026-12-06 | 3536 | 活跃 |
| 188 | [Kotilo](https://github.com/kotilo-dev/kotilo) | 桌面/Web | **Tauri** | 0 | Apache-2.0 | 2026-10 | 桌面 | 多家 CLI agent | 2026-12-06 | 134 | 活跃 |

## 放缓（23）

| # | 项目 | 类型 | 框架 | Star | 许可证 | 亮相 | 平台 / 形态 | 支持的 agent | 最后更新 | 提交数 | 状态 |
| ---: | --- | --- | --- | ---: | --- | --- | --- | --- | --- | ---: | --- |
| 1 | [AionUi](https://github.com/iOfficeAI/AionUi) | 桌面/Web | Electron | 34695 | Apache-2.0 | 2025-08 | 桌面 + WebUI | 多家 CLI agent | 2026-11-05 | 6002 | 放缓 |
| 2 | [opcode](https://github.com/winfunc/opcode) | 桌面/Web | **Tauri** | 22489 | AGPL-3.0 | 2025-06 | 桌面 | Claude Code | 2026-11-06 | 220 | 放缓 |
| 3 | [remodex](https://github.com/Emanuele-web04/remodex) | 远程/移动 | **Swift 原生** | 3353 | Apache-2.0 | 2026-03 | Web | Codex / OpenCode | 2026-11-03 | 579 | 放缓 |
| 4 | [dmux](https://github.com/standardagents/dmux) | 终端 TUI | **Node TUI** | 1825 | MIT | 2025-08 | TUI（tmux） | 多家 CLI agent | 2026-08-16 | 747 | 放缓 |
| 5 | [Waku](https://github.com/egoist/waku) | 桌面/Web | **GPUI（Rust）** | 1632 | GPL-3.0 | 2026-07 | macOS | 多家 CLI agent | 2026-10-02 | 484 | 放缓 |
| 6 | [smux](https://github.com/ShawnPana/smux) | 终端 TUI | **Shell 脚本** | 1529 | MIT | 2026-02 | 终端 / TUI | 多家 CLI agent | 2026-10-05 | 35 | 放缓 |
| 7 | [CCManager](https://github.com/kbwo/ccmanager) | 终端 TUI | **Node TUI** | 1283 | MIT | 2025-06 | TUI | 多家 CLI agent | 2026-10-27 | 788 | 放缓 |
| 8 | [49Agents IDE](https://github.com/49-Agents/49-IDE) | Agent IDE | Electron | 592 | *BSL* | 2026-02 | 自托管 Web | 多家 CLI agent | 2026-09-07 | 376 | 放缓 |
| 9 | [Dorothy](https://github.com/Charlie85270/Dorothy) | 桌面/Web | Electron | 358 | MIT | 2026-01 | 桌面 | 多家 CLI agent | 2026-10-23 | 189 | 放缓 |
| 10 | [tempest](https://github.com/tempestai-dev/tempest) | 桌面/Web | **Tauri** | 202 | Apache-2.0 | 2026-06 | 桌面 | 多家 CLI agent | 2026-11-06 | 462 | 放缓 |
| 11 | [Shep](https://github.com/stumptowndoug/shep) | 终端 TUI | **Tauri** | 85 | MIT | 2026-03 | macOS 终端 | 多家 CLI agent | 2026-10-20 | 458 | 放缓 |
| 12 | [grove](https://github.com/thisguymartin/grove) | 终端 TUI | **Go TUI** | 80 | *未声明* | 2026-03 | 终端 / TUI | 多家 CLI agent | 2026-09-24 | 85 | 放缓 |
| 13 | [zaivern-code](https://github.com/tacyan/zaivern-code) | 桌面/Web | **egui（Rust）** | 58 | Apache-2.0 | 2026-07 | 桌面 | 多家 CLI agent | 2026-10-01 | 861 | 放缓 |
| 14 | [conductor-oss](https://github.com/charannyk06/conductor-oss) | 桌面/Web | **Web 应用** | 57 | Apache-2.0 | 2026-03 | 桌面 | 多家 CLI agent | 2026-08-27 | 1378 | 放缓 |
| 15 | [dockterm](https://github.com/munvard/dockterm) | 终端 TUI | Electron | 54 | MIT | 2026-06 | 终端 / TUI | Claude Code | 2026-10-13 | 420 | 放缓 |
| 16 | [vibecraft](https://github.com/rayzhudev/vibecraft) | 桌面/Web | Electron | 35 | Apache-2.0 | 2026-03 | 桌面 | Claude Code / Codex | 2026-11-04 | 37 | 放缓 |
| 17 | [agentdock](https://github.com/vishalnarkhede/agentdock) | 远程/移动 | **Web 应用** | 29 | MIT | 2026-02 | Web | Claude Code / Cursor | 2026-09-03 | 250 | 放缓 |
| 18 | [octomux](https://github.com/ShreyPaharia/octomux) | 桌面/Web | Electron | 27 | MIT | 2026-03 | 桌面 | 多家 CLI agent | 2026-08-27 | 1764 | 放缓 |
| 19 | [repomon](https://github.com/AliHamzaAzam/repomon) | 终端 TUI | **Tauri** | 25 | Apache-2.0 | 2026-05 | 终端 / TUI | Claude Code / Codex | 2026-10-04 | 1342 | 放缓 |
| 20 | [opentandem](https://github.com/opentandem/opentandem) | 远程/移动 | **Node CLI** | 22 | AGPL-3.0 | 2026-10 | 手机 + Web | 多家 CLI agent | 2026-11-05 | 4 | 放缓 |
| 21 | [agent-session-manager](https://github.com/izll/agent-session-manager) | 终端 TUI | **Go TUI** | 16 | MIT | 2025-12 | 终端 / TUI | 多家 CLI agent | 2026-09-25 | 71 | 放缓 |
| 22 | [alchemist-coder](https://github.com/Alekla0126/alchemist-coder) | 桌面/Web | Electron | 12 | AGPL-3.0 | 2026-09 | 桌面 | 多家 CLI agent | 2026-11-03 | 186 | 放缓 |
| 23 | [taskpods](https://github.com/yanairon/taskpods) | 终端 TUI | **Python** | 5 | MIT | 2025-08 | 终端 / TUI | 多家 CLI agent | 2026-10-08 | 129 | 放缓 |

## 停更（26）

| # | 项目 | 类型 | 框架 | Star | 许可证 | 亮相 | 平台 / 形态 | 支持的 agent | 最后更新 | 提交数 | 状态 |
| ---: | --- | --- | --- | ---: | --- | --- | --- | --- | --- | ---: | --- |
| 1 | [Void（已弃用）](https://github.com/voideditor/void) | Agent IDE | Electron | 28688 | MIT | 2024-09 | 桌面（VS Code 分支） | 自带 agent（任意模型） | 2026-06-02 | 2772 | 停更 |
| 2 | [Aperant](https://github.com/AndyMik90/Aperant) | 桌面/Web | Electron | 14629 | AGPL-3.0 | 2025-12 | 桌面 | Claude Code | 2026-06-14 | 1106 | 停更 |
| 3 | [1Code](https://github.com/21st-dev/1code) | 桌面/Web | Electron | 5556 | Apache-2.0 | 2026-01 | 桌面 | Claude Code / Codex | 2026-02-24 | 103 | 停更 |
| 4 | [VibeTunnel](https://github.com/amantus-ai/vibetunnel) | 远程/移动 | **Swift 原生** | 4709 | MIT | 2025-06 | 浏览器终端 | 任意终端 agent | 2026-08-05 | 2084 | 停更 |
| 5 | [CodexMonitor](https://github.com/Dimillian/CodexMonitor) | 桌面/Web | **Tauri** | 4385 | MIT | 2026-01 | 桌面 | Codex | 2026-03-26 | 972 | 停更 |
| 6 | [Automaker](https://github.com/AutoMaker-Org/automaker) | 桌面/Web | Electron | 3221 | MIT | 2025-12 | 桌面 + Web 看板 | 多家 CLI agent | 2026-05-22 | 2281 | 停更 |
| 7 | [Crystal（已弃用）](https://github.com/stravu/crystal) | 桌面/Web | Electron | 3131 | MIT | 2025-06 | 桌面 | Claude Code / Codex | 2026-02-26 | 672 | 停更 |
| 8 | [Collaborator](https://github.com/collabs-inc/collab-public) | 桌面/Web | Electron | 3084 | *FSL* | 2026-03 | 桌面画布 | 任意终端 agent | 2026-06-16 | 443 | 停更 |
| 9 | [Helmor](https://github.com/dohooo/helmor) | 桌面/Web | **Tauri** | 1330 | Apache-2.0 | 2026-04 | 桌面 | 多家 CLI agent | 2026-07-24 | 1831 | 停更 |
| 10 | [takopi](https://github.com/banteg/takopi) | 远程/移动 | **Python** | 1067 | MIT | 2025-12 | Telegram | 多家 CLI agent | 2026-05-25 | 382 | 停更 |
| 11 | [PearAI](https://github.com/trypear/pearai-app) | Agent IDE | Electron | 712 | MIT | 2024-10 | 桌面（VS Code 分支） | 自带 agent | 2025-05-15 | — | 停更 |
| 12 | [OpenADE](https://github.com/bearlyai/OpenADE) | 桌面/Web | Electron | 380 | *未声明* | 2026-02 | 桌面 | Claude Code / Codex | 2026-07-24 | 382 | 停更 |
| 13 | [crew44](https://github.com/getcrew44/crew44) | 桌面/Web | Electron | 351 | MIT | 2026-05 | 桌面 | 多家 CLI agent | 2026-06-11 | 218 | 停更 |
| 14 | [aizen](https://github.com/vivy-company/aizen) | 桌面/Web | **Swift 原生** | 312 | GPL-3.0 | 2025-10 | macOS | 多家 CLI agent | 2026-07-26 | 1523 | 停更 |
| 15 | [vibe-tree](https://github.com/sahithvibudhi/vibe-tree) | 桌面/Web | Electron | 273 | MIT | 2025-07 | 桌面 + Web | 多家 CLI agent | 2026-07-25 | 281 | 停更 |
| 16 | [constellagent](https://github.com/owengretzinger/constellagent) | 桌面/Web | Electron | 217 | *未声明* | 2026-02 | macOS | 未注明 | 2026-05-05 | 75 | 停更 |
| 17 | [openkanban](https://github.com/TechDufus/openkanban) | 终端 TUI | **Go TUI** | 158 | AGPL-3.0 | 2025-12 | 终端 / TUI | 多家 CLI agent | 2026-06-12 | 118 | 停更 |
| 18 | [Vigla](https://github.com/Kilbex/Vigla) | 桌面/Web | **Tauri** | 114 | Apache-2.0 | 2026-07 | 桌面 | 多家 CLI agent | 2026-07-27 | 8 | 停更 |
| 19 | [mozzie](https://github.com/usemozzie/mozzie) | 桌面/Web | **Tauri** | 48 | MIT | 2026-03 | 桌面 | 多家 CLI agent | 2026-03-12 | 23 | 停更 |
| 20 | [Tenex](https://github.com/Mockapapella/tenex) | 终端 TUI | **Rust TUI** | 47 | Apache-2.0 | 2025-11 | 终端 / TUI | 多家 CLI agent | 2026-07-28 | 495 | 停更 |
| 21 | [Codelane](https://github.com/faiyaz26/codelane) | 桌面/Web | **Tauri** | 19 | AGPL-3.0 | 2026-01 | 桌面 | 多家 CLI agent | 2026-03-27 | 530 | 停更 |
| 22 | [CrewBench](https://github.com/CrewBench/CrewBench) | 桌面/Web | Electron | 4 | Apache-2.0 | 2026-01 | 桌面 | 多家 CLI agent | 2026-01-27 | 25 | 停更 |
| 23 | [ade（alexsds）](https://github.com/alexsds/ade) | 桌面/Web | **GPUI（Rust）** | 4 | MIT | 2026-03 | 桌面 | 未注明 | 2026-04-23 | 351 | 停更 |
| 24 | [tumuxi](https://github.com/tlepoid/tumuxi) | 终端 TUI | **Go TUI** | 1 | MIT | 2025-12 | 终端 / TUI | 多家 CLI agent | 2026-03-30 | 340 | 停更 |
| 25 | [thane](https://github.com/MaranathaTech/thane) | 终端 TUI | **Swift 原生** | 1 | AGPL-3.0 | 2026-04 | macOS 终端 | 未注明 | 2026-05-25 | 18 | 停更 |
| 26 | [tmuy](https://github.com/nick1udwig/tmuy) | 终端 TUI | **Rust CLI** | 0 | *未声明* | 2026-03 | 终端 / TUI | Claude Code / Codex | 2026-03-20 | 50 | 停更 |

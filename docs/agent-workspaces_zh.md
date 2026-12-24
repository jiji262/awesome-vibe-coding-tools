# ADE（智能体开发环境）、CLI 工作台与手机控制对照

[English](agent-workspaces.md) · [返回清单](../README_zh.md)

快照日期：**2026-12-24**。星数通过 GitHub API 查询，是注明日期的历史值，不是实时徽章。共收录 **76 个仓库**，包含低星但相关的例外，以及历史项目。

## 范围与方法

综合 GitHub API 检索、网页调研与 ADE 生态目录核查，覆盖 ADE（智能体开发环境）、桌面 GUI 工作台、CLI 编排器、任务/团队控制台、ACP 客户端、终端复用器与手机/IM 桥接。候选仓库元数据、许可证正文、发布标签与文档均已逐一核对，以校准能力边界。这是注明日期的调研，不能保证穷尽 GitHub 上的所有项目。

最接近原始需求的是复用本机 Claude Code/Codex CLI（及主流 ACP harness）的工具。阅读时区分：

- **发现能力：** 检测已装可执行文件、识别运行中进程、导入历史记录，是三种不同能力。
- **Agent 与模型：** 换 API Provider/模型，不能直接证明换了持有会话的 CLI Agent。
- **交接方式：** 同一应用线程接力、携历史新建 Agent/thread、Bot 间工作流连线交接、恢复原生 Provider 会话，是不同契约。隐藏推理、工具状态、缓存和附件通常无法完整迁移。
- **手机能力：** 导入配置、手机浏览器、原生 App、控制同一桌面运行会话，不能互相替代。本地执行通常要求主机在线。
- **证据等级：** “未证实”表示本轮资料不足，不代表绝对不支持；没有逐个安装实测。已核验发布标签的能力会单独注明。

按原始需求，优先比较 **Agent Orchestrator、T3 Code 与 Paseo** 的已发布应用内会话中跨 Provider 交接（Kettu、Synara 与 SoduWork 文档亦宣称支持上下文交接或 harness 切换）；**Orca、Kettu、TaroBird、OpenChamber、Terax、AionUI 与 OpenBot** 的多 CLI ADE 与多端工作台；**Multica、Paperclip 与 Omnara** 的任务/团队/平台控制台。独立闭源商业 ADE（如 **GitKraken Kepler**、**Augment Intent**、**Agentastic** 与 **Conductor**）收录在[主清单](../README_zh.md#agent-workbenches)，不计入下方的开源 GitHub 仓库对照。下表保留邻近类、小众类和历史类，避免只展示推荐项目而隐藏检索结果。

## CLI 工作台与桌面 ADE (33)

| 项目 | 星数 | CLI 接入 / 定位 | Agent / 模型边界 | 手机 / 状态 | 许可 |
| --- | --- | --- | --- | --- | --- |
| [stablyai/orca](https://github.com/stablyai/orca) | 209,858 | 本机多 CLI ADE：worktree、Orca Bots、多仓库项目、可拖拽终端、Design Mode、AI Diff 归因、Linear/Jira、SSH、MCP 与 `orca` CLI | 支持选模型与热切 Codex 账号；同聊天跨 Agent 接力未证实；Threads 仍实验性 | iOS（App Store）/ Android（Google Play 与 APK）beta | MIT |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 110,419 | 控制已安装 CLI，复用已有订阅 | v0.1.17：多仓库项目、Workflows（beta）、线程分组/独立窗口（beta）、Subagents 面板、语音笔记、原生恢复已停线程、同应用线程预算内上下文交接、可选模型 | iOS / Android / Web | MIT |
| [multica-ai/multica](https://github.com/multica-ai/multica) | 61,628 | 桌面检测已装 CLI；issue、小队、运行管理与结构化提问卡片 | 模型调整影响后续 run；同会话跨 Agent 接力未证实 | Web；iOS 仅源码，尚未上架 | Multica License, additional restrictions |
| [iOfficeAI/AionUi](https://github.com/iOfficeAI/AionUi) | 35,006 | 自动发现本机 CLI；桌面与 WebUI 协作 | 按 Agent 选模型；独立会话；跨 Agent 接力未证实 | WebUI / 消息渠道 | Apache-2.0 |
| [getpaseo/paseo](https://github.com/getpaseo/paseo) | 28,790 | 自动发现原生 CLI Provider（含 Claude、Codex、Antigravity、Copilot、OpenCode、Pi、Mistral Vibe `vibe-acp`）；多主机工作台 | v0.19.0–v0.22.4：基于主机 SQLite 时间线（`paseo.db`）的会话内跨 Provider 切换与预算内交接、主机持久化队列及通知预览隐藏 | iOS / Android / Web | Apache-2.0（第三方组件各依原许可） |
| [slopus/happy](https://github.com/slopus/happy) | 25,190 | 桌面/手机 Agent 工作台；可配置原生执行引擎 | 默认自有执行循环；不兼容引擎通过交接重建上下文；旧 CLI 进入维护期 | iOS / Android / Web | MIT |
| [openbot-hub/openbot](https://github.com/openbot-hub/openbot) | 19,140 | 本地优先桌面工作台（由 `nightly-labs/openbot` 迁移），支持 Codex、Claude、Grok、OpenCode、Gemini、Cursor、Cline、Kimi、Devin、Copilot 与 ACP Agent | 每 Agent 独立工作区、任务队列与内置浏览器；同聊天跨 Agent 接力未证实；默认全权限执行 | Web（`openbot.run/app`）/ iPhone App（WebRTC） | PolyForm Noncommercial 1.0.0（商业用途需授权） |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,684 | Paradev（原 Superset，桌面 v2.0.x）：CLI ADE，集成 worktree、终端、审查与预览 | 换 Agent 会开新会话；macOS 为主，Linux 实验，暂无 Windows 包 | iPhone / iPad：Pro | MIT |
| [OrchestratorInc/agent-orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) | 16,161 | 自动检测本机 CLI；任务、worktree 与审查 | v0.14.6–v0.16.2：空闲本地会话可换 Agent/模型；历史有预算；云会话不支持切换 | iOS / Android | Apache-2.0 |
| [siteboon/claudecodeui](https://github.com/siteboon/claudecodeui) | 15,119 | CloudCLI：本机 Claude、Codex、Cursor、OpenCode 的 Web UI | 自动发现已有会话；可选模型；新聊天选择 Provider | 浏览器 / PWA | AGPL-3.0 |
| [openchamber/openchamber](https://github.com/openchamber/openchamber) | 14,004 | 开源 ADE（桌面、Web/PWA、VS Code、移动端），内置 OpenCode 并通过 Claude Agent 接入本机 Claude Code，支持 Lead 编排、Session Goals 与扩展生态 | 内置 OpenCode 并接入 Claude Agent；多模型并行对比不等于同会话跨 CLI 原生交接 | iOS TestFlight / Android canary APK / Web PWA | MIT |
| [EKKOLearnAI/ekko-studio](https://github.com/EKKOLearnAI/ekko-studio) | 12,133 | 检测并启动本机 CLI；Global 模式复用原配置 | 多 Agent/模型工作台；同会话跨 Agent 接力未证实 | App / Web 连接 | BUSL-1.1 |
| [omnigent-ai/omnigent](https://github.com/omnigent-ai/omnigent) | 11,924 | 带 UI 与共享会话的 CLI meta-harness | 会话内可选模型；多 Agent 协作不等于主引擎接力；原生 wrapper 不支持 Windows | 终端 / Web / 手机 | Apache-2.0 |
| [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork) | 10,360 | 自托管团队多 harness 工作台（Pi、OpenCode、DeepSeek Harness、Qwen Code、Kimi Code、Codex） | 文档宣称支持会话中切换 harness 保留历史与工作区及云端交接；精确 Provider 状态迁移语义未核实 | Web 与手机端开发中 | MITNC-1.0（`MIT + NO CLAUDE 许可`，排除 Anthropic） |
| [crynta/terax-ai](https://github.com/crynta/terax-ai) | 9,538 | 轻量 Rust/Tauri 2 终端优先 ADE，直接运行未修改的本机 Claude Code 与 Codex，集成 worktree、Git 图谱、diff 审查与 Web 预览 | Claude Code 与 Codex 可互起真实会话、移交任务并回报结果；属于分会话接力而非原位换引擎 | 仅桌面（macOS / Linux / Windows） | Apache-2.0 |
| [get-bb/bb](https://github.com/get-bb/bb) | 7,046 | 多 CLI IDE、共享服务器与执行主机 | 已发布的接力会新建 thread 并引用旧 thread，复用工作区 | Web；Android alpha | MIT |
| [op7418/CodePilot](https://github.com/op7418/CodePilot) | 6,555 | 本机 Claude、Codex 与 Antigravity（`agy`）运行时与多 Provider 助手 | v0.70.1 首次执行后仍锁定运行时；可在该运行时内换模型/Provider | 消息平台桥接 | BUSL-1.1 |
| [generalaction/emdash](https://github.com/generalaction/emdash) | 6,404 | 自动发现本机 CLI；桌面 ADE，集成 worktree、工单导入（Linear/GitHub/Jira/GitLab）、审查与 SSH | 按任务/聊天选择 Agent；跨 Agent 历史移交未证实 | 专用手机控制未证实 | Apache-2.0 |
| [tiann/hapi](https://github.com/tiann/hapi) | 5,690 | CLI wrapper 与自托管远程会话控制 | Claude/Codex 可按模式限制换模型；跨 Agent 接力未证实 | PWA / Telegram；原生端需构建 | AGPL-3.0 |
| [Orkas-AI/Orkas](https://github.com/Orkas-AI/Orkas) | 5,433 | 本地优先桌面 AI 团队，Commander 协同内置专家角色与已装 Claude Code、Codex、OpenCode、OpenClaw、Hermes-Agent | Commander 与内置专家共用模型配置；外部 CLI 以独立本机会话运行 | 桌面（macOS / Windows）；手机端未证实 | MIT |
| [spacering-net/codeg](https://github.com/spacering-net/codeg) | 5,066 | 多 CLI ACP 工作台；桌面 / Web / Docker | 文档宣称历史导入/恢复/交接；同线程切换语义未核实 | iOS / Android APK | Apache-2.0 |
| [golutra/golutra](https://github.com/golutra/golutra) | 3,893 | Tauri 桌面多 CLI 编排 | 同会话接力未证实；README 与许可的商业使用表述存在差异 | 手机控制仍列为 Upcoming | BUSL-1.1 |
| [RunMaestro/Maestro](https://github.com/RunMaestro/Maestro) | 3,696 | 桌面本机 CLI 会话、worktree、自动化与群聊 | 跨 Agent 咨询/群聊不等于切换同一原生会话 | Web / 局域网 / 隧道 | AGPL-3.0 |
| [happier-dev/happier](https://github.com/happier-dev/happier) | 2,886 | 检测已有 CLI；加密多设备控制 | 可控制模型；同会话跨 Agent 接力明确尚未发布 | iOS / Android / Web / 桌面 | MIT |
| [Emanuele-web04/synara](https://github.com/Emanuele-web04/synara) | 2,470 | 本地优先桌面 ADE，复用本机已装 Codex、Claude Code、Cursor 等运行环境，提供托管 worktree 与作用域 MCP | 文档宣称支持跨工具链保留项目上下文的 Provider 交接；精确同会话原生状态语义未核实 | 桌面；专用手机控制未证实 | MIT |
| [supabitapp/supacode](https://github.com/supabitapp/supacode) | 2,405 | 原生 macOS 终端/worktree 控制台 | Claude/Codex/Copilot hooks；需 macOS 26+；同聊天接力未证实 | 手机支持未证实 | FSL-1.1-ALv2 |
| [nimbalyst/nimbalyst](https://github.com/nimbalyst/nimbalyst) | 2,234 | 本机 Claude/Codex 可视化工作区；Crystal 后继 | 并行会话与模型/Provider 选择；同线程跨 Agent 接力未证实 | iPhone / iPad；Android 计划中 | MIT |
| [KettuAI/Kettu](https://github.com/KettuAI/Kettu) | 2,155 | 本地优先桌面 ADE，支持 50 个编程智能体（原生接入 Claude Code、Codex、OpenCode、Pi、Cline、DeepSeek Harness、ZCode + 43 个 ACP harness），最多 9 分屏、自动 worktree、diff/命令审批、交互制品、远程桌面串流与插件市场 | 复用本机 CLI/订阅；文档宣称支持上下文交接、分叉与回合中纠偏；精确同线程原生状态迁移未核实 | iOS/iPadOS SwiftUI（TestFlight beta）、Android APK、社区鸿蒙 NEXT、端到端加密 Web（`app.kettu.sh`）与自托管中继 | AGPL-3.0（`LICENSE-EXCEPTION` 含非 AGPL 的 affectUI 豁免；插件 API 为 MIT） |
| [maddada/Ghostex](https://github.com/maddada/Ghostex) | 1,925 | Rust/GPUI 多 CLI 原生工作台 | 宣称任务中可交接；同会话上下文契约未核实 | Android APK / iOS TestFlight | MIT |
| [flyhero/antumi](https://github.com/flyhero/antumi) | 1,400 | 本机 CLI 检测、聊天、任务看板与额度 | Agent 移交可见文本；切回可恢复其原生会话；可选模型 | Android APK / 鸿蒙未签名 HAP（端到端加密） | AGPL-3.0（已由 Apache-2.0 变更为 AGPL-3.0） |
| [kdlbs/kandev](https://github.com/kdlbs/kandev) | 1,328 | 多 CLI 运行时的看板/流水线 ADE | 可能使用托管运行时；按步骤配置 Agent/模型；同聊天接力未证实 | 浏览器，经 VPN / 隧道 | AGPL-3.0 |
| [johannesjo/parallel-code](https://github.com/johannesjo/parallel-code) | 1,139 | 本地桌面 ADE（macOS / Linux），在独立 worktree（可选 Docker）中并行运行已装 Claude Code、Codex、OpenCode、Copilot CLI 与 Antigravity CLI 并内置 diff/合并审查 | 按任务/worktree 选定 Agent；同聊天跨 Agent 迁移未证实 | 扫码配对手机浏览器 / Android App（Wi-Fi 或 Tailscale） | MIT |
| [cloveric/tarobird](https://github.com/cloveric/tarobird) | 885 | 开源自托管 IM 风格 ADE，运行官方本机 CLI（Codex、Claude Code、DeepSeek Harness、Kimi Code、Antigravity、Pi、OpenCode `opencode acp`），支持多主机私网、多 Bot 群聊、ADHD 多窗格面板（最多 12 格）、可视化工作流画布、Superagent 委派与远程控屏 | 每个 Bot 绑定独立引擎、模型与工作区；可视化工作流边（`handoff`、`broadcast`、`merge`）在 Bot/会话间传递提示与文件，而非原位切换单个原生 CLI 会话 | iOS（App Store 与 TestFlight）/ Android（Google Play 与 APK）/ Web / macOS / Windows / Linux | AGPL-3.0 |

## 终端工作区与手机桥接 (14)

| 项目 | 星数 | CLI 接入 / 定位 | Agent / 模型边界 | 手机 / 状态 | 许可 |
| --- | --- | --- | --- | --- | --- |
| [warpdotdev/warp](https://github.com/warpdotdev/warp) | 66,421 | 内置 Agent 与外部 CLI 支持的智能终端 ADE | 运行外部 CLI 不代表跨 Agent 原生会话迁移 | 远程能力依赖相应服务 | AGPL-3.0 / MIT components |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 56,325 | 持久化终端运行时；识别运行中 Agent 活动 | 进程/状态识别与安装扫描不同；模型由各 CLI 控制 | SSH；社区客户端 Ovis / Collie | Apache-2.0 |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,306 | macOS 终端、工作区、浏览器与 Agent 通知 | 独立 CLI 进程；同聊天接力未证实；客户端/服务器许可不同 | 付费 iOS TestFlight beta | GPL-3.0-or-later client; BUSL server directories |
| [chenhg5/cc-connect](https://github.com/chenhg5/cc-connect) | 16,739 | 将已装 CLI Agent 桥接到消息平台 | /switch 选择会话；/provider 选择 API 服务，不代表 CLI 引擎交接 | 微信 / 飞书 / Telegram 等 | MIT |
| [smtg-ai/claude-squad](https://github.com/smtg-ai/claude-squad) | 9,015 | tmux + worktree 本机多 CLI 管理器 | 按会话选 profile；同聊天跨 Agent 接力未证实 | 未确认专用手机端 | AGPL-3.0 |
| [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou) | 7,742 | Mac 刘海区与 Windows/Linux 顶栏伴侣，监控并审批 Claude、Codex、Cursor、Gemini、Antigravity 与 Copilot | 支持会话审批与内置多 Provider 聊天；跨 CLI 原生会话交接未证实 | iPhone TestFlight（iCloud 实时活动）/ Android APK（局域网） | 代码 MIT；名称与素材保留所有权利 |
| [agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires) | 5,513 | 多 CLI TUI + Web，集成 tmux、worktree 与 diff | 按会话选 Agent；跨 Agent 接力未证实；Windows 需 WSL2 | 手机浏览器 | MIT |
| [amantus-ai/vibetunnel](https://github.com/amantus-ai/vibetunnel) | 4,711 | 浏览器远程控制终端会话 | 包装任意命令；不提供结构化多 Agent 对话迁移 | 浏览器；最新发布仍为 beta | MIT |
| [SeemSeam/claude_codex_bridge](https://github.com/SeemSeam/claude_codex_bridge) | 3,654 | 通过 tmux / WezTerm 进行可见多 CLI 协作 | 切换 Agent/窗口并发消息；同会话换引擎未证实 | Android 控制器 APK | AGPL-3.0 |
| [awslabs/cli-agent-orchestrator](https://github.com/awslabs/cli-agent-orchestrator) | 2,029 | AWS Labs 基于 tmux 的多 CLI 编排器，协调 Kiro CLI、Claude Code、Codex CLI 与 Antigravity CLI，提供 Claude/Codex 插件市场接入 | 主管/子代理交接通过拉起或通知独立 tmux 会话实现，而非同会话原位换引擎 | 未确认专用手机端 | Apache-2.0 |
| [standardagents/dmux](https://github.com/standardagents/dmux) | 1,835 | 并行 CLI Agent 的 tmux/worktree 复用器 | 可同时启动多 Agent、原生续会话；跨 Agent 迁移未证实 | 未确认专用手机端 | MIT |
| [asheshgoplani/agent-deck](https://github.com/asheshgoplani/agent-deck) | 1,449 | 基于 tmux 的多智能体 TUI 编排器，支持 Claude Code、Codex、Gemini CLI、Antigravity、OpenCode、Kimi 与 Pi，带分组、分叉、worktree 与成本追踪 | `session send` 在运行中会话间传递指令；按各 harness 原生分叉；同会话跨引擎迁移未证实 | Conductor / 远程工作流；移动端形态请查阅文档 | MIT |
| [kbwo/ccmanager](https://github.com/kbwo/ccmanager) | 1,293 | 面向 worktree 的 CLI 会话管理器（不依赖 tmux），支持 Claude Code、Gemini、Codex、Cursor、Copilot、Cline、OpenCode 与 Kimi | 支持在 worktree 间复制 Claude Code 会话数据；跨引擎同会话迁移未证实 | 未确认专用手机端 | MIT |
| [K9i-0/sozoro](https://github.com/K9i-0/sozoro) | 1,145 | Sozoro（原 CC Pocket）：自托管、移动优先 ADE，通过本机 Bridge 控制 Claude/Codex/Antigravity | Claude 订阅登录需显式启用 Bridge 选项；同会话换 Agent 未证实 | iOS / Android；macOS 应用；Windows/Linux 实验版 | MIT |

## 任务与团队控制台 (5)

| 项目 | 星数 | CLI 接入 / 定位 | Agent / 模型边界 | 手机 / 状态 | 许可 |
| --- | --- | --- | --- | --- | --- |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 124,080 | 任务、角色、预算、审批与本机 CLI adapters | Agent 配置与续会话；同聊天换引擎未证实；聊天仍实验性 | 适配手机的管理界面 | MIT |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 96,264 | Agent Canvas 运行 OpenHands 与第三方 CLI/ACP Agent | 本地 / Docker / 远程后端；模型 profiles；原 CLI 跨 Agent 迁移未证实 | Web 前端；原生手机端未证实 | MIT core; check enterprise components |
| [humanlayer/humanlayer](https://github.com/humanlayer/humanlayer) | 13,080 | 机器 daemon 与 Claude/Codex/OpenCode/Pi 团队工作台 | 任务/计划/审查；同会话换引擎未证实；自托管指南尚不完整 | 桌面 / Web；手机支持未证实 | Apache-2.0 |
| [builderz-labs/mission-control](https://github.com/builderz-labs/mission-control) | 6,602 | 自托管任务、运行审查、花费与运行时发现 | Adapter 深度不一；实时会话消息依赖 gateway；schema/API 仍 alpha | 专用手机支持未证实 | MIT |
| [omnara-ai/omnara](https://github.com/omnara-ai/omnara) | 3,514 | 可自托管的托管式 Agent 平台与 SDK（`@omnara/sdk`），跨机器运行 Agent 并内置工具、密钥、权限与流式输出 | 定位为托管运行平台与 API，非本机已装 CLI 桌面包装器；跨 CLI 会话迁移未证实 | Web / Omnara Cloud；原生移动端随版本而异 | Apache-2.0 |

## 邻近工具：执行模型或范围不同 (13)

| 项目 | 星数 | CLI 接入 / 定位 | Agent / 模型边界 | 手机 / 状态 | 许可 |
| --- | --- | --- | --- | --- | --- |
| [anomalyco/opencode](https://github.com/anomalyco/opencode) | 235,860 | 自有编程 Agent，提供终端、Rust TUI 预览、桌面与 IDE 界面 | 多模型后端，不是发现 Claude/Codex CLI 的包装器 | 服务器 / Web 路径，按部署核实 | MIT |
| [farion1231/cc-switch](https://github.com/farion1231/cc-switch) | 163,731 | CLI 安装、Provider、MCP、Skills 与会话工具 | 配置管理器；通过 CLI 命令恢复；配置同步不等于手机控制 | 未证实对话远程控制 | MIT |
| [aaif-goose/goose](https://github.com/aaif-goose/goose) | 58,168 | 自有 Agent 与 Claude/Codex ACP Provider | ACP 续会话/分叉有限制；当前桌面版已移除旧手机隧道 | Roaming 仍实验性，旧手机配对已移除 | Apache-2.0 |
| [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) | 54,770 | 聊天/知识库/Agent；Code Mate 检测并启动本机 CLI | Code Mate 打开系统终端；手机配对仅导入配置 | 有手机 App；配对不含历史或 Agent 遥控 | AGPL-3.0 |
| [different-ai/openwork](https://github.com/different-ai/openwork) | 24,872 | 基于 OpenCode 的 Cowork 桌面，支持 Skills、MCP 与多模型 | 外部 CLI 的 MCP 集成不等于本机多 CLI 编排 | 手机接续未证实 | MIT core; enterprise directory separate |
| [winfunc/opcode](https://github.com/winfunc/opcode) | 22,501 | Claude Code GUI；由 Claudia 改名 | 仅 Claude；v0.2.0 发布于 2025-08-31；勿与旧名重复计数 | 手机控制未证实 | AGPL-3.0 |
| [YishenTu/claudian](https://github.com/YishenTu/claudian) | 16,374 | Obsidian 内的多 CLI Agent 插件 | 依赖桌面 Obsidian；共享记忆不等于原生会话迁移 | 仅桌面 | MIT |
| [eigent-ai/eigent](https://github.com/eigent-ai/eigent) | 16,062 | 基于 CAMEL 的桌面 Cowork 与角色 Agent 团队 | 自有 Agent 框架；编排已装 Claude/Codex CLI 未证实 | 手机控制未证实 | Apache-2.0 |
| [NanmiCoder/cc-haha](https://github.com/NanmiCoder/cc-haha) | 15,920 | 自带 Agent 的桌面、worktree、团队与电脑操作 | 内置 claude-haha 引擎；商业软件/接单用途须核查授权 | H5 / 微信 / 飞书 / 钉钉 | Custom Community Source |
| [fathah/hermes-desktop](https://github.com/fathah/hermes-desktop) | 14,711 | 面向 Hermes Agent 的桌面伴侣 | 聚焦单一 Agent，不是通用本机 Claude/Codex CLI 工作台 | 本轮未核实 | MIT |
| [AndyMik90/Aperant](https://github.com/AndyMik90/Aperant) | 14,637 | Aperant（原 Auto Claude）：自主多智能体看板/worktree 桌面应用，支持最多 12 个并行终端与 QA 循环 | 偏向 Claude 框架；2.x 桌面端进入维护模式，正重构 3.0；通用多 CLI 编排未证实 | 仅桌面 | AGPL-3.0 |
| [stagewise-io/stagewise](https://github.com/stagewise-io/stagewise) | 6,840 | 自带 Agent 的 IDE，集成实时浏览器与调试工具 | BYOK/API 模型；编排已装 Claude/Codex CLI 未证实 | 手机控制未证实 | AGPL-3.0 |
| [coder/xum](https://github.com/coder/xum) | 2,095 | Xum，原 Mux；本地/SSH 工作区与多模型 | 自有 Agent 执行循环，不是 Claude/Codex CLI 壳 | server mode 响应式 Web UI | AGPL-3.0 |

## 弃用、归档或停止商业维护的参考项目 (5)

| 项目 | 星数 | CLI 接入 / 定位 | Agent / 模型边界 | 手机 / 状态 | 许可 |
| --- | --- | --- | --- | --- | --- |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 29,079 | 多编程 Agent 的任务/worktree/审查工作台 | 2026-04-10 宣布公司关闭；转社区/本地形态继续 | 旧托管远程服务退出 | Apache-2.0 |
| [21st-dev/1code](https://github.com/21st-dev/1code) | 5,549 | 使用内置运行时的 Claude/Codex 工作台 | 2026-07-07 归档；换 Agent 会携历史创建新聊天 | 云 Agent PWA，未证实接管本机会话 | Apache-2.0 |
| [stravu/crystal](https://github.com/stravu/crystal) | 3,133 | 原 Claude/Codex 会话与 worktree 管理器 | 2026 年 2 月弃用；后继为 Nimbalyst；未归档不等于仍维护 | 手机能力以新产品文档为准 | MIT |
| [fynnfluegge/agtx](https://github.com/fynnfluegge/agtx) | 1,770 | 面向 Claude Code、Codex、Cursor 与 Grok 的终端黑板 ADE | 作者虽未归档仓库，但已公告停止活跃开发并转向原生 tmux + 自定义扩展（`claude-tmux-resurrect`） | 扫码配对可安装 Web 看板（`serve`） | Apache-2.0 |
| [sugyan/claude-code-webui](https://github.com/sugyan/claude-code-webui) | 1,138 | 仅 Claude 的浏览器界面 | 2026-05-29 归档；非当前多 CLI 替代品 | 浏览器 | MIT |

## 小众项目与观察工具：保留，但不冒充高星同类 (6)

| 项目 | 星数 | CLI 接入 / 定位 | Agent / 模型边界 | 手机 / 状态 | 许可 |
| --- | --- | --- | --- | --- | --- |
| [kzahel/yepanywhere](https://github.com/kzahel/yepanywhere) | 573 | 检测本机 CLI 与会话的手机 Web 客户端 | 主要支持 Claude/Codex；其余实验性；跨 Agent 接力未证实 | Web；原生手机端开发/计划中 | MIT |
| [rebornix/Agmente](https://github.com/rebornix/Agmente) | 552 | ACP / Codex app-server 的 iOS 客户端 | 远程协议客户端；桌面 CLI 检测与引擎交接未证实 | iOS | MIT |
| [formulahendry/acp-ui](https://github.com/formulahendry/acp-ui) | 534 | 跨平台 ACP 客户端，桌面/Web/Android | 需单独配置 Adapter；手机/Web 需要远程 WebSocket | Android APK；iOS 需构建 | MIT |
| [pugliatechs/polpo](https://github.com/pugliatechs/polpo) | 47 | 多 CLI 手机控制台与会话浏览器 | 规模很小；跨 Agent 上下文迁移未证实 | Web 控制台 | MIT |
| [Ericonaldo/AgentMonitor](https://github.com/Ericonaldo/AgentMonitor) | 36 | Claude/Codex 执行与监控控制台 | 规模很小；GitHub 元数据未识别许可证 | 浏览器 / relay | License not identified |
| [CHATS-lab/VibeLens](https://github.com/CHATS-lab/VibeLens) | 21 | 本地多 Agent 日志回放与分析 | 仅观察分析，不是执行控制；低星辅助工具 | 未核实 | MIT |

## 关键证据与版本边界

1. **Agent Orchestrator：** [v0.14.6 release](https://github.com/OrchestratorInc/agent-orchestrator/releases/tag/v0.14.6) 已发布 Agent 切换并移除 Developer mode 限制（后续已迭代至 `v0.16.2`）。[切换规则](https://docs.orchestrator.inc/guides/per-role-agents/#switch-agents-mid-session) 要求本地会话空闲，云会话不能切。[标签内交接实现](https://github.com/OrchestratorInc/agent-orchestrator/blob/v0.14.6/backend/internal/domain/handoff_note.go) 会按预算截取历史，并可回查保存的记录；不是原生状态无损迁移。
2. **T3 Code：** [v0.1.2 交接契约](https://github.com/pingdotgg/t3code/blob/v0.1.2/docs/user/portable-handoffs.md) 在应用线程内移交选定历史，不复制推理、工具调用状态与附件；[v0.1.10](https://github.com/pingdotgg/t3code/releases/tag/v0.1.10) 新增对已停止 Claude、Codex、OpenCode 与 Cursor 线程的原生恢复（native resume）及 T3 Connect 主机设备审批；[v0.1.12](https://github.com/pingdotgg/t3code/releases/tag/v0.1.12)–[v0.1.13](https://github.com/pingdotgg/t3code/releases/tag/v0.1.13) 增加多仓库项目、持久化 Workflows（beta）及跨机 Linked threads；[v0.1.16](https://github.com/pingdotgg/t3code/releases/tag/v0.1.16)–[v0.1.17](https://github.com/pingdotgg/t3code/releases/tag/v0.1.17) 新增线程分组（beta）、独立线程窗口（beta）、Subagents 面板、语音笔记、终端浏览器跳转、按仓库选 GitHub 账号与 Broadcast 模式（beta）。
3. **Orca：** [v1.4.321](https://github.com/stablyai/orca/releases/tag/v1.4.321) 与 [Orca Bots](https://orca.dev/bots) 将隔离 worktree、Ghostty 级可拖拽终端、Design Mode、AI Diff 归因、Linear/Jira 抽屉与 `orca` CLI 自动化，同可由聊天、邮件、issue 或日程触发的自主 Bots 结合。[Orca 手机文档](https://orca.dev/docs/mobile) 确认原生 iOS（App Store）与 Android（Google Play 及 APK）伴侣端目前仍明确标注为 beta。
4. **Kettu 与 TaroBird：** [Kettu README](https://github.com/KettuAI/Kettu#readme)（`v0.1.105`）记录了 7 个原生 CLI 集成与 43 个 ACP harness、最多 9 分屏、上下文交接/分叉、交互制品预览，以及端到端加密的 iOS（TestFlight）、Android APK、社区鸿蒙 NEXT 与 Web 客户端。[TaroBird README](https://github.com/cloveric/tarobird#readme) 与[引擎详情文档](https://github.com/cloveric/tarobird/blob/main/docs/details.md)（`v1.14.1`）说明直接调度官方本机 CLI（`codex`、`claude`、`kimi`、`dsh`、`agy`、`pi`、`opencode acp`），提供 App Store iOS、Google Play Android、Web 与跨主机 Bot 间可视化工作流交接（`handoff`/`broadcast`/`merge`），每个 Bot 绑定独立引擎与工作区。
5. **Paseo / bb / Antumi / Happier / CodePilot：** [Paseo v0.19.0](https://github.com/getpaseo/paseo/releases/tag/v0.19.0)（[PR #11410](https://github.com/getpaseo/paseo/pull/11410)）至 [v0.22.4](https://github.com/getpaseo/paseo/releases/tag/v0.22.4) 基于主机持久化 SQLite 时间线（`paseo.db`）支持同聊天会话内跨 Provider 切换与预算内交接，新增 Mistral Vibe（`vibe-acp`）与可选推送预览隐藏。[bb 稳定版交接实现](https://github.com/get-bb/bb/blob/desktop-v0.47.1/packages/client-core/src/prompt/thread-handoff-request.ts) 会创建引用旧 thread 的新 thread。[Antumi 架构](https://github.com/flyhero/antumi/blob/main/docs/ARCHITECTURE.md) 与[手机端文档](https://github.com/flyhero/antumi/blob/main/docs/MOBILE.md) 记载了可见历史交接与端到端加密的 Android/鸿蒙客户端。[Happier 专项文档](https://docs.happier.dev/sessions/continue-with-another-agent) 明确标注跨 Agent 接力尚未发布。[CodePilot v0.70.0 设计说明](https://github.com/op7418/CodePilot/blob/v0.70.0/docs/insights/runtime-thread-ownership-and-handoff.md) 在首次执行后仍锁定运行时。
6. **OpenChamber、Terax、Synara、Orkas、Parallel Code 与 Multica：** [OpenChamber README](https://github.com/openchamber/openchamber#readme)（`v2.12.0`）说明内置 OpenCode + 本机 Claude Agent 集成、Leads、Session Goals 与 iOS TestFlight / Android APK / VS Code 客户端。[Terax README](https://github.com/crynta/terax-ai#readme) 记载未修改的 Claude Code 与 Codex 可互起真实会话并移交任务。[Synara README](https://github.com/Emanuele-web04/synara#readme)、[Orkas README](https://github.com/Orkas-AI/Orkas#readme)、[Parallel Code README](https://github.com/johannesjo/parallel-code#readme)、[Multica README](https://github.com/multica-ai/multica#readme)（[Provider 文档](https://multica.ai/docs/providers)、[手机文档](https://multica.ai/docs/mobile-app)）、[Emdash Providers](https://emdash.com/docs/providers)、[Ekko 本机 CLI 模式](https://github.com/EKKOLearnAI/ekko-studio/blob/main/docs/native-coding-agents.md)、[Nimbalyst 手机能力](https://nimbalyst.com/mobile-agent-management/)、[Maestro README](https://github.com/RunMaestro/Maestro#readme)、[OpenBot README](https://github.com/openbot-hub/openbot#readme)、[SoduWork README](https://github.com/mdiri-ai/SoduWork#readme) 与 [Coucou README](https://github.com/Louis-CFM/coucou#readme) 支撑各自接入与手机边界。Codeg、Ghostex、Kettu、Synara 与 SoduWork 宣称支持交接或 harness 切换，但本轮未核实其同会话原生状态迁移语义。
7. **手机限制：** [Orca 手机端](https://orca.dev/docs/mobile) 仍 beta；[Paradev](https://github.com/ParadevAI/Paradev#readme) 的 iPhone/iPad 与远程自动化功能需 Pro 订阅。[HAPI v0.30.7 契约](https://github.com/tiann/hapi/blob/v0.30.7/docs/api/client-contract/rest.md#session-config--mode--model--effort-per-flavor) 列出 Claude/Codex 模型控制限制。[Cherry 手机配对](https://github.com/CherryHQ/cherry-studio-app#-made-for-mobile-connected-to-cherry) 仅导入配置，不含桌面历史/控制。[goose 手机说明](https://goose-docs.ai/docs/experimental/remote-access/mobile-access/) 说明旧隧道已移除。[cmux 价格页](https://cmux.com/pricing) 将 iOS 列入付费早期访问。
8. **不同执行模型与 tmux 编排器：** [Happy harness](https://happy.engineering/recepies/harnesses/) 区分默认自有 Agent 循环与原生引擎；[Cherry Code Mate](https://www.cherryai.com/docs/en/cherrystudio/preview/code-cli/) 检测本机 CLI 后打开系统终端；[cc-connect v1.5.0](https://github.com/chenhg5/cc-connect/blob/v1.5.0/README.md) 区分会话/API Provider 命令；[Herdr Agent 检测](https://herdr.dev/docs/agents/) 识别运行中的终端活动而非安装扫描器；[CLI Agent Orchestrator](https://github.com/awslabs/cli-agent-orchestrator#readme)、[Agent Deck](https://github.com/asheshgoplani/agent-deck#readme) 与 [CCManager](https://github.com/kbwo/ccmanager#readme) 协调多个独立终端/worktree 会话，而非原位替换单个原生对话引擎。

## 许可证与生命周期核查

本清单的 MIT 许可不等于所链接工具都采用 MIT。GitHub 的 `licenseInfo` 仅作发现线索；判断授权时要看当前许可证正文、组件范围和版本标签。

- **源码可见、非 OSI 或混合条款：** [SoduWork](https://github.com/mdiri-ai/SoduWork/blob/main/LICENSE) 已从 MIT 改为 **`MIT + NO CLAUDE License (MITNC-1.0)`**，明确排除 Anthropic, PBC 及关联方。[Kettu](https://github.com/KettuAI/Kettu/blob/main/LICENSE-EXCEPTION) 采用 AGPL-3.0 并附带针对非 AGPL `affectUI` 组件的第 7 条豁免（仅限随 Kettu 使用），插件 API 目录 `packages/plugin-api` 为 MIT。[Antumi](https://github.com/flyhero/antumi/blob/main/LICENSE) 已从 Apache-2.0 变更为 AGPL-3.0。[Multica](https://github.com/multica-ai/multica/blob/main/LICENSE)、[OpenBot](https://github.com/openbot-hub/openbot/blob/main/LICENSE)（PolyForm Noncommercial 1.0.0，商业用途需另购授权）、[Ekko](https://github.com/EKKOLearnAI/ekko-studio/blob/main/LICENSE)、[CodePilot](https://github.com/op7418/CodePilot/blob/v0.70.0/LICENSE)、[Supacode](https://github.com/supabitapp/supacode/blob/main/LICENSE)、[cmux](https://github.com/manaflow-ai/cmux/blob/main/LICENSE)、[Coucou](https://github.com/Louis-CFM/coucou/blob/main/LICENSE-ASSETS.md)（代码 MIT；名称、Mochi 角色、图标与音效保留所有权利）、[cc-haha](https://github.com/NanmiCoder/cc-haha/blob/main/LICENSING.md) 存在用途限制或组件差异。[Paseo](https://github.com/getpaseo/paseo/blob/main/LICENSE) 自身代码保持 Apache-2.0，第三方组件保留各自许可。[Paradev](https://github.com/ParadevAI/Paradev/blob/main/LICENSE.md)（原 Superset）已将桌面工作台从 Elastic-2.0 改签为 MIT。[Golutra](https://github.com/golutra/golutra/blob/master/LICENSE) 的 README 与许可商业表述有差异，不能仅凭宣传推断授权。
- **改名去重：** `nightly-labs/openbot` 跳转到 **openbot-hub/openbot**；`superset-sh/superset` 跳转到 **ParadevAI/Paradev**；`bfly123/claude_code_bridge` 跳转到 **SeemSeam/claude_codex_bridge**；`getAsterisk/claudia` 跳转到 **winfunc/opcode**；`coder/mux` 跳转到 **coder/xum**；`block/goose` 跳转到 **aaif-goose/goose**；`K9i-0/ccpocket` 跳转到 **K9i-0/sozoro**。每个规范仓库只计一次。
- **维护状态：** [agtx](https://github.com/fynnfluegge/agtx#readme) 虽未归档，但作者已公告停止活跃开发并转向原生 tmux 扩展；[Aperant](https://github.com/AndyMik90/Aperant#readme)（原 Auto Claude）的 2.x 桌面端进入维护模式、正重构 3.0；[Crystal](https://github.com/stravu/crystal#readme) 虽未归档，但已弃用并转向 Nimbalyst；[1Code](https://github.com/21st-dev/1code) 已归档。[Vibe Kanban 关闭公告](https://www.vibekanban.com/blog/shutdown) 说明转社区/本地形态。[Opcode v0.2.0](https://github.com/winfunc/opcode/releases/tag/v0.2.0) 证明已有下载包，README 的“即将发布”过时，但该 release 本身已是 2025 年。历史项目保留供迁移参考，不列默认首选。

纯框架、Skills 集、API 网关、仅用量监控和通用远程桌面产品，原则上不进入核心对照；具有直接相关 UI 或桥接能力时才列为邻近类。小项目保留发现记录，但不作为高星推荐。

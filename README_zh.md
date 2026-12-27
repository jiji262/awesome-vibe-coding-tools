# Awesome Vibe Coding Tools ✨

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![欢迎贡献](https://img.shields.io/badge/贡献者-欢迎-brightgreen.svg?style=flat)](CONTRIBUTING.md)

> 精心整理的 AI 编程插件、IDE、开发工具与 workflow 系统列表，通过人工智能提升编程效率。

**调研更新：2026-12-24。** 近期阅读覆盖 2026 年 10 月 5 日至 12 月 24 日；工具补充与生命周期校对涵盖快速演进的 ADE（智能体开发环境）生态、2026 年 12 月模型与移动端新品发布，以及改名、变更许可、归档或停止运营的项目。更新条目均核对官方文档与仓库。

## 📋 目录

- [AI 增强型 IDE 和编辑器](#-ai-增强型-ide-和编辑器)
- [终端 AI 编程助手](#-终端-ai-编程助手)
- [VS Code 扩展插件](#-vs-code-扩展插件)
- [在线开发平台](#-在线开发平台)
- [企业级解决方案](#-企业级解决方案)
- [专业工具](#-专业工具)
- [ADE（智能体开发环境）、工作台与远程控制](#agent-workbenches)
- [CLI 工作流系统与增强套件](#cli-workflow-systems)
- [工作流系统与规格驱动开发](#workflow-systems)
- [多智能体编排与协作](#multi-agent-orchestration)
- [任务、记忆与工作区管理](#task-memory-workspace)
- [Skills、上下文工程与 Agent 套件](#skills-context-packs)
- [可视化工作流工具](#visual-workflow-tooling)
- [历史 / 不可用工作流参考](#historical-workflow-references)
- [近期文章与实践指南](#recent-reading)
- [贡献指南](#-贡献指南)
- [许可证](#-许可证)

## 🚀 AI 增强型 IDE 和编辑器

- **[Grok Build（原 Cursor）](https://cursor.com/):** SpaceX 于 2026 年 8 月完成收购并于 [2026 年 11 月 30 日更名](https://grok.com/news/cursor-is-now-grok-build)后的 SpaceXSI 统一 AI 编程桌面应用。采用脱离 VS Code 内核、基于 Worker 线程重写的新版 Agents Window（面向数十至数百并行智能体），支持多人协作 Projects 及跨 Slack/Teams/Linear/GitHub/Jira 的团队智能体、双向实时语音通话、在线托管 Live Apps、交互式画布、`@cursor/agent-sdk`、iOS 远控，并继续支持 Grok 与第三方前沿大模型。
- **[Devin Desktop（原 Windsurf）](https://devin.ai/desktop):** Cognition 整合后的 AI IDE，结合 Devin Local 持久化后台本地会话、Claude Opus/Sonnet 5.6 与 GPT-6.3 Astra 支持、多标签 Agent Command Center、Devin Bots 画布管理、强化版 Local Hands 安全护栏、MCP 工具审批控制与内置 Devin Review。
- **[Kiro](https://kiro.dev/):** AWS 的规格驱动 IDE，也是 Amazon Q Developer IDE 插件的官方继任产品。提供需求/设计/任务工作流、Shared Kiro Crew 团队共享工作区、跨 IDE/CLI/Web 的多端记忆同步、Kiro Enterprise Management 正式版（Policy-as-Code、CloudTrail、OpenTelemetry）、Kiro Reviewer 预览、Amazon Ergo 开源权重模型预览、可配置上下文压缩阈值与优化后的分类器“Approve for me”审批（`1.7.76`）、Remote SSH/Dev Containers/Cloud Sessions、命令沙箱及 Kiro Mobile（Android）。
- **[Google Antigravity](https://antigravity.google/):** 谷歌的 agent-first 开发平台，涵盖桌面端、IDE、CLI、SDK 与 [Android/iOS 原生移动应用](https://antigravity.google/blog/antigravity-mobile/)（`2026-12-21`，可远控本机构建或云端 Remote Agents，支持单手 diff 审查与命令审批）。默认搭载 Gemini 4 Neon，支持 Carbon/Argon + Hydrogen Orchestrator 动态路由、`/swarm` 多子代理协同、交互式 MCP Apps（SEP-1865）、Dynamic Workflows、SSH 远程连接、GitHub PR 实时状态、语音模式与官方插件市场。
- **[JetBrains Air](https://www.jetbrains.com/air/):** 在 JetBrains 2026.3 系列 IDE 中达到正式发布（GA），现已作为标准智能体工作区内置。通过 ACP 运行并审查 Junie（含 Eco Mode 与免费 Junie Lite）、Claude Code、Codex、Gemini、GitHub Copilot（支持复用现有订阅）与 OpenCode，提供审批前文件编辑 diff 预览、行级 diff 审查、可折叠推理视图、多项目窗口控制、用量成本估算横幅、Git worktree、本地模型支持、Air Cloud、iOS/Android 伴侣应用及 Air Governance 企业治理。
- **[腾讯云 CodeBuddy](https://cloud.tencent.com/product/codebuddy):** AI 驱动的 IDE，用于自动化前端/后端/数据库生成，集成多种 LLM 选择和 Figma 转代码功能。
- **[Trae](https://trae.ai/):** 字节跳动的自动化构建工具，同步 Figma 设计到代码，专门针对小团队的低代码原型开发。
- **[Zed](https://zed.dev/):** Rust 驱动的 120fps 高速编辑器（`v1.33.0`），通过 Agent Client Protocol（ACP）接入外部 CLI 智能体（Claude、Codex 等），支持子智能体自动上下文压缩与实时选模型、Git 面板统一暂存/未暂存 diff 切换、远程项目全局 agent skills、`AGENTS.md` 规范及云端或自托管 Zeta 2.1 编辑预测。
- **[Apple Xcode](https://developer.apple.com/xcode/):** 苹果官方 macOS/iOS/Swift 开发 IDE，现已内置智能体编程能力。Xcode 26.3 引入基于 MCP 的原生智能体集成（支持 Claude Agent、OpenAI Codex 等）；Xcode 27 进一步扩展前沿模型选择（含 Gemini）、专属 Intelligence 面板/规划模式与苹果官方策展的开发者 agent skills。
- **[通义灵码](https://tongyi.aliyun.com/lingma):** 阿里巴巴的旗舰代码助手，支持中英文、主要 IDE 和独立运行。
- **[百度 Comate](https://comate.baidu.com/):** 多语言支持，50% 真实采用率，支持所有主要 IDE 和插件，端到端开发自动化。
- **[Qoder](https://qoder.ai/):** 智能代码生成和编程助手，支持多种编程语言，提供代码补全、错误检测和智能重构功能。
- **[Crystal (Claude Code Manager)](https://github.com/stravu/crystal):** 历史上的 Claude/Codex 会话与 worktree 管理器；2026 年 2 月弃用，后继项目为 [Nimbalyst](https://github.com/nimbalyst/nimbalyst)。
- **[Void](https://voideditor.com/):** 开源 Cursor 替代品，检查点可视化，支持任何模型/本地托管的智能体 AI，注重企业隐私。
- **[IntelliJ IDEA AI](https://www.jetbrains.com/idea/):** 企业级主流 Java IDE，原生 AI 补全与大型项目代码导航；在 JetBrains 2026.3+ 中已与 JetBrains Air 深度整合以支持多智能体编排。

## 💻 终端 AI 编程助手

- **[Claude Code](https://claude.ai/code):** Anthropic 的智能体编程工具（[anthropics/claude-code](https://github.com/anthropics/claude-code)，`v2.1.358`），覆盖终端、IDE、桌面端与后台例行任务（`/schedule` 与 webhooks）。默认搭载 1M 上下文的 **Claude Opus 5.6** 与 **Claude Sonnet 5.6**（2026 年 12 月 21 日发布，保持 5.5 价位），支持堆叠分支审查、与 Claude Desktop 的会话流转、可单独停止子任务的并行工作流、`/code-review` 读取 `REVIEW.md`、TypeScript Mods、MCP Tasks 与 beta 版 MCP 服务器技能（`server:skill`）、`PreSkillShellCommand` 钩子、Chrome DOM/网络检查、`AGENTS.md` 回退读取，以及覆盖 Bedrock/Vertex/Foundry 的 Code Mode。
- **[Antigravity CLI (`agy`)](https://antigravity.google/cli):** 谷歌面向个人、AI Pro 与 Ultra 订阅的主力终端智能体，提供 [Agent View](https://antigravity.google/blog/agent-view-in-antigravity-cli/)（`2026-12-17`，在统一终端总控视图追踪本地与 SSH 并行会话）、Auto 模式、`/plugin` 插件市场、云端远程智能体会话、移动端配对、SSH 图片输入，以及供外部编辑器接入的 `agy acp` 服务模式。
- **[Gemini CLI](https://github.com/google-gemini/gemini-cli):** 谷歌开源终端智能体（`v0.74.1`），持续面向 Gemini Code Assist Standard/Enterprise 与 API/Vertex 工作流维护，支持 headless 自主计划执行、MCP 集成及容器化 IDE 沙箱桥接。
- **[Aider](https://aider.chat/):** 终端 Git 集成的结对编程工具，高 Swe-bench 分数，专注于补丁和智能代码导航。
- **[Cosine CLI](https://cosine.sh/cli):** 终端中的自主 AI 工程师，具备完整的本地工具访问能力。能够像真实开发者一样规划、编写、测试和迭代。具备终端和网页之间的跨平台连续性，在真实环境中运行，可访问本地文件、构建和测试。无需切换上下文。
- **[Goose](https://github.com/aaif-goose/goose):** 开源本地优先智能体（`v1.64.0`），提供桌面端、CLI 和 API，支持基于 `models.dev` 的统一 Provider 目录、`PostToolUse` 结果/错误钩子、MCP 扩展与交互式 MCP App UI、ACP 协议、macOS 沙箱及 Adversary Mode 安全审查。隶属 Linux Foundation 的 Agentic AI Foundation。
- **[Kode CLI](https://github.com/shareAI-lab/Kode-CLI):** 开源多模型 CLI 智能体（原 `Kode`），支持 GLM、Qwen、Kimi、DeepSeek 等。具备多模型协作、专家模型咨询（`AskExpertModel`）、并行子代理处理和 Tab 键快速切换模型。
- **[Factory CLI](https://factory.ai/product/ide):** 面向终端和 IDE 的 AI Droids，支持多模型（Claude、GPT、Gemini）。具备可调节的自主性级别、百万行代码库的智能搜索和跨平台上下文记忆。原生支持 VS Code、JetBrains、Vim 等，具备企业级安全性。
- **[OpenCode](https://github.com/anomalyco/opencode):** 开源编程智能体（`v2.6.7`，并推出 Rust 编写的 `opencode-native` TUI 预览），提供终端、桌面和 IDE 界面，支持 LSP、多模型服务、Responses API 持久化执行（Persistent）模式、Markdown/JSON 会话导出、内联 HTML 预览、桌面端定时/事件驱动 Automations 与插件 HTTP hooks。
- **[Warp](https://github.com/warpdotdev/warp):** 智能体终端，包含内置编程 Agent，也可运行外部 Claude Code、Codex 等 CLI。客户端现已开源，可选服务另有条款。
- **[Codex CLI](https://github.com/openai/codex):** OpenAI 开源终端编程智能体（`rust-v0.180.0`），接入 **GPT-6.3 Astra**（持久化模式与原生音视频理解）并与 ChatGPT 合并共享用量池。支持在 `codex exec`/`codex review` 中设置 `--effort`/`--verbosity`/`--reasoning-summary`、合资格 `workspace-write` 会话默认自动审批审查、默认 TUI 工作区视图、远控与设备配对（`/rc`、`/remote`）、共享 MCP 连接、阻断式 `PreToolUse` hooks、智能体托管 Git worktree、模块化 `SKILL.md` 技能与 `--oss` 本地 Ollama/LM Studio 执行。
- **[GitHub Copilot CLI](https://github.com/features/copilot/cli):** GitHub 终端原生编码智能体，支持 Copilot Fusion 多模型路由、`/plan`、`/permissions assisted` 智能审批、`/code` 一键转入 VS Code、`/settings` 面板、Browser Use 插件预览、企业沙箱网络/自定义 CA 控制、本地模型发现、MCP/plugins/skills 与跨端云会话控制。
- **[Junie CLI](https://github.com/JetBrains/junie):** JetBrains 面向终端、IDE 与 CI/CD 流水线的 AI 编程智能体，支持多厂商前沿大模型、向运行中子智能体直接发消息及 MCP 集成。
- **[Crush](https://github.com/charmbracelet/crush):** Charmbracelet 的智能体，多模型和 LSP，高度可定制的终端编码。
- **[Grok Build TUI（原 Cursor CLI）](https://cursor.com/cli):** Grok Build 的配套终端智能体（[官方文档](https://docs.x.ai/build/overview)），将 SpaceXSI TUI 与 Cursor 智能体框架及第三方模型整合，支持规划模式、子智能体、worktree、远程控制、无头 CI 脚本、MCP、hooks 与 skills。
- **[Devin CLI](https://cli.devin.ai/):** Cognition 官方终端编程智能体，将 Devin 工作流、Claude Opus/Sonnet 5.6 与 GPT-6.3 Astra 直接带入本地开发者终端。
- **[ZCode](https://github.com/zai-org/ZCode):** Z.ai 开源编程智能体运行框架（Apache-2.0），涵盖桌面应用、Web 界面与终端 Agent CLI，支持 GLM-5.4 及可扩展多模型工作流。
- **[Kimi Code CLI](https://github.com/MoonshotAI/kimi-code):** 月之暗面（Moonshot AI）开源终端编程智能体及配套桌面应用（`kimi-code-desktop`，MIT，已归档仓库 `MoonshotAI/kimi-cli` 的继任项目）。
- **[Mistral Vibe](https://github.com/mistralai/mistral-vibe):** Mistral 开源的极简 CLI 编程智能体（`v3.2.9`，Apache-2.0），支持 `vibe-acp` 接入外部 ADE。
- **[Groq Code CLI](https://github.com/build-with-groq/groq-code-cli):** 可扩展插件框架，CLI 工作流自动化，完全可定制。
- **[Amp](https://ampcode.com/):** 从 Sourcegraph 独立拆分（Amp Frontier Corp.）的前沿编程智能体与开发环境，在可热切换的临时云端虚拟机（“Orbs”）中执行自主任务并自动保留未提交改动，支持 Orb 内网页浏览、GitLab 与 GitHub 集成、Threads HTTP API、Mac 与 Apple Watch 应用、多人协作 Spaces、CLI 与多模型路由。
- **[iflow CLI](https://github.com/iflow-ai/iflow-cli):** 智能工作流自动化CLI工具，为开发者提供AI驱动的任务编排和终端中的简化开发流程。
- **[Qoder CLI](https://qoder.com/cli):** Qoder 的命令行版本，将智能代码生成和 AI 编程辅助带到终端，支持多语言和智能重构功能。
- **[qwen-code](https://github.com/QwenLM/qwen-code):** 阿里云开发的终端编程智能体，生活在数字世界中。具备全代码库感知、OAuth 认证、多模型支持和强大的代码理解能力。支持代码生成、调试和重构，拥有 100 万上下文窗口和视觉模型集成。
- **[Auggie](https://augmentcode.com/cli):** Augment Code 的命令行版本，将企业级AI编程辅助带到终端，具有大上下文窗口和法规遵从性功能。
- **[Pi](https://pi.dev/):** 开源终端编程 harness，支持多种模型服务、树状会话历史，以及扩展、skills 和提示词模板。提供交互、print/JSON、RPC 和 SDK 使用方式。
- **[Kiro CLI](https://kiro.dev/docs/cli/):** 用于构建、测试和部署应用的终端智能体，提供交互与 headless 模式、Kiro Reviewer（`/review`）、`PreToolUse`/`PermissionRequest` hooks、ACP 集成，以及跨 Kiro IDE 与 Web 同步的多端记忆。
- **[Rovo Dev CLI](https://support.atlassian.com/rovo/docs/use-rovo-dev-cli/):** Atlassian 的终端编程智能体，集成 Jira/Confluence 上下文，支持规划、会话恢复、项目记忆、Git worktree 模式和 MCP。

## 🔌 VS Code 扩展插件

- **[GitHub Copilot](https://github.com/features/copilot):** 全流程智能体交付助手，内置跨 VS Code、github.com、Visual Studio 与 GitHub Mobile 的 Copilot Fusion 多模型编排（Single、Cascade、Critique），支持 Claude Opus/Sonnet 5.6、GPT-6.3 Astra、Gemini Helium、Kimi K3.1 Pro 及 GPT-Ada 私有预览（`2026-12-21`）。提供 VS Code Agents Window、Adaptive/Max 档位 Copilot Code Review 与 Secret Protection AI Scan 正式版（`2026-12-15`）、Browser Use 预览、GitHub Copilot Evals 预览、手机远控本地智能体与托管 MCP 连接器。
- **[Cline](https://github.com/cline/cline):** 自主 AI 智能体，具备文件/网络编辑功能，完全开源可扩展，支持 CLI 模式。
- **[Continue](https://github.com/continuedev/continue):** 开源编程智能体与 IDE 扩展，支持自定义模型、内联代码对话、仓库上下文与 CLI/CI 工作流。
- **[RooCode](https://github.com/RooCodeInc/Roo-Code):** 多智能体 VS Code 扩展，已于 2026 年 5 月 15 日归档，原团队转向云端智能体 [Roomote](https://roomote.dev/)；社区分支由 [Zoo Code](https://github.com/Zoo-Code-Org/Zoo-Code) 继续维护。
- **[KiloCode](https://github.com/Kilo-Org/kilocode):** Roo/Cline 超集，编排器模式和错误恢复，基于积分的系统，高级多智能体权限。
- **[Cody (Sourcegraph)](https://sourcegraph.com/docs/cody):** 多仓库代码搜索与助手；**已宣布于 2027 年 1 月 31 日终止生命周期（EOL）**（[官方公告](https://sourcegraph.com/blog/sunsetting-cody-future-of-code-intelligence)），Sourcegraph 将重心转向面向外部编程智能体的 Code Search、Deep Search 与 MCP 上下文基础设施。
- **[CodeGPT](https://codegpt.co/):** 编辑器内聊天/AI 调试，解释，代码/测试/文档生成，支持 OpenAI/Anthropic。
- **[Graphite](https://graphite.dev/):** 堆叠 PR 工作流，即时 AI 代码审查评论，侧边栏分支管理。
- **[Tabnine](https://www.tabnine.com/):** 本地部署，适应个人编码风格，适合隐私/安全优先的团队。
- **[Gemini Code Assist](https://codeassist.google/):** 深度谷歌/Colab 集成，实时代码支持。
- **[ChatGPT for VS Code](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt):** 直接 OpenAI 聊天集成，支持调试/测试/文档生成。
- **[Augment Code](https://augmentcode.com/):** 20万+ 上下文令牌，针对大型企业仓库和法规遵从性进行优化，支持 SOC2 级部署。

## 🌐 在线开发平台

- **[Cosine](https://cosine.sh/):** 由 Genie 2 驱动的自主 AI 编码代理，设计用于端到端完成任务而无需人工监督。具备异步任务分配、多智能体部署，以及与 Slack、Jira、Linear 的工作流集成。在 SWE-Lancer 基准测试中达到 72%，在生产级任务中领先。
- **[v0 (Vercel)](https://v0.app/):** 基于 Vercel Sandbox 虚拟机预览的自然语言 React/shadcn UI 与全栈应用构建平台，支持自动创建 Git 分支/PR 工作流、v0 Skills、全库 `Security Check` 漏洞审计、Slack MCP 集成与 ChatGPT Business 账号联动。
- **[Bolt.new (StackBlitz)](https://bolt.new/):** 基于 WebContainers 的浏览器内全栈应用创建与部署，提供可视化版本历史、Expo 移动应用导出和团队级 token 用量管理，无需本地工具。
- **[Lovable](https://lovable.dev/):** 默认采用 TanStack Start 框架的自然语言全栈 Web 与[原生 iOS/Android 移动应用](https://lovable.dev/blog/create-native-mobile-apps-with-lovable)构建平台，全部项目预览现已迁至 Rust 原生开发服务器 [OJ](https://lovable.dev/blog/every-lovable-preview-now-runs-on-oj)，支持 Lovable Cloud MCP、权限/RLS 安全审计，以及企业级 AWS/Azure BYOC 私有网络部署。
- **[Replit AI Agent/Ghostwriter](https://replit.com/ai):** 浏览器 IDE 与 Cloud Agents，支持多语言编程、性能/监控子智能体，以及面向团队仓库提交可审查 PR。
- **[Google AI Studio](https://aistudio.google.com/):** 由 Antigravity coding agent 驱动的 prompt-to-production 应用构建平台。支持 Firebase 后端、Workspace 集成、移动端灵感捕获、原生 Android 应用生成、Play 测试轨发布，以及导出到 Antigravity。
- **[Knack](https://www.knack.com/):** 自动化代码/数据驱动开发，针对速度/质量/团队用例优化。
- **[CodeWP](https://codewp.ai/):** WordPress 的 AI 网站构建器，端到端生成和部署。
- **[Figma Make](https://www.figma.com/):** Figma 的 AI 驱动功能，通过自然语言提示创建功能性原型和 Web 应用。自动生成前端和后端代码，并支持 Supabase 集成。
- **[Base44](https://base44.com/):** 被 Wix 收购的 AI 无代码平台，支持自然语言对话、Figma 画板导入与 URL 转应用，内置数据库、认证、存储、分析和邮件功能。
- **[Conductor](https://conductor.build/):** 本地与云端多智能体 ADE（现为 **Conductor from Meta**，`0.107.x`；加入 Meta 后曾一度宣布关闭 Conductor Cloud，随后团队[更新公告](https://www.conductor.build/announcement)确认将继续开发 Conductor）。在隔离 Git worktree 或云端 microVM 沙箱中并行运行 Claude Code、Codex、Google Antigravity、Cursor、OpenCode 及 Meta 的 Muse Code / 免费 Muse Ember 1.1，提供持久化管理智能体（[Conductors](https://www.conductor.build/changelog/0.107.0-introducing-conductors)）、支持语音模式的 iOS [远程控制正式版](https://www.conductor.build/changelog/0.106.0-remote-control)、既有会话导入及多人实时协作工作区。
- **[Aura](https://www.aura.build/):** AI 增强的开发平台，提供实时协作、智能代码分析和自动化优化，用于构建高性能应用。
- **[Verdent](https://www.verdent.ai/):** 基于云的 AI 开发平台，专注于可持续和高效的应用开发，具备 AI 驱动的代码审查和性能优化。

## 🏢 企业级解决方案

- **[Codex (OpenAI)](https://openai.com/codex/):** 云智能体，CLI，私有部署，具备审计/安全选项的综合代码生成。
- **[Devin (Cognition)](https://devin.ai/):** 自主软件工程师平台，包含 [Devin Mobile](https://devin.ai/mobile)（iPhone/iPad App Store 正式上线与 Android 公开测试，支持实时语音与手机端 PR 合并）、带目标与预算控制的 Devin Bots、Claude Opus/Sonnet 5.6、GPT-6.3 Astra、SWE-2.1 与 SWE-2 Flash 模型、AWS Transform 原生集成、配备 NVIDIA T4 GPU 的云端虚拟机、Devin Review 2.0、Devin Security 漏洞扫描、Devin Apps 云端托管以及捆绑的 Devin Desktop 席位。
- **[Replit](https://replit.com/):** 多智能体工作空间，自然语言生成，多用户协作。
- **[Jules (Google)](https://jules.google/):** 谷歌异步 GitHub 编程智能体；已于 2026 年 11 月 12 日进入只读模式，正处于 2026 年 12 月 31 日永久关闭前的最后一周，后台智能体能力已整合进 [Google Antigravity](https://antigravity.google/)，可通过 `@google/jules` 导出数据。
- **[Open SWE (LangGraph)](https://swe.langchain.com/):** 开源企业智能体平台，工作流可定制性。
- **[OpenHands / Agent Canvas](https://github.com/OpenHands/OpenHands):** 可自托管的 Agent 控制中心，支持 OpenHands 与外部 Claude Code、Codex、Pi、OpenCode、ACP Agent，以及本地/Docker/远程后端和定时、事件驱动的自动化。
- **[Coder Agents](https://coder.com/blog/introducing-coder-agents):** 内置在 Coder control plane 中的自托管、模型无关 coding agents。集中管理模型、提示词、工作区、用量、MCP、skills、subagents 和后台执行，可运行在客户自有基础设施上。
- **[UiPath for Coding Agents](https://www.uipath.com/developers/coding-agents):** 面向 Claude Code、Codex、Gemini CLI、Cursor 等 coding agents 的企业自动化平台层。让 agents 构建、审查、测试和治理 UiPath 自动化，并接入 RBAC、审计和策略控制。
- **[Amazon Q Developer](https://aws.amazon.com/q/developer/):** AWS 原生编码助手；**已宣布于 2027 年 4 月 30 日停止支持 IDE 插件与付费 Pro 订阅**（[AWS 官方文档](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/what-is.html)），官方推荐迁移至 [Kiro](https://kiro.dev/)（AWS 控制台内嵌与聊天集成保持可用）。
- **[IBM CodeAssist](https://www.ibm.com/products/watsonx-code-assistant):** AI 驱动的大型机开发者自动化，为受监管行业量身定制。
- **[Tabnine Enterprise](https://www.tabnine.com/):** 私有云，大型团队的合规/安全。
- **[GitHub Copilot app](https://github.com/features/ai/github-app):** 桌面智能体工作区，提供跨仓库并行编排的 Copilot Projects、Azure DevOps 公开预览与 GitHub Enterprise Server（GHES）正式支持、Browser Use 预览及 macOS/Windows Computer Use、隔离 worktree、自进化 Automations 与跨端云沙箱。

## 🔧 专业工具

- **[RepoPrompt](https://repoprompt.com/):** Mac 原生 AI 代码库上下文构建、MCP 服务与 diff 审查工具，适合结构化代码提示与版本迭代。
- **[REA](https://github.com/morluto/rea):** 自主多智能体逆向工程工具，可对无文档代码库、应用运行时行为与原生二进制程序进行分析。
- **[Craft Anything](https://github.com/storytold/craft-anything):** 基于 Rust 的软件拆解与重制框架，辅助编程智能体理解现有软件原理并构建新实现。
- **[DeepCode (Snyk)](https://snyk.io/product/deepcode-ai/):** AI 快速代码安全分析和可操作的修复建议。
- **[Umami](https://umami.is/):** AI 驱动的前端优化/性能分析。
- **[TraceRoot AI](https://traceroot.ai/):** 错误定位和补丁建议，自动根因分析。
- **[Chrome DevTools for agents](https://developer.chrome.com/docs/devtools/agents):** 稳定版 Chrome DevTools MCP server、CLI 和 agent skills，让 coding agents 检查真实浏览器状态、调试运行时问题、模拟用户，并在发布前运行 Lighthouse 审计。
- **[CLI-Anything](https://github.com/HKUDS/CLI-Anything):** 开源框架（Apache-2.0），通过将桌面应用与常规软件封装为结构化 CLI 接口（`CLI-Hub`），使各类软件成为智能体原生工具。
- **[Browser Use / Browser Harness](https://github.com/browser-use/browser-use):** 开源浏览器智能体基础设施与 CLI（`browser-harness`，MIT），让 Claude Code、Codex、Cursor 通过 CLI、MCP 与 skills 操作本机已登录的真实 Chrome 会话。
- **[OpenCLI](https://github.com/jackwener/OpenCLI):** 开源工具（Apache-2.0），将任意网站与本机已登录 Chrome 会话转化为可供 AI 智能体调用的确定性 CLI 与浏览器自动化入口。
- **[agent-browser](https://github.com/vercel-labs/agent-browser):** Vercel Labs 的 AI 智能体浏览器自动化 CLI，通过无障碍树快照和元素引用执行导航、表单操作、截图与浏览器验收。
- **[agent-desktop](https://github.com/vercel-labs/agent-desktop):** Vercel Labs 的桌面电脑操控（Computer Use）CLI，支持编程智能体检查与自动化操作原生桌面应用。
- **[Playwright CLI](https://github.com/microsoft/playwright-cli):** 微软的浏览器自动化 CLI，提供编程智能体 skills、具名浏览器会话、截图和测试代码生成，用于验证真实应用流程。
- **[TokenEconomizer](https://github.com/microsoft/TokenEconomizer):** 微软研究院与 UC Berkeley 开源的黑盒成本控制系统（MIT），通过经验驱动优化降低编程智能体的 token 消耗。
- **[Rust Anything](https://github.com/erkamyaman/rust-anything):** 开源智能体迁移工具（Apache-2.0），支持将 TS/JS/Python/Go/Java/C/Swift 应用按模块逐步重写为 Rust，并在每一步与原程序比对验证。
- **[Floorplan](https://github.com/haydenschmitty/floorplan):** 开源 Claude Code 与 Codex 插件（MIT），将整个代码库绘制为交互式、通俗易懂的组件、文件与网络请求架构图。
- **[CodeRabbit](https://www.coderabbit.ai/):** AI PR 审查工具，识别潜在缺陷并提供代码建议，通过团队审查控制辅助交付智能体生成的改动。
- **[Greptile](https://www.greptile.com/):** AI 代码审查智能体，索引仓库文件、函数和依赖，结合变更行之外的代码与团队自定义上下文评估 PR。
- **[Open Code Review](https://github.com/alibaba/open-code-review):** 阿里巴巴开源的确定性规则 + LLM 混合架构代码审查工具，面向大规模智能体生成 PR 的安全与质量门禁。
- **[SkillSpector](https://github.com/NVIDIA/SkillSpector):** NVIDIA 开源的 AI Agent Skills 安全扫描器，检测提示词注入、密钥泄露、恶意模式与高风险工具调用。
- **[Blitz](https://blitzjs.com/):** Next.js 原生 AI 插件，快速前端开发。
- **[BlackBox AI](https://blackbox.ai/):** 代码补全加安全扫描一体化。
- **[ColDeco](https://coldeco.ai/):** 可视化 AI 生成的代码检查和审查。
- **[IntelliDev](https://intellidev.ai/):** ML 驱动的终端工作流助手，用于开发/日志/任务。
- **[Antigravity Reset Tracker](https://reset-antigravity.com/zh/):** 非官方的 Google Antigravity 配额重置观测站，提供免费的实时 [SVG 徽章](https://reset-antigravity.com/api/badge.svg) 和 [RSS 订阅](https://reset-antigravity.com/feed.xml)。


<a id="agent-workbenches"></a>
## 🖥️ ADE（智能体开发环境）、工作台与远程控制

涵盖 ADE（Agentic Development Environments）、本机多 CLI 工作台、任务控制台与手机/IM 桥接，通过在隔离 Git worktree 或沙箱中并行编排智能体、统一 diff 审查与跨端远控来支撑多代理协作。详见 [76 个 ADE 与工作台项目功能对照](docs/agent-workspaces_zh.md)，包含注明日期（`2026-12-24`）的 GitHub 星数、Agent/模型切换、手机可用性、许可和维护状态；配置同步本身不代表手机遥控。

- **[Orca](https://github.com/stablyai/orca):** 多 CLI ADE（`v1.4.321`，209.9k★），集成隔离 Git worktree、[Orca Bots](https://orca.dev/bots)（由聊天、邮件、issue 或日程触发）、多仓库项目、Ghostty 级可拖拽终端、Design Mode（点选 DOM 注入提示）、AI Diff 归因、Linear/Jira 抽屉、SSH、MCP、`orca` CLI，以及已上架 App Store / Google Play 的 beta 伴侣端。
- **[T3 Code](https://github.com/pingdotgg/t3code):** 桌面/Web/手机 ADE（`v0.1.17`，110.4k★），控制已装 CLI 并复用已有订阅；已支持多仓库项目、持久化 Workflows（beta）、线程分组与独立窗口（beta）、Subagents 面板、语音笔记、终端浏览器跳转、Broadcast 模式（beta）、跨机 Linked threads、原生线程恢复、T3 Connect 主机设备授权，以及保留应用线程的预算内跨 Provider 上下文交接。
- **[AionUI](https://github.com/iOfficeAI/AionUi):** 通过 ACP 或适配器发现已装 CLI 的桌面/WebUI Cowork 应用，支持选模型与消息渠道远控；独立会话不代表跨 Agent 上下文移交。
- **[Multica](https://github.com/multica-ai/multica):** 桌面自动检测本机 CLI 运行时（`v0.17.3`），提供 issue 派发、结构化提问卡片、小队、运行记录与审查。源码可见、许可有附加限制；iOS 当前需从源码构建。
- **[Paseo](https://github.com/getpaseo/paseo):** 自动发现原生 CLI Provider（含基于 `vibe-acp` 的 Mistral Vibe）的桌面/手机多主机 ADE（`v0.22.4`）；支持基于主机持久化 SQLite 时间线（`paseo.db`）的会话内跨 Provider 切换（带预算内上下文交接与分段回退）、重启不丢失队列及可选推送预览隐藏。
- **[Agent Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator):** 本机 CLI 检测（`v0.16.2`）、worktree、任务、审查和 iOS/Android 控制；支持空闲本地会话的 Agent/模型切换，历史移交受预算限制。
- **[Paradev（原 Superset）](https://github.com/ParadevAI/Paradev):** 开源 CLI Agent ADE（`desktop-v2.0.x`，已从 Elastic-2.0 改为 MIT 许可），提供逐任务 worktree、终端、diff/PR 审查、内置预览与新会话接力。macOS 为主，iPhone/iPad 与自动化任务需 Pro。
- **[CloudCLI / Claude Code UI](https://github.com/siteboon/claudecodeui):** Claude、Codex、Cursor、OpenCode 的自托管 Web/PWA，提供自动会话发现、聊天、终端、文件和 Git 工具。
- **[Happy](https://github.com/slopus/happy):** 复用订阅、可配置原生执行引擎的桌面/手机 Agent 工作台；默认使用自有 Agent 循环，不兼容切换通过上下文交接完成。
- **[OpenBot](https://github.com/openbot-hub/openbot):** 本地优先的持久化 AI 队友桌面工作台（由 `nightly-labs/openbot` 迁移，`v0.95.0`），通过 ACP 运行本机 Codex、Claude Code、Grok CLI、OpenCode、Gemini、Cursor CLI、Cline CLI、Kimi Code、Devin CLI、Copilot CLI 与 Mistral Vibe，集成内置浏览器、任务队列与 WebRTC Web/iPhone 访问。采用 PolyForm Noncommercial 1.0.0（商业用途需另购授权）。
- **[OpenChamber](https://github.com/openchamber/openchamber):** MIT 开源 ADE（`v2.12.0`，14k★），覆盖桌面、Web/PWA、VS Code、iOS TestFlight 与 Android APK，内置 OpenCode 并通过 Claude Agent 连接本机 Claude Code，支持 Lead 领队编排、Session Goals、多模型并行对比、worktree 与社区扩展生态。
- **[Ekko Studio](https://github.com/EKKOLearnAI/ekko-studio):** 本机多 CLI 桌面/Web 工作台，支持自动检测、复用原生配置和 App relay；BUSL-1.1，商业用途有限制。
- **[Omnigent](https://github.com/omnigent-ai/omnigent):** 多 harness CLI 运行时，支持共享会话、UI、会话内选模型，以及终端/浏览器/手机访问；原生终端 wrapper 不支持 Windows。
- **[SoduWork](https://github.com/mdiri-ai/SoduWork):** 自托管团队多 harness 工作台（支持 Pi、OpenCode、DeepSeek Harness、Qwen Code、Kimi Code、Codex），文档说明支持会话中切换 harness 并保留历史与工作区以及云端交接；采用 MITNC-1.0（`MIT + NO CLAUDE 许可`，排除 Anthropic 及关联方）；Web 与移动端开发中。
- **[Terax](https://github.com/crynta/terax-ai):** 轻量 Rust/Tauri 2 终端优先 ADE（Apache-2.0，9.5k★），直接运行未修改的本机 Claude Code 与 Codex 并支持互相拉起会话与任务交接，内置 Git 图谱、worktree、diff 审查与本地服务自动 Web 预览。
- **[Coucou](https://github.com/Louis-CFM/coucou):** Mac 刘海区（及 Windows/Linux 顶栏）与 iPhone（TestFlight，基于 iCloud 实时活动/灵动岛）及 Android（局域网 APK）伴侣，用于监控和审批 Claude Code、Codex、Cursor、Gemini CLI、Antigravity 与 Copilot 会话。代码 MIT，品牌与素材保留所有权利。
- **[Emdash](https://github.com/generalaction/emdash):** 跨平台 ADE，检测已装 CLI，集成并行 worktree、Linear/GitHub/Jira/GitLab 工单导入、聊天/终端视图、审查和 SSH 开发。
- **[Orkas](https://github.com/Orkas-AI/Orkas):** 本地优先桌面 AI 团队（MIT，5.4k★），由 Commander 调度内置专家智能体并与本机已装 Claude Code、Codex、OpenCode、OpenClaw 与 Hermes-Agent 协同。
- **[Omnara](https://github.com/omnara-ai/omnara):** 开源可自托管的托管式 Agent 平台与 SDK（Apache-2.0，3.5k★），可在任意模型与机器上运行智能体，内置工具、密钥、权限与实时流式输出。
- **[Nimbalyst](https://github.com/nimbalyst/nimbalyst):** Crystal 的后继项目，提供 Claude/Codex 可视化工作区、并行会话、worktree、文档/代码编辑、审查与 iPhone/iPad 控制。
- **[bb](https://github.com/get-bb/bb):** 多 CLI IDE，支持共享服务器、执行主机、Web/桌面访问和 Android alpha；换 Provider 会在同工作区创建引用旧 thread 的新 thread。
- **[CodePilot](https://github.com/op7418/CodePilot):** 支持 Claude、Codex 与 Antigravity（`agy`）运行时、多 API Provider 与消息平台桥接；聊天首次执行后锁定运行时。BUSL-1.1。
- **[HAPI](https://github.com/tiann/hapi):** CLI wrapper 与自托管 Web/PWA/Telegram 会话控制；支持 Claude/Codex 模型控制，具体限制依运行时而定。
- **[Happier](https://github.com/happier-dev/happier):** 已装 CLI 发现与加密的桌面/Web/手机控制；文档中的同会话跨 Agent 接力尚未进入发布版。
- **[Synara](https://github.com/Emanuele-web04/synara):** 本地优先 MIT 桌面 ADE（2.5k★），复用本机已装 Codex、Claude Code、Cursor 等运行环境，提供托管 Git worktree、自动化、作用域 MCP 与文档化的 Provider 交接。
- **[Kettu](https://github.com/KettuAI/Kettu):** 本地优先桌面 ADE（`v0.1.105`，2.2k★），支持 50 个编程智能体（原生接入 Claude Code、Codex、OpenCode、Pi、Cline、DeepSeek Harness、ZCode + 43 个 ACP harness），提供最多 9 分屏、自动 worktree、diff/命令审批卡片、交互制品预览、远程桌面串流、插件市场，以及端到端加密的 iOS（TestFlight）、Android APK、社区鸿蒙 NEXT 与 Web 客户端。AGPL-3.0 附 `affectUI` 豁免；插件 API 为 MIT。
- **[CLI Agent Orchestrator (AWS Labs)](https://github.com/awslabs/cli-agent-orchestrator):** Apache-2.0 的 tmux 多智能体编排器（`v2.6.0`），在隔离 tmux 会话中协调 Kiro CLI、Claude Code、Codex CLI 与 Antigravity CLI 并支持主管/子代理交接。
- **[Agent Deck](https://github.com/asheshgoplani/agent-deck):** MIT 许可的 tmux TUI 编排器（`v1.16.46`），覆盖 Claude Code、Codex、Gemini CLI、Antigravity、OpenCode、Kimi 与 Pi，支持分组、会话分叉、Git worktree、成本追踪与跨会话消息发送。
- **[Antumi](https://github.com/flyhero/antumi):** 本地优先 CLI 工作台（已变更为 AGPL-3.0 许可），提供 Agent/模型切换、可见历史交接、任务、worktree、额度与定时，并提供端到端加密的 Android APK 与鸿蒙（HarmonyOS）手机端。
- **[CCManager](https://github.com/kbwo/ccmanager):** MIT 许可的 worktree 优先 CLI 会话管理器（无需 tmux），支持 Claude Code、Gemini CLI、Codex CLI、Cursor Agent、Copilot CLI、Cline CLI、OpenCode 与 Kimi CLI，支持跨 worktree 复制 Claude 会话数据。
- **[Parallel Code](https://github.com/johannesjo/parallel-code):** MIT 许可的本地 macOS/Linux 桌面 ADE（`v7.2.0`），在独立 Git worktree（可选 Docker）中并行运行已装 Claude Code、Codex、OpenCode、Copilot CLI 与 Antigravity CLI，并支持扫码配对手机浏览器与 Android App 远控。
- **[TaroBird](https://github.com/cloveric/tarobird):** 开源自托管 IM 风格 ADE（`v1.14.1`，AGPL-3.0），直接调度官方本机 CLI（Codex、Claude Code、DeepSeek Harness、Kimi Code、Antigravity、Pi、OpenCode `opencode acp`），支持多主机私网、多 Bot 群聊、ADHD 多窗格面板（最多 12 格）、可视化 Bot 间工作流画布、Superagent 委派、远程控屏，以及原生 macOS、Windows、Linux、iOS（App Store）、Android（Google Play）与 Web 端。
- **[Herdr](https://github.com/herdrdev/herdr):** 持久化终端运行时，识别运行中 Agent，支持会话恢复、SSH 与 Agent 消息；进程识别与扫描已装 CLI 不同。
- **[cmux](https://github.com/manaflow-ai/cmux):** 原生 macOS 终端工作区，包含 Agent 通知、浏览器与自动化 API；iOS 为付费 beta，服务器目录与客户端采用不同许可。
- **[cc-connect](https://github.com/chenhg5/cc-connect):** 将已装编程 CLI 接入微信、飞书、Telegram、Slack 等消息平台；切会话/API Provider 的命令不代表跨 CLI 上下文迁移。
- **[VibeTunnel](https://github.com/amantus-ai/vibetunnel):** 通过浏览器和手机控制已有终端会话及编程 CLI；定位为终端桥接，不是结构化跨 Agent 聊天工作台。
- **[CC Switch](https://github.com/farion1231/cc-switch):** 桌面 CLI/Provider 配置、安装、MCP、Skills、用量与会话工具；是配套配置管理器，不是统一对话运行时。
- **[GitKraken Kepler](https://www.gitkraken.com/kepler):** 商业独立多仓库 ADE（“智能体驱动开发的总控台”），以可视化 Agent Graph 跨 Jira、Linear、GitHub、GitLab 与 Azure DevOps 编排模型/引擎无关的编码会话（Claude Code、Codex、Copilot、Cursor、OpenCode）。
- **[Intent (Augment Code)](https://intentapp.dev/):** 商业桌面 ADE，围绕“协调者—实现者—验证者”活规格流水线，在隔离 Git worktree 中并行调度编程智能体（Augment `auggie`、Claude Code、Codex）并设置人工审批检查点。
- **[Agentastic](https://www.agentastic.dev/):** 商业原生 macOS 多智能体 ADE，支持 50+ 编程智能体在隔离 Git worktree 或 Apple/Docker 容器中运行，集成编辑器、终端、浏览器自动化与智能体审查。
- **[Awesome ADE](https://github.com/kyrolabs/awesome-ade):** 开源 ADE 精选目录，按 5 层技术栈（Harness、Orchestrator、Isolation、Surface、Context）梳理 TUI、tmux 框架、桌面应用、Web 控制台与沙箱工具。

<a id="cli-workflow-systems"></a>
## 🧰 CLI 工作流系统与增强套件

- **[anomalyco/opencode](https://github.com/anomalyco/opencode)：** 开源编码代理。
- **[code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)：** OMO，最佳智能体运行框架（原 oh-my-opencode），为 OpenCode 和相关编码代理提供异步子代理、精选工具与更强的代理体验。
- **[UfoMiao/zcf](https://github.com/UfoMiao/zcf)：** 面向 Claude Code 与 Codex 的零配置代码流。
- **[Yeachan-Heo/oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex)：** OmX，为 OpenAI Codex CLI 提供 hooks、智能体团队、HUD 等增强能力。
- **[alvinunreal/oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim)：** oh-my-opencode 的精简、清理与微调版本，显著降低 token 消耗。
- **[agent-sh/agentsys](https://github.com/agent-sh/agentsys)：** 面向 Claude Code、OpenCode、Codex、Cursor、Kiro 的自动化系统，用插件、agents 与 skills 自动化 AI 编码周边工作。
- **[zhukunpenglinyutong/ai-max](https://github.com/zhukunpenglinyutong/ai-max)：** 一键提升 Claude Code“智商”的增强套件，包含生产级 agents、skills、hooks、commands、rules 与 MCP 配置。

<a id="workflow-systems"></a>
## 🧠 工作流系统与规格驱动开发

- **[obra/superpowers](https://github.com/obra/superpowers)：** 一个真正有效的智能体技能框架与软件开发方法论。
- **[github/spec-kit](https://github.com/github/spec-kit)：** 帮助你快速开始规格驱动开发（Spec-Driven Development）的工具包。
- **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)：** 谷歌开源插件（Apache-2.0，`egm.dev`），将保留项目上下文撰写规格的“大象（Elephant）”与无状态、以全新视角审校的“金鱼（Goldfish）”审查者解耦。
- **[awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows):** AI-Driven Development Life Cycle 工作流，通过持久状态和人工审批节点串联需求、决策、实现、测试与运维。支持 Kiro、Claude Code、Codex、Cursor、OpenCode、GitHub Copilot 等编程智能体。
- **[Tencent/LoopForge](https://github.com/Tencent/LoopForge)：** 腾讯开源的 Go 语言自托管编程智能体交付编排器，通过脚本化阶段与人工审批门禁调度 CodeBuddy、Codex 与 Claude Code。
- **[bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)：** 敏捷 AI 驱动开发的突破性方法。
- **[open-gsd/gsd-core](https://github.com/open-gsd/gsd-core)：** GSD Core（已归档仓库 `gsd-build/get-shit-done` 的继任项目），轻量的元提示、上下文工程与规格驱动开发系统。
- **[Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)：** 面向 AI 编码助手的规格驱动开发（SDD）。
- **[OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files)：** 在 Claude Code 中实现类 Manus 的持久化 Markdown 规划技能，即支撑那次 20 亿美元收购背后的工作流模式。
- **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)：** 一个 MCP 服务器，为 AI 辅助软件开发提供结构化规格驱动工作流工具，并带有实时 Web 仪表盘与 VSCode 扩展。
- **[Pimzino/claude-code-spec-workflow](https://github.com/Pimzino/claude-code-spec-workflow)：** 面向 Claude Code 的自动化工作流，提供新功能的规格驱动开发流程与缺陷修复流程。
- **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd)：** 把 AI 编码代理转化为生产可用的规格驱动开发系统，覆盖需求、设计、任务到实现。
- **[Q00/ouroboros](https://github.com/Q00/ouroboros)：** 停止提示式写作，开始精确定义。
- **[papaoloba/spec-based-claude-code](https://github.com/papaoloba/spec-based-claude-code)：** 使用自定义斜杠命令在 Claude Code 中实现规格驱动开发工作流。
- **[pdoronila/cc-sdd](https://github.com/pdoronila/cc-sdd)：** 在 Claude Code 内部实现的规格驱动开发工作流。
- **[kellemar/claude-code-specs-generator](https://github.com/kellemar/claude-code-specs-generator)：** 受 Amazon Kiro IDE 启发的文档与上下文管理系统，可生成结构化规格文档，增强 Claude Code 对项目的理解。

<a id="multi-agent-orchestration"></a>
## 🤖 多智能体编排与协作

- **[affaan-m/ECC](https://github.com/affaan-m/ECC)：** 面向 Claude Code、Codex、OpenCode、Cursor 等的智能体编排与性能优化系统（原 `everything-claude-code`），涵盖 skills、memory、安全与研究优先开发。
- **[ruvnet/ruflo](https://github.com/ruvnet/ruflo)：** MIT 开源智能体元框架（`v3.88.1`，85.1k★），用于部署协同多智能体集群与长程自主工作流。
- **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)：** 把完整 AI agency 带到你手边：从前端专家到社区运营、从创意注入到现实校验，每个智能体都有明确人格、流程与交付物。
- **[wshobson/agents](https://github.com/wshobson/agents)：** 面向 Claude Code 的智能自动化与多智能体编排。
- **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)：** 可自托管的 Agent 团队控制台，提供角色、任务、预算、审批、定时和本机 Claude/Codex adapters；Agent 聊天仍为实验性。
- **[Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode)：** 面向 Claude Code 的多智能体编排系统，支持 Autopilot、Ultrapilot、Swarm、Pipeline、Ecomode 五种执行模式，并内置大量 skills 与专用 agents。
- **[fengshao1227/ccg-workflow](https://github.com/fengshao1227/ccg-workflow)：** 多模型协作开发系统：Claude 负责编排，Codex 负责后端，Gemini 负责前端，提供一键安装与覆盖全流程的命令集。
- **[stellarlinkco/myclaude](https://github.com/stellarlinkco/myclaude)：** 多智能体编排工作流系统，支持 Claude Code、Codex、Gemini 与 OpenCode。
- **[SeemSeam/claude_codex_bridge](https://github.com/SeemSeam/claude_codex_bridge)：** 基于 tmux/WezTerm 的 Claude、Codex 与 Gemini 实时多 AI 协作桥接（原 `bfly123/claude_code_bridge`），具备持久上下文。
- **[catlog22/maestro-flow](https://github.com/catlog22/maestro-flow)：** 意图驱动的多智能体工作流编排框架（已归档仓库 `catlog22/Claude-Code-Workflow` 的演进版），提供自适应生命周期引擎、知识图谱、hooks 与可视化面板。
- **[Ido-Levi/Hephaestus](https://github.com/Ido-Levi/Hephaestus)：** 半结构化智能体框架：工作流会随着智能体发现需求而自我构建，而不是完全依赖预先预测。
- **[avivl/claude-007-agents](https://github.com/avivl/claude-007-agents)：** 统一的 AI 智能体编排系统，涵盖 14 个类别中的数十个专用 agents，用于现代软件开发。
- **[N1nEmAn/acca](https://github.com/N1nEmAn/acca)：** 多 AI 协作工作流系统，让 Antigravity 编排 Claude CLI 与 Codex CLI 协同工作。
- **[williamnie/aegisFlow](https://github.com/williamnie/aegisFlow)：** 多智能体工作流：调用本地 CLI 工具，把一个想法转化为完整 PRD 和技术设计，并调度工具进行开发。

<a id="task-memory-workspace"></a>
## 🗂️ 任务、记忆与工作区管理

- **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)：** 跨会话持久化记忆压缩与自动上下文注入工具，支持 Claude Code、Codex、Gemini CLI 与 GitHub Copilot。
- **[eyaltoledano/claude-task-master](https://github.com/eyaltoledano/claude-task-master)：** 可嵌入 Cursor、Lovable、Windsurf、Roo 等环境的 AI 任务管理系统。
- **[BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban)：** 多 Agent 任务/worktree/审查工作台；公司于 2026 年 4 月宣布关闭，转社区/本地形态继续，旧托管远程服务退出。
- **[gastownhall/beads](https://github.com/gastownhall/beads)：** 基于 Git 的编码代理记忆与任务图谱增强工具（由 `steveyegge/beads` 迁移）。
- **[gastownhall/gastown](https://github.com/gastownhall/gastown)：** Gas Town：多智能体工作区管理器（由 `steveyegge/gastown` 迁移）。
- **[snarktank/ai-dev-tasks](https://github.com/snarktank/ai-dev-tasks)：** 一个用于管理 AI 开发智能体的简洁任务管理系统。

<a id="skills-context-packs"></a>
## 🧩 Skills、上下文工程与 Agent 套件

- **[mattpocock/skills](https://github.com/mattpocock/skills)：** 提炼自真实 `.agents` 工作流的 `SKILL.md` 软件工程技能集，覆盖规划、TDD、重构与架构设计。
- **[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)：** Addy Osmani 整理的生产级 AI 编程智能体工程技能集，覆盖 Web 质量、性能、测试与代码审查。
- **[google/skills](https://github.com/google/skills)：** 谷歌官方推出的 Agent Skills 集合，覆盖 Google Cloud、Firebase、Android、Web 与 Gemini 技术栈，兼容主流 MCP 与 `SKILL.md` 框架。
- **[janestreet/agent_skills](https://github.com/janestreet/agent_skills)：** Jane Street 开源的 `SKILL.md` 技能集（MIT），首发 `socratic-tutor` 以诊断评估和间隔复习的方式指导结构化技术学习。
- **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)：** Cloudflare 开源的多阶段安全审计技能，产出经独立核验、机器可读的漏洞报告。
- **[pbakaus/impeccable](https://github.com/pbakaus/impeccable)：** 面向 Claude Code、Codex、Cursor、Copilot 与 Gemini CLI 的前端设计词表，提供 `critique`/`audit`/`polish` 命令与本地反“AI 廉价感”校验钩子。
- **[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)：** 提炼自知名品牌设计系统的 `DESIGN.md` 规范合集，放入项目即可引导编程智能体生成风格统一的界面组件。
- **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)：** 为编程智能体注入审美方向的模块化技能集，结合艺术指导、参考图与浏览器实测，告别千篇一律的默认 UI。
- **[heydamir/unslop](https://github.com/heydamir/unslop)：** 九轮递进式前端界面审校与修复技能，自动排查并消除常见“氛围编程”AI 视觉套路。
- **[GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src)：** Chrome 团队维护的现代 Web 平台最佳实践指南源，防止编程智能体输出过时或已废弃的浏览器 API。
- **[ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)：** 精选的 Claude Skills、资源与工具清单，用于定制 Claude AI 工作流。
- **[Context7](https://github.com/upstash/context7):** Upstash 的文档上下文工具，通过 CLI + Skills 或 MCP，为编程智能体获取最新、版本对应的库文档与示例。
- **[muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering)：** 面向上下文工程、多智能体架构与生产级智能体系统的综合 Agent Skills 集合。
- **[garrytan/gstack](https://github.com/garrytan/gstack)：** 复现 Garry Tan 当前的 Claude Code 配置：15 个带强观点的工具，分别扮演 CEO、设计师、工程经理、发布经理、文档工程师和 QA。
- **[Vercel Plugin for Coding Agents](https://vercel.com/changelog/introducing-vercel-plugin-for-coding-agents)：** 面向 Claude Code 和 Cursor 的官方上下文插件，实时注入 Vercel 平台知识。内置 47+ skills、专用 agents、slash commands 和 post-tool 校验。
- **[diet103/claude-code-infrastructure-showcase](https://github.com/diet103/claude-code-infrastructure-showcase)：** 展示 Claude Code 基础设施实践示例，包含 skill 自动激活、hooks 与 agents。
- **[OneRedOak/claude-code-workflows](https://github.com/OneRedOak/claude-code-workflows)：** 作者长期重度使用 Claude Code 后沉淀出的最佳工作流与配置，基于 AI 原生创业实践经验。
- **[feiskyer/claude-code-settings](https://github.com/feiskyer/claude-code-settings)：** 面向氛围编程（vibe coding）的 Claude Code 设置、命令与 agents。
- **[quboqin/template-agenticide-vibecoding](https://github.com/quboqin/template-agenticide-vibecoding)：** 基于 Spec-Driven 与 Test-Driven 的 Claude Code 定制化研发流程与 AI 团队协作框架。

<a id="visual-workflow-tooling"></a>
## 🛠️ 可视化工作流工具

- **[nexu-io/open-design](https://github.com/nexu-io/open-design)：** 开源、本地优先的协作式 AI 设计智能体工作空间，支持与编程智能体协同制作原型、网站、应用和动效资产。
- **[meta/astryx](https://github.com/meta/astryx)：** Meta 开源的高可定制、面向智能体就绪的 React 设计系统，内置 MCP 服务与本地 AI 设计令牌规则。
- **[breaking-brake/cc-wf-studio](https://github.com/breaking-brake/cc-wf-studio)：** 面向 AI 智能体的可视化工作流编辑器，支持自然语言编辑、导出并运行工作流。
- **[Stitch](https://stitch.withgoogle.com/)：** Google Labs 的 AI 原生 UI 设计画布，可把自然语言转成高保真界面，支持快速迭代、批注反馈，以及面向后续开发工具的导出。
- **[OleynikAleksandr/antigravity-subagents](https://github.com/OleynikAleksandr/antigravity-subagents)：** 为 Antigravity IDE 提供专用子智能体基础设施。

<a id="historical-workflow-references"></a>
## 🕰️ 历史 / 不可用工作流参考

- **zengruifeng56-del/auto-dev-scheduler：** 与 OpenSpec 深度绑定的 AI 并发自动调度工具。该仓库在 2026 年 3 月 22 日检查时已无法在 GitHub 访问，因此这里仅作为历史参考保留。


<a id="recent-reading"></a>
## 📚 近期文章与实践指南

以下均为官方来源，按发布日期倒序排列。补充进工具清单的既有项目不代表近期刚发布。

| 发布日期 | 文章 | 实践价值 |
| --- | --- | --- |
| 2026-12-22 | [Every Lovable preview now runs on OJ](https://lovable.dev/blog/every-lovable-preview-now-runs-on-oj) | 完成从 Vite 向 Rust 原生开发服务器 OJ 的全面迁移，显著加快智能体实时预览启动与迭代速度。 |
| 2026-12-21 | [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) | 发布 1M 上下文的 Claude Opus 5.6（长程智能体编程、空间/视觉与电脑操控）与 Sonnet 5.6（claude.ai 新默认模型），保持 5.5 价位并同步上线 Claude Code `v2.1.354`、Devin、Conductor 与 GitHub Copilot。 |
| 2026-12-21 | [Introducing Google Antigravity on Android and iOS](https://antigravity.google/blog/antigravity-mobile/) | 推出原生移动端总控应用，可配对本机 Antigravity 桌面/CLI/IDE 会话或启动云端 Remote Agents，支持单手 diff 审查与命令审批。 |
| 2026-12-21 | [GPT-Ada is now in private preview for GitHub Copilot](https://github.blog/changelog/2026-12-21-gpt-ada-is-now-in-private-preview-for-github-copilot/) | OpenAI 面向复杂代码库长程多智能体协作的编码模型 GPT-Ada 在 GitHub Copilot 开启私有预览。 |
| 2026-12-21 | [Claude Opus 5.6 and Claude Sonnet 5.6 are now available in Devin](https://devin.ai/blog/claude-opus-5-6-sonnet-5-6) | 在 FrontierCode 2.0 基准中，Opus 5.6（57.6%，$3.12/任务）与 Sonnet 5.6（52.1%，$1.61/任务）分列前两位，并已上线 Devin Desktop、CLI 与 Cloud 预览。 |
| 2026-12-18 | [0.107.0: Introducing Conductors](https://www.conductor.build/changelog/0.107.0-introducing-conductors) | 推出可启动并监管多个子工作区与会话的持久化管理智能体（Conductors），承接 [Remote control 正式版（`0.106.0`）](https://www.conductor.build/changelog/0.106.0-remote-control)与 [Antigravity 集成（`0.103.0`）](https://www.conductor.build/changelog/0.103.0-antigravity-in-conductor)。 |
| 2026-12-17 | [Introducing Agent View in Antigravity CLI](https://antigravity.google/blog/agent-view-in-antigravity-cli/) | 在 `agy` 中引入统一终端总控视图，集中追踪本地与 SSH 并行会话、快速发现等待审批的提示并避免终端关闭丢失进度。 |
| 2026-12-17 | [Create native mobile apps with Lovable](https://lovable.dev/blog/create-native-mobile-apps-with-lovable) | 将 Lovable 从 Web 应用扩展至自然语言构建、云设备或真机测试并发布原生 iOS 与 Android 应用。 |
| 2026-12-11 | [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) | 发布具备原生音视频感知与 Codex 持久化模式的旗舰推理/编程模型，显著降低单个合入任务的 token 成本（同步见 [Devin 评测](https://devin.ai/blog/gpt-6-3-astra)）。 |
| 2026-12-07 | [Multiplayer Agents Everywhere you Work](https://cursor.com/changelog/multiplayer-slack) | 将团队共享智能体延伸至 Slack、Microsoft Teams、Linear、GitHub 与 Jira，支持多人共同 @ 调度、纠偏与审查云端运行。 |
| 2026-12-02 | [Introducing Devin in AWS Transform: From modernized code to production on AWS](https://devin.ai/blog/devin-in-aws-transform) | 直接在 AWS Transform 迁移任务中启动 Devin 会话，执行端到端测试、修复回归并提交可审查 PR 直至上线。 |
| 2026-12-02 | [Devin Gets a GPU](https://devin.ai/blog/devin-gets-a-gpu) | 为 Devin Cloud 虚拟机引入 NVIDIA T4 GPU 支持，使自主智能体可编译、渲染并可视化测试图形、游戏、机器学习与科学计算任务。 |
| 2026-12-01 | [Amazon Ergo is now available in Kiro](https://kiro.dev/blog/ergo/) | 亚马逊 1M 上下文开源权重软件工程模型 Ergo 在 Kiro 开启预览（1.2x 积分倍率），适合高频低成本智能体迭代。 |
| 2026-11-30 | [Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build) | SpaceXSI 与 Cursor 统一品牌为 Grok Build，推出脱离 VS Code 内核重写的 Worker 线程 Agents Window 与 Grok Build TUI，并保留第三方模型支持。 |
| 2026-11-30 | [Shared Kiro Crew: one AI agent workspace for your whole team](https://kiro.dev/blog/crew-for-teams/) | 团队共享同一 AI Crew 的记忆、技能与排程，一人纠偏全员受益；同期发布 [Kiro Enterprise Management 正式版](https://kiro.dev/blog/enterprise-management/)。 |
| 2026-11-24 | [Bringing MCP Apps to Antigravity](https://antigravity.google/blog/mcp-apps-in-antigravity) | 基于开放标准 SEP-1865 实现 MCP Apps，让 MCP 工具在 Antigravity 内直接渲染交互式 HTML 图表、检视器与自定义视图。 |
| 2026-11-24 | [Introducing SWE-2.1](https://cognition.com/blog/swe-2-1) | 纯强化学习升级版代码模型，重点提升长程软件工程与网络安全基准表现（FrontierCode 2.0、Terminal-Bench 4.1、ExploitGym）。 |
| 2026-11-18 | [Gemini 4 Neon in Google Antigravity](https://antigravity.google/blog/gemini-4-neon-in-google-antigravity) | 推出作为日常主力模型的 Gemini 4 Neon，在 Carbon 的深层长程推理与 Hydrogen 的高速执行之间取得平衡。 |
| 2026-11-17 | [Introducing Devin Bots: from tasks to outcomes](https://devin.ai/blog/introducing-devin-bots) | 带记忆的持久化管理智能体负责长期目标并协调并行子 Devin 团队，仅在关键决策时向工程师汇总确认。 |
| 2026-11-11 | [Air in JetBrains IDEs: Run and Review AI Coding Agents](https://blog.jetbrains.com/ai/2026/11/air-in-jetbrains-ides-ga/) | JetBrains 2026.3 原生内置 Air，通过 ACP 统一运行并按行审查 Junie、Claude、Codex、Gemini、Copilot 与 OpenCode。 |
| 2026-11-10 | [Cursor Projects is now multiplayer](https://cursor.com/blog/projects-multiplayer) | 多人协作工作区把统一上下文与跨成员的智能体协同带入同一 Project。 |
| 2026-11-09 | [Sunsetting Sourcegraph Cody and building the future of code intelligence](https://sourcegraph.com/blog/sunsetting-cody-future-of-code-intelligence) | 公布 Cody 于 2027 年 1 月 31 日终止生命周期，Sourcegraph 聚焦面向外部编程智能体的 Code Search、Deep Search 与 MCP 上下文基础设施。 |
| 2026-11-06 | [Voice Chat with Agents](https://cursor.com/changelog/voice-chat) | 支持在 IDE、Web 与 iOS 端与编程智能体进行双向实时语音通话，随时追问 diff、检查进度与调整方向。 |
| 2026-11-06 | [Beyond code generation: A developer's guide to agentic engineering](https://github.blog/ai-and-ml/github-copilot/beyond-code-generation-a-developers-guide-to-agentic-engineering/) | 总结面向智能体工程的规格收敛、多智能体并行编排、变更审查与生产排障实践。 |
| 2026-11-05 | [Build Live Apps in Cursor](https://cursor.com/changelog/build-live-apps) | 云端智能体可直接在编辑器内完成脚手架、安全检查、Postgres/SSO 配置并发布可分享的在线 Web 应用。 |
| 2026-11-04 | [Introducing routines in Claude Code](https://claude.com/resources/articles/introducing-routines-in-claude-code) | 通过定时与 webhook 触发的 `/schedule` 例行会话，自动化告警分诊、PR 移植与回归巡检。 |
| 2026-10-29 | [Jules Turndown](https://jules.google/docs/changelog/2026-10-29/) | 独立版 Jules 已于 11 月 12 日转入只读并将于 12 月 31 日停服，后台编程能力并入 Antigravity；可通过 `@google/jules` 导出数据。 |
| 2026-10-28 | [Route and orchestrate models with GitHub Copilot Fusion](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/) | 按工作量档位在 Single、Cascade、Critique 模式间动态路由与编排多前沿模型。 |
| 2026-10-28 | [GitHub Universe 2026: Evolving every layer of the stack](https://github.blog/news-insights/company-news/github-universe-2026-evolving-every-layer-of-the-stack/) | 发布跨仓库并行的 Copilot Projects、跨端云沙箱、Computer Use 预览与自进化 Automations。 |
| 2026-10-20 | [Agent SDK](https://cursor.com/changelog/agent-sdk) | 使用 `@cursor/agent-sdk` 将自定义智能体定义为包含指令、工具、skills、MCP 连接与评测的代码目录。 |
| 2026-10-20 | [Introducing memory in Kiro IDE and CLI](https://kiro.dev/blog/memory-in-ide-cli/) | 介绍 Kiro IDE 与 CLI 共享偏好和仓库知识的基础架构（已于 11 月 30 日扩展为 IDE/CLI/Web 跨设备同步）。 |
| 2026-10-16 | [Cloud Agent Canvases and Environment Improvements](https://cursor.com/changelog/cloud-agent-canvases-and-environments) | 云端智能体可生成可分享的交互画布；beta 版 Environments API 用于管理执行环境。 |
| 2026-10-06 | [Stack Overflow Developer Survey 2026: AI](https://survey.stackoverflow.co/2026/ai) | 12,255 名编程智能体受访者中，Claude Code 以 65.5% 领先，其次为 GitHub Copilot（58.7%）、OpenAI Codex（29.5%）、Cursor（25.5%）、Google Antigravity（16.0%）、Gemini Code Assist（14.6%）与 OpenCode（13.6%）；73% 的 AI 用户每天使用编程助手/智能体。 |
| 2026-10-05 | [ReviewBench: An open benchmark for AI code review](https://github.blog/ai-and-ml/reviewbench-an-open-benchmark-for-ai-code-review/) | 研究预览版审查基准，提供公开 PR、标注缺陷、评估工具及 precision/recall 指标，用于比较审查智能体。 |


## 🤝 贡献指南

欢迎贡献！请阅读我们的[贡献指南](CONTRIBUTING.md)，了解如何提交拉取请求、报告问题和建议新工具。

### 如何贡献

1. Fork 此仓库
2. 创建新分支 (`git checkout -b feature/new-tool`)
3. 添加您的工具，使用正确的格式和官方 URL
4. 提交更改 (`git commit -am 'Add new tool: ToolName'`)
5. 推送到分支 (`git push origin feature/new-tool`)
6. 创建拉取请求

### 工具提交指南

- 包含官方网站 URL
- 提供清晰、简洁的描述
- 适当分类
- 确保工具使用 AI 进行编码/开发
- 对 workflow 系统和 agent 套件，请放入最合适的 workflow 分类

## 📄 许可证

本项目采用 MIT 许可证 - 详情请查看 [LICENSE](LICENSE) 文件。

## ⭐ Star 

如果您觉得这个列表有帮助，请考虑给个 star！⭐

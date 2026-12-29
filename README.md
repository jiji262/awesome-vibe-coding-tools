# Awesome Vibe Coding Tools ✨

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Contributors Welcome](https://img.shields.io/badge/contributors-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)

> A curated list of vibe coding plugins, IDEs, development tools, and workflow systems that enhance programming productivity through artificial intelligence.

**Research refresh: 2026-12-24.** Recent reading covers October 5–December 24, 2026; catalog additions and lifecycle updates cover the fast-growing Agentic Development Environment (ADE) ecosystem, December 2026 model/mobile launches, and renamed, relicensed, archived, or sunset projects. Updated entries are checked against official documentation and repositories.

## 📋 Table of Contents

- [AI-Enhanced IDEs & Editors](#ai-enhanced-ides--editors)
- [Terminal-Based AI Agents](#terminal-based-ai-agents)
- [VS Code Extensions](#vs-code-extensions)
- [Web-Based Development Platforms](#web-based-development-platforms)
- [Enterprise & Platform Solutions](#enterprise--platform-solutions)
- [Specialized Tools](#specialized-tools)
- [Agentic Development Environments (ADEs), Workbenches & Remote Control](#agent-workbenches)
- [CLI Workflow Systems & Agent Enhancers](#cli-workflow-systems)
- [Workflow Systems & Spec-Driven Development](#workflow-systems)
- [Multi-Agent Orchestration & Collaboration](#multi-agent-orchestration)
- [Task, Memory & Workspace Management](#task-memory-workspace)
- [Skills, Context Engineering & Agent Packs](#skills-context-packs)
- [Visual Workflow Tooling](#visual-workflow-tooling)
- [Historical / Unavailable Workflow References](#historical-workflow-references)
- [Recent Articles & Practical Guides](#recent-reading)
- [Contributing](#contributing)
- [License](#license)

## 🚀 AI-Enhanced IDEs & Editors

- **[Grok Build (formerly Cursor)](https://cursor.com/):** SpaceXSI's unified AI coding desktop app following SpaceX's August 2026 acquisition and [November 30, 2026 rebrand](https://grok.com/news/cursor-is-now-grok-build). Features a rewritten worker-thread Agents Window (decoupled from VS Code internals for dozens or hundreds of parallel agents), multiplayer Projects and team agents across Slack/Teams/Linear/GitHub/Jira, two-way voice chat, shareable Live Apps, interactive canvases, `@cursor/agent-sdk`, iOS remote control, and multi-model support (Grok alongside third-party frontier models).
- **[Devin Desktop (formerly Windsurf)](https://devin.ai/desktop):** Cognition's rebranded AI IDE pairing Devin Local with persistent background local sessions, Claude Opus/Sonnet 5.6 and GPT-6.3 Astra support, a multi-tab Agent Command Center, Devin Bots canvas management, hardened Local Hands security guardrails, MCP tool approval controls, and integrated Devin Review.
- **[Kiro](https://kiro.dev/):** AWS's spec-driven IDE and official successor to Amazon Q Developer IDE plugins. Features requirements/design/task workflows, Shared Kiro Crew team workspaces, cross-device memory sync across IDE/CLI/Web, Kiro Enterprise Management GA (policy-as-code, CloudTrail, OpenTelemetry), Kiro Reviewer preview, Amazon Ergo open-weight model preview, configurable compaction thresholds and refined classifier-assisted "Approve for me" permissions (`1.7.76`), Remote SSH/Dev Containers/Cloud Sessions, OS command sandboxing, and Kiro Mobile for Android.
- **[Google Antigravity](https://antigravity.google/):** Google's agent-first development platform spanning the Antigravity desktop app, IDE, CLI, SDK, and [native Android & iOS mobile app](https://antigravity.google/blog/antigravity-mobile/) (`2026-12-21`) for remote-controlling local builds or cloud Remote Agents with one-handed diff review and approvals. Powered by Gemini 4 Neon (default) alongside Carbon/Argon + Hydrogen Orchestrator routing, `/swarm` subagent teams, interactive MCP Apps (SEP-1865), Dynamic Workflows, SSH remote connections, live GitHub PR status, Voice Mode, and an official Plugin Marketplace.
- **[JetBrains Air](https://www.jetbrains.com/air/):** Generally available in JetBrains 2026.3 IDEs as a built-in agentic workspace supporting Junie (including Eco Mode and free Junie Lite), Claude Code, Codex, Gemini, GitHub Copilot (BYO subscription), and OpenCode via ACP. Features pre-approval file-edit diff previews, line-anchored diff review, collapsible reasoning views, multi-project window controls, usage cost-estimation banners, Git worktrees, local model support, Air Cloud, iOS/Android companion apps, and Air Governance.
- **[CodeBuddy (Tencent Cloud)](https://cloud.tencent.com/product/codebuddy):** AI-driven IDE for automated frontend/backend/database generation, integrated with multiple LLM choices and Figma-to-code capabilities.
- **[Trae](https://trae.ai/):** ByteDance automated builder, syncs Figma design to code, and specializes in low-code prototyping for small teams.
- **[Zed](https://zed.dev/):** Rust-powered 120fps editor (`v1.33.0`) with Agent Client Protocol (ACP) integration for external CLI agents (Claude, Codex, and others), automated subagent compaction and on-the-fly subagent model selection, unified Git Panel staged/unstaged diff switching, global agent skills in remote projects, `AGENTS.md` support, and cloud or self-hostable Zeta 2.1 edit predictions.
- **[Apple Xcode](https://developer.apple.com/xcode/):** Apple's IDE for macOS/iOS/Swift development with built-in agentic coding. Xcode 26.3 introduced native MCP-based integration for autonomous coding agents (such as Claude Agent and OpenAI Codex), while Xcode 27 expanded frontier model support (including Gemini), a dedicated Intelligence tab/plan mode, and Apple-curated agent skills.
- **[Lingma (Tongyi Lingma)](https://tongyi.aliyun.com/lingma):** Alibaba's flagship code assistant, supports Chinese/English, major IDEs and standalone operation.
- **[Comate (Baidu)](https://comate.baidu.com/):** Multi-lingual, 50% real adoption, supports all major IDEs and plugins, end-to-end developer automation.
- **[Qoder](https://qoder.ai/):** Intelligent code generation and programming assistant with support for multiple programming languages, offering code completion, error detection, and smart refactoring capabilities.
- **[Crystal (Claude Code Manager)](https://github.com/stravu/crystal):** Historical Claude/Codex session and worktree manager; deprecated in February 2026 in favor of [Nimbalyst](https://github.com/nimbalyst/nimbalyst).
- **[Void](https://voideditor.com/):** Open-source Cursor alternative, checkpoint visualization, agentic AI with any model/local hosting, privacy-focused for enterprise use.
- **[IntelliJ IDEA AI](https://www.jetbrains.com/idea/):** Enterprise mainstream Java IDE with native AI completion, code navigation for massive projects. Now integrated with JetBrains Air for multi-agent orchestration in JetBrains 2026.3+.


## 💻 Terminal-Based AI Agents

- **[Claude Code](https://claude.ai/code):** Anthropic's agentic coding tool ([anthropics/claude-code](https://github.com/anthropics/claude-code), `v2.1.358`) across terminal, IDE, desktop, and background routines (`/schedule` and webhooks). Defaults to 1M-context **Claude Opus 5.6** and **Claude Sonnet 5.6** (launched December 21, 2026 at unchanged 5.5 pricing), with stacked review support, session mobility with Claude Desktop, parallel subagents with selective single-agent stop, `REVIEW.md` rules in `/code-review`, TypeScript Mods, MCP Tasks & beta MCP server skills (`server:skill`), `PreSkillShellCommand` hooks, Chrome DOM/network inspection, `AGENTS.md` fallback, and Code Mode across Bedrock/Vertex/Foundry.
- **[Antigravity CLI (`agy`)](https://antigravity.google/cli):** Google's primary terminal agent for individual, AI Pro, and Ultra tiers, featuring [Agent View](https://antigravity.google/blog/agent-view-in-antigravity-cli/) (`2026-12-17`) for tracking parallel local and SSH sessions from one terminal dashboard, Auto mode, `/plugin` marketplace extensions, cloud remote-agent sessions, mobile app pairing, SSH image prompts, and `agy acp` editor server mode.
- **[Gemini CLI](https://github.com/google-gemini/gemini-cli):** Google's open-source terminal agent (`v0.74.1`) maintained for Gemini Code Assist Standard/Enterprise and API/Vertex workflows, with headless autonomous plan execution, MCP integrations, and containerized IDE sandboxing.
- **[Aider](https://aider.chat/):** Terminal Git-integrated pair programmer, high Swe-bench scores, focused on patching and smart code navigation.
- **[Cosine CLI](https://cosine.sh/cli):** Autonomous AI engineer in your terminal with full local tool access. Plans, writes, tests, and iterates like a real developer. Features cross-surface continuity between terminal and web, runs in your actual environment with access to local files, builds, and tests. No context switching required.
- **[Goose](https://github.com/aaif-goose/goose):** Open-source local-first agent (`v1.64.0`) with desktop, CLI, and API interfaces, a unified `models.dev`-backed provider catalog, `PostToolUse` result/error hooks, MCP extensions & interactive MCP App UIs, ACP support, macOS sandboxing, and Adversary Mode security review. Part of the Linux Foundation's Agentic AI Foundation.
- **[Kode CLI](https://github.com/shareAI-lab/Kode-CLI):** Open-source multi-model CLI agent (formerly `Kode`) supporting GLM, Qwen, Kimi, DeepSeek, and more. Features multi-model collaboration, expert model consultation (`AskExpertModel`), parallel subagents, and Tab-key model switching.
- **[Factory CLI](https://factory.ai/product/ide):** AI Droids for terminal and IDE with multi-model support (Claude, GPT, Gemini). Features adjustable autonomy levels, agentic search for million-line codebases, and cross-platform context memory. Works natively in VS Code, JetBrains, Vim, and more with enterprise-grade security.
- **[OpenCode](https://github.com/anomalyco/opencode):** Open-source coding agent (`v2.6.7`, plus `opencode-native` Rust TUI preview) with terminal, desktop, and IDE interfaces, LSP support, multi-model providers, Persistent mode on Responses API models, Markdown/JSON session export, inline HTML previews, scheduled/event-driven Desktop Automations, and plugin HTTP hooks.
- **[Warp](https://github.com/warpdotdev/warp):** Agentic terminal with a built-in coding agent and support for external Claude Code, Codex, and other CLI agents. The client is now open source; optional services have separate terms.
- **[Codex CLI](https://github.com/openai/codex):** OpenAI's open-source terminal coding agent (`rust-v0.180.0`) powered by **GPT-6.3 Astra** (persistent mode & native audio/video understanding) and unified ChatGPT+Codex usage pools. Features `--effort`/`--verbosity`/`--reasoning-summary` in `codex exec`/`codex review`, default automatic approval review for eligible `workspace-write` sessions, default TUI workspace views, remote control & device pairing (`/rc`, `/remote`), shared MCP connections, blocking `PreToolUse` hooks, agent-managed Git worktrees, modular `SKILL.md` skills, and `--oss` local Ollama/LM Studio execution.
- **[GitHub Copilot CLI](https://github.com/features/copilot/cli):** Terminal-native GitHub coding agent with Copilot Fusion routing, `/plan`, `/permissions assisted` classifier approvals, `/code` VS Code handoff, `/settings` dashboard, Browser Use plugin preview, enterprise sandbox network/CA controls, local model discovery, MCP/plugins/skills, and remote cloud session steering.
- **[Junie CLI](https://github.com/JetBrains/junie):** JetBrains' AI coding agent for terminal, IDE, and CI/CD pipelines with multi-vendor frontier LLM support, direct messaging to running subagents, and MCP integrations.
- **[Crush](https://github.com/charmbracelet/crush):** Charmbracelet's agent, multi-model and LSP, highly customizable terminal-based coding.
- **[Grok Build TUI (formerly Cursor CLI)](https://cursor.com/cli):** Companion terminal agent to Grok Build ([docs](https://docs.x.ai/build/overview)), uniting SpaceXSI's TUI with Cursor's agent harness and third-party models, with plan mode, subagents, worktrees, remote control, headless CI scripting, MCP, hooks, and skills.
- **[Devin CLI](https://cli.devin.ai/):** Cognition's official terminal coding agent bringing Devin workflows, Claude Opus/Sonnet 5.6, and GPT-6.3 Astra directly into local developer terminals.
- **[ZCode](https://github.com/zai-org/ZCode):** Z.ai's open-source coding agent harness (Apache-2.0) spanning a desktop app, web UI, and terminal agent CLI with GLM-5.4 and extensible multi-model workflows.
- **[Kimi Code CLI](https://github.com/MoonshotAI/kimi-code):** Moonshot AI's open-source terminal coding agent and companion desktop app (`kimi-code-desktop`, MIT, successor to archived `MoonshotAI/kimi-cli`).
- **[Mistral Vibe](https://github.com/mistralai/mistral-vibe):** Mistral's minimal open-source CLI coding agent (`v3.2.9`, Apache-2.0) with `vibe-acp` support for external ADEs.
- **[Groq Code CLI](https://github.com/build-with-groq/groq-code-cli):** Extensible plugin framework for workflow automation in CLI, fully customizable.
- **[Amp](https://ampcode.com/):** Independent frontier coding agent and dev environment (spun out of Sourcegraph) running autonomous tasks in temporary, hot-swappable cloud VMs ("Orbs") with uncommitted-work restore, web browsing, GitLab & GitHub integration, a Threads HTTP API, Mac & Apple Watch apps, multiplayer Spaces, CLI, and multi-model routing.
- **[iflow CLI](https://github.com/iflow-ai/iflow-cli):** Intelligent workflow automation CLI tool for developers, providing AI-powered task orchestration and streamlined development processes in the terminal.
- **[Qoder CLI](https://qoder.com/cli):** Command-line version of Qoder, bringing intelligent code generation and AI programming assistance to the terminal with multi-language support and smart refactoring capabilities.
- **[qwen-code](https://github.com/QwenLM/qwen-code):** Terminal-based coding agent from Alibaba Cloud that lives in the digital world. Features full codebase awareness, OAuth authentication, multi-model support, and strong code understanding capabilities. Supports code generation, debugging, and refactoring with 1M context window and vision model integration.
- **[Auggie](https://augmentcode.com/cli):** Command-line version of Augment Code, bringing enterprise-grade AI coding assistance to the terminal with large context windows and regulatory compliance features.
- **[Pi](https://pi.dev/):** Open-source terminal coding harness with multiple model providers, tree-structured sessions, and extensions, skills, and prompt templates. Supports interactive, print/JSON, RPC, and SDK use.
- **[Kiro CLI](https://kiro.dev/docs/cli/):** Terminal agent for building, testing, and deploying applications, with interactive and headless modes, Kiro Reviewer (`/review`), `PreToolUse`/`PermissionRequest` hooks, ACP integration, and cross-device memory synced with Kiro IDE and Web.
- **[Rovo Dev CLI](https://support.atlassian.com/rovo/docs/use-rovo-dev-cli/):** Atlassian's terminal coding agent with Jira/Confluence context, planning, session restoration, project memory, Git worktree mode, and MCP integrations.



## 🔌 VS Code Extensions

- **[GitHub Copilot](https://github.com/features/copilot):** Agentic delivery assistant with Copilot Fusion multi-model orchestration (Single, Cascade, Critique) across VS Code, github.com, Visual Studio, and GitHub Mobile, supporting Claude Opus/Sonnet 5.6, GPT-6.3 Astra, Gemini Helium, Kimi K3.1 Pro, and GPT-Ada private preview (`2026-12-21`). Includes a dedicated VS Code Agents Window, Adaptive/Max Copilot Code Review & Secret Protection AI Scan GA (`2026-12-15`), Browser Use preview, GitHub Copilot Evals preview, mobile local-agent control, and managed MCP connectors.
- **[Cline](https://github.com/cline/cline):** Autonomous AI agent with file/web editing, fully open-source and extensible, supports CLI mode.
- **[Continue](https://github.com/continuedev/continue):** Open-source coding agent and IDE extension supporting custom models, inline code chat, repository context, and CLI/CI workflows.
- **[RooCode](https://github.com/RooCodeInc/Roo-Code):** Multi-agent VS Code extension archived on May 15, 2026 as the original team pivoted to [Roomote](https://roomote.dev/); community continuation is maintained at [Zoo Code](https://github.com/Zoo-Code-Org/Zoo-Code).
- **[KiloCode](https://github.com/Kilo-Org/kilocode):** Roo/Cline superset, orchestrator mode and error recovery, credit-based system, advanced multi-agent permissions.
- **[Cody (Sourcegraph)](https://sourcegraph.com/docs/cody):** Multi-repo code search and assistant; **end of life announced for January 31, 2027** ([announcement](https://sourcegraph.com/blog/sunsetting-cody-future-of-code-intelligence)) as Sourcegraph refocuses on Code Search, Deep Search, and MCP context infrastructure for external coding agents.
- **[CodeGPT](https://codegpt.co/):** In-editor chat/AI debugging, explanations, code/test/doc generation, supports OpenAI/Anthropic.
- **[Graphite](https://graphite.dev/):** Stacked PR workflow, instant AI code review comments, sidebar branch management.
- **[Tabnine](https://www.tabnine.com/):** Local deployment, adaptive to personal coding style, ideal for privacy/security-first teams.
- **[Gemini Code Assist](https://codeassist.google/):** Deep Google/Colab integration for real-time code support.
- **[ChatGPT for VS Code](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt):** Direct OpenAI chat integration, supports debugging/testing/doc generation.
- **[Augment Code](https://augmentcode.com/):** 200K+ context tokens, optimized for large enterprise repos and regulatory compliance, with SOC2-ready deployment.


## 🌐 Web-Based Development Platforms

- **[Cosine](https://cosine.sh/):** Autonomous AI coding agent powered by Genie 2, designed to complete tasks end-to-end without human supervision. Features asynchronous task assignment, multi-agent deployment, and workflow integrations with Slack, Jira, and Linear. Achieves 72% on SWE-Lancer benchmark, leading in production-grade tasks.
- **[v0 (Vercel)](https://v0.app/):** Natural language to React/shadcn UI and full-stack web apps powered by Vercel Sandbox VM previews, automatic Git branch/PR workflows, v0 Skills, built-in codebase `Security Check` auditing, Slack MCP integration, and ChatGPT Business sign-in.
- **[Bolt.new (StackBlitz)](https://bolt.new/):** Full-stack app creation/deployment in-browser leveraging WebContainers, visual version history, Expo mobile export, and team token governance with no local tooling required.
- **[Lovable](https://lovable.dev/):** Natural-language full-stack web and [native iOS/Android mobile app](https://lovable.dev/blog/create-native-mobile-apps-with-lovable) builder defaulting to TanStack Start, with all previews running on [OJ](https://lovable.dev/blog/every-lovable-preview-now-runs-on-oj) (Rust-native dev server), Lovable Cloud MCP, permission/RLS security checks, and enterprise BYOC deployment on AWS and Azure.
- **[Replit AI Agent/Ghostwriter](https://replit.com/ai):** Browser IDE and Cloud Agents with multi-lingual coding, performance/monitoring subagents, and reviewable pull requests against team repositories.
- **[Google AI Studio](https://aistudio.google.com/):** Google's prompt-to-production app builder powered by the Antigravity coding agent. Supports Firebase-backed apps, Workspace integrations, mobile idea capture, native Android app generation, Play test-track publishing, and export to Antigravity.
- **[Knack](https://www.knack.com/):** Automated code/data-driven dev, optimized for speed/quality/team use cases.
- **[CodeWP](https://codewp.ai/):** AI site builder for WordPress, end-to-end generation and deployment.
- **[Figma Make](https://www.figma.com/):** Figma's AI-powered feature that creates functional prototypes and web apps from natural language prompts. Automatically generates frontend and backend code with Supabase integration for backend services.
- **[Base44](https://base44.com/):** Wix-acquired AI no-code platform for building web and mobile apps through natural language, Figma frame imports, and URL-to-app conversion, with built-in database, auth, storage, analytics, and email.
- **[Conductor](https://conductor.build/):** Multi-agent local and cloud ADE (now **Conductor from Meta**, `0.107.x`; after joining Meta and initially announcing a Conductor Cloud shutdown, the team [updated its announcement](https://www.conductor.build/announcement) confirming continued development). Runs parallel coding agents (Claude Code, Codex, Google Antigravity, Cursor, OpenCode, and Meta's Muse Code / free Muse Ember 1.1) in isolated Git worktrees or cloud microVM sandboxes, with persistent manager agents ([Conductors](https://www.conductor.build/changelog/0.107.0-introducing-conductors)), [Remote Control GA](https://www.conductor.build/changelog/0.106.0-remote-control) for iOS with voice mode, session import, and multiplayer workspaces.
- **[Aura](https://www.aura.build/):** AI-enhanced development platform offering real-time collaboration, intelligent code analysis, and automated optimization for building high-performance applications.
- **[Verdent](https://www.verdent.ai/):** Cloud-based AI development platform focused on sustainable and efficient application development with AI-driven code reviews and performance optimization.


## 🏢 Enterprise & Platform Solutions

- **[Codex (OpenAI)](https://openai.com/codex/):** Cloud agents, CLI, private deployments, comprehensive codegen with audit/security options.
- **[Devin (Cognition)](https://devin.ai/):** Autonomous software engineer platform with [Devin Mobile](https://devin.ai/mobile) (iPhone/iPad App Store GA + Android open testing with live voice and mobile PR merge), Devin Bots (persistent manager agents with outcomes & budgets leading parallel Devin teams), Claude Opus/Sonnet 5.6, GPT-6.3 Astra, SWE-2.1 & SWE-2 Flash models, Devin in AWS Transform, GPU-enabled Cloud VMs (NVIDIA T4), Devin Review 2.0, Devin Security vulnerability scanning, Devin Apps cloud hosting, and bundled Devin Desktop seats.
- **[Replit](https://replit.com/):** Multi-agent workspaces, natural language generation, multi-user collaboration.
- **[Jules (Google)](https://jules.google/):** Asynchronous GitHub coding agent; read-only since November 12, 2026 in its final week ahead of permanent shutdown on December 31, 2026 as capabilities consolidate into [Google Antigravity](https://antigravity.google/). Export state via `@google/jules`.
- **[Open SWE (LangGraph)](https://swe.langchain.com/):** Open-source enterprise agent platform, workflow customizability.
- **[OpenHands / Agent Canvas](https://github.com/OpenHands/OpenHands):** Self-hosted control center for OpenHands and third-party Claude Code, Codex, Pi, OpenCode, and ACP agents, with local/Docker/remote backends and scheduled or event-driven automations.
- **[Coder Agents](https://coder.com/blog/introducing-coder-agents):** Self-hosted, model-agnostic coding agents built into the Coder control plane. Provides centralized controls for models, prompts, workspaces, usage, MCP, skills, subagents, and background execution on customer infrastructure.
- **[UiPath for Coding Agents](https://www.uipath.com/developers/coding-agents):** Enterprise automation platform layer for Claude Code, Codex, Gemini CLI, Cursor, and other coding agents. Lets agents build, review, test, and govern UiPath automations with RBAC, audit, and policy controls.
- **[Amazon Q Developer](https://aws.amazon.com/q/developer/):** AWS-native coding assistant; **end of support for Amazon Q Developer IDE plugins and paid Pro subscriptions announced for April 30, 2027** ([AWS docs](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/what-is.html)), with [Kiro](https://kiro.dev/) as the official successor (AWS Management Console and chat integrations remain active).
- **[IBM CodeAssist](https://www.ibm.com/products/watsonx-code-assistant):** AI-powered mainframe developer automation, tailored for regulated industries.
- **[Tabnine Enterprise](https://www.tabnine.com/):** Private cloud, compliance/security for large teams.
- **[GitHub Copilot app](https://github.com/features/ai/github-app):** Desktop agent workspace with Copilot Projects for multi-repository parallel agents, Azure DevOps preview and GitHub Enterprise Server (GHES) GA, Browser Use preview and Computer Use (macOS/Windows), isolated worktrees, self-improving automations, and cross-surface cloud sandboxes.


## 🔧 Specialized Tools

- **[RepoPrompt](https://repoprompt.com/):** Mac-native AI file/code context builder, MCP server, and diff review workflow for structured codebase prompting.
- **[REA](https://github.com/morluto/rea):** Autonomous multi-agent reverse-engineering toolkit that analyzes undocumented codebases, runtime application behavior, and native binaries.
- **[Craft Anything](https://github.com/storytold/craft-anything):** Rust-based framework for inspecting how existing software works and guiding coding agents to craft clean implementations.
- **[DeepCode (Snyk)](https://snyk.io/product/deepcode-ai/):** AI fast code security analysis and actionable fix recommendations.
- **[Umami](https://umami.is/):** AI-driven frontend optimization/performance analytics.
- **[TraceRoot AI](https://traceroot.ai/):** Bug location & patch suggestion, automatic root cause.
- **[Chrome DevTools for agents](https://developer.chrome.com/docs/devtools/agents):** Stable Chrome DevTools MCP server, CLI, and agent skills that let coding agents inspect live browser state, debug runtime issues, emulate users, and run Lighthouse audits before shipping.
- **[CLI-Anything](https://github.com/HKUDS/CLI-Anything):** Open-source framework (Apache-2.0) making desktop applications and software agent-native by wrapping them with structured CLI interfaces (`CLI-Hub`).
- **[Browser Use / Browser Harness](https://github.com/browser-use/browser-use):** Open-source browser agent infrastructure and CLI (`browser-harness`, MIT) letting Claude Code, Codex, and Cursor operate real logged-in Chrome sessions via CLI, MCP, and skills.
- **[OpenCLI](https://github.com/jackwener/OpenCLI):** Open-source tool (Apache-2.0) converting websites and logged-in Chrome sessions into deterministic CLIs and browser-use targets for AI agents.
- **[agent-browser](https://github.com/vercel-labs/agent-browser):** Vercel Labs' browser automation CLI for AI agents, using accessibility snapshots and element references for navigation, form interaction, screenshots, and browser-based verification.
- **[agent-desktop](https://github.com/vercel-labs/agent-desktop):** Vercel Labs' computer-use CLI enabling AI coding agents to inspect and automate native desktop applications.
- **[Playwright CLI](https://github.com/microsoft/playwright-cli):** Microsoft's browser automation CLI with coding-agent skills, named browser sessions, screenshots, and test-code generation for checking real application flows.
- **[TokenEconomizer](https://github.com/microsoft/TokenEconomizer):** Microsoft Research & UC Berkeley open-source black-box cost control system (MIT) reducing coding-agent token spend through experience-driven optimization.
- **[Rust Anything](https://github.com/erkamyaman/rust-anything):** Open-source agentic migration tool (Apache-2.0) for incrementally rewriting TS/JS/Python/Go/Java/C/Swift apps into Rust with step-by-step equivalence verification against the original.
- **[Floorplan](https://github.com/haydenschmitty/floorplan):** Open-source Claude Code and Codex plugin (MIT) that maps a codebase into an interactive, plain-English architectural diagram of components, files, and requests.
- **[CodeRabbit](https://www.coderabbit.ai/):** AI pull-request reviewer that flags potential defects and offers code suggestions, with review controls for teams shipping agent-generated changes.
- **[Greptile](https://www.greptile.com/):** AI code-review agent that indexes repository files, functions, and dependencies to assess pull requests beyond the changed lines and apply custom team context.
- **[Open Code Review](https://github.com/alibaba/open-code-review):** Alibaba's open-source hybrid deterministic + LLM pull-request review engine built to audit high-volume agent-generated code at scale.
- **[SkillSpector](https://github.com/NVIDIA/SkillSpector):** NVIDIA's security scanner for AI agent skills, detecting prompt injection, secret exfiltration, vulnerabilities, and unsafe tool patterns.
- **[Blitz](https://blitzjs.com/):** Native Next.js AI plugin for rapid frontend dev.
- **[BlackBox AI](https://blackbox.ai/):** Code completion plus security scan all-in-one.
- **[ColDeco](https://coldeco.ai/):** Visual AI-generated code inspection and review.
- **[IntelliDev](https://intellidev.ai/):** ML-powered terminal workflow assistant for devs/logs/tasks.


<a id="agent-workbenches"></a>
## 🖥️ Agentic Development Environments (ADEs), Workbenches & Remote Control

Agentic Development Environments (ADEs), local multi-CLI workspaces, task consoles, and mobile/IM bridges that run parallel coding agents in isolated Git worktrees or sandboxes with unified diff review and remote control. See the [76-project ADE comparison](docs/agent-workspaces.md) for dated GitHub stars (`2026-12-24`), agent/model switching, mobile availability, licenses, and maintenance status; configuration sync alone is not phone control.

- **[Orca](https://github.com/stablyai/orca):** Multi-CLI ADE (`v1.4.321`, 209.9k★) with isolated Git worktrees, [Orca Bots](https://orca.dev/bots) (triggered by chat, email, issues, or schedules), multi-repo projects, Ghostty-class draggable terminals, Design Mode (DOM-to-prompt), AI Diff Attribution, Linear/Jira drawers, SSH, MCP, `orca` CLI, and App Store / Google Play (beta) mobile companions.
- **[T3 Code](https://github.com/pingdotgg/t3code):** Desktop/Web/mobile ADE (`v0.1.17`, 110.4k★) controlling installed CLI agents and existing subscriptions; ships multi-repository projects, durable Workflows (beta), Thread groups & windows (beta), a Subagents panel, Voice notes, Terminal browser links, Broadcast mode (beta), Linked threads across machines, native thread resume, T3 Connect host device approval, and cross-provider handoffs that preserve the app thread with budgeted context.
- **[AionUI](https://github.com/iOfficeAI/AionUi):** Desktop/WebUI cowork app that discovers installed CLI agents through ACP or adapters, with model selection and remote messaging; independent sessions do not imply cross-agent context transfer.
- **[Multica](https://github.com/multica-ai/multica):** Desktop auto-detection of local CLI runtimes (`v0.17.3`), issue assignment, structured agent questions, squads, run tracking, and review. Source-available with additional license restrictions; iOS currently builds from source.
- **[Paseo](https://github.com/getpaseo/paseo):** Desktop/mobile multi-host ADE (`v0.22.4`) that discovers native CLI providers (including Mistral Vibe via `vibe-acp`); supports in-chat mid-conversation provider switching with bounded context handoff on durable host SQLite timelines (`paseo.db`), host-persisted queues, and opt-in push preview hiding.
- **[Agent Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator):** Local CLI discovery (`v0.16.2`), worktrees, tasks, review, and iOS/Android control; ships agent/model switching in idle local sessions with bounded history handoff.
- **[Paradev (formerly Superset)](https://github.com/ParadevAI/Paradev):** Open-source CLI-agent ADE (`desktop-v2.0.x`, MIT, relicensed from Elastic-2.0) with per-task worktrees, terminals, diff/PR review, in-app previews, and new-session handoffs. macOS-first; iPhone/iPad and automations require Pro.
- **[CloudCLI / Claude Code UI](https://github.com/siteboon/claudecodeui):** Self-hosted Web/PWA for Claude, Codex, Cursor, and OpenCode, with automatic session discovery, chat, terminal, files, and Git tools.
- **[Happy](https://github.com/slopus/happy):** Desktop/mobile agent workspace with existing subscriptions and configurable native harnesses; the default engine is its own agent loop and incompatible switches use context handoff.
- **[OpenBot](https://github.com/openbot-hub/openbot):** Local-first desktop workspace (moved from `nightly-labs/openbot`, `v0.95.0`) for persistent AI teammates running local Codex, Claude Code, Grok CLI, OpenCode, Gemini, Cursor CLI, Cline CLI, Kimi Code, Devin CLI, Copilot CLI, and Mistral Vibe over ACP, with embedded browser, task queues, and WebRTC web/iPhone access. PolyForm Noncommercial 1.0.0 (commercial license required).
- **[OpenChamber](https://github.com/openchamber/openchamber):** Open-source MIT ADE (`v2.12.0`, 14k★) across Desktop, Web/PWA, VS Code, iOS TestFlight, and Android APK, bundling OpenCode and connecting local Claude Code via Claude Agent, with Lead agents, Session Goals, multi-model comparison runs, worktrees, and community extensions.
- **[Ekko Studio](https://github.com/EKKOLearnAI/ekko-studio):** Local multi-CLI desktop/Web workspace with automatic detection, native configuration reuse, and app relay; BUSL-1.1 with commercial-use restrictions.
- **[Omnigent](https://github.com/omnigent-ai/omnigent):** Multi-harness CLI runtime with shared sessions, UI, mid-session model selection, and terminal/browser/phone access; native terminal wrappers are not available on Windows.
- **[SoduWork](https://github.com/mdiri-ai/SoduWork):** Self-hosted multi-harness workbench for teams and agents (Pi, OpenCode, DeepSeek Harness, Qwen Code, Kimi Code, Codex) documenting mid-conversation harness switching with retained history/workspace and cloud handoff; licensed under MITNC-1.0 (`MIT + NO CLAUDE License`, excluding Anthropic/affiliates); web and mobile apps in progress.
- **[Terax](https://github.com/crynta/terax-ai):** Lightweight Rust/Tauri 2 terminal-first ADE (Apache-2.0, 9.5k★) running unmodified local Claude Code and Codex side by side with cross-agent session spawning/handoff, Git graph, worktrees, diff review, and auto-detected local web previews.
- **[Coucou](https://github.com/Louis-CFM/coucou):** Mac notch (and Windows/Linux top-bar) plus iPhone (TestFlight, iCloud Live Activity/Dynamic Island) and Android (local Wi-Fi APK) companion for monitoring and approving Claude Code, Codex, Cursor, Gemini CLI, Antigravity, and Copilot sessions. MIT code; branding/assets all rights reserved.
- **[Emdash](https://github.com/generalaction/emdash):** Cross-platform ADE that detects installed CLI agents and combines parallel worktrees, Linear/GitHub/Jira/GitLab ticket intake, chat/terminal views, review, and SSH development.
- **[Orkas](https://github.com/Orkas-AI/Orkas):** Local-first desktop AI team (MIT, 5.4k★) whose Commander coordinates built-in specialist agents alongside installed Claude Code, Codex, OpenCode, OpenClaw, and Hermes-Agent.
- **[Omnara](https://github.com/omnara-ai/omnara):** Open-source, self-hostable managed agent platform and SDK (Apache-2.0, 3.5k★) for running AI agents on any model and machine with built-in tools, secrets, permissions, and live streaming.
- **[Nimbalyst](https://github.com/nimbalyst/nimbalyst):** Crystal's successor: visual Claude/Codex workspace with parallel sessions, worktrees, document/code editors, review, and iPhone/iPad control.
- **[bb](https://github.com/get-bb/bb):** Multi-CLI IDE with shared servers, execution hosts, Web/desktop access, and Android alpha; provider handoff creates a new thread referencing the old one in the same workspace.
- **[CodePilot](https://github.com/op7418/CodePilot):** Claude, Codex, and Antigravity (`agy`) runtimes, multiple API providers, and messaging bridges; a chat's runtime locks after its first execution. BUSL-1.1.
- **[HAPI](https://github.com/tiann/hapi):** CLI wrappers and self-hosted session control from Web/PWA/Telegram, including Claude/Codex model controls with runtime-specific restrictions.
- **[Happier](https://github.com/happier-dev/happier):** Existing-CLI discovery and encrypted desktop/Web/mobile control; its documented same-session cross-agent continuation is not yet in released builds.
- **[Synara](https://github.com/Emanuele-web04/synara):** Local-first MIT desktop ADE (2.5k★) reusing installed Codex, Claude Code, Cursor, and other local runtimes with managed Git worktrees, automations, scoped MCP, and documented provider handoffs.
- **[Kettu](https://github.com/KettuAI/Kettu):** Local-first desktop ADE (`v0.1.105`, 2.2k★) supporting 50 coding agents (native Claude Code, Codex, OpenCode, Pi, Cline, DeepSeek Harness, ZCode + 43 ACP harnesses) across up to 9 split panes with automatic worktrees, diff/command approval cards, interactive artifacts, remote desktop streaming, plugin marketplace, and E2EE iOS (TestFlight), Android APK, community HarmonyOS NEXT, and Web clients. AGPL-3.0 with `affectUI` exception; plugin API MIT.
- **[CLI Agent Orchestrator (AWS Labs)](https://github.com/awslabs/cli-agent-orchestrator):** Apache-2.0 tmux-based multi-agent orchestrator (`v2.6.0`) coordinating Kiro CLI, Claude Code, Codex CLI, and Antigravity CLI across isolated tmux sessions with supervisor/worker handoffs.
- **[Agent Deck](https://github.com/asheshgoplani/agent-deck):** MIT tmux-backed TUI orchestrator (`v1.16.46`) for Claude Code, Codex, Gemini CLI, Antigravity, OpenCode, Kimi, and Pi with groups, session forking, Git worktrees, cost tracking, and cross-session messaging.
- **[Antumi](https://github.com/flyhero/antumi):** Local-first CLI workspace (relicensed to AGPL-3.0) with agent/model switching, visible-history handoff, tasks, worktrees, quotas, scheduling, and end-to-end encrypted Android APK and HarmonyOS mobile clients.
- **[CCManager](https://github.com/kbwo/ccmanager):** MIT worktree-first CLI session manager (no tmux required) for Claude Code, Gemini CLI, Codex CLI, Cursor Agent, Copilot CLI, Cline CLI, OpenCode, and Kimi CLI, with Claude session copying across worktrees.
- **[Parallel Code](https://github.com/johannesjo/parallel-code):** MIT local macOS/Linux desktop ADE (`v7.2.0`) running installed Claude Code, Codex, OpenCode, Copilot CLI, and Antigravity CLI in isolated Git worktrees (optional Docker) with QR-paired phone browser and Android app control.
- **[TaroBird](https://github.com/cloveric/tarobird):** Open-source, self-hosted IM-style ADE (`v1.14.1`, AGPL-3.0) running official local CLIs (Codex, Claude Code, DeepSeek Harness, Kimi Code, Antigravity, Pi, OpenCode via `opencode acp`) across multi-host private networks, featuring multi-Bot groups, ADHD multi-pane board (up to 12 panes), visual Bot-to-Bot workflow canvas, Superagent delegation, remote screen control, and native macOS, Windows, Linux, iOS (App Store), Android (Google Play), and Web apps.
- **[Herdr](https://github.com/herdrdev/herdr):** Persistent terminal runtime with running-agent detection, session restore, SSH, and agent messaging; process detection differs from scanning installed CLIs.
- **[cmux](https://github.com/manaflow-ai/cmux):** Native macOS terminal workspaces, agent notifications, browser, and automation APIs; iOS is paid beta, and server directories have different licensing from the client.
- **[cc-connect](https://github.com/chenhg5/cc-connect):** Connects installed coding CLIs to WeChat, Feishu, Telegram, Slack, and other messengers; session/API-provider commands do not establish cross-CLI context migration.
- **[VibeTunnel](https://github.com/amantus-ai/vibetunnel):** Browser and phone control of existing terminal sessions, including coding CLIs; a terminal bridge rather than a structured cross-agent chat workspace.
- **[CC Switch](https://github.com/farion1231/cc-switch):** Desktop CLI/provider configuration, installation, MCP, skills, usage, and session tools; a companion configuration manager rather than a unified conversation runtime.
- **[GitKraken Kepler](https://www.gitkraken.com/kepler):** Proprietary standalone multi-repo ADE ("Mission Control for Agent-driven Development") orchestrating agent-agnostic coding sessions (Claude Code, Codex, Copilot, Cursor, OpenCode) across Jira, Linear, GitHub, GitLab, and Azure DevOps with a visual Agent Graph.
- **[Intent (Augment Code)](https://intentapp.dev/):** Proprietary desktop ADE built around a Coordinator–Implementor–Verifier living-spec pipeline running parallel coding agents (Augment `auggie`, Claude Code, Codex) in isolated Git worktrees with human-in-the-loop checkpoints.
- **[Agentastic](https://www.agentastic.dev/):** Proprietary native macOS multi-agent ADE supporting 50+ coding agents in isolated Git worktrees or Apple/Docker containers, with integrated editor, terminals, browser automation, and agentic review.
- **[CodeForge 10](https://codeforge10.com/):** Proprietary local desktop ADE (`v1.1.0`, macOS arm64 & Linux x86_64 live, Windows in store qualification; MIT 10-tool [MCP & Open VSX connector](https://github.com/HalMaor/codeforge10-mcp)) running 1–4 model consensus blueprints across Claude, GPT, Gemini, and Grok with cross-family code review, voice/sketch intake, live GUI preview, paired CoreForge 10 AST/SQL context skeletonization, and Linux 256 MB diskless `/dev/kvm` micro-VM verification ($0 14-day trial; direct $0-markup BYOK or build credits).
- **[Awesome ADE](https://github.com/kyrolabs/awesome-ade):** Curated open-source directory mapping the 5-layer ADE stack (Harness, Orchestrator, Isolation, Surface, Context) across TUIs, tmux harnesses, desktop apps, web consoles, and sandboxes.

<a id="cli-workflow-systems"></a>
## 🧰 CLI Workflow Systems & Agent Enhancers

- **[anomalyco/opencode](https://github.com/anomalyco/opencode):** The open source coding agent.
- **[code-yeongyu/oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent):** OMO, the best agent harness (formerly oh-my-opencode), providing async subagents, curated tools, and a stronger agent experience for OpenCode and related coding agents.
- **[UfoMiao/zcf](https://github.com/UfoMiao/zcf):** Zero-Config Code Flow for Claude Code and Codex.
- **[Yeachan-Heo/oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex):** OmX, power tools for OpenAI Codex CLI with hooks, agent teams, HUDs, and more.
- **[alvinunreal/oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim):** Slimmed, cleaned, and fine-tuned oh-my-opencode fork that consumes much less tokens.
- **[agent-sh/agentsys](https://github.com/agent-sh/agentsys):** A system for Claude Code, OpenCode, Codex, Cursor, and Kiro that automates everything around AI coding with plugins, agents, and skills.
- **[zhukunpenglinyutong/ai-max](https://github.com/zhukunpenglinyutong/ai-max):** A one-click upgrade pack for Claude Code with production-grade agents, skills, hooks, commands, rules, and MCP configuration.

<a id="workflow-systems"></a>
## 🧠 Workflow Systems & Spec-Driven Development

- **[obra/superpowers](https://github.com/obra/superpowers):** An agentic skills framework and software development methodology that works.
- **[github/spec-kit](https://github.com/github/spec-kit):** Toolkit to help you get started with Spec-Driven Development.
- **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model):** Google's open-source plugin (Apache-2.0, `egm.dev`) separating context-rich specification drafting ("Elephant") from stateless, fresh-eyes review ("Goldfish").
- **[awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows):** AI-Driven Development Life Cycle workflows connecting requirements, decisions, implementation, tests, and operations through persistent state and human approval gates. Supports Kiro, Claude Code, Codex, Cursor, OpenCode, and GitHub Copilot.
- **[Tencent/LoopForge](https://github.com/Tencent/LoopForge):** Self-hosted Go workflow orchestrator for coding-agent delivery across CodeBuddy, Codex, and Claude Code with scripted stages and human approval gates.
- **[bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD):** Breakthrough Method for Agile AI Driven Development.
- **[open-gsd/gsd-core](https://github.com/open-gsd/gsd-core):** GSD Core (successor to archived `gsd-build/get-shit-done`), a lightweight meta-prompting, context engineering, and spec-driven development system.
- **[Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec):** Spec-driven development (SDD) for AI coding assistants.
- **[OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files):** Claude Code skill implementing Manus-style persistent markdown planning, the workflow pattern behind the $2B acquisition.
- **[Pimzino/spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp):** A Model Context Protocol server that provides structured spec-driven development workflow tools for AI-assisted software development, with a real-time web dashboard and VS Code extension.
- **[Pimzino/claude-code-spec-workflow](https://github.com/Pimzino/claude-code-spec-workflow):** Automated workflows for Claude Code, featuring spec-driven development for new features and a streamlined bug-fix workflow.
- **[gotalab/cc-sdd](https://github.com/gotalab/cc-sdd):** Spec-driven development for team workflows, transforming AI coding agents into production-ready requirements, design, tasks, and implementation pipelines.
- **[Q00/ouroboros](https://github.com/Q00/ouroboros):** Stop prompting. Start specifying.
- **[papaoloba/spec-based-claude-code](https://github.com/papaoloba/spec-based-claude-code):** Implementation of a Spec-Driven Development workflow in Claude Code using custom slash commands.
- **[pdoronila/cc-sdd](https://github.com/pdoronila/cc-sdd):** Spec Driven Development Workflow inside Claude Code.
- **[kellemar/claude-code-specs-generator](https://github.com/kellemar/claude-code-specs-generator):** A documentation and context management system inspired by Amazon's Kiro IDE that generates structured specification documents for Claude Code.

<a id="multi-agent-orchestration"></a>
## 🤖 Multi-Agent Orchestration & Collaboration

- **[affaan-m/ECC](https://github.com/affaan-m/ECC):** The agent harness performance optimization system (formerly `everything-claude-code`). Skills, instincts, memory, security, and research-first development for Claude Code, Codex, OpenCode, Cursor, and beyond.
- **[ruvnet/ruflo](https://github.com/ruvnet/ruflo):** Open-source MIT agent meta-harness (`v3.88.1`, 85.1k★) for deploying coordinated multi-player agent swarms and long-running autonomous workflows.
- **[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents):** A complete AI agency at your fingertips, from frontend wizards to Reddit community ninjas, from whimsy injectors to reality checkers, with specialized experts, processes, and deliverables.
- **[wshobson/agents](https://github.com/wshobson/agents):** Intelligent automation and multi-agent orchestration for Claude Code.
- **[paperclipai/paperclip](https://github.com/paperclipai/paperclip):** Self-hosted agent-team control plane with roles, tasks, budgets, approvals, scheduling, and local Claude/Codex adapters; agent chat remains experimental.
- **[Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode):** Multi-agent orchestration for Claude Code with Autopilot, Ultrapilot, Swarm, Pipeline, and Ecomode modes, plus many built-in skills and specialized agents.
- **[fengshao1227/ccg-workflow](https://github.com/fengshao1227/ccg-workflow):** A multi-model collaborative development system with Claude orchestration, Codex backend support, Gemini frontend support, and a full-stack command set.
- **[stellarlinkco/myclaude](https://github.com/stellarlinkco/myclaude):** Multi-agent orchestration workflow for Claude Code, Codex, Gemini, and OpenCode.
- **[SeemSeam/claude_codex_bridge](https://github.com/SeemSeam/claude_codex_bridge):** Real-time multi-AI collaboration via tmux/WezTerm (formerly `bfly123/claude_code_bridge`) for Claude, Codex, and Gemini with persistent context.
- **[catlog22/maestro-flow](https://github.com/catlog22/maestro-flow):** Intent-driven multi-agent workflow orchestrator (successor to archived `catlog22/Claude-Code-Workflow`) with an adaptive lifecycle engine, knowledge graph, hooks, and visual dashboard.
- **[Ido-Levi/Hephaestus](https://github.com/Ido-Levi/Hephaestus):** A semi-structured agentic framework where workflows build themselves as agents discover what needs to be done.
- **[avivl/claude-007-agents](https://github.com/avivl/claude-007-agents):** A unified AI agent orchestration system featuring dozens of specialized agents across 14 categories for modern software development.
- **[N1nEmAn/acca](https://github.com/N1nEmAn/acca):** A multi-AI collaborative workflow system that lets Antigravity orchestrate Claude CLI and Codex CLI together.
- **[williamnie/aegisFlow](https://github.com/williamnie/aegisFlow):** A multi-agent workflow that turns an idea into a full PRD and technical design, then orchestrates local toolchains to build it.

<a id="task-memory-workspace"></a>
## 🗂️ Task, Memory & Workspace Management

- **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem):** Persistent cross-session memory compression and automatic context injection supporting Claude Code, Codex, Gemini CLI, and GitHub Copilot.
- **[eyaltoledano/claude-task-master](https://github.com/eyaltoledano/claude-task-master):** An AI-powered task management system you can drop into Cursor, Lovable, Windsurf, Roo, and others.
- **[BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban):** Multi-agent task/worktree/review workspace; the company announced shutdown in April 2026, with community/local continuation and retirement of hosted remote services.
- **[gastownhall/beads](https://github.com/gastownhall/beads):** A Git-backed memory and issue graph upgrade for coding agents (moved from `steveyegge/beads`).
- **[gastownhall/gastown](https://github.com/gastownhall/gastown):** Gas Town, a multi-agent workspace manager (moved from `steveyegge/gastown`).
- **[snarktank/ai-dev-tasks](https://github.com/snarktank/ai-dev-tasks):** A simple task management system for managing AI dev agents.

<a id="skills-context-packs"></a>
## 🧩 Skills, Context Engineering & Agent Packs

- **[mattpocock/skills](https://github.com/mattpocock/skills):** Practical `SKILL.md` software engineering skills for planning, TDD, refactoring, and architecture distilled from real `.agents` workflows.
- **[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills):** Production-grade engineering skills for AI coding agents covering web quality, performance, testing, and code review.
- **[google/skills](https://github.com/google/skills):** Official Agent Skills for Google Cloud, Firebase, Android, Web, and Gemini technologies across MCP- and `SKILL.md`-compatible harnesses.
- **[janestreet/agent_skills](https://github.com/janestreet/agent_skills):** Jane Street's open-source `SKILL.md` collection (MIT), starting with `socratic-tutor` for structured diagnostic and spaced-review technical learning with coding agents.
- **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill):** Coding-agent skill for multi-phase security audits with independently verified, machine-readable findings.
- **[pbakaus/impeccable](https://github.com/pbakaus/impeccable):** Frontend design vocabulary, `critique`/`audit`/`polish` commands, and local anti-"AI slop" engine hooks for Claude Code, Codex, Cursor, Copilot, and Gemini CLI.
- **[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md):** Curated `DESIGN.md` specifications analyzed from popular brand design systems so coding agents generate cohesive UI components.
- **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill):** Modular art-direction, reference-image, and browser-check skills that steer coding agents away from generic UI defaults.
- **[heydamir/unslop](https://github.com/heydamir/unslop):** Nine-pass UI redline audit and remediation skill that transforms generic vibe-coded interfaces into intentional visual designs.
- **[GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src):** Chrome team's web platform guidance pack keeping coding agents aligned with current browser APIs and best practices.
- **[ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills):** A curated list of awesome Claude Skills, resources, and tools for customizing Claude AI workflows.
- **[Context7](https://github.com/upstash/context7):** Upstash's documentation context tool that retrieves current, version-specific library documentation and examples for coding agents through CLI + Skills or MCP.
- **[muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering):** A comprehensive collection of Agent Skills for context engineering, multi-agent architectures, and production agent systems.
- **[garrytan/gstack](https://github.com/garrytan/gstack):** Garry Tan's current Claude Code setup with 15 opinionated tools covering CEO, designer, engineering management, release, docs, and QA roles.
- **[Vercel Plugin for Coding Agents](https://vercel.com/changelog/introducing-vercel-plugin-for-coding-agents):** Official context plugin for Claude Code and Cursor that injects Vercel platform knowledge in real time. Ships 47+ skills, specialist agents, slash commands, and post-tool validation.
- **[diet103/claude-code-infrastructure-showcase](https://github.com/diet103/claude-code-infrastructure-showcase):** Examples of Claude Code infrastructure with skill auto-activation, hooks, and agents.
- **[OneRedOak/claude-code-workflows](https://github.com/OneRedOak/claude-code-workflows):** Battle-tested workflows and configurations distilled from heavy Claude Code usage in an AI-native startup context.
- **[feiskyer/claude-code-settings](https://github.com/feiskyer/claude-code-settings):** Claude Code settings, commands, and agents for vibe coding.
- **[quboqin/template-agenticide-vibecoding](https://github.com/quboqin/template-agenticide-vibecoding):** A customized Claude Code R&D workflow system and AI team collaboration framework based on spec-driven and test-driven development.

<a id="visual-workflow-tooling"></a>
## 🛠️ Visual Workflow Tooling

- **[nexu-io/open-design](https://github.com/nexu-io/open-design):** Open-source, local-first collaborative AI design agent workspace for creating prototypes, websites, apps, and motion assets alongside coding agents.
- **[meta/astryx](https://github.com/meta/astryx):** Meta's customizable, agent-ready open-source React design system with a built-in MCP server and localized AI design-token rules.
- **[breaking-brake/cc-wf-studio](https://github.com/breaking-brake/cc-wf-studio):** A visual workflow editor for AI agents with natural-language editing, export, and run support.
- **[Stitch](https://stitch.withgoogle.com/):** Google Labs' AI-native UI design canvas that turns natural language into high-fidelity interfaces. Supports rapid iteration, critique, and export toward downstream developer tools.
- **[OleynikAleksandr/antigravity-subagents](https://github.com/OleynikAleksandr/antigravity-subagents):** Infrastructure that enables Antigravity IDE to utilize specialized sub-agents.

<a id="historical-workflow-references"></a>
## 🕰️ Historical / Unavailable Workflow References

- **zengruifeng56-del/auto-dev-scheduler:** An AI concurrent auto-scheduling tool deeply integrated with OpenSpec. The repository was unavailable on GitHub when checked on March 22, 2026, so it is kept here as a historical reference.


<a id="recent-reading"></a>
## 📚 Recent Articles & Practical Guides

Official sources, ordered by publication date. Older tools added to the catalog are not necessarily new releases.

| Published | Article | Practical takeaway |
| --- | --- | --- |
| 2026-12-22 | [Every Lovable preview now runs on OJ](https://lovable.dev/blog/every-lovable-preview-now-runs-on-oj) | Completes Lovable's migration from Vite to OJ, a Rust-native dev server that accelerates live agent preview startup and iteration. |
| 2026-12-21 | [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) | Ships 1M-context Claude Opus 5.6 (long-horizon agentic coding, spatial/vision & computer use) and Sonnet 5.6 (new claude.ai default) at unchanged 5.5 pricing, rolling out immediately in Claude Code `v2.1.354`, Devin, Conductor, and GitHub Copilot. |
| 2026-12-21 | [Introducing Google Antigravity on Android and iOS](https://antigravity.google/blog/antigravity-mobile/) | Launches native mobile mission control to pair with local Antigravity desktop/CLI/IDE sessions or run cloud Remote Agents with one-handed diff review and approvals. |
| 2026-12-21 | [GPT-Ada is now in private preview for GitHub Copilot](https://github.blog/changelog/2026-12-21-gpt-ada-is-now-in-private-preview-for-github-copilot/) | Opens private preview of OpenAI's long-horizon coding model tailored for deep multi-agent coordination across complex repositories. |
| 2026-12-21 | [Claude Opus 5.6 and Claude Sonnet 5.6 are now available in Devin](https://devin.ai/blog/claude-opus-5-6-sonnet-5-6) | Benchmarks Opus 5.6 (57.6% at $3.12/task) and Sonnet 5.6 (52.1% at $1.61/task) at the top of FrontierCode 2.0 across Devin Desktop, CLI, and Cloud preview. |
| 2026-12-18 | [0.107.0: Introducing Conductors](https://www.conductor.build/changelog/0.107.0-introducing-conductors) | Adds persistent manager chats ("Conductors") that launch and oversee child workspaces/chats, following [Remote control GA (`0.106.0`)](https://www.conductor.build/changelog/0.106.0-remote-control) and [Antigravity support (`0.103.0`)](https://www.conductor.build/changelog/0.103.0-antigravity-in-conductor). |
| 2026-12-17 | [Introducing Agent View in Antigravity CLI](https://antigravity.google/blog/agent-view-in-antigravity-cli/) | Adds a unified terminal mission-control view in `agy` to track parallel local and SSH sessions, catch waiting permission prompts, and preserve in-progress work. |
| 2026-12-17 | [Create native mobile apps with Lovable](https://lovable.dev/blog/create-native-mobile-apps-with-lovable) | Extends Lovable beyond web apps to building, testing on cloud devices or personal phones, and shipping native iOS and Android apps from natural-language prompts. |
| 2026-12-11 | [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) | Launches OpenAI's flagship reasoning and coding model with native audio/video perception, persistent mode in Codex, and lower cost per merged task (also benchmarked in [Devin](https://devin.ai/blog/gpt-6-3-astra)). |
| 2026-12-07 | [Multiplayer Agents Everywhere you Work](https://cursor.com/changelog/multiplayer-slack) | Extends shared team agents across Slack, Microsoft Teams, Linear, GitHub, and Jira so teammates can mention, steer, and review cloud runs together. |
| 2026-12-02 | [Introducing Devin in AWS Transform: From modernized code to production on AWS](https://devin.ai/blog/devin-in-aws-transform) | Launch Devin sessions directly from AWS Transform migration jobs to run end-to-end tests, fix regressions, and open reviewable PRs through to production. |
| 2026-12-02 | [Devin Gets a GPU](https://devin.ai/blog/devin-gets-a-gpu) | Adds NVIDIA T4 GPU support to Devin Cloud VMs so autonomous agents can compile, render, and visually test graphics, game, ML, and scientific workloads. |
| 2026-12-01 | [Amazon Ergo is now available in Kiro](https://kiro.dev/blog/ergo/) | Rolls out Amazon's 1M-context open-weight software engineering model in Kiro preview at a 1.2x credit multiplier for fast, low-cost agent iterations. |
| 2026-11-30 | [Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build) | SpaceXSI and Cursor unify under Grok Build with a from-scratch worker-thread Agents Window (decoupled from VS Code internals) and companion Grok Build TUI while preserving third-party models. |
| 2026-11-30 | [Shared Kiro Crew: one AI agent workspace for your whole team](https://kiro.dev/blog/crew-for-teams/) | Teams share one AI crew with unified memory, skills, and schedules so one engineer's correction propagates to everyone; launched alongside [Kiro enterprise management GA](https://kiro.dev/blog/enterprise-management/). |
| 2026-11-24 | [Bringing MCP Apps to Antigravity](https://antigravity.google/blog/mcp-apps-in-antigravity) | Implements the open MCP Apps extension (SEP-1865) so MCP tools render interactive HTML charts, inspectors, and custom views directly inside Antigravity. |
| 2026-11-24 | [Introducing SWE-2.1](https://cognition.com/blog/swe-2-1) | Pure-RL coding model upgrade targeting long-horizon software workflows and cybersecurity benchmarks (FrontierCode 2.0, Terminal-Bench 4.1, ExploitGym). |
| 2026-11-18 | [Gemini 4 Neon in Google Antigravity](https://antigravity.google/blog/gemini-4-neon-in-google-antigravity) | Introduces Gemini 4 Neon as the daily-driver coding/agent model balancing Carbon's deep long-horizon reasoning with Hydrogen's fast execution. |
| 2026-11-17 | [Introducing Devin Bots: from tasks to outcomes](https://devin.ai/blog/introducing-devin-bots) | Persistent manager agents with memory own ongoing goals and coordinate teams of parallel child Devins, surfacing only key decisions to engineers. |
| 2026-11-11 | [Air in JetBrains IDEs: Run and Review AI Coding Agents](https://blog.jetbrains.com/ai/2026/11/air-in-jetbrains-ides-ga/) | JetBrains 2026.3 ships Air natively to run Junie, Claude, Codex, Gemini, Copilot, and OpenCode via ACP with line-anchored diff review and local model support. |
| 2026-11-10 | [Cursor Projects is now multiplayer](https://cursor.com/blog/projects-multiplayer) | Shared team workspaces combine unified context and agent-to-agent coordination across teammates working in the same Project. |
| 2026-11-09 | [Sunsetting Sourcegraph Cody and building the future of code intelligence](https://sourcegraph.com/blog/sunsetting-cody-future-of-code-intelligence) | Sets January 31, 2027 EOL for Cody as Sourcegraph pivots toward Code Search, Deep Search, and MCP context infrastructure for external coding agents. |
| 2026-11-06 | [Voice Chat with Agents](https://cursor.com/changelog/voice-chat) | Real-time two-way voice calls let developers query diffs, inspect runs, and steer coding agents across IDE, web, and iOS. |
| 2026-11-06 | [Beyond code generation: A developer's guide to agentic engineering](https://github.blog/ai-and-ml/github-copilot/beyond-code-generation-a-developers-guide-to-agentic-engineering/) | Practical workflow patterns for scoping specs, orchestrating parallel agents, verifying diffs, and debugging production incidents. |
| 2026-11-05 | [Build Live Apps in Cursor](https://cursor.com/changelog/build-live-apps) | Cloud agents scaffold, security-check, provision Postgres/SSO, and publish shareable live web apps directly from the editor. |
| 2026-11-04 | [Introducing routines in Claude Code](https://claude.com/resources/articles/introducing-routines-in-claude-code) | Scheduled and webhook-triggered `/schedule` sessions automate recurring triage, PR porting, and verification workflows. |
| 2026-10-29 | [Jules Turndown](https://jules.google/docs/changelog/2026-10-29/) | Standalone Jules entered read-only mode on November 12 ahead of December 31 shutdown as background coding consolidates into Antigravity; export via `@google/jules`. |
| 2026-10-28 | [Route and orchestrate models with GitHub Copilot Fusion](https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/) | Effort-based multi-model orchestration routes tasks across Single, Cascade, and Critique execution patterns. |
| 2026-10-28 | [GitHub Universe 2026: Evolving every layer of the stack](https://github.blog/news-insights/company-news/github-universe-2026-evolving-every-layer-of-the-stack/) | Introduces Copilot Projects across multiple repositories, cross-surface cloud sandboxes, Computer Use preview, and self-improving automations. |
| 2026-10-20 | [Agent SDK](https://cursor.com/changelog/agent-sdk) | Define custom agents as versioned folders of instructions, tools, skills, MCP connections, and evals with `@cursor/agent-sdk`. |
| 2026-10-20 | [Introducing memory in Kiro IDE and CLI](https://kiro.dev/blog/memory-in-ide-cli/) | Foundation for Kiro memory sharing preferences and repo knowledge across IDE and CLI (expanded to cross-device IDE/CLI/Web sync on November 30). |
| 2026-10-16 | [Cloud Agent Canvases and Environment Improvements](https://cursor.com/changelog/cloud-agent-canvases-and-environments) | Cloud agents can produce shareable interactive canvases; the beta Environments API manages their execution environments. |
| 2026-10-06 | [Stack Overflow Developer Survey 2026: AI](https://survey.stackoverflow.co/2026/ai) | Among 12,255 coding-agent respondents, Claude Code leads (65.5%), followed by GitHub Copilot (58.7%), OpenAI Codex (29.5%), Cursor (25.5%), Google Antigravity (16.0%), Gemini Code Assist (14.6%), and OpenCode (13.6%); 73% of AI users use coding assistants/agents daily. |
| 2026-10-05 | [ReviewBench: An open benchmark for AI code review](https://github.blog/ai-and-ml/reviewbench-an-open-benchmark-for-ai-code-review/) | Research-preview benchmark with public pull requests, labeled findings, evaluation tooling, and precision/recall metrics for comparing review agents. |


## 🤝 Contributing

Contributions are welcome! 

### How to Contribute

1. Fork this repository
2. Create a new branch (`git checkout -b feature/new-tool`)
3. Add your tool with proper formatting and official URL
4. Commit your changes (`git commit -am 'Add new tool: ToolName'`)
5. Push to the branch (`git push origin feature/new-tool`)
6. Create a Pull Request

### Tool Submission Guidelines

- Include the official website URL
- Provide a clear, concise description
- Categorize appropriately
- Ensure the tool uses AI for coding/development
- For workflow systems and agent stacks, place them in the most relevant workflow category

## 📄 License

This project is licensed under the MIT License.

## ⭐ Star History

If you find this list helpful, please consider giving it a star! ⭐

---

**Made with ❤️ **

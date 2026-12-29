<div align="center">

# SuperAI Open-Source Community / SuperAI 开源社区

**Open AI Plugin Ecosystem · 1,916 Zero-Trust Verified Plugins · 6 Local-First Desktop Workstations**

**开放式 AI 插件生态 · 1,916 款零信任认证开源插件 · 六大本地优先桌面工作站**

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg?style=flat-square)](https://github.com/superai-fan/superai-plugin-registry/blob/main/LICENSE)
[![Plugins: 1,916](https://img.shields.io/badge/Plugins-1%2C916%20Verified%20%7C%2023%20Categories-111111.svg?style=flat-square)](https://github.com/superai-fan/superai-plugin-registry)
[![Zero-Trust Gate](https://img.shields.io/badge/Security-6--Layer%20Zero--Trust%20Audited-222222.svg?style=flat-square)](https://github.com/superai-fan/.github/blob/main/SECURITY.md)
[![Website](https://img.shields.io/badge/Website-superai.fan-000000.svg?style=flat-square)](https://superai.fan)

[Official Portal / 官网](https://superai.fan) · [Desktop Clients & SDK / 客户端与 SDK](https://github.com/superai-fan/superai-desktop) · [Plugin Registry (1,916) / 插件注册中心](https://github.com/superai-fan/superai-plugin-registry) · [Community Hub (1,821) / 社区插件总仓](https://github.com/superai-fan/superai-community-plugins) · [Security Policy / 安全策略](https://github.com/superai-fan/.github/blob/main/SECURITY.md) · [Contributing / 贡献指南](https://github.com/superai-fan/.github/blob/main/CONTRIBUTING.md)

</div>

---

## Vision & Ecosystem Scale / 生态愿景与规模

**English**: **SuperAI** pairs six local-first AI desktop workstations with an open, zero-trust audited ecosystem of **`1,916` verified open-source plugins** across all **23 official categories**. Instead of bloating agent context windows with hundreds of static tools, SuperAI discovers and routes the exact plugin needed on demand—unifying **SuperAI**, **MCP (Model Context Protocol)**, and **`SKILL.md`** playbooks under permissive open-source licenses (`MIT` / `Apache-2.0`).

**中文**：**SuperAI 开源社区**将六大本地优先 AI 桌面工作站与 **`1,916` 款零信任认证开源插件**连接在一起，完整覆盖 **23 大官方分类**。通过两步式动态工具发现与按需路由机制，统一兼容 **SuperAI**、**MCP** 与 **`SKILL.md`** 技能规范，在最小权限沙盒中安全释放生产级 AI 能力。

### Ecosystem Breakdown / 1,916 款开源插件构成

| Tier / 层级 | Repository / 仓库入口 | Count / 数量 | Highlights / 核心定位 |
| :--- | :--- | :---: | :--- |
| **Desktop Portal & Plugin SDK** | [`superai-fan/superai-desktop`](https://github.com/superai-fan/superai-desktop) | **6 Clients** | Official portal for **HARNESS / CODE / LOCAL / DOCS / AGENT / STUDIO** + MIT Python/TS SDK |
| **Standalone AI Workstations** | [`superai-fan/superai-plugin-registry`](https://github.com/superai-fan/superai-plugin-registry) | **`55`** | Full-stack web/bridge apps (`SuperAI-CUT`, `ClipForge`, `Matrix Global`, `Exam Studio`, etc.) |
| **Flagship Curated Collection** | [`superai-fan/superai-flagship-plugins`](https://github.com/superai-fan/superai-flagship-plugins) | **`40`** | 37,600+ LOC deep clean-room flagship plugins (`390/390` automated tests passing) |
| **Community & Native-Core Hub** | [`superai-fan/superai-community-plugins`](https://github.com/superai-fan/superai-community-plugins) | **`1,821`** | 23-category community plugin hub + 8 clean-room MIT native core plugins (`Voice`, `TTS`, `Office`, `Git Worktree`, etc.) |
| **Total Verified Ecosystem** | **[`superai-plugin-registry`](https://github.com/superai-fan/superai-plugin-registry)** | **`1,916`** | **100% 6-Layer Zero-Trust Audited · 23/23 Categories Active · Automated CI Green** |

---

## Six Official Desktop Workstations / 六大官方桌面工作站

Download official Windows / macOS / Linux installers at **[superai.fan/#clients](https://superai.fan/#clients)** or explore the MIT Plugin SDK in [`superai-fan/superai-desktop`](https://github.com/superai-fan/superai-desktop):

- **SuperAI HARNESS** — Multi-agent orchestration & dynamic 2-step plugin routing hub / 多智能体编排与动态插件路由中枢
- **SuperAI CODE** — Local-first AI coding workstation with Git worktree isolation & MCP dev tools / 本地优先 AI 编程工作站
- **SuperAI LOCAL** — Privacy-first offline AI hub with local models, RAG memory & zero cloud lock-in / 隐私优先离线本地端
- **SuperAI DOCS** — Knowledge, PDF translation, Office read-only preview & document studio / 知识库与长文档工坊
- **SuperAI AGENT** — Autonomous personal productivity assistant with sandboxed approvals / 个人自主效率代理
- **SuperAI STUDIO** — Multimodal video, audio, TTS, storyboard & creator matrix workstation / 多模态音视频创意工坊

---

## Three-Pillar Architecture / 三大核心架构

```mermaid
flowchart LR
    U["User / Agent Intent<br/>用户场景与自然语言意图"] --> P1

    subgraph P1["1. Dynamic Cloud Tool Discovery<br/>动态工具发现与两步路由"]
        direction TB
        S1["Step 1: search_superai_tools<br/>Match Top-K across 23 Categories"] --> S2["Step 2: invoke_superai_tool<br/>Dispatch Verified Plugin"]
    end

    subgraph P2["2. 6-Layer Zero-Trust Security Gate<br/>6 重零信任隐私与安全门禁"]
        direction TB
        Z1["JSON Schema v2 & SemVer"] --> Z2["Permissive License Allowlist<br/>MIT / Apache-2.0 / BSD / ISC"]
        Z2 --> Z3["0 Secrets · 0 Private IPs · 0 Poison RED"]
    end

    subgraph P3["3. Unified Open Protocols<br/>统一开放协议兼容层"]
        direction TB
        E1["SuperAI Native Runtime"]
        E2["MCP (Model Context Protocol)"]
        E3["SKILL.md Playbooks"]
    end

    P1 --> P2 --> P3
```

---

## 23 Official Plugin Categories / 23 大官方开源插件分类矩阵 (`1,916` Plugins)

| # | Official Category ID | Category / 中英分类 | Representative Capabilities / 代表插件与核心能力 | Plugins |
| :---: | :--- | :--- | :--- | :---: |
| 01 | [`security-permissions`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/01-security-permissions) | **安全与权限**<br/>Security & Permissions | 自动授权审查、策略校验、密钥防泄露<br/>_Approval Guard, eBPF Policy Lint, Secret Leak Guard_ | `79` |
| 02 | [`plugin-marketplace`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/02-plugin-marketplace) | **插件市场与管理**<br/>Plugin Marketplace & Management | 插件签名校验、依赖审计、脚手架生成<br/>_Plugin Sig Verify, Dependency Auditor, Scaffold Gen_ | `79` |
| 03 | [`tools-capabilities`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/03-tools-capabilities) | **工具与能力**<br/>Tools & Capabilities | 表格智析、极速图压、智能简历匹配<br/>_TableViz Studio, PixelShrink, Resume Matcher_ | `82` |
| 04 | [`workflow-automation`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/04-workflow-automation) | **工作流与自动化**<br/>Workflow & Automation | 桌面自动化操控、流程画布、视觉 RPA<br/>_Desktop Control, FlowCanvas, UI-TARS RPA_ | `85` |
| 05 | [`sessions-messaging`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/05-sessions-messaging) | **会话与消息**<br/>Sessions & Messaging | 会话时间线回溯、会议秘书、跨会话检索<br/>_Timeline Rewind, Meetily Secretary, Cross-Chat Search_ | `81` |
| 06 | [`memory`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/06-memory) | **记忆**<br/>Memory | 知识图谱大脑、FSRS 闪卡、认知记忆<br/>_LightRAG Brain, FSRS Flashcards, Cognitive Memory_ | `84` |
| 07 | [`skill-packs`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/07-skill-packs) | **技能包**<br/>Skill Packs | 公考工坊、爆款文风提炼、垂直技能包<br/>_Civil Exam Studio, Viral Style Distiller, Industry Skill Packs_ | `81` |
| 08 | [`dev-runtime`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/08-dev-runtime) | **开发与运行时**<br/>Development & Runtime | 持久化终端、API 调试台、热重载工具<br/>_Persistent Terminal, ApiLab Studio, Hot Reload_ | `81` |
| 09 | [`browser-web`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/09-browser-web) | **浏览器与网页**<br/>Browser & Web | 网页归档通、链接解析、跨域与协议调试<br/>_WebArchive Studio, Link Parser, HTTP Range & CORS_ | `79` |
| 10 | [`models-accounts`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/10-models-accounts) | **模型与账号接入**<br/>Models & Account Access | 提示词武库、模型配额中枢、多模型路由<br/>_PromptArena Studio, Model Quota Hub, Token Router_ | `80` |
| 11 | [`identity-comms`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/11-identity-comms) | **身份与通信**<br/>Identity & Communications | 出海多平台矩阵、全渠道消息桥接<br/>_Matrix Global, Omnichannel IM, QQ Companion_ | `80` |
| 12 | [`vision-multimodal`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/12-vision-multimodal) | **视觉与多模态**<br/>Vision & Multimodal | 对话剪辑、短视频合成、修图与多模态<br/>_SuperAI-CUT, ClipForge, VideoLingo, IOPaint, 3D Splat_ | `92` |
| 13 | [`notifications-integrations`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/13-notifications-integrations) | **通知与集成**<br/>Notifications & Integrations | 创作者矩阵中控、Webhook 路由与告警<br/>_Creator Matrix Console, Webhook Router, Alert Guard_ | `76` |
| 14 | [`docs-rendering`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/14-docs-rendering) | **文档与渲染**<br/>Docs & Rendering | Office 只读预览、论文精译、架构导图<br/>_Office Preview, PDF Craft, DrawFlow, MindMap, Exam Studio_ | `108` |
| 15 | [`usage-billing`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/15-usage-billing) | **用量与计费**<br/>Usage & Billing | 财务记账报表、财报看板、预算熔断<br/>_ezBookkeeping Report, FinSheet Studio, Budget Guard_ | `78` |
| 16 | [`entertainment`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/16-entertainment) | **娱乐**<br/>Entertainment | 二次元桌宠、虚拟陪伴与互动剧场<br/>_Airi Companion, Pet Companion, Comic Theater_ | `77` |
| 17 | [`voice-audio`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/17-voice-audio) | **语音与音频**<br/>Voice & Audio | 语音输入转写、语音朗读、配乐与音轨分离<br/>_Voice Input ASR, Voice TTS, CosyVoice, ACE Music, StemMix_ | `88` |
| 18 | [`remote-mobile`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/18-remote-mobile) | **远程与移动端**<br/>Remote & Mobile | 远程工作区、移动端同步桥接与终端编排<br/>_SSH Workspace, Mobile Sync Bridge, Tmux Planner_ | `76` |
| 19 | [`themes-appearance`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/19-themes-appearance) | **主题与外观**<br/>Themes & Appearance | 矢量图标坊、封面海报排版与主题定制<br/>_VectorSVG Studio, CoverCraft Poster, Aurora Themes_ | `78` |
| 20 | [`agi-architecture`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/20-agi-architecture) | **AGI 架构探索**<br/>AGI Architecture Exploration | 情感心智、多智能体协同与沙盒推演<br/>_Affective Mind, Agent Teams, AI-Town Sandbox_ | `97` |
| 21 | [`git-code-review`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/21-git-code-review) | **Git 与代码评审**<br/>Git & Code Review | 代码变更工作树、仓库架构解构与代码评审<br/>_Git Worktree, RepoWiki Studio, Branch Hygiene_ | `100` |
| 22 | [`ui-enhancements`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/22-ui-enhancements) | **UI 增强**<br/>UI Enhancements | 截图生成代码、侧边栏增强与无障碍审计<br/>_Screenshot-to-Code, Pro Sidebar, A11y Auditor_ | `77` |
| 23 | [`wsl-windows-interop`](https://github.com/superai-fan/superai-community-plugins/tree/main/categories/23-wsl-windows-interop) | **WSL 与 Windows 互操作**<br/>WSL & Windows Interop | WSL 工作区、Windows 互操作与端口映射<br/>_WSL Workspace, Windows MCP, Port & Path Bridge_ | `78` |

Explore the complete machine-readable catalog in [`superai-fan/superai-plugin-registry`](https://github.com/superai-fan/superai-plugin-registry) or browse source code by category in [`superai-fan/superai-community-plugins`](https://github.com/superai-fan/superai-community-plugins).

---

## Get Involved / 加入与贡献

- **Submit Your Plugin in 3 Minutes / 3 分钟提交插件**: Fork [`superai-fan/superai-plugin-registry`](https://github.com/superai-fan/superai-plugin-registry), add your entry to `registry/registry.json`, verify locally with `python scripts/validate_registry.py`, and open a Pull Request.
- **Build with the MIT Plugin SDK / 使用开源 SDK 开发**: Follow the 5-minute Python & TypeScript quickstart in [`superai-fan/superai-desktop`](https://github.com/superai-fan/superai-desktop).
- **Feedback & Issue Tracking / 反馈与交流**: Open an issue or feature proposal in [`superai-fan/superai-desktop/issues`](https://github.com/superai-fan/superai-desktop/issues) or review our [Contributing Guide](https://github.com/superai-fan/.github/blob/main/CONTRIBUTING.md).
- **Security Disclosure / 安全漏洞披露**: Read our [Zero-Trust Security Policy](https://github.com/superai-fan/.github/blob/main/SECURITY.md).

---

<div align="center">
<sub>Built by the SuperAI Open-Source Community · <a href="https://superai.fan">https://superai.fan</a> · MIT Licensed</sub>
</div>

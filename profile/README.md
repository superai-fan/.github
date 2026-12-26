<div align="center">

# SuperAI Open-Source Community

**Open AI Plugin Ecosystem · Dynamic Cloud Tool Hub · Local-First Workstations**

**开放式 AI 插件生态 · 动态云端工具调度中心 · 本地优先工作站**

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg?style=flat-square)](https://github.com/superai-fan/superai-plugin-registry/blob/main/LICENSE)
[![Zero-Trust Gate](https://img.shields.io/badge/Security-Zero--Trust%20Scanned-111111.svg?style=flat-square)](https://github.com/superai-fan/.github/blob/main/SECURITY.md)
[![Runtime: Hybrid](https://img.shields.io/badge/Runtime-Cloud%20%2B%20Local%20Hybrid-222222.svg?style=flat-square)](https://github.com/superai-fan/superai-plugin-registry)
[![Website](https://img.shields.io/badge/Website-superai.fan-000000.svg?style=flat-square)](https://superai.fan)

[Website](https://superai.fan) · [Plugin Registry](https://github.com/superai-fan/superai-plugin-registry) · [Security Policy](./SECURITY.md) · [Contributing](./CONTRIBUTING.md) · [Discussions](https://github.com/orgs/superai-fan/discussions)

</div>

---

## Vision / 生态愿景

**SuperAI** connects local-first AI workstations with an open, zero-trust verified plugin ecosystem. Instead of bloating every agent context window with hundreds of static tool definitions, SuperAI discovers and routes the exact tool needed for the user's current scene on demand—across local bridges, cloud MCP services, hybrid GPU workers, and lightweight `SKILL.md` playbooks.

**SuperAI 开源社区**致力于将本地优先的 AI 工作站与开放、零信任审计的插件生态连接起来。我们不向模型上下文静态塞入海量冗余工具，而是基于当前任务意图按需检索并精准调度所需插件，统一兼容本地桥接、云端 MCP、混合算力与 `SKILL.md` 技能规范。

---

## Three-Pillar Architecture / 三大核心架构

```mermaid
flowchart LR
    U["User / Agent Scene<br/>用户场景与自然语言意图"] --> P1

    subgraph P1["1. Dynamic Cloud Tool Discovery<br/>动态云端工具发现与路由"]
        direction TB
        S1["Step 1: search_superai_tools<br/>GET /v1/cloud-tools/match?scene=..."] --> S2["Step 2: invoke_superai_tool<br/>POST /v1/cloud-tools/invoke"]
    end

    subgraph P2["2. Zero-Trust Security Gate<br/>零信任安全与合规门禁"]
        direction TB
        Z1["Schema & SemVer Validation"] --> Z2["Permissive License Allowlist<br/>MIT / Apache-2.0 / BSD / ISC"]
        Z2 --> Z3["Secret, Path & Policy Audit<br/>零密钥 / 零内网路径 / 零恶意载荷"]
    end

    subgraph P3["3. Multi-Ecosystem Compatibility<br/>多生态统一兼容层"]
        direction TB
        E1["SuperAI Native Runtime"]
        E2["MCP (Model Context Protocol)"]
        E3["SKILL.md Playbooks"]
        E4["DSH-Compatible Clients"]
    end

    P1 --> P2 --> P3
```

```text
+-----------------------------------------------------------------------------+
|  [User Intent] --> search_superai_tools(scene) --> Top-K Ranked Plugins     |
|                          |                                                  |
|                          v                                                  |
|                [Zero-Trust Security Gate]                                   |
|        Schema + Permissive License + Secret/Leak Scan + Policy Gate         |
|                          |                                                  |
|                          v                                                  |
|            invoke_superai_tool(slug, payload)                               |
|       +----------+-----------+------------+----------------+                |
|       | SuperAI  |    MCP    |  SKILL.md  | DSH-Compatible |                |
|       +----------+-----------+------------+----------------+                |
+-----------------------------------------------------------------------------+
```

1. **Dynamic Cloud Tool Discovery / 动态云端工具发现** — Two-step intent routing (`search_superai_tools` → `invoke_superai_tool`) keeps agent prompts lean while unlocking dozens of specialized production tools.
2. **Zero-Trust Security Gate / 零信任安全门禁** — Every PR into the registry is automatically validated for Draft 2020-12 JSON Schema conformance, strictly permissive open-source licensing, policy compliance, and zero secret or host-path leakage.
3. **Multi-Ecosystem Compatibility / 多生态兼容** — A single manifest (`superai-plugin.json`) bridges `SuperAI`, `MCP`, `SKILL.md`, and `DSH-Compatible` runtimes seamlessly.

---

## Featured Open Plugin Categories / 开放插件分类矩阵

| Category / 分类 | Slug | Representative Capabilities / 核心能力 | Execution Modes |
| :--- | :--- | :--- | :--- |
| **Video & Media**<br/>视频与视觉媒体 | `video-media` | Conversational video editing, short-video assembly, multilingual dubbing, film commentary, AI storyboards | `hybrid` |
| **E-Commerce & Growth**<br/>电商与矩阵增长 | `ecommerce-growth` | Product photo inpainting & upscaling, digital avatar hosts, viral copy distillation, multi-channel creator matrix | `hybrid`, `local_bridge`, `cloud_mcp`, `skill_md` |
| **Writing & Office**<br/>写作与高效办公 | `writing-office` | Academic PDF translation, slide deck synthesis, meeting minutes, knowledge-graph RAG, serial fiction, bookkeeping reports | `hybrid`, `local_bridge`, `cloud_mcp` |
| **Study & Exams**<br/>学习与考试提效 | `study-exams` | Exam paper compilation & drills, structured essay coaching, real-time spoken language tutoring | `local_bridge`, `hybrid` |
| **Audio & 3D**<br/>音频与三维创作 | `audio-3d` | Expressive TTS voice studios, BGM composition, audio-to-MIDI transcription, single-image 3D mesh, WebGL 3D campus tours, podcasts | `hybrid`, `local_bridge` |
| **Developer & RPA**<br/>开发与自动化 | `developer-rpa` | Vision-driven GUI RPA automation, screenshot-to-code frontend generation, multi-agent simulation sandboxes | `local_bridge`, `cloud_mcp`, `hybrid` |

Explore all **55 vetted open plugins across 23 official categories** in [`superai-fan/superai-plugin-registry`](https://github.com/superai-fan/superai-plugin-registry).

---

## Get Involved / 加入与贡献

- **Submit Your Plugin in 3 Minutes / 3 分钟提交插件**: Fork [`superai-fan/superai-plugin-registry`](https://github.com/superai-fan/superai-plugin-registry), add your manifest entry to `registry/registry.json`, verify locally with `python scripts/validate_registry.py`, and open a Pull Request.
- **Join Community Discussions / 加入社区讨论**: Propose new tool categories, protocol extensions, or local workstation adapters in [GitHub Discussions](https://github.com/orgs/superai-fan/discussions).
- **Report a Security Issue / 安全漏洞披露**: Review our [Zero-Trust Security Policy](./SECURITY.md) before disclosing vulnerabilities.

---

<div align="center">
<sub>Built with ❤️ by the SuperAI Open-Source Community · <a href="https://superai.fan">https://superai.fan</a> · MIT Licensed</sub>
</div>

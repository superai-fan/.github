# Security Policy / 安全与零信任审计策略

**SuperAI Open-Source Community** enforces a **Zero-Trust Security Gate** across all public repositories and community plugin submissions under [`https://github.com/superai-fan`](https://github.com/superai-fan).

**SuperAI 开源社区**对 [`https://github.com/superai-fan`](https://github.com/superai-fan) 下的全部公开仓库与社区插件提交执行严格的**零信任安全门禁**。

---

## 1. Zero-Trust Plugin Submission Requirements / 插件提交零信任红线

Every plugin listed in `superai-plugin-registry` MUST satisfy all automated CI checks and maintainer reviews:

1. **Permissive Open-Source License Only / 仅允许宽松开源协议**
   - Allowed SPDX identifiers: `MIT`, `Apache-2.0`, `BSD-3-Clause`, `BSD-2-Clause`, `ISC`, `Unlicense`.
   - Copyleft, source-available, proprietary, or ambiguous licenses are automatically rejected.
2. **Zero Secrets & Zero Infrastructure Leakage / 零密钥与零内网泄露**
   - No API keys, tokens, private keys, or hardcoded credentials.
   - No private/internal IP addresses, localhost-only backdoors, or developer machine file paths.
   - No undocumented external telemetry endpoints or hidden data exfiltration.
3. **Compliance & Safe Scope / 合规与安全边界**
   - No malware, keyloggers, credential harvesters, unauthorized bypass tools, cryptominers, or personal-use-only non-compliant assets.
   - All plugin endpoints and homepages must use HTTPS (`https://`) with clear, verifiable ownership.
4. **Deterministic Schema Verification / 结构化校验**
   - Every submission must pass `python scripts/validate_registry.py` and the `pytest` verification suite without warnings or overrides.

---

## 2. Supported Versions / 安全维护范围

| Repository / 仓库 | Branch / 版本 | Security Support / 安全支持 |
| :--- | :--- | :--- |
| `superai-plugin-registry` | `main` (Manifest v1) | Supported / 持续维护 |
| `.github` | `main` | Supported / 持续维护 |

---

## 3. Reporting a Vulnerability / 漏洞报告渠道

If you discover a security vulnerability, malicious plugin submission, supply-chain risk, or accidental secret exposure:

- **Do NOT open a public GitHub Issue** with exploit details or exposed secrets.
- **Preferred Channel**: Submit a private report via [GitHub Security Advisories](https://github.com/superai-fan/superai-plugin-registry/security/advisories/new).
- **Email Contact**: Send encrypted or plain details to `security@superai.fan` with:
  - Affected repository, commit SHA, or plugin `slug`;
  - Minimal reproduction steps or proof-of-concept;
  - Estimated impact and suggested remediation (if known).

---

## 4. Disclosure & Response SLA / 响应时效

| Stage / 阶段 | Target SLA / 目标时效 |
| :--- | :--- |
| Initial acknowledgement / 首次确认 | Within **24 hours** |
| Triage & severity assessment / 定级评估 | Within **72 hours** |
| High/Critical registry quarantine or fix / 高危隔离与修复 | Within **72 hours** (immediate quarantine for active malicious payloads) |
| Coordinated public advisory / 协同披露 | After fix deployment & reporter confirmation |

Thank you for helping keep the SuperAI ecosystem safe, transparent, and trustworthy for every developer and workstation user.

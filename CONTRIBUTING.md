# Contributing to SuperAI Open-Source Community / 社区贡献指南

Welcome! We are excited to build an open, local-first, zero-trust AI plugin ecosystem together.

欢迎参与 **SuperAI 开源社区**建设！无论您是提交全新插件、完善双语文档、改进路由算法，还是参与安全门禁规则评审，我们都非常欢迎您的贡献。

---

## Ways to Contribute / 参与方式

1. **Publish a Plugin / 提交插件**: Add your open-source `SuperAI HARNESS`, `MCP`, or `SKILL.md` plugin to [`superai-plugin-registry`](https://github.com/superai-fan/superai-plugin-registry).
2. **Improve Intent Routing & Tooling / 改进路由与校验工具**: Enhance schema validation, zero-trust scanners, or bilingual intent matching in `scripts/validate_registry.py`.
3. **Documentation & Examples / 文档与示例**: Improve guides, manifest examples, and bilingual (English + 中文) clarity.
4. **Community Feedback / 参与交流**: Share ideas, bug reports, and RFCs in [`superai-fan/superai-desktop/issues`](https://github.com/superai-fan/superai-desktop/issues).

---

## Quick Pull Request Workflow / PR 提交规范

1. **Fork & Branch / 派生与建分支**
   ```bash
   git clone https://github.com/<your-handle>/superai-plugin-registry.git
   cd superai-plugin-registry
   git checkout -b feat/add-<your-plugin-slug>
   ```
2. **Follow Manifest & License Rules / 遵守清单与协议规范**
   - Ensure your plugin entry adheres strictly to `schema/superai-plugin.schema.json`.
   - Use only approved permissive licenses: `MIT`, `Apache-2.0`, `BSD-3-Clause`, `BSD-2-Clause`, `ISC`, or `Unlicense`.
   - Provide accurate, concise `name_en`, `name_zh`, `summary_en`, `summary_zh`, and `intent_tags`.
3. **Run Local Verification Gate / 本地自检**
   ```bash
   python scripts/validate_registry.py
   python scripts/validate_registry.py --match "<your-scene-keyword>"
   pytest -v
   ```
4. **Open a Pull Request / 发起 PR**
   - Fill out the PR checklist completely.
   - Ensure all GitHub Actions CI checks (`Zero-Trust Registry Validation`) pass 100%.

---

## Commit Style / 提交信息约定

We recommend [Conventional Commits](https://www.conventionalcommits.org/):

- `feat(registry): add <plugin-slug> plugin manifest`
- `fix(validator): tighten secret leak pattern checks`
- `docs(readme): clarify dynamic cloud tool routing examples`
- `test(registry): add regression coverage for bilingual routing`

---

## Code of Conduct / 社区行为准则

- Be respectful, constructive, and welcoming to contributors of all backgrounds.
- Never submit obfuscated binaries, hidden network beacons, proprietary third-party code, or personal/private credentials.
- By contributing to repositories in `https://github.com/superai-fan`, you agree that your contributions will be licensed under the repository's **MIT License**.

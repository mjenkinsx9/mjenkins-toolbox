# Cross-harness support

| Harness | Marketplace command | Plugin manifest |
|---|---|---|
| Claude Code | `/plugin marketplace add` | `.claude-plugin/plugin.json` |
| GitHub Copilot CLI | `copilot plugin marketplace add` | reads `.claude-plugin/plugin.json` |
| OpenAI Codex | `codex plugin marketplace add` | `.codex-plugin/plugin.json` |
| Pi | no marketplace command; install each repo with `pi install git:github.com/mjenkinsx9/<plugin>` | `skills/` via Pi package conventions; `autogit` can also wire a Pi extension |
| Gemini CLI | `gemini extensions install <repo>` (no catalog) | `gemini-extension.json` (MCP) |
| Cursor | none (official marketplace + `/add-plugin`) | `.cursor-plugin/plugin.json` |

Each plugin repo ships the manifest needed by the manifest-based harnesses
above and exposes portable skills for Pi. The portable core is **Agent Skills**
(`SKILL.md`), which Claude Code, Codex, Copilot CLI, Cursor, and Pi all
support; Gemini uses an MCP-based extension model.

For the per-harness install commands, see [Installation](02-installation.md).

---

Back to the documentation index: [README.md](README.md)

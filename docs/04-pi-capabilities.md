# Pi capabilities

Pi reads the portable `skills/` directories from each plugin repo when installed
with `pi install git:github.com/mjenkinsx9/<plugin>`. It does not read the
Claude `.claude-plugin/`, Codex `.codex-plugin/`, or marketplace JSON files.

| Plugin | Pi capability |
|---|---|
| `skill-kit` | Loads `/skill:improving-skills` for improving and scoring Agent Skills. |
| `anchor` | Loads `/skill:anchor-review` for review, diff/context gathering, repo learnings, status, and diagnostics using the bundled Anchor CLI. |
| `autogit` | Loads `/skill:autogit-ops` for status/on/off/undo/ship. Automatic Pi after-turn shipping requires the one-time `node .../autogit/index.js setup` extension wiring plus per-repo `/skill:autogit-ops on`. |

Pi package installs run with the user's local permissions. Review third-party
plugin source before installing, and only enable `autogit` in repos where
automatic commits and pushes are desired.

See [Installation → Pi](02-installation.md#pi) for the install and setup
commands.

---

Back to the documentation index: [README.md](README.md)

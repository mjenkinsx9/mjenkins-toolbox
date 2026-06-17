<div align="center">

# 🧺 mjenkins-toolbox

### A personal plugin marketplace for AI coding agents

**Add the catalog once, then install any plugin from it — in whichever coding agent you use.**

[![validate](https://github.com/mjenkinsx9/mjenkins-toolbox/actions/workflows/validate.yml/badge.svg)](https://github.com/mjenkinsx9/mjenkins-toolbox/actions/workflows/validate.yml)
![Plugins](https://img.shields.io/badge/plugins-3-blue)
![Harnesses](https://img.shields.io/badge/harnesses-Claude_Code_·_Codex_·_Pi_·_Copilot_·_more-6c5ce7)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

</div>

---

This repo is a **plugin marketplace**: small agent-specific catalogs that point
at plugins living in their own repos. Claude-compatible agents read
[`marketplace.json`](.claude-plugin/marketplace.json); Codex reads
[`marketplace.json`](.agents/plugins/marketplace.json). Pi does not have a
marketplace catalog command, so Pi users install the plugin repos directly as
Pi packages. The catalogs stay tiny; each plugin owns its code, CI, releases,
and docs.

## Plugins

| Plugin | What it does |
|---|---|
| [`skill-kit`](https://github.com/mjenkinsx9/skill-kit) | Author, evaluate, security-review, and autonomously improve Agent Skills. |
| [`anchor`](https://github.com/mjenkinsx9/anchor) | Personal code review (`/anchor`): severity-graded findings, per-repo learnings, and codebase maps. |
| [`autogit`](https://github.com/mjenkinsx9/autogit) | Auto-commits and pushes every agent turn in opted-in repos. Inert until you run `/autogit on`. |

## Quick start

Each coding agent has its own plugin format and marketplace command, so install
in each harness you use. In Claude Code:

```
/plugin marketplace add mjenkinsx9/mjenkins-toolbox
/plugin install skill-kit@mjenkins-toolbox
```

Other harnesses (GitHub Copilot CLI, OpenAI Codex, Pi, Gemini CLI, Cursor) have
their own commands — see [Installation](docs/02-installation.md).

## 📚 Documentation

Full docs live in [`docs/`](docs/README.md). Start with the overview, then dig
into installation and the per-harness details.

| Doc | Description |
|---|---|
| [Overview](docs/01-overview.md) | What the toolbox is and how the marketplace model works. |
| [Installation](docs/02-installation.md) | Add the catalog and install per harness: Claude Code, Copilot, Codex, Pi, Gemini, Cursor. |
| [Plugins](docs/03-plugins.md) | The three listed plugins, installing by name, and updates. |
| [Pi capabilities](docs/04-pi-capabilities.md) | What each plugin exposes when installed as a Pi package. |
| [Cross-harness support](docs/05-cross-harness.md) | Matrix of marketplace commands and plugin manifests per harness. |
| [Adding a plugin](docs/06-adding-a-plugin.md) | How to list a new plugin in the catalog. |

Each listed plugin keeps its own full documentation map:

| Plugin | Repo | Documentation |
|---|---|---|
| anchor | [mjenkinsx9/anchor](https://github.com/mjenkinsx9/anchor) | [docs map](https://github.com/mjenkinsx9/anchor/blob/main/docs/README.md) |
| autogit | [mjenkinsx9/autogit](https://github.com/mjenkinsx9/autogit) | [docs map](https://github.com/mjenkinsx9/autogit/blob/main/docs/README.md) |
| skill-kit | [mjenkinsx9/skill-kit](https://github.com/mjenkinsx9/skill-kit) | [docs map](https://github.com/mjenkinsx9/skill-kit/blob/main/docs/README.md) |

Full documentation map: [docs/README.md](docs/README.md)

## 📄 License

[MIT](LICENSE) © 2026 Mike Jenkins — each plugin carries its own license in its
own repo.

# Overview

**mjenkins-toolbox** is a personal plugin marketplace for AI coding agents.
Add the catalog once, then install any plugin from it — in whichever coding
agent you use.

This repo is a **plugin marketplace**: small agent-specific catalogs that point
at plugins living in their own repos. Claude-compatible agents read
[`marketplace.json`](../.claude-plugin/marketplace.json); Codex reads
[`marketplace.json`](../.agents/plugins/marketplace.json). Pi does not have a
marketplace catalog command, so Pi users install the plugin repos directly as
Pi packages. The catalogs stay tiny; each plugin owns its code, CI, releases,
and docs.

> **Format note.** Every coding agent has its own plugin format and its own
> marketplace command — there is no single cross-vendor standard yet. Each
> plugin in this catalog ships the manifest for every harness below, so you can
> install it in whichever agent you use — see
> [Cross-harness support](05-cross-harness.md). Commands and doc links
> throughout these docs are verified against each tool's official
> documentation, but these interfaces move quickly, so check the linked docs
> for your version. Pi support uses Pi's package and Agent Skills conventions
> rather than the Claude/Codex marketplace manifests.

## What's inside

- **[Installation](02-installation.md)** — how to add the catalog and install
  plugins in each supported harness.
- **[Plugins](03-plugins.md)** — the three plugins this catalog lists and how to
  install and update them.
- **[Pi capabilities](04-pi-capabilities.md)** — what each plugin exposes when
  installed as a Pi package.
- **[Cross-harness support](05-cross-harness.md)** — the matrix of marketplace
  commands and plugin manifests per harness.
- **[Adding a plugin](06-adding-a-plugin.md)** — how to list a new plugin in the
  catalog.

---

Back to the documentation index: [README.md](README.md)

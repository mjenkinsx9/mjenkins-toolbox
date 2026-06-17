# Adding a plugin

Each plugin lives in its own repo with agent-specific manifests at the root.

## List it for Claude-compatible agents

Add an entry to
[`.claude-plugin/marketplace.json`](../.claude-plugin/marketplace.json):

```json
{
  "name": "my-plugin",
  "source": { "source": "github", "repo": "mjenkinsx9/my-plugin" },
  "description": "One line on what it does.",
  "category": "development",
  "keywords": ["..."]
}
```

CI validates the catalog (manifest parses, every entry has a description and a
resolvable source) on every push and PR.

## List it for Codex

Add the matching entry to
[`.agents/plugins/marketplace.json`](../.agents/plugins/marketplace.json):

```json
{
  "name": "my-plugin",
  "source": { "source": "url", "url": "mjenkinsx9/my-plugin", "ref": "main" },
  "policy": {
    "installation": "AVAILABLE",
    "authentication": "ON_INSTALL"
  },
  "category": "Developer Tools"
}
```

## Make it usable from Pi

Pi does not use this catalog file. To make a plugin usable from Pi, keep the
portable skill content under `skills/` (directories with `SKILL.md`) or declare
Pi resources in the plugin repo's `package.json` under a `pi` key. Users install
that plugin repo directly with `pi install git:github.com/mjenkinsx9/my-plugin`.

---

Back to the documentation index: [README.md](README.md)

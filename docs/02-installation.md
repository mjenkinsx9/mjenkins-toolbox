# Installation

**Installation differs by harness. If you use more than one, install in each
one separately.**

## Claude Code

```
/plugin marketplace add mjenkinsx9/mjenkins-toolbox
/plugin install skill-kit@mjenkins-toolbox
```

Or enable it everywhere by adding to `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "mjenkins-toolbox": {
      "source": { "source": "github", "repo": "mjenkinsx9/mjenkins-toolbox" }
    }
  }
}
```

Docs: [Plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces) ·
[Plugins reference](https://code.claude.com/docs/en/plugins-reference)

## GitHub Copilot CLI

Copilot CLI reads `.claude-plugin/plugin.json`, so the Claude-format plugins
here are compatible.

```
copilot plugin marketplace add mjenkinsx9/mjenkins-toolbox
copilot plugin install skill-kit@mjenkins-toolbox
```

Inside a session the interactive forms are `/plugin marketplace add OWNER/REPO`
and `/plugin install plugin@marketplace`.

Docs: [Finding & installing plugins](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-finding-installing) ·
[CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)

## OpenAI Codex

Codex has its own marketplace and expects a `.codex-plugin/plugin.json` per
plugin and a catalog at `.agents/plugins/marketplace.json`, both of which the
plugins ship:

```
codex plugin marketplace add mjenkinsx9/mjenkins-toolbox
codex plugin add skill-kit@mjenkins-toolbox
```

In an interactive CLI session, run `/plugins` to browse. In the Codex app, use
the **Plugin Directory** and click **Add to Codex**.

Docs: [Codex plugins](https://developers.openai.com/codex/plugins) ·
[Build a plugin](https://developers.openai.com/codex/plugins/build) ·
[CLI reference](https://developers.openai.com/codex/cli/reference)

## Pi

Pi installs shared capabilities as **Pi packages**. There is no separate
`marketplace add` command in Pi; the Pi equivalent is to install each plugin
repo from this catalog:

```bash
pi install git:github.com/mjenkinsx9/skill-kit
pi install git:github.com/mjenkinsx9/anchor
pi install git:github.com/mjenkinsx9/autogit
```

If you keep local clones under `~/github`, install those instead:

```bash
pi install ~/github/skill-kit
pi install ~/github/anchor
pi install ~/github/autogit
```

Then restart Pi or run `/reload`, and use the skills by name:

```text
/skill:improving-skills
/skill:anchor-review
/skill:autogit-ops status
```

To update installed Pi packages:

```bash
pi update --extensions
```

For `autogit`, the skill can run status/on/off/undo/ship commands. Automatic
after-turn shipping in Pi also needs autogit's Pi extension wired once, then a
per-repo opt-in:

```bash
node ~/.pi/agent/git/github.com/mjenkinsx9/autogit/index.js setup
```

Then, inside the repo you want to auto-ship:

```text
/skill:autogit-ops on
```

Repos without `autogit on` are inert. If you installed from a local clone,
you can also run `node ~/github/autogit/index.js setup`.

Docs: [Pi packages](https://pi.dev/docs/packages) ·
[Pi skills](https://pi.dev/docs/skills) ·
[Pi extensions](https://pi.dev/docs/extensions)

See also [Pi capabilities](04-pi-capabilities.md) for what each plugin exposes
once installed as a Pi package.

## Gemini CLI

Gemini installs **one extension repo at a time** (no shared catalog), and
extensions use a `gemini-extension.json` manifest, which each plugin ships.
Install each plugin from its own repo:

```
gemini extensions install https://github.com/mjenkinsx9/skill-kit
gemini extensions update skill-kit
```

Docs: [Gemini CLI extensions](https://geminicli.com/docs/extensions/) ·
[Extension reference](https://geminicli.com/docs/extensions/reference/)

## Cursor

Cursor installs from its own marketplace with `/add-plugin` (or the
[cursor.com/marketplace](https://cursor.com/marketplace) UI). There is **no
user command to add an arbitrary GitHub marketplace** — Teams/Enterprise can
import a repo via **Dashboard → Settings → Plugins → Add Marketplace**. Each
plugin ships the `.cursor-plugin/plugin.json` Cursor expects.

Docs: [Cursor plugins](https://cursor.com/docs/plugins) ·
[Authoring reference](https://cursor.com/docs/reference/plugins)

---

Back to the documentation index: [README.md](README.md)

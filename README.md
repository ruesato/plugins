# ruesato-plugins

A plugin marketplace for [Claude Code](https://code.claude.com) and [OpenAI Codex](https://developers.openai.com/codex) (Google Antigravity installs plugins directly from each plugin's repository URL).

This repository is an **index only** — it contains no plugin code. Each plugin
lives in its own repository and is referenced here by a pinned tag.

## Install

None of these clients has a built-in "install all plugins in a marketplace" flag, so each plugin is installed by name (or repo URL in Antigravity). Run all lines below to install everything available for your client, or pick individual plugins.

### Claude Code

```text
/plugin marketplace add ruesato/plugins
/plugin install lastcall@ruesato-plugins
/plugin install floreo@ruesato-plugins
/plugin install pilot-light@ruesato-plugins
/plugin install revue@ruesato-plugins
```

### OpenAI Codex

```bash
codex plugin marketplace add ruesato/plugins
codex plugin add floreo@ruesato-plugins
codex plugin add revue@ruesato-plugins
```

### Google Antigravity

Antigravity installs directly from each plugin repository (no marketplace index needed):

```bash
agy plugin install https://github.com/ruesato/agent-skill-floreo.git
agy plugin install https://github.com/ruesato/agent-skill-revue.git
```

Or clone directly into your global Antigravity plugins folder (works in the Antigravity app and IDE without the CLI):

```bash
git clone https://github.com/ruesato/agent-skill-floreo.git ~/.gemini/config/plugins/floreo
git clone https://github.com/ruesato/agent-skill-revue.git ~/.gemini/config/plugins/revue
```

Every repository here is public, so no GitHub account, SSH key, or `gh` login
is needed.

### If adding the marketplace fails to authenticate

Some Claude Code versions clone `owner/repo` shorthand over SSH rather than
HTTPS, which fails on a machine with no GitHub SSH key. If the first command
reports an authentication error or `Permission denied (publickey)`, add the
marketplace by its full HTTPS URL instead:

```
/plugin marketplace add https://github.com/ruesato/plugins.git
```

Setting `CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` fixes the shorthand the same way,
for every marketplace and plugin on that machine.

## Plugins

| Plugin | Version | Source | What it does |
|---|---|---|---|
| `lastcall` | v0.9.0 | [ruesato/agent-skills-lastcall](https://github.com/ruesato/agent-skills-lastcall) | Close out an agentic work session: meters tokens, time, and cost from transcripts, summarizes what actually landed, and gates every durable action behind your approval. Optionally reports your 5-hour and 7-day rate-limit windows. Ships `/lastcall` and `/tally`. |
| `floreo` | v1.7.1 | [ruesato/agent-skill-floreo](https://github.com/ruesato/agent-skill-floreo) | Turn agent-created content into beautiful, self-contained HTML documents optimized for human reading. Ships `/floreo`, `/floreo:draft`, `/floreo:setup`, and `/floreo:unsetup`. Available for Claude Code, Antigravity, Codex, and Gemini CLI. |
| `pilot-light` | v0.2.0 | [ruesato/agent-skill-pilot-light](https://github.com/ruesato/agent-skill-pilot-light) | Authenticated Playwright for concurrent agent sessions with isolated profile seeding and login-wall recovery hooks. |
| `revue` | v0.3.4 | [ruesato/agent-skill-revue](https://github.com/ruesato/agent-skill-revue) | UX review plugin for designs and running web apps: reads Figma files, screenshots, docs, design systems, and live local web builds, interviews you on what the files leave out, scores UX, and writes a report with visual evidence. Ships `/revue` and `/revue:revue-learn`. Available for Claude Code, Antigravity, Codex, and Gemini CLI. |

## Adding a plugin

1. Publish the plugin in its own repo with `.claude-plugin/plugin.json` at the root.
2. Tag a release (`v0.1.0`).
3. Add an entry to `.claude-plugin/marketplace.json` with a `url` source pinned
   to that tag — a full `https://` clone URL, not a `github`/`owner-repo` source.
   The `github` source type clones over SSH, so it locks out anyone without a
   key even when the repository is public.
4. Bump the entry's `version` on every release — clients do not see updates otherwise.

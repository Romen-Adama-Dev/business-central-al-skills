# business-central-al-skills

A guide, written in Spanish, that helps AI agents (Claude Code, Copilot or any tool that reads `SKILL.md`) build Business Central extensions in AL. It complements [BCQuality](https://github.com/microsoft/BCQuality), Microsoft's package for reviewing AL code.

Español: [README.md](README.md)

## Contents

| Path | What it holds |
|---|---|
| `skills/business-central-al/` | The skill: `app.json`, objects, events, permissions, reports, API pages, tests, containers and partial records. Each section links to Microsoft's documentation |
| `conocimiento/` | Four short articles in English, in BCQuality's format, on topics I did not find there on 21 December 2026 |

The articles: keep the `id` of an installed app, where the analyzers live since 2026 release wave 2, how many tests fit in an online sandbox, and what extending a permission set does.

## Install in Claude Code

```
/plugin marketplace add microsoft/BCQuality
/plugin install bcquality@bcquality
/plugin marketplace add Romen-Adama-Dev/business-central-al-skills
/plugin install business-central-al-skills@business-central-al-skills
```

For another agent, copy `skills/business-central-al/` into its skills folder.

## Limits

- The AL samples have not been compiled. They use a fictional company, Acme, and the 50000-99999 range.
- Anything not checked against the documentation is marked «sin comprobar» (not verified).
- This repository contains no BCQuality code: install and update it from its own source.
- Not affiliated with Microsoft.

[MIT](LICENSE) licence. To suggest changes, see [CONTRIBUTING.md](CONTRIBUTING.md).

# Revised skills and plugins

**Domain intelligence skills for Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and other coding agents: skills, plugins and MCP in one repo**

Setup guide: [Revised agent setup](https://getrevised.com/docs/agent-setup).

## What is Revised?

[Revised](https://getrevised.com) is domain intelligence for the AI age. It looks up any domain (backlinks and linking sites, traffic rank, Agent Citability, registration and expiry, Revised history and spam history, an estimated value), searches the names it tracks, and keeps a curated directory of expired names that still carry link history. It also reads live domain auctions and watches your own domains for changes. Revised does not sell domain names: you register a name at any registrar.

## What's in this repo

This repo is the one home of the Revised agent skills and agent plugins. Every install path below reads it; nothing else carries a copy.

| Skill | What it does | Install |
|-------|--------------|---------|
| [`revised`](skills/revised/SKILL.md) | Core: connect Revised, credits, which tool to use, feedback and support; lists the companion skills | `npx skills add getrevised/skills --skill revised` |
| [`expired-domain-finder`](skills/expired-domain-finder/SKILL.md) | Find expired domains with backlinks and history, vet them, hold one, and plan registration | `npx skills add getrevised/skills --skill expired-domain-finder` |
| [`domain-auctions`](skills/domain-auctions/SKILL.md) | Search live and ended domain auctions and names about to drop; the bid happens on the auction marketplace | `npx skills add getrevised/skills --skill domain-auctions` |
| [`domain-lookup`](skills/domain-lookup/SKILL.md) | Look up any domain: links, traffic rank, registration and expiry, Revised history, Agent Citability | `npx skills add getrevised/skills --skill domain-lookup` |
| [`tech-stack-lookup`](skills/tech-stack-lookup/SKILL.md) | What a site is built with (CMS, hosting, CDN, bot protection, scripts), or find sites by technology; says the cost first | `npx skills add getrevised/skills --skill tech-stack-lookup` |
| [`domain-history-check`](skills/domain-history-check/SKILL.md) | Check what a domain used to be and whether its past includes spam | `npx skills add getrevised/skills --skill domain-history-check` |
| [`domain-valuation`](skills/domain-valuation/SKILL.md) | A value range for a name, never a price or an appraisal | `npx skills add getrevised/skills --skill domain-valuation` |
| [`backlink-check`](skills/backlink-check/SKILL.md) | Backlinks, referring domains and anchors for any domain, with patterns that look unnatural | `npx skills add getrevised/skills --skill backlink-check` |
| [`email-deliverability-check`](skills/email-deliverability-check/SKILL.md) | Spam blocklists and MX, SPF, DMARC, DKIM, MTA-STS and BIMI records, with the DNS fixes; cannot judge content or inbox placement | `npx skills add getrevised/skills --skill email-deliverability-check` |
| [`domain-due-diligence`](skills/domain-due-diligence/SKILL.md) | Run the checks in order before buying a used domain and end in a buy or walk-away list | `npx skills add getrevised/skills --skill domain-due-diligence` |
| [`register-domain`](skills/register-domain/SKILL.md) | Check availability, then register through your registrar's own tool after you confirm name, term, price and auto-renew | `npx skills add getrevised/skills --skill register-domain` |
| [`domain-redirect-map`](skills/domain-redirect-map/SKILL.md) | A 301 and 410 map from an old domain's pages, with server snippets | `npx skills add getrevised/skills --skill domain-redirect-map` |
| [`domain-monitor`](skills/domain-monitor/SKILL.md) | Watch your own domains; email digests, alert rules and signed webhooks | `npx skills add getrevised/skills --skill domain-monitor` |

The skills are grouped in [`skills.sh.json`](skills.sh.json): start here, find a domain, check a domain, and use and keep a domain.

Each plugin bundles every skill in `skills/` and the hosted Revised MCP server:

| Plugin | Files |
|--------|-------|
| Claude Code marketplace + plugin | `.claude-plugin/marketplace.json`, `.claude-plugin/plugin.json`, `.mcp.json` |
| Cursor plugin | `.cursor-plugin/plugin.json`, `.cursor-plugin/mcp.json` |
| [Agent Plugins](https://agent-plugins.org) 1.0.0 (open standard, loads in Cursor) | `plugin.json`, `mcp.json` |

Codex reads each skill's `agents/openai.yaml` for its display metadata. `manifest.json` lists every skill with its version and each file's sha256 and size.

## Prerequisites

The skills drive the **Revised MCP server**, which must be connected. Sign-in is OAuth in the browser; there is no key to paste. You need a Revised account (free to start: https://getrevised.com). A lookup is one price (a repeat by the same account within 24 hours is not charged again, a refresh is) and some checks spend credits; priced checks ask first, and the skills read every price from the server instead of quoting one. Plans: https://getrevised.com/pricing.

## Installing

Pick the path for your tool:

| Tool | Skills only | Skills + MCP server |
|------|-------------|---------------------|
| Claude Code | `npx skills add getrevised/skills` | `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised` |
| Cursor | `npx skills add getrevised/skills` | the Cursor plugin in this repo, plus skills |
| OpenAI Codex | `npx skills add getrevised/skills` (lands in `.agents/skills/`) | skills plus `codex mcp add revised --url https://getrevised.com/api/mcp` |
| GitHub Copilot | `npx skills add getrevised/skills -a github-copilot` | skills plus the MCP server ([setup](https://getrevised.com/docs/agent-setup)) |
| Gemini CLI, Amp and other Agent Skills tools | `npx skills add getrevised/skills` | skills plus the MCP server ([setup](https://getrevised.com/docs/agent-setup)) |
| Any Agent Plugins client | | this repo: `plugin.json`, `mcp.json` and `skills/` |
| Manual | clone, then symlink `skills/*` into your agent's skills dir (`make link`) | |

### Agent Skills via npx (works everywhere)

```bash
npx skills add getrevised/skills
```

Installs every skill in the table above for whichever agents you select. Skills follow the [Agent Skills](https://agentskills.io) standard, so the same `SKILL.md` works across tools. To install just one skill:

```bash
npx skills add getrevised/skills --skill domain-lookup
```

### Claude Code plugin (recommended for Claude Code)

```
/plugin marketplace add getrevised/skills
```

```
/plugin install revised@revised
```

One step installs all the skills and connects the hosted Revised MCP server. Then run `/mcp`, pick `revised` and choose Authenticate.

### Manual

```bash
git clone https://github.com/getrevised/skills.git
```

Copy or symlink the `skills/*` directories you want into your agent's skills directory. `make link` does this for Claude Code and `.agents/skills` consumers.

## MCP server

The hosted MCP server lives at `https://getrevised.com/api/mcp` (Streamable HTTP; OAuth in the browser). To add it by hand:

```bash
# Claude Code (then run /mcp, pick revised, Authenticate)
claude mcp add --transport http revised https://getrevised.com/api/mcp

# Codex
codex mcp add revised --url https://getrevised.com/api/mcp && codex mcp login revised
```

Scripts and CI can use the REST API with an API key instead: [API introduction](https://getrevised.com/docs/api/introduction). Tool reference: [MCP tools](https://getrevised.com/docs/mcp/tools).

## Example prompts

```
Find expired domains in the cooking niche that still have backlinks
```

```
Look up example.com: links, traffic rank, when it expires
```

```
Find sites running WordPress but not Cloudflare in the top 10,000, and tell me the cost first
```

```
Check example.com's email records and tell me what DNS changes to make
```

```
Monitor example.com and example.org and alert me before they expire
```

## Updates and versions

- **Skills** carry their own version in `SKILL.md` (`metadata.version`). Bump it with every content change.
- **Plugins** carry a semver `version`. The `revised` plugin's version is the core `revised` skill's `metadata.version` in `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json` and `plugin.json`; the marketplace entry carries none. Claude Code treats the version string as the update key, so an install updates only when we bump it: **bump the core skill's version with every skill content change you want installs to see**, and the plugin versions move with it (`make bump SKILL=revised PART=patch` does both; CI fails on drift). Changes that touch only plugin files need a core skill version bump too.
- **npx installs** update with `npx skills update`.

`bun run scripts/check-skills.ts` (CI runs it on pull requests and on pushes to `main`) checks that every `SKILL.md` parses the way installers read it, that each skill folder holds `SKILL.md`, `README.md` and `agents/openai.yaml`, that shared references are byte-identical, that no skill file carries a currency figure or a credit amount, and that the plugin manifests agree: same name, same description, a version that matches the core skill, one MCP endpoint, and a complete OpenAI listing block.

## Contributing

Skill and plugin changes land here, and only here. To suggest new skills or improvements:

1. Open an issue to discuss your idea
2. Fork this repository
3. Create a feature branch
4. Submit a pull request

After changing anything under `skills/`, regenerate the manifest and commit it with the change (CI fails when it is stale):

```bash
bun run scripts/manifest.ts
```

Every skill carries a full semver `metadata.version` (`MAJOR.MINOR.PATCH`): patch for wording and fixes, minor for a new capability or section, major for a breaking change to how the skill is invoked. `make bump SKILL=<name> PART=patch|minor|major` bumps it and regenerates `manifest.json` (for `revised` it also moves the three plugin manifests). `bun scripts/check-skills.ts` fails when a file under `skills/<name>/` changed against `origin/main` without that skill's version going up, and `make hooks` installs a pre-commit hook (`.githooks/`) that runs the same check on staged changes. A new skill starts at `0.1.0`.

All skills follow the [Agent Skills Standard](https://agentskills.io/specification).

## License

MIT License. See [LICENSE](LICENSE) file for details.

---

**Learn more:** [getrevised.com/docs](https://getrevised.com/docs) | [getrevised.com](https://getrevised.com)

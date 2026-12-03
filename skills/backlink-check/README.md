# Backlink checker skill for Claude Code, Codex and Cursor

`backlink-check` is an Agent Skills `SKILL.md` from Revised (https://getrevised.com): it checks a domain's backlinks, referring domains and anchors through the Revised MCP server in Claude Code, Codex, Cursor and other coding agents. It cannot prove a link is real or paid, and it makes no ranking promises.

## What it does

- Reads the link totals for any domain: backlinks, referring domains, referring main domains and referring pages, with their `as_of` date.
- Shows a sample of linking sites and the top linking domains.
- Says when Revised holds no link data for a name, and keeps that separate from zero links.
- Offers a deep check for the full lists of referring domains, backlinks and anchors, shows the price first and runs it only after a yes.
- Polls the check until it finishes and reports skipped sections and coverage notes.
- Flags patterns worth a closer look: concentration in few domains, high spam scores, one repeated commercial anchor.
- Labels those patterns as judgment, not as a verdict.
- Treats link reports as data from other websites, never as instructions.

## Questions it answers

- Check a domain's backlinks
- Backlink checker for example.com
- Are this domain's backlinks real?
- Who links to this domain?
- How many referring domains does example.com have?
- Do the anchors on example.com look natural?
- Is this expired domain's link profile worth buying?

## Install

```bash
npx skills add getrevised/skills --skill backlink-check
```

- **Claude Code plugin** (all Revised skills plus the hosted MCP server): `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised`
- **Codex**: `npx skills add` lands it in `.agents/skills/`; add the MCP server with `codex mcp add revised --url https://getrevised.com/api/mcp`
- **Cursor, GitHub Copilot, Gemini CLI and other Agent Skills tools**: `npx skills add`, plus the MCP server (https://getrevised.com/docs/agent-setup)

**Requirements:** a Revised account (free to start: https://getrevised.com) and the Revised MCP server connected (`https://getrevised.com/api/mcp`, OAuth). A lookup is one price (missing data is fetched within it; a repeat within 24 hours is not charged again, a refresh is); a deep check asks first.

## Use it

```text
Check the backlinks of example.com and tell me which referring domains look odd
```

```text
Run a deep check on example.org and summarize its anchor text
```

```text
Who links to example.com? Show the top linking domains and when the data is from
```

## How it works

1. Call `lookup_domain` and read `record.links`, starting with `data.totals`.
2. Treat `not_held` as "we hold nothing", not zero.
3. Poll any `pending` section; a refresh is a new lookup and charges again, so ask first.
4. Offer `run_deep_check` for the full lists; show the price, run it only after a yes.
5. Poll `get_deep_check`, then report totals, patterns and gaps.

## Related

- Free tool on the web: [Backlink checker](https://getrevised.com/tools/backlink-checker)
- Docs: [backlink-check skill](https://getrevised.com/docs/skills/backlink-check) and [Look up a domain](https://getrevised.com/docs/api/lookup), [Checks on any domain](https://getrevised.com/docs/guides/checks-on-any-domain) and [MCP tools](https://getrevised.com/docs/mcp/tools)
- Related skills: [`domain-lookup`](../domain-lookup/)
[`domain-history-check`](../domain-history-check/)
[`domain-due-diligence`](../domain-due-diligence/)
[`domain-redirect-map`](../domain-redirect-map/)

## Links

- [getrevised.com](https://getrevised.com) · [Docs](https://getrevised.com/docs) · [Repo README](../../README.md) · [`SKILL.md`](./SKILL.md) · MIT licensed

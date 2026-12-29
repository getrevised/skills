# Tech stack lookup skill for Claude Code, Codex and Cursor

`tech-stack-lookup` is an Agent Skills `SKILL.md` from Revised (https://getrevised.com): it reads what a website is built with, and finds websites by the technology they run, through the Revised MCP server in Claude Code, Codex, Cursor and other agents. It covers CMS, framework, hosting and country, CDN, bot protection and third-party scripts, with first and last seen dates and change history. It tells you the cost before a search that returns many sites, and it holds no owner or contact details.

## What it does
- Reads one site's stack with `get_tech_stack`: products, categories, first and last seen, hosting, CDN, WAF, third-party hosts and the history of added and dropped technologies.
- Finds sites with `search_by_technology`: products to include or exclude, category, hosting provider and country, CDN, WAF, a third-party host and a Revised traffic rank range, sorted by rank or last scanned.
- Says the price per site returned and the most a request can spend before it searches, and pages only when you say so.
- Treats `empty` and `detecting` as unknown, never as "none".
- Enriches a lead list's best rows, not the whole list.

## Questions it answers
- What is example.com built with?
- Which CMS and CDN does this site use?
- Who hosts example.org, and in which country?
- Find sites running WordPress and WooCommerce but not Cloudflare in the top 10,000
- Which sites load this third-party script?
- Build me a lead list of sites using a given platform
- When did this site move to a new platform?

## Install
```bash
npx skills add getrevised/skills --skill tech-stack-lookup
```

- **Claude Code plugin** (all Revised skills plus the hosted MCP server): `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised`
- **Codex**: `npx skills add` lands it in `.agents/skills/`; add the MCP server with `codex mcp add revised --url https://getrevised.com/api/mcp`
- **Cursor, GitHub Copilot, Gemini CLI and other Agent Skills tools**: `npx skills add`, plus the MCP server (https://getrevised.com/docs/agent-setup)

**Requirements:** a Revised account (free to start: https://getrevised.com) and the Revised MCP server connected (`https://getrevised.com/api/mcp`, OAuth). A technology search spends credits per site returned and the skill says the price first.

## Use it
```text
What is example.com built with? Include hosting and CDN.
```

```text
Find sites running WordPress with WooCommerce, hosted in the US, in the top 10,000. Tell me the cost first.
```

```text
Which sites in the top 5,000 use a bot-protection vendor but not a CDN?
```

## How it works
1. Check the MCP server and call `whoami`.
2. For one site, call `get_tech_stack` and read `state`; poll on `detecting`.
3. For a search, turn the question into filters, state the per-site price and the worst-case total, and wait for a yes.
4. Call `search_by_technology`, report spend and balance, and ask before each next page.
5. Stop with the stack or list, the dates and the credits spent.

## Related
- Docs: [tech-stack-lookup skill](https://getrevised.com/docs/skills/tech-stack-lookup) and [MCP tools](https://getrevised.com/docs/mcp/tools)
- Related skills: [`domain-lookup`](../domain-lookup/), [`backlink-check`](../backlink-check/), [`domain-due-diligence`](../domain-due-diligence/), [`revised`](../revised/)

## Links
- [getrevised.com](https://getrevised.com) · [Docs](https://getrevised.com/docs) · [Repo README](../../README.md) · [`SKILL.md`](./SKILL.md) · MIT licensed

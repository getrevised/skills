# Domain auctions search skill for Claude Code, Codex and Cursor

`domain-auctions` is an Agent Skills `SKILL.md` from Revised (https://getrevised.com): it searches live and ended domain auctions on GoDaddy Auctions, drop.com.au and DropCatch through the Revised MCP server in Claude Code, Codex, Cursor and other agents, and watches the ones you pick. It does not sell, bid or buy, and it cannot predict a closing price.

## What it does
- Searches live auctions with link, traffic, Revised history, Agent Citability and value-range signals on each row.
- Browses in the Auctions page's own order (`recommended`, low-signal names hidden) instead of the default newest-first order.
- Filters by extension, category, source marketplace, linking sites, years of Revised history, last seen bid and end time.
- Reads one auction closely, including its strongest linking domains.
- Gives each row's marketplace `url`, the page where you bid: Revised sells nothing.
- Lists names about to drop (`search_expiring`) on plans that include it.
- Watches and unwatches auctions, and lists what you watch.
- Shows ended auctions from the last year, with the source's final price where it publishes one.

## Questions it answers
- Find domain auctions for my niche
- Which expired domain auctions have backlinks from Wikipedia?
- What are the best domain auctions ending soon?
- Which domains are about to drop?
- Show GoDaddy auctions with backlinks
- What did similar domain auctions end at?
- Watch this auction and tell me what I am watching

## Install
```bash
npx skills add getrevised/skills --skill domain-auctions
```

- **Claude Code plugin** (all Revised skills plus the hosted MCP server): `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised`
- **Codex**: `npx skills add` lands it in `.agents/skills/`; add the MCP server with `codex mcp add revised --url https://getrevised.com/api/mcp`
- **Cursor, GitHub Copilot, Gemini CLI and other Agent Skills tools**: `npx skills add`, plus the MCP server (https://getrevised.com/docs/agent-setup)

**Requirements:** a Revised account (free to start: https://getrevised.com) and the Revised MCP server connected (`https://getrevised.com/api/mcp`, OAuth). Searching, reading and watching auctions is free of credits; plans cap how many rows an account reads a day. Lookups, valuations and history checks on a row are separate and ask first.

## Use it
```text
Find live domain auctions about gardening ending in the next two days, with at least one linking site
```

```text
Show the best auctions on drop.com.au right now and give me the link to bid on each
```

```text
Watch the top two from that list, then show me my watch list
```

## How it works
1. Check the MCP server and call `whoami`.
2. Ask what the names are for, then call `search_auctions` with `sort: "recommended"` and `hide_low_signal: true`, narrowed by your filters.
3. Read each row: last seen bid, end time, links, first and last crawl, value range, nulls kept as nulls.
4. Open the shortlist with `get_auction` and hand over each row's `url` to bid at the marketplace.
5. Watch the ones you choose, and stop with a shortlist and the gaps listed. The policy guardrail for expired domains applies.

## Related
- Free tool on the web: [Auctions](https://getrevised.com/app/auctions) (the same view in the app)
- Docs: [domain-auctions skill](https://getrevised.com/docs/skills/domain-auctions) and [Auctions API](https://getrevised.com/docs/api/auctions), [Expiring](https://getrevised.com/docs/api/expiring), [Watching](https://getrevised.com/docs/api/watching) and [MCP tools](https://getrevised.com/docs/mcp/tools)
- Related skills: [`domain-lookup`](../domain-lookup/), [`domain-valuation`](../domain-valuation/), [`domain-history-check`](../domain-history-check/), [`expired-domain-finder`](../expired-domain-finder/)

## Links
- [getrevised.com](https://getrevised.com) · [Docs](https://getrevised.com/docs) · [Repo README](../../README.md) · [`SKILL.md`](./SKILL.md) · MIT licensed

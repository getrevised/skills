# Domain valuation skill for Claude Code, Codex and Cursor

`domain-valuation` is an Agent Skills `SKILL.md` from Revised (https://getrevised.com): it estimates what a domain name might sell for through the Revised MCP server in Claude Code, Codex, Cursor and other agents, always as a range, not a price. It is not an appraisal or an offer, and a name with too little signal gets no figure.

## What it does
- Calls `estimate_value` only after showing the price and getting your yes.
- Reports the low to high range first, then the model's point estimate as a secondary figure.
- Explains that the point estimate runs high for dropped and expired names, which usually sell near the low end.
- Says "no estimate" for a name with too little signal, never zero, and nothing is charged.
- Names the model version and the note that came with the answer.
- Refuses to call the figure an appraisal, a listing price or an offer.
- Reads only the name you type: it does not say whether the name is listed or for sale.
- Retries once on `VALUATION_UNAVAILABLE` and waits out rate limits.

## Questions it answers
- How much is my domain worth?
- Run a domain valuation on example.com
- Domain name value estimator
- What does a domain valuation cost, and when is it free?
- What range might this domain sell for?
- What does a domain valuation range mean?
- Is this expired domain worth what the estimate says?
- What if the valuation says there is no estimate?

## Install
```bash
npx skills add getrevised/skills --skill domain-valuation
```

- **Claude Code plugin** (all Revised skills plus the hosted MCP server): `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised`
- **Codex**: `npx skills add` lands it in `.agents/skills/`; add the MCP server with `codex mcp add revised --url https://getrevised.com/api/mcp`
- **Cursor, GitHub Copilot, Gemini CLI and other Agent Skills tools**: `npx skills add`, plus the MCP server (https://getrevised.com/docs/agent-setup)

**Requirements:** a Revised account (free to start: https://getrevised.com) and the Revised MCP server connected (`https://getrevised.com/api/mcp`, OAuth). A valuation is priced and asks first; a name with no figure and a failed call cost nothing.

## Use it
```text
How much is example.com worth? Give me the range
```

```text
Value example.org and tell me how much to trust the estimate
```

```text
Estimate example.net, it expired last month
```

## How it works
1. Check the MCP server and call `whoami`.
2. Call `estimate_value` without `confirm` to get the price, and show it.
3. After your yes, call again with `confirm: true`.
4. Report the range first, then the point estimate, and the expired-name caveat where it applies.
5. Stop with the range described as directional, not an appraisal.

## Related
- Free tool on the web: [Domain valuation](https://getrevised.com/tools/domain-valuation)
- Docs: [domain-valuation skill](https://getrevised.com/docs/skills/domain-valuation) and [Evaluating a domain](https://getrevised.com/docs/guides/evaluating-a-domain) and [MCP tools](https://getrevised.com/docs/mcp/tools)
- Related skills: [`domain-lookup`](../domain-lookup/), [`domain-history-check`](../domain-history-check/), [`domain-auctions`](../domain-auctions/)

## Links
- [getrevised.com](https://getrevised.com) · [Docs](https://getrevised.com/docs) · [Repo README](../../README.md) · [`SKILL.md`](./SKILL.md) · MIT licensed

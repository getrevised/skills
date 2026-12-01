# Domain lookup skill for Claude Code, Codex and Cursor

`domain-lookup` is an Agent Skills `SKILL.md` from Revised (https://getrevised.com): it looks up any domain by name through the Revised MCP server in Claude Code, Codex, Cursor and other agents, and reports what Revised holds: registration and expiry, links, traffic rank, Agent Citability, archive history and a value range. It does not return owner or contact details, and it says so when Revised holds nothing.

## What it does
- Looks up any registrable name, listed in the directory or not, with `lookup_domain`.
- Reports registration facts from a live registry and DNS check: availability, registrar, registered and expiry dates, days until expiry.
- Reports backlinks and referring domains from `totals`, with a sample of linking sites.
- Reports the Chrome top-1M traffic band, and says "not held" for a name that was never on the list.
- Reports Agent Citability (score, label, basis), archive capture years, detected technology and a stored value range.
- Includes email reputation with every lookup.
- Reads `coverage` first and offers a priced live fill only after you see the estimate and say yes.
- Reads one directory listing with `get_domain`.

## Questions it answers
- Do a domain lookup on example.com
- Look up a domain's backlinks and traffic
- When does this domain expire?
- Who is the registrar for this domain?
- Show domain info for example.com
- What is the Agent Citability of this domain?
- What does Revised know about this domain?
- Which sections are missing and can you fill them?

## Install
```bash
npx skills add getrevised/skills --skill domain-lookup
```

- **Claude Code plugin** (all Revised skills plus the hosted MCP server): `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised`
- **Codex**: `npx skills add` lands it in `.agents/skills/`; add the MCP server with `codex mcp add revised --url https://getrevised.com/api/mcp`
- **Cursor, GitHub Copilot, Gemini CLI and other Agent Skills tools**: `npx skills add`, plus the MCP server (https://getrevised.com/docs/agent-setup)

**Requirements:** a Revised account (free to start: https://getrevised.com) and the Revised MCP server connected (`https://getrevised.com/api/mcp`, OAuth). A lookup spends credits automatically, once per name per 24 hours, and the skill tells you first. A live fill asks first.

## Use it
```text
Look up example.com and tell me when it expires and who the registrar is
```

```text
Look up example.org: backlinks, referring domains and the traffic band
```

```text
What is the Agent Citability of example.com, and what is it based on?
```

## How it works
1. Check the MCP server and call `whoami`.
2. Tell you a lookup spends credits, then call `lookup_domain`.
3. Read `coverage`, then each section with its `as_of` date; `not_held` is reported as "we hold nothing", never zero.
4. If most sections are missing, show the live-fill estimate and fill only after your yes, polling with the handles.
5. Stop with what is held, what is not, and the dates.

## Related
- Free tool on the web: [Backlink checker](https://getrevised.com/tools/backlink-checker), [Website traffic checker](https://getrevised.com/tools/website-traffic-checker) and [Agent Citability checker](https://getrevised.com/tools/agent-citability-checker)
- Docs: [domain-lookup skill](https://getrevised.com/docs/skills/domain-lookup) and [Lookup API](https://getrevised.com/docs/api/lookup) and [MCP tools](https://getrevised.com/docs/mcp/tools)
- Related skills: [`domain-history-check`](../domain-history-check/), [`domain-valuation`](../domain-valuation/), [`domain-auctions`](../domain-auctions/), [`expired-domain-finder`](../expired-domain-finder/)

## Links
- [getrevised.com](https://getrevised.com) · [Docs](https://getrevised.com/docs) · [Repo README](../../README.md) · [`SKILL.md`](./SKILL.md) · MIT licensed

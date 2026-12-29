# Expired domain finder skill for Claude Code, Codex and Cursor

`expired-domain-finder` is an Agent Skills `SKILL.md` from Revised (https://getrevised.com): it finds expired domains that fit your own site through the Revised MCP server in Claude Code, Codex, Cursor and other agents, vets each one, and plans registration and redirects. It does not sell domains, and it cannot say whether a name will rank or bring traffic.

## What it does

- Reads your site first and writes a brief: topic, audience, language, geography and the pages a redirect could point at.
- Maps your topic onto Revised category codes from `list_categories` and searches the directory with `search_domains` by category, TLD, links, age and Agent Citability.
- Reaches names outside the directory with `search_pool` on a paid plan, and warns that pool rows carry no score or curation.
- Vets each survivor against your site: topical match, the `check_spam_history` screen, linking sites, red flags, freshness and, if price matters, an `estimate_value` range.
- Holds the names you are deciding on with `hold_domain`, and says plainly that a hold does not register anything.
- Plans registration at Cloudflare, Vercel or Porkbun and registers only after you confirm name, term, total price and auto-renew.
- Builds a 301 and 410 redirect map from the old site's real URLs, and refuses blanket homepage redirects.
- Refuses plans that match expired domain abuse, and never promises ranking, traffic or penalty immunity.

## Questions it answers

- Find expired domains for my site
- Is there an expired domain finder that checks backlinks?
- Find expired domains with backlinks from real sites
- Which expired domains fit my niche?
- Give me a list of expired domains in one category
- How do I vet an expired domain before I register it?
- Can an agent hold an expired domain while I decide?
- How do I redirect an expired domain without it looking like spam?

## Install

```bash
npx skills add getrevised/skills --skill expired-domain-finder
```

- **Claude Code plugin** (all Revised skills plus the hosted MCP server): `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised`
- **Codex**: `npx skills add` lands it in `.agents/skills/`; add the MCP server with `codex mcp add revised --url https://getrevised.com/api/mcp`
- **Cursor, GitHub Copilot, Gemini CLI and other Agent Skills tools**: `npx skills add`, plus the MCP server (https://getrevised.com/docs/agent-setup)

**Requirements:** a Revised account (free to start: https://getrevised.com) and the Revised MCP server connected (`https://getrevised.com/api/mcp`, OAuth). Lookups spend credits; priced checks ask first. Searching is free.

## Use it

```text
Find expired domains for my site at https://example.com, and shortlist the three best fits
```

```text
Search Revised for expired .com domains with at least one recognisable linking site in a category you read off list_categories, and vet the top two
```

```text
Plan the redirects for an old domain I just registered, using the old URLs in Revised history and the pages on https://example.org
```

## How it works

1. Reads your site and shows you the brief before searching widely.
2. Calls `list_categories`, then `search_domains` with structural filters, and reads `total` as well as `count`.
3. Takes `get_domain` on the survivors and vets each against your site, asking before every confirm-gated check.
4. Holds the names you want, then plans registration and redirects with confirm gates.
5. Stops with a short list, risks and unknowns stated, or with every candidate rejected.

## Related

- Free tools on the web: [expired domains](https://getrevised.com/app/expired) and [expired domain checker](https://getrevised.com/tools/expired-domain-checker)
- Docs: [expired-domain-finder skill](https://getrevised.com/docs/skills/expired-domain-finder), [finding domains](https://getrevised.com/docs/guides/finding-domains) and [holds](https://getrevised.com/docs/guides/holds)
- Related skills: [`domain-due-diligence`](../domain-due-diligence/), [`register-domain`](../register-domain/), [`domain-redirect-map`](../domain-redirect-map/), [`domain-auctions`](../domain-auctions/)

## Links

- [getrevised.com](https://getrevised.com) · [Docs](https://getrevised.com/docs) · [Repo README](../../README.md) · [`SKILL.md`](./SKILL.md) · MIT licensed

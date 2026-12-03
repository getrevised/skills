# Domain redirect map skill: 301 redirects from an old domain in Claude Code, Codex and Cursor

`domain-redirect-map` is an Agent Skills `SKILL.md` from Revised (https://getrevised.com): it builds a redirect map for an expired or old domain from the Revised MCP server and the records you hold, maps each URL to a relevant page with a 301 or returns 410, and writes the snippet for your host in Claude Code, Codex, Cursor and other agents. It cannot say whether redirects will pass ranking value, and it never claims they will.

## What it does

- Lists the old site's real URLs from the backlinks deep check and your own records, keeping content pages and dropping assets, feeds and tracking URLs.
- Reads who links to the domain with `lookup_domain`, and offers a priced `run_deep_check` backlinks section to see which old URLs the links hit.
- Maps each URL to the closest genuinely relevant page on your site with a 301, and uses 410 where nothing relevant exists.
- Refuses blanket redirects to the homepage, chains, loops and wildcard targets.
- Says the domain is not a topical fit when few old URLs have an honest counterpart.
- Writes `redirects.csv` with `source,target,status,reason` and shows the counts before anything is deployed.
- Gives snippets for Cloudflare Bulk Redirects, a Worker, `vercel.json`, Netlify `_redirects` and nginx.
- Verifies a sample with `curl -sI` and keeps the redirect plan under the expired-domain-abuse guardrail.

## Questions it answers

- How do I redirect an expired domain?
- How do I set up 301 redirects from an old domain?
- Can you make a redirect map for old URLs?
- What should I do with an expired domain's backlinks?
- Should old URLs return 301 or 410?
- Is redirecting everything to the homepage a bad idea?
- How do I redirect an old domain on Cloudflare, Vercel or nginx?

## Install

```bash
npx skills add getrevised/skills --skill domain-redirect-map
```

- **Claude Code plugin** (all Revised skills plus the hosted MCP server): `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised`
- **Codex**: `npx skills add` lands it in `.agents/skills/`; add the MCP server with `codex mcp add revised --url https://getrevised.com/api/mcp`
- **Cursor, GitHub Copilot, Gemini CLI and other Agent Skills tools**: `npx skills add`, plus the MCP server (https://getrevised.com/docs/agent-setup)

**Requirements:** a Revised account (free to start: https://getrevised.com) and the Revised MCP server connected (`https://getrevised.com/api/mcp`, OAuth). A lookup is one price (a repeat within 24 hours is not charged again, a refresh is); priced checks ask first.

## Use it

```text
Build a redirect map from old-example.com to the pages on https://example.org and write redirects.csv
```

```text
Which old URLs on example.com had inbound links, and what should each redirect to?
```

```text
Write the Cloudflare Worker for this redirects.csv and tell me how to check it
```

## How it works

1. Takes the old domain and your page inventory from `sitemap.xml`.
2. Reads `record.links` from `lookup_domain` and, with your yes to the price, the backlinks deep check.
3. Lists old URLs from the deep check and your records and maps each to a 301, a 410 or an omission.
4. Shows the whole map with counts and waits for your approval.
5. Writes the snippet for your host and gives the `curl -sI` checks to run after deploy.

## Related

- Free tool on the web: [backlink checker](https://getrevised.com/tools/backlink-checker)
- Docs: [domain-redirect-map skill](https://getrevised.com/docs/skills/domain-redirect-map) and [lookup API](https://getrevised.com/docs/api/lookup)
- Related skills: [`register-domain`](../register-domain/), [`expired-domain-finder`](../expired-domain-finder/), [`backlink-check`](../backlink-check/)

## Links

- [getrevised.com](https://getrevised.com) · [Docs](https://getrevised.com/docs) · [Repo README](../../README.md) · [`SKILL.md`](./SKILL.md) · MIT licensed

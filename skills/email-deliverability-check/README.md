# Email deliverability check skill for Claude Code, Codex and Cursor

`email-deliverability-check` is an Agent Skills `SKILL.md` from Revised (https://getrevised.com): it checks a domain against spam blocklists and reads its MX, SPF, DMARC, DKIM, MTA-STS and BIMI records through the Revised MCP server in Claude Code, Codex, Cursor and other coding agents, then writes the DNS records to fix them. It cannot judge message content or inbox placement.

## What it does

- Runs `check_email_reputation` for one domain and reads blocklist results per list and target.
- Always says which lists were queried, and never reports an errored or unavailable list as clean.
- Reads email health findings for MX, SPF, DMARC, DKIM, MTA-STS and BIMI.
- Separates a listed domain, a listed mail server and a broken record, since each needs a different fix.
- Writes DNS records in standard RFC syntax, with provider values taken from the provider's own docs.
- Changes DNS only after you agree to each record.
- Explains how to handle a blocklist listing without promising a removal.
- Says up front what it cannot see: message content and inbox placement.

## Questions it answers

- Email blacklist check for my domain
- Domain blacklist check
- Email deliverability check
- Is my domain on a spam blocklist?
- Check SPF, DMARC and DKIM for example.com
- Why is my email going to spam?
- What DMARC record should I publish?
- Is my MX record set up correctly?

## Install

```bash
npx skills add getrevised/skills --skill email-deliverability-check
```

- **Claude Code plugin** (all Revised skills plus the hosted MCP server): `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised`
- **Codex**: `npx skills add` lands it in `.agents/skills/`; add the MCP server with `codex mcp add revised --url https://getrevised.com/api/mcp`
- **Cursor, GitHub Copilot, Gemini CLI and other Agent Skills tools**: `npx skills add`, plus the MCP server (https://getrevised.com/docs/agent-setup)

**Requirements:** a Revised account (free to start: https://getrevised.com) and the Revised MCP server connected (`https://getrevised.com/api/mcp`, OAuth). The check spends credits for a complete report; a partial report is free.

## Use it

```text
Check example.com on spam blocklists and tell me what is wrong with its email records
```

```text
Write the DMARC record for example.com, starting in monitoring mode
```

```text
My domain example.org was listed on a blocklist. What do I fix first?
```

## How it works

1. Call `check_email_reputation` for the domain (or read `email_reputation` from a lookup).
2. Read `report`: status, `lists_checked`, per-list results, errored lists and `health` findings.
3. Sort each finding by cause: listed domain, listed server or broken record.
4. Write the DNS records in standard syntax and publish them only after you agree.
5. Verify with `dig`, then re-check.

## Related

- Free tool on the web: [Blacklist checker](https://getrevised.com/tools/blacklist-checker)
- Docs: [email-deliverability-check skill](https://getrevised.com/docs/skills/email-deliverability-check) and [Email reputation API](https://getrevised.com/docs/api/email-reputation) and [MCP tools](https://getrevised.com/docs/mcp/tools)
- Related skills: [`domain-lookup`](../domain-lookup/)
[`domain-monitor`](../domain-monitor/)
[`domain-due-diligence`](../domain-due-diligence/)

## Links

- [getrevised.com](https://getrevised.com) · [Docs](https://getrevised.com/docs) · [Repo README](../../README.md) · [`SKILL.md`](./SKILL.md) · MIT licensed

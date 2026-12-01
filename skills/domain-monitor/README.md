# Domain monitoring skill for Claude Code, Codex and Cursor

`domain-monitor` is an Agent Skills `SKILL.md` from Revised (https://getrevised.com): it adds your own domains to a private watch list through the Revised MCP server in Claude Code, Codex, Cursor and other coding agents, reads what changed, and sets email digests, alert rules and signed webhooks. It reports stored data from scheduled re-checks; reading the list starts no live check.

## What it does

- Adds names or a whole portfolio to a private list, with an optional label.
- Reads each name's monitor status, last and next check, and stored summary.
- Shows the email reputation state of each name: blocklists and mx, spf and dmarc results.
- Reads the change log for expiry, registration status, blocklist listings, email records and referring domains.
- Sets the digest cadence and per-account, per-label or per-domain alert rules, after asking before any email opt-in.
- Creates a signed webhook, tests it and reads the delivery log.
- Includes a receiver example that verifies the signature and de-duplicates events.
- Removes names only after you confirm.

## Questions it answers

- Monitor my domains
- Set up domain expiry alerts
- Alert me when my domain changes
- Send a webhook when my domain changes
- What changed on my domains since last week?
- Tell me if my domain gets blocklisted
- Label my domains and alert on one group

## Install

```bash
npx skills add getrevised/skills --skill domain-monitor
```

- **Claude Code plugin** (all Revised skills plus the hosted MCP server): `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised`
- **Codex**: `npx skills add` lands it in `.agents/skills/`; add the MCP server with `codex mcp add revised --url https://getrevised.com/api/mcp`
- **Cursor, GitHub Copilot, Gemini CLI and other Agent Skills tools**: `npx skills add`, plus the MCP server (https://getrevised.com/docs/agent-setup)

**Requirements:** a Revised account (free to start: https://getrevised.com) and the Revised MCP server connected (`https://getrevised.com/api/mcp`, OAuth). Every tool in this skill is free of credits; the plan sets the name and webhook limits.

## Use it

```text
Add example.com and example.org to my monitored domains with the label portfolio
```

```text
What changed on my monitored domains since 2026-11-01?
```

```text
Set a weekly digest and an instant alert when a domain lands on a blocklist
```

## How it works

1. Add the names with `add_my_domains` and read each `accepted`, `duplicate` or `invalid`.
2. Read the list and each name's `monitor` status.
3. Read the change log with `list_my_domain_changes`; a baseline is not a change.
4. Set the digest and alert rules, asking before any email opt-in.
5. Add a signed webhook, store the secret once, test it and check the deliveries.

## Related

- Free tool on the web: [My domains API](https://getrevised.com/docs/api/my-domains)
- Docs: [domain-monitor skill](https://getrevised.com/docs/skills/domain-monitor) and [My domains API](https://getrevised.com/docs/api/my-domains) and [MCP tools](https://getrevised.com/docs/mcp/tools)
- Related skills: [`domain-lookup`](../domain-lookup/)
[`email-deliverability-check`](../email-deliverability-check/)
[`domain-valuation`](../domain-valuation/)

## Links

- [getrevised.com](https://getrevised.com) · [Docs](https://getrevised.com/docs) · [Repo README](../../README.md) · [`SKILL.md`](./SKILL.md) · MIT licensed

# Register a domain from Claude Code, Codex and Cursor: an AI agent registration skill

`register-domain` is an Agent Skills `SKILL.md` from Revised (https://getrevised.com): it checks that a name is free with the Revised MCP server, compares Cloudflare Registrar, Vercel and Porkbun, and registers the name through the registrar's own agent tools in Claude Code, Codex, Cursor and other agents. It never buys without your confirmation, and it cannot tell you whether a name is a good buy.

## What it does

- Checks availability with `check_availability`, which asks the registry; `unknown` is never treated as available.
- Compares Cloudflare Registrar, Vercel and Porkbun by how an agent drives them and when each fits.
- Warns that country-code TLDs vary by registrar and can carry eligibility rules.
- Gets a live quote from the registrar, and says plainly when a price is above the standard rate.
- Asks you to confirm the exact name, term, total price with currency and auto-renew setting in one message before any charge.
- Never handles card numbers, registrar passwords or API secrets, and never drives a checkout page.
- Sets up DNS and HTTPS after registration, and releases a Revised hold with `outcome: "registered"`.
- Flags expired domain abuse before it helps register a name.

## Questions it answers

- How do I register a domain from Claude Code?
- Can an AI agent buy a domain for me?
- Is this domain available?
- How do I register a domain on Cloudflare with an agent?
- Which registrar can an agent drive: Cloudflare, Vercel or Porkbun?
- What should I confirm before an agent registers a domain?
- How do I point a new domain at my site after registering?

## Install

```bash
npx skills add getrevised/skills --skill register-domain
```

- **Claude Code plugin** (all Revised skills plus the hosted MCP server): `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised`
- **Codex**: `npx skills add` lands it in `.agents/skills/`; add the MCP server with `codex mcp add revised --url https://getrevised.com/api/mcp`
- **Cursor, GitHub Copilot, Gemini CLI and other Agent Skills tools**: `npx skills add`, plus the MCP server (https://getrevised.com/docs/agent-setup)

**Requirements:** a Revised account (free to start: https://getrevised.com) and the Revised MCP server connected (`https://getrevised.com/api/mcp`, OAuth). Availability checks spend credits per answered name; the registrar charges separately.

## Use it

```text
Is example.com available? Check it with Revised and show me what each registrar would need
```

```text
Register example.org on Cloudflare for me, but ask me to confirm the name, term, price and auto-renew first
```

```text
I registered example.com. Set up DNS and release my Revised hold as registered
```

## How it works

1. Fixes the name and checks `check_availability` for the registry's answer.
2. Helps you choose a registrar and gets its live quote through its own MCP server, CLI or API.
3. Asks for one confirmation covering name, term, price, auto-renew and account.
4. Runs the purchase only after your yes, then verifies it with the registrar's read call.
5. Sets DNS and HTTPS, releases a hold if one was active, and offers `add_my_domains`.

## Related

- Free tool on the web: [expired domain checker](https://getrevised.com/tools/expired-domain-checker)
- Docs: [register-domain skill](https://getrevised.com/docs/skills/register-domain) and [availability API](https://getrevised.com/docs/api/availability)
- Related skills: [`expired-domain-finder`](../expired-domain-finder/), [`domain-due-diligence`](../domain-due-diligence/), [`domain-redirect-map`](../domain-redirect-map/), [`domain-monitor`](../domain-monitor/)

## Links

- [getrevised.com](https://getrevised.com) · [Docs](https://getrevised.com/docs) · [Repo README](../../README.md) · [`SKILL.md`](./SKILL.md) · MIT licensed

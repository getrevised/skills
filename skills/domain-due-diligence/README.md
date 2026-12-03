# Domain due diligence skill: check a domain before buying, in Claude Code, Codex and Cursor

`domain-due-diligence` is an Agent Skills `SKILL.md` from Revised (https://getrevised.com): it checks one domain before you buy it, running a lookup, the spam-history screen, the value range and the email reputation through the Revised MCP server in Claude Code, Codex, Cursor and other agents, and ending in a buy, buy with caveats or walk-away list with reasons. It cannot clear a trademark, predict rankings or call a name safe.

## What it does

- Runs `lookup_domain` and reads each record section as held or not held, never as zero.
- Runs the `check_spam_history` screen, reads the whole verdict, timeline and caveats, and never reads `no_history` as clean.
- Applies a vetting checklist: topical match to your site, red flags, linker quality and reject rules.
- Reads email reputation from the lookup and re-checks with `check_email_reputation` only when needed, so you are not charged twice.
- Gets a value range with `estimate_value` and leads with the range, never an appraisal.
- Offers an optional paid `run_deep_check` for referring domains, backlinks and anchors, with the price first.
- Gives manual trademark guidance and flags brand risk without clearing it.
- Ends with buy, buy with caveats and walk-away lists, and says what it could not verify.

## Questions it answers

- Should I buy this domain?
- How do I check a domain before buying it?
- Is this expired domain safe to buy?
- What are the red flags when buying a used domain?
- Was this domain ever used for spam or adult content?
- Are this domain's backlinks real?
- Is this domain on an email blocklist?

## Install

```bash
npx skills add getrevised/skills --skill domain-due-diligence
```

- **Claude Code plugin** (all Revised skills plus the hosted MCP server): `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised`
- **Codex**: `npx skills add` lands it in `.agents/skills/`; add the MCP server with `codex mcp add revised --url https://getrevised.com/api/mcp`
- **Cursor, GitHub Copilot, Gemini CLI and other Agent Skills tools**: `npx skills add`, plus the MCP server (https://getrevised.com/docs/agent-setup)

**Requirements:** a Revised account (free to start: https://getrevised.com) and the Revised MCP server connected (`https://getrevised.com/api/mcp`, OAuth). A lookup is one price (a repeat within 24 hours is not charged again, a refresh is); priced checks ask first.

## Use it

```text
Run due diligence on example.com before I buy it for my site at https://example.org
```

```text
Is example.net safe to buy? Show me the checks you ran and what you could not verify
```

```text
Give me a buy, buy with caveats and walk-away list for these three names
```

## How it works

1. Takes the name, your plan for it and your site, and shows the order of checks with which ones spend credits.
2. Looks up the name and reads each section as held or not held.
3. Screens its history, reads the years of history and applies the reject rules.
4. Reads linkers, email reputation and a value range, asking before each confirm-gated call.
5. Writes the verdict lists with reasons and unknowns.

## Related

- Free tool on the web: [spam history checker](https://getrevised.com/tools/spam-history-checker)
- Docs: [domain-due-diligence skill](https://getrevised.com/docs/skills/domain-due-diligence) and [evaluating a domain](https://getrevised.com/docs/guides/evaluating-a-domain)
- Related skills: [`domain-history-check`](../domain-history-check/), [`domain-valuation`](../domain-valuation/), [`backlink-check`](../backlink-check/), [`email-deliverability-check`](../email-deliverability-check/)

## Links

- [getrevised.com](https://getrevised.com) · [Docs](https://getrevised.com/docs) · [Repo README](../../README.md) · [`SKILL.md`](./SKILL.md) · MIT licensed

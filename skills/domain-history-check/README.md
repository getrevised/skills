# Domain history check skill for Claude Code, Codex and Cursor

`domain-history-check` is an Agent Skills `SKILL.md` from Revised (https://getrevised.com): it checks what a domain used to be, year by year, and whether its past includes spam, using Revised history through the Revised MCP server in Claude Code, Codex, Cursor and other agents. It is a screen built from Revised history, not proof, and it never calls a name clean or safe.

## What it does
- Runs `check_spam_history` only after showing the price and getting your yes.
- Returns a verdict (`clean`, `content_changed_hands`, `spam_history`, `restricted_history`, `no_history` or `inconclusive`) with reasons by year.
- Reports coverage: which years have history and how many pages were sampled.
- Reads the year-by-year timeline, the topics and the changes between years, and opens the page for the years that matter.
- Passes on every caveat, and treats thin history as thin evidence.
- Treats `no_history` and `inconclusive` as not enough to say, never as clean.
- Polls `get_spam_history_check` when a check takes longer than the call waits.
- Notes that a failed check is refunded.

## Questions it answers
- Was this domain used for spam?
- Check domain history before buying
- Run a domain history check on example.com
- What did this domain look like in the past?
- Did this domain change hands?
- What did this domain host over the years?
- Is a short history a problem?
- Which years of this domain's history matter?

## Install
```bash
npx skills add getrevised/skills --skill domain-history-check
```

- **Claude Code plugin** (all Revised skills plus the hosted MCP server): `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised`
- **Codex**: `npx skills add` lands it in `.agents/skills/`; add the MCP server with `codex mcp add revised --url https://getrevised.com/api/mcp`
- **Cursor, GitHub Copilot, Gemini CLI and other Agent Skills tools**: `npx skills add`, plus the MCP server (https://getrevised.com/docs/agent-setup)

**Requirements:** a Revised account (free to start: https://getrevised.com) and the Revised MCP server connected (`https://getrevised.com/api/mcp`, OAuth). The history check is priced and asks first; a failed check is refunded. A lookup for first and last crawl dates is one price and spends credits automatically (a repeat within 24 hours is not charged again).

## Use it
```text
Check the history of example.com before I buy it: was it ever spam?
```

```text
Run a domain history check on example.org and show me the years that changed
```

```text
Which years of example.net have history, and is the evidence thin?
```

## How it works
1. Check the MCP server and call `whoami`.
2. Call `check_spam_history` without `confirm` to get the price, and show it.
3. After your yes, call again with `confirm: true`, and poll `get_spam_history_check` if it returns an id.
4. Read the verdict, reasons, coverage, timeline and caveats, and open the pages for the key years.
5. Stop with the verdict, its caveats and what the screen cannot see.

## Related
- Free tool on the web: [Spam history checker](https://getrevised.com/tools/spam-history-checker)
- Docs: [domain-history-check skill](https://getrevised.com/docs/skills/domain-history-check) and [Checks on any domain](https://getrevised.com/docs/guides/checks-on-any-domain) and [MCP tools](https://getrevised.com/docs/mcp/tools)
- Related skills: [`domain-lookup`](../domain-lookup/), [`domain-valuation`](../domain-valuation/), [`expired-domain-finder`](../expired-domain-finder/)

## Links
- [getrevised.com](https://getrevised.com) · [Docs](https://getrevised.com/docs) · [Repo README](../../README.md) · [`SKILL.md`](./SKILL.md) · MIT licensed

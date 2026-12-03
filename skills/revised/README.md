# Revised skill: connect Claude Code, Codex and Cursor to domain intelligence

`revised` is the core Agent Skills `SKILL.md` from Revised (https://getrevised.com): it teaches Claude Code, Codex, Cursor and other coding agents to connect the Revised MCP server, read credits and plan, and pick the right tool for a domain question. Revised is domain intelligence for the AI age: look up any domain, search expired domains, check spam history and value a name. This skill does not sell or register domains and does not judge whether a name is a good buy.

## What it does

- Connects the Revised MCP server in Claude Code, Codex, Cursor, VS Code or over the REST API, and explains the OAuth sign-in.
- Calls `whoami` once to read the plan, the credit balance, what each feature costs for this account and the latest skill version.
- Explains which tools spend credits automatically, which ask for a yes first, and which are free.
- Keeps a "Choosing a tool" table for every Revised tool, so the agent picks `lookup_domain`, `search_domains`, `check_spam_history` or `estimate_value` for the right question.
- Looks up one name in short form: one lookup, one price, missing data fetched within it.
- Offers feedback and support: `send_feedback` and `contact_support`, only after you agree to the text.
- Carries the expired-domain-abuse guardrail and the rules on nulls and republishing open-tier names.
- Lists the companion skills and offers the install command when a request matches one.

## Questions it answers

- How do I connect Revised to Claude Code?
- What does a Revised lookup cost?
- Which Revised tool do I use to find expired domains?
- How do I see my Revised credit balance and plan?
- Does a Revised lookup tell me if a domain is listed in the directory?
- How do I use the Revised MCP server in Codex or Cursor?
- How do I update the Revised skill?
- How do I send feedback to Revised from my agent?

## Install

```bash
npx skills add getrevised/skills --skill revised
```

- **Claude Code plugin** (all Revised skills plus the hosted MCP server): `/plugin marketplace add getrevised/skills` then `/plugin install revised@revised`
- **Codex**: `npx skills add` lands it in `.agents/skills/`; add the MCP server with `codex mcp add revised --url https://getrevised.com/api/mcp`
- **Cursor, GitHub Copilot, Gemini CLI and other Agent Skills tools**: `npx skills add`, plus the MCP server (https://getrevised.com/docs/agent-setup)

**Requirements:** a Revised account (free to start: https://getrevised.com) and the Revised MCP server connected (`https://getrevised.com/api/mcp`, OAuth). Lookups spend credits; priced checks ask first.

## Use it

```text
Connect Revised to Claude Code and tell me my plan and credit balance
```

```text
Which Revised tool should I use to check whether example.com was ever used for spam?
```

```text
Look up example.com with Revised and tell me what is held and what is not
```

## How it works

1. Checks whether the Revised tools are in the tool list and, if not, gives the connect command for your client.
2. Calls `whoami` and reports the plan, balance and which tools cost credits, then compares its version with `skill.latest_version`.
3. Matches your question to a tool using the "Choosing a tool" table and says before any call that spends credits.
4. Runs confirm-gated tools without `confirm` first, shows the price and calls again only after your yes.
5. Offers the matching companion skill, with its install command, when the job is bigger than the short form.

## Related

- Free tool on the web: [Revised tools](https://getrevised.com/tools)
- Docs: [revised skill](https://getrevised.com/docs/skills/revised), [agent setup](https://getrevised.com/docs/agent-setup) and [MCP tools](https://getrevised.com/docs/mcp/tools)
- Related skills: [`expired-domain-finder`](../expired-domain-finder/), [`domain-lookup`](../domain-lookup/), [`domain-due-diligence`](../domain-due-diligence/), [`domain-monitor`](../domain-monitor/)

## Links

- [getrevised.com](https://getrevised.com) · [Docs](https://getrevised.com/docs) · [Repo README](../../README.md) · [`SKILL.md`](./SKILL.md) · MIT licensed

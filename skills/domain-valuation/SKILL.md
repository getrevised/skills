---
name: domain-valuation
description: "Estimate what a domain name might sell for through the Revised MCP server in Claude Code, Codex, Cursor and other agents. It returns a low to high range and a model point estimate, always presented as a range, not a price, and never as an appraisal or an offer. A name with too little signal returns no figure and costs nothing. Use when asked \"how much is my domain worth\", \"domain valuation\", \"domain name value estimator\" or \"free domain valuation\"."
license: MIT
compatibility: Requires the Revised MCP server (https://getrevised.com/api/mcp) connected, or a Revised API key for the REST API
metadata:
  author: revised
  version: "0.1.2"
---

# Domain valuation

Estimate what a domain name might sell for. The answer is a range, not a price: a low to high band from a model trained on aftermarket sales. It is directional. It is not an appraisal, an offer or a promise that anyone will pay it, and it cannot see a name's brand fit or a buyer's budget.

## Before the first call

This skill drives the Revised MCP server. If tools such as `whoami` and `lookup_domain` are not in your tool list, connect it first:

- Claude Code: `claude mcp add --transport http revised https://getrevised.com/api/mcp`, then `/mcp`, pick `revised`, Authenticate.
- Codex: `codex mcp add revised --url https://getrevised.com/api/mcp && codex mcp login revised`.
- Other clients: https://getrevised.com/docs/agent-setup. Scripts and CI can use the REST API with a key: https://getrevised.com/docs/api/introduction.

Sign-in is OAuth in the browser; there is no key to paste. Then call `whoami` once: it returns the plan, the credit balance and what each feature costs for this account. `whoami` reports the latest version of the core `revised` skill only (`skill.latest_version`), not of this one, so do not compare this skill against it. If the person asks whether their skills are current, suggest `npx skills update`. Use only the tools the server lists.

**Credits.** Read every price from `whoami` or the tool's own reply; never type one from memory. Plans: https://getrevised.com/pricing.

- **Confirm-gated:** `estimate_value`. Call without `confirm`, show the returned price, call again with `confirm: true` only after a yes in this conversation. A name with too little signal returns no figure and costs nothing, and so does a failed call.
- **Free:** the confirmation step itself. On `INSUFFICIENT_CREDITS` (nothing spent) or `low_balance: true`, give the person the reply's `action_url` verbatim.

## The job

1. **Name.** Take one domain such as `example.com`. `https://` and `www.` are stripped and a subdomain is reduced to its registrable name. An IP address, path, port or query is refused with `INVALID_ARGUMENT`.
2. **Ask first.** Call `estimate_value` with `domain` and no `confirm`. It spends nothing and answers `status: "confirmation_required"` with the price. Show it and wait for a yes.
3. **Run it.** Call again with `confirm: true`. Optionally add `idempotency_key` (8 to 120 characters: letters, digits and `. _ : -`) so a retry after a timeout is charged once. The call takes 4 to 8 seconds; allow for that before treating it as failed.
4. **Read the reply.** `low_usd` (10th percentile), `estimate_usd` (the aftermarket point estimate), `high_usd` (90th percentile), `low_confidence`, `model_version` and `note`, in whole US dollars.
   - If `low_confidence` is true the range is too wide: give `low_usd` as a rough floor and do not quote `estimate_usd` as the value.
   - **Lead with the range**: "a range, not a price", low to high, then the point estimate as a secondary figure.
   - If the name has dropped or expired, say that `estimate_usd` runs high for those names, which usually sell near `low_usd`.
   - If `junk: true` with null figures: there is no estimate for this name. Say that. It is not worth zero; we hold no figure. Nothing was charged.
5. **Say what it is.** A directional estimate from a model, `model_version` as given. It reads only the name typed: it does not say whether the name is listed anywhere, available or for sale.
6. **Several names.** Value only the few that matter: each call is a model run with its own per-minute limit.

## Free context, no extra charge

If the person already ran a lookup, its `valuation` section holds a stored `low_usd` and `high_usd`. An auction row also carries `value_low_usd` and `value_high_usd`. Both are ranges and both may be null. Quote them as ranges with their source. For more depth on a lookup, `domain-lookup`.

## Errors

- `RATE_LIMITED`: wait `retry_after_seconds`.
- `VALUATION_UNAVAILABLE`: the model did not answer. Retry once, later.
- `INSUFFICIENT_CREDITS`: nothing was spent. Give the person `action_url`, and `upgrade_url` and `topup_url` if present, verbatim.

## Rules

- Never type a price or credit amount. Read it from the reply.
- Never present the figure as an appraisal, a listing price, an offer to buy or sell, or what the name is "worth". Say "estimated range".
- Never give the point estimate without the range beside it.
- A null figure means we hold nothing, never zero.
- Do not say a name is a good or bad buy on a valuation alone.
- Only `open`-tier names may be repeated publicly. The estimate is for the person's own use.

## Stop condition

Stop when the person has the low to high range, the point estimate marked as a secondary figure, the note about expired names where it applies, and a plain statement that it is directional. Do not negotiate or set an asking price.

## Hand off

History before buying: `domain-history-check`. Everything held on the name: `domain-lookup`. Auctions with value ranges: `domain-auctions`.

---
name: domain-monitor
description: "Monitor your own domains through the Revised MCP server in Claude Code, Codex, Cursor and other coding agents: add names to a private list, read what changed (expiry, registration status, blocklist listings, email records, referring domains), and set email digests, alert rules and signed webhooks. It reports stored data on a schedule and starts no live check by reading. Use when asked to \"monitor my domains\", \"set up domain expiry alerts\", \"alert me when my domain changes\" or \"send a webhook when my domain changes\"."
license: MIT
compatibility: Requires the Revised MCP server (https://getrevised.com/api/mcp) connected, or a Revised API key for the REST API
metadata:
  author: revised
  version: "0.1.0"
---

# Domain monitor

Keep a private list of the domains you own or follow, read the change log, and decide where alerts go: an email digest, instant email, or a signed webhook. Revised re-checks the names on a schedule and logs what moved. It reports what it holds, so a null is "not held yet", never zero.

## Before the first call

This skill drives the Revised MCP server. If tools such as `whoami` and `lookup_domain` are not in your tool list, connect it first:

- Claude Code: `claude mcp add --transport http revised https://getrevised.com/api/mcp`, then `/mcp`, pick `revised`, Authenticate.
- Codex: `codex mcp add revised --url https://getrevised.com/api/mcp && codex mcp login revised`.
- Other clients: https://getrevised.com/docs/agent-setup. Scripts and CI can use the REST API with a key: https://getrevised.com/docs/api/introduction.

Sign-in is OAuth in the browser; there is no key to paste. Then call `whoami` once: it returns the plan, the credit balance and what each feature costs for this account. If it also returns a `skills` list, find this skill's name there: when its `latest_version` is newer than this skill's `metadata.version`, tell the person to run `npx skills update`, then carry on. (`skill.latest_version` is the core `revised` skill's version; do not compare this skill against it.) Use only the tools the server lists.

**Credits.** Read every price from `whoami` or the tool's own reply; never type one from memory. Plans: https://getrevised.com/pricing.

**This skill spends no credits.** Every tool below is free. The plan sets how many names you may monitor, how many webhooks you get and which email cadences are open; read a refusal's message and relay it instead of guessing a limit. Monitoring is on the paid plans: on Free, `add_my_domains` is refused with `UPGRADE_REQUIRED` and there are no alert webhooks. Daily and instant alert emails are on Starter and Business.

## Set up monitoring

1. **Add the names.** `add_my_domains` with `domains` (1 to 2,000 names or URLs per call) and an optional `label` applied to every name in the call. Each answer is `accepted`, `duplicate` or `invalid` (with a reason). A name is reduced to its registrable domain (`shop.example.com` is stored as `example.com`). If the call would pass the plan's cap, nothing is added and the refusal is `RATE_LIMITED` with the cap: send fewer names or remove some. Adding starts the first live check.
2. **Read the list.** `list_my_domains` (`limit` up to 50, `offset`; `next_offset` is null on the last page). Each row has `id`, name, `label`, `note`, a `summary` of the latest stored values and `monitor`: `status` (`pending`, `tracked` or `failed`), `reason_text` when failed, `last_checked_at` and `next_check_at`. `email_reputation` carries `state` (`clean`, `listed` or `unchecked`), the `listed` blocklist names, `auth` for mx, spf and dmarc, and `checked_at`. `monitoring` on the page says when the scheduled re-check last ran and how many names are overdue. `get_my_domain` reads one row by `id`. A `failed` row is retried later: say the reason, do not loop.
3. **Label and annotate.** `update_my_domain` with `id` and `label` (up to 80 characters) or `note` (up to 1,000). An empty string or null clears it. Labels let one alert rule cover a group.
4. **Read what changed.** `list_my_domain_changes`, newest first. `since` takes an ISO date such as `2026-11-01`; `domain_id` picks one row; `material_only: true` keeps what a digest would list. An entry with `kind: "baseline"` is the first sighting of a name, not a change. Each real change has `changes` as `{field, from, to, material}`: valuation range, history verdict, citability band, referring domains, registration status, expiry date, availability, and expiry within 30 days. Reading the log starts no check.
5. **Choose the alerts.** `get_my_domain_alerts` first. Then `set_my_domain_alerts`:
   - `cadence`: `off`, `daily` or `weekly`. It is off until the person chooses. **Choosing a cadence opts them in to email: ask first.** Instant email needs the same opt-in, and the one-click unsubscribe in every email turns both off together.
   - `types`: a map of change type to true or false.
   - `rules`: each has a `scope` (`{type: "account"}`, `{type: "label", label}` or `{type: "domain", domain_id}`), a `type` (`referring_domains`, `expiry_soon`, `registration_status`, `history_verdict`, `citability_band`, `traffic_band`, `blocklist_listed`, `blocklist_delisted`, `email_auth_changed`, `dmarc_policy_weakened`), `email` (`off`, `digest`, `instant`), `webhook` (true or false), `enabled` and `params`. `expiry_soon` takes `days`; `referring_domains` takes `drop_pct`, `rise_pct` and `min_change`; `registration_status` takes `kinds` (`any`, `available`, `dropped`, `transferred`); `blocklist_listed` and `blocklist_delisted` take `lists`; `email_auth_changed` takes `auth_mode` (`broken` or `any`). The most specific rule wins: domain, then label, then account, then the built-in default. `remove: true` deletes a rule. `blocklist_listed` and `email_auth_changed` are on by default; `blocklist_delisted` and `dmarc_policy_weakened` are off until switched on.
6. **Add a webhook if the person wants one.** `get_my_domain_webhook` first. `set_my_domain_webhook` takes an https `url` with a public host name (no address, credentials, port or redirect); `add: true` makes another, `id` picks one, `enabled`, `rotate_secret` and `remove` change it. **The signing secret is returned only when it is made:** tell the person to store it now, and never write it to a file, a commit or a log. A webhook only receives an alert that matches a rule with `webhook` on. `test_my_domain_webhook` sends one signed `test` event (one attempt, no domain name). `list_my_domain_webhook_deliveries` shows `status` (`pending`, `sending`, `delivered`, `dead`), `attempts` and the last HTTP status; a row names its domain by `domain_id`. To verify signatures in the receiver, read `references/verify-webhook.md`.
7. **Remove names.** `remove_my_domains` with `ids`, `domains` or both. It is permanent and the label and note are not kept: list the names, get a yes, then call.

## Rules

- Names in the list are private to the account and appear only in that account's alerts.
- Ask before choosing a cadence, adding a webhook or removing names.
- Reading the list or the log never starts a live check. If the person wants fresh data on one name, that is `lookup_domain` with its own price and confirm step, and `domain-lookup` covers it.
- A null or missing value means Revised holds nothing, never zero. The list does not run the valuation or history checks, so those can stay null.
- Do not promise delivery of an alert at a given time: webhooks retry with backoff and can end `dead`; say so.
- Never put the webhook secret, or an API key, in a message you write to a file or a ticket.

## Stop condition

Stop when the names are on the list with each `monitor` status read back, the alert choices the person made are set and read back with `get_my_domain_alerts`, and any webhook has passed `test_my_domain_webhook` or the person has skipped it. Do not keep polling a `pending` row.

## Hand off

For a fresh full record of one name, `domain-lookup`. For email setup problems that an alert flags, `email-deliverability-check`. For what a name might be worth, `domain-valuation`.

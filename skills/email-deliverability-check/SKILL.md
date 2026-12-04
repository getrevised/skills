---
name: email-deliverability-check
description: "Check a domain's email reputation and setup through the Revised MCP server in Claude Code, Codex, Cursor and other coding agents: spam blocklist listings, then MX, SPF, DMARC, DKIM, MTA-STS and BIMI findings, with the DNS records to fix them. It cannot judge message content or inbox placement. Use when asked \"email blacklist check\", \"domain blacklist check\", \"email deliverability check\", \"is my domain on a spam blocklist\" or \"check SPF DMARC DKIM\"."
license: MIT
compatibility: Requires the Revised MCP server (https://getrevised.com/api/mcp) connected, or a Revised API key for the REST API
metadata:
  author: revised
  version: "0.1.1"
---

# Email deliverability check

Check which spam blocklists a domain and its mail servers appear on, and read its email records (MX, SPF, DMARC, DKIM, MTA-STS, BIMI). Then write the DNS records that fix what is broken. It cannot judge the content of any message, and it cannot say whether mail reaches an inbox or the spam folder: a clean report is not a delivery guarantee.

## Before the first call

This skill drives the Revised MCP server. If tools such as `whoami` and `lookup_domain` are not in your tool list, connect it first:

- Claude Code: `claude mcp add --transport http revised https://getrevised.com/api/mcp`, then `/mcp`, pick `revised`, Authenticate.
- Codex: `codex mcp add revised --url https://getrevised.com/api/mcp && codex mcp login revised`.
- Other clients: https://getrevised.com/docs/agent-setup. Scripts and CI can use the REST API with a key: https://getrevised.com/docs/api/introduction.

Sign-in is OAuth in the browser; there is no key to paste. Then call `whoami` once: it returns the plan, the credit balance and what each feature costs for this account. `whoami` reports the latest version of the core `revised` skill only (`skill.latest_version`), not of this one, so do not compare this skill against it. If the person asks whether their skills are current, suggest `npx skills update`. Use only the tools the server lists.

**Credits.** Read every price from `whoami` or the tool's own reply; never type one from memory. Plans: https://getrevised.com/pricing.

This skill's tools:

- **Automatic, no confirm step** (tell the person it costs credits before the FIRST call): `check_email_reputation`, only for a complete report, once per domain per 24 hours; a partial report and a failed check are free. `lookup_domain` also carries the same report in `email_reputation`, once per name per 24 hours, but it is the larger lookup: use it only when the person wants the whole record.
- **Free:** `whoami`, `get_credit_balance`. On `INSUFFICIENT_CREDITS` (nothing spent) or `low_balance: true`, give the person the reply's `action_url` verbatim.

## Check and fix

1. **Name the domain.** One registrable name such as `example.com`, the domain the mail is sent from. Tell the person the check costs credits, then call `check_email_reputation` with `domain`. If a `lookup_domain` for this name already ran, read its `email_reputation` instead: `status` is `ok` (with `report` and `listed`, the lists flagging the domain itself), `pending` (call `lookup_domain` again with `poll` set to the handle) or `failed`.
2. **Read `report`.**
   - `status`: `ok` or `partial`. On `partial`, name the list that could not be checked and say this report was not charged. A retry that comes back complete is charged automatically, so say that before offering it.
   - `lists_checked`: always say which lists were queried. A result speaks only for those lists.
   - `results`: per list and target, `state` is `listed`, `clean` or `error`. A `listed` entry carries `reasons`: pass them on word for word.
   - `errored_lists` and `unavailable_lists`: lists that could NOT be checked. Never call them clean.
   - `health`: findings with `check`, `status`, `code` and `detail`. Read `detail` and any fix hint it carries.
   - `checked_at`: say when.
3. **Separate the causes.** A listing of the domain, a listing of a mail server it sends from, and a missing or broken record are different problems with different fixes. Say which one each finding is. DKIM is checked against common selectors only, so "no DKIM found" can mean an uncommon selector: ask which selector the sending service uses before calling it missing.
4. **Write the DNS fixes.** Ask where DNS is hosted and what sends the domain's mail. Take any value that belongs to a provider (an SPF `include:` host, a DKIM public key) from that provider's own documentation; never invent one. Show the record, then change DNS only after the person agrees. Use only these standard shapes, with `example.com` as a placeholder:
   - **SPF** (RFC 7208): one TXT record at the domain, only one per domain: `example.com. TXT "v=spf1 include:<provider-host> ~all"`. List every service that sends mail for the domain. The record may cause at most ten DNS-querying terms in total (RFC 7208, section 4.6.4).
   - **DKIM** (RFC 6376): a TXT record at `<selector>._domainkey.example.com` with `v=DKIM1; k=rsa; p=<public key from the sender>`. The sending service generates the key pair and tells you the selector and the public key.
   - **DMARC** (RFC 7489): a TXT record at `_dmarc.example.com`: `v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com`. Start at `p=none`, read the aggregate reports, and move to `p=quarantine` then `p=reject` only after every legitimate sender passes SPF or DKIM aligned with the From domain.
   - **MX** (RFC 5321, section 5.1): `example.com. MX 10 mail.example.com.` with a preference number and a host name that resolves to an address. A domain that never receives mail can publish a null MX (RFC 7505): `example.com. MX 0 .`
   - **MTA-STS** (RFC 8461): a TXT record at `_mta-sts.example.com`: `v=STSv1; id=<changing string>`, plus a policy file served over HTTPS at `https://mta-sts.example.com/.well-known/mta-sts.txt` with the lines `version: STSv1`, `mode: testing`, `mx: mail.example.com` and `max_age: <seconds>`. Start in `testing`; move to `enforce` once it works. Change the `id` whenever the policy file changes.
   - **BIMI** (draft specification, bimigroup.org): a TXT record at `default._bimi.example.com`: `v=BIMI1; l=https://example.com/logo.svg`. It depends on a DMARC policy of `quarantine` or `reject`, and some mailbox providers also ask for a verified mark certificate (`a=` tag). Say it is optional.
5. **Handle a listing.** Read the `reasons` and the list's own removal page. Removal is requested from the list operator, and the cause (a compromised account, an open relay, a bad sending pattern) must be fixed first or the listing returns. Do not promise a removal or a date.
6. **Verify.** After the person publishes a record, confirm it is live with `dig TXT _dmarc.example.com +short` (or the matching name), then call `check_email_reputation` again. A repeat inside 24 hours is not charged. DNS caching can delay what resolvers see.

## Rules

- Never type a price or credit amount; read it from `whoami` or the tool reply.
- Say what the report does not cover: message content, sending volume and patterns, inbox or spam-folder placement, and any list not in `lists_checked`.
- Never present a `partial` report, an errored list or an unavailable list as clean.
- A null field means we hold nothing, never zero.
- Do not change DNS, run a DNS provider's CLI or edit infrastructure files without the person's yes for that record.
- Do not promise deliverability, inbox placement or a delisting.
- The domain you type is not stored or logged by Revised; still, check only names the person owns or has a reason to check.

## Stop condition

Stop when the person has the list status with the lists named, each finding sorted by cause, the records to publish, and a way to verify them, or when a refusal blocks the check. Do not loop on a partial report: offer one retry.

## Hand off

For the whole domain record, `domain-lookup`. For daily blocklist and email-record alerts on your own names, `domain-monitor`. Before buying a used name, `domain-due-diligence`.

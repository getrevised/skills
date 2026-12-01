# Verify a Revised alert webhook

Every alert is POSTed as JSON `{id, type, created_at, data}` with two headers:

```http
X-Revised-Signature: t=<unix seconds>,v1=<hex HMAC-SHA256 of "<t>.<raw body>" with your secret>
X-Revised-Event-Id: <the same on every retry>
```

The secret is returned only when the webhook is created or its secret is rotated. Keep it in your secret store, not in the repo.

Rules for the receiver:

- Compute the HMAC over `<t>.<raw body>` using the raw bytes of the body as received, before any JSON parsing.
- Compare with a constant-time check.
- De-duplicate on `X-Revised-Event-Id`: a failed delivery is retried, and the id is the same on every retry.
- Answer with a 2xx status once the event is stored. A delivery that keeps failing is retried with backoff and then marked dead.
- A `test` event carries no domain name.

A minimal receiver in TypeScript (Bun):

```ts
import { createHmac, timingSafeEqual } from "node:crypto";

const secret = process.env.REVISED_WEBHOOK_SECRET ?? "";
const seen = new Set<string>(); // use a durable store in production

function verify(header: string, raw: string): boolean {
  const parts = Object.fromEntries(header.split(",").map((p) => p.split("=") as [string, string]));
  const expected = createHmac("sha256", secret).update(`${parts.t}.${raw}`).digest("hex");
  const given = Buffer.from(parts.v1 ?? "", "hex");
  const want = Buffer.from(expected, "hex");
  return given.length === want.length && timingSafeEqual(given, want);
}

Bun.serve({
  port: 3000,
  async fetch(req) {
    const raw = await req.text();
    if (!verify(req.headers.get("x-revised-signature") ?? "", raw)) {
      return new Response("bad signature", { status: 401 });
    }
    const eventId = req.headers.get("x-revised-event-id") ?? "";
    if (seen.has(eventId)) return new Response("ok");
    seen.add(eventId);
    const event = JSON.parse(raw) as { id: string; type: string; created_at: string; data: unknown };
    console.log(event.type, event.id);
    return new Response("ok");
  },
});
```

Source: the `set_my_domain_webhook` tool description and https://getrevised.com/docs/api/my-domains.

# Production: performance and reliability

Live pages: https://docs.fianto.xyz/developers/webhooks/retries-and-delivery.md, https://docs.fianto.xyz/developers/devnet.md,
`/developers/pagination-and-rate-limits.md`, `/developers/errors.md`, `/developers/idempotency.md`,
`/developers/card-payments.md`, `/merchants/needs-attention.md`, `/merchants/paypal-payments.md`

The checklist comes first. The Fianto facts behind each recommendation are cited inline; the
recommendations themselves are standard engineering for those facts.

## Go-live checklist

- [ ] Merchant approved; receiving wallet has a USDC token account
- [ ] Production env has `FIANTO_APP_ID`, `FIANTO_APP_SECRET`, `FIANTO_WEBHOOK_SECRET`; none in client bundles
- [ ] Webhook URL (exact final `https` URL, no redirect) shows **Active** (verified); `test.event` delivered
- [ ] Webhook handler dedupes on `event.id` in the fulfilment transaction and answers in < 10 s
- [ ] Fulfilment only on `order.paid` / `subscription.created`; `success_url` page says "confirming"
- [ ] Prices decided server-side; cancel routes check ownership
- [ ] `onError` / `onVerificationError` go to monitoring; reconcile job scheduled
- [ ] Button page: same origin as `success_url`, COOP `same-origin-allow-popups` if COOP is set
- [ ] Payer copy never says "not charged"; support path for refunds (crypto: from the merchant's wallet; card and PayPal: the dashboard)
- [ ] The whole flow was paid on devnet with test USDC (testing.md), and the live key, live webhook URL and live `whsec_` are the ones in production (each network has its own)
- [ ] Every handler branches `method === 'card'`, then `method === 'paypal'`, then `else` (crypto), even before the merchant takes cards or PayPal
- [ ] Taking cards: tested on devnet with Stripe test keys
- [ ] Taking PayPal: tested on devnet with a PayPal sandbox app's keys, and a PayPal sample (`--method paypal`) reaches the PayPal branch
- [ ] A refund path is written down for the merchant: card and PayPal refunds in the dashboard, crypto refunds from the wallet; `payment.refunded` keeps any refund total (refunds-and-disputes.md)
- [ ] One-time crypto checkouts can be paid by transfer: `transfer.refund_due` is handled (SDK 0.8.0+, or `onEvent`) and turns into a task for the merchant; the merchant's team knows **Payments** → **Transfer refunds** (Owner, Admin or Finance marks items refunded)
- [ ] If shop, payment-link or written-invoice sales must reach your code: the Shop application's webhook URL is set and verified too (no-code.md)

## Switch from Test mode to Live mode

1. The merchant is approved. In **Live mode**, the API key gets its live secret ("Create live key"
   on a key made before approval, or the secret shown when a new key is created).
2. Put the live `fian_sk_live_…` secret in the production environment. Remove any
   `FIANTO_NETWORK=devnet`.
3. Create the products and prices again in Live mode (devnet ones are not copied) and update the
   price ids in your config.
4. Send the receiving wallet any real USDC once (its mainnet USDC token account).
5. In Live mode, set the production webhook URL, copy its own `whsec_…` and deploy it.
6. Check: `npx @fianto/cli whoami` shows the webhook **Active**; `npx @fianto/cli trigger
   test.event` reaches the route. Then the merchant makes one small real payment themselves (an agent
   never moves funds).

## Webhook route: acknowledge fast, work in the background

- Fianto counts any 2xx within **10 s** as delivered; slower is a failed attempt even if the work
  finished. After **5 exhausted deliveries in a row** the endpoint is suspended.
- So: verify → dedupe-insert `event.id` → update the order row → enqueue slow work (emails,
  shipping, ERP calls) → return. Keep the handler to one short database transaction.
- If fulfilment work is queued, make the queue job idempotent by `event.id` / `order_id` too.
- Return 500 (throw) only for failures a retry can fix; Fianto retries 7 more times over ~28 h. For
  an event you will never handle, return 2xx.

## Read your own database, not Fianto

- Webhooks already push every state change. Your success/"confirming" page should read **your**
  order row (written by the webhook), polling your own endpoint every few seconds while it shows
  "confirming".
- Fall back to one server-side `fianto.orders.retrieveByOrderId(orderId)` only when your row is still
  pending after a while (e.g. the webhook URL is not verified yet). Limits: 600 reads/min per
  application, 300 requests/min per IP.

## Reconcile instead of trusting delivery alone

Deliveries are at least once, but a suspended or never-verified URL, or a bug, can leave gaps.
Run a periodic job (e.g. hourly):

```ts
import { Fianto } from '@fianto/sdk';

const fianto = new Fianto();
const LOOKBACK_MS = 48 * 60 * 60 * 1000; // longer than the ~28 h delivery-retry window

export async function reconcile() {
  const oldest = Date.now() - LOOKBACK_MS;
  // Events come newest first, but deliveries are unordered and retried for ~28 h, so an older
  // event can be missing while newer ones were processed: skip processed ids, never stop at one.
  for await (const event of fianto.events.list({ limit: 100 })) {
    if (Date.parse(event.timestamp) < oldest) break;
    if (await alreadyProcessed(event.id)) continue;
    await handleEvent(event); // the same idempotent code your webhook route calls
  }
}

declare function alreadyProcessed(id: string): Promise<boolean>; // your dedupe table
declare function handleEvent(event: unknown): Promise<void>;
```

Events are kept **90 days**. Webhook `order.paid` and `GET /v1/events` share the same envelope, so
one handler serves both.

## Client and retries

- Create one `Fianto` client per process (module scope) and reuse it; on Cloudflare Workers create
  it per request from `c.env`, since secrets exist only there.
- Defaults: `timeoutMs` 30 000 per attempt, `maxRetries` 2 (network errors, timeouts, 408, 429,
  5xx, and 409 `idempotency_request_in_progress` / `checkout_unavailable`). A `Retry-After` over
  10 s is thrown at once (for a 429, as `RateLimitError` with `retryAfterSeconds`). Back off in your
  job queue rather than blocking a request.
- Checkout creation sits on the payer's critical path: consider a lower per-call `timeoutMs` there
  and rely on the same `idempotencyKey` to recover (see api.md). Never retry a create with a new key.
- Pass `signal` (an `AbortSignal`) to tie a call to the incoming request's lifetime.

## Rate-limit budget

| Limit | Scope |
|---|---|
| 300 requests/min | per IP |
| 120 writes + 600 reads/min | per application |
| 300 writes/min | per merchant, across applications |
| 10 test events/hour | per application |

Bulk work (backfills, exports of your own) should page with `limit: 100` and `for await`, run in a
background job, and honour `RateLimitError.retryAfterSeconds`. For CSV exports of payments, orders,
subscriptions or customers, the dashboard's Export button on each of those lists already does it.

## Caching the catalogue

Prices are **never edited** (only added or ended), so `fianto.prices.retrieve(id)` for a given id
can be cached for a long time; re-check its `status` (`ACTIVE` / `ENDED`) when it matters, since an
ended price or product makes session creation fail (`price_ended`, `product_ended`). Product names and descriptions can be edited, so cache products
briefly. Most integrations keep price ids in config (`FIANTO_PRICE_PRO`) and never need to list them
at request time.

## Frontend

- Open checkout synchronously in the click handler (popup blockers); the SDK button does.
- `Cross-Origin-Opener-Policy: same-origin-allow-popups` on the page with the button, and serve it
  from the `success_url` origin.
- The browser packages need no provider or key: import `FiantoButton` only in the client component
  that renders it.

## Observability

- Log `err.requestId` (`X-Request-Id`, `req_…`) for every `APIError` and quote it to
  support@fianto.xyz. With raw HTTP (not the SDK) you can send your own `X-Request-Id` (8–64 of
  `[A-Za-z0-9_-]`) and Fianto keeps it, joining your logs with Fianto's.
- Wire `onError` (checkout route) and `onVerificationError` / `onError` (webhook route) to your error
  tracker: the browser sees most server-side failures (401, 403, most 5xx) only as 500
  `internal_error`, and a wrong webhook secret only ever answers 400.
- Alert on: webhook 4xx/5xx rates, time since the last `order.paid`, reconcile finding events the
  webhook missed, the dashboard's **Needs attention** counts (past-due subscriptions, unmatched
  transfers, failed payments whose funds landed; with cards also a Stripe connection to reconnect,
  card subscriptions that could not be charged through Stripe, disputes needing a response, and card
  refunds or Stripe payouts that failed in the last 30 days; with PayPal also "Fix PayPal" while the
  PayPal connection needs a fix, and PayPal disputes waiting for an answer in the disputes count).
- If you keep a refund total: seed it once from `GET /v1/payments/{id}` (`refunded_amount`), add
  `refundDelta` once per event id, and compare it with `GET /v1/payments/{id}`; on a difference while
  none of that payment's events is in flight, re-seed it from `GET /v1/payments/{id}` (webhooks.md).
- Keep server clocks in sync (NTP): >300 s skew rejects every delivery.

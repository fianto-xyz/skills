# Webhooks

Live pages: https://docs.fianto.xyz/developers/webhooks/overview.md,
https://docs.fianto.xyz/developers/webhooks/verify.md,
https://docs.fianto.xyz/developers/webhooks/events.md (every payload in full),
https://docs.fianto.xyz/developers/webhooks/retries-and-delivery.md,
https://docs.fianto.xyz/developers/card-payments.md (both rails, refund totals),
https://docs.fianto.xyz/developers/shop-sales.md, https://docs.fianto.xyz/developers/payment-link-sales.md

## Endpoint and the verification challenge

One webhook endpoint per application, set in the dashboard (Developers → the API key → **Webhook** →
**Add** or **Edit**: "URL we post to", **Save URL**, password and code). URL rules: `https`; no user/password/`#fragment`; port 443 or ≥1024; public IP (re-checked
every attempt); ≤2,048 chars.

A new URL is **pending** until it passes a signed `endpoint.verification` request:

```json
{ "type": "endpoint.verification", "timestamp": "2026-09-28T10:00:00.000Z", "network": "mainnet", "data": { "challenge": "…" } }
```

Answer within **5 s** with HTTP **200** and `{"challenge":"<the value received>"}`. Other statuses fail;
redirects are not followed. Checks: 10/hour per endpoint, 30/hour per account (`too_many_probes`).
The SDK handlers answer the challenge themselves — once they have the right secret. If the first check
failed because the secret was missing, fix it and click "Verify again".

**Events published before the application's URL is first verified are stored but never
delivered**, even after you verify one later (read them with `GET /v1/events`, kept 90 days). Verify
the URL before taking payments. (A URL that was verified and later suspended *holds* its events
instead — see Delivery semantics.)

The signing secret (`whsec_…`) appears via **Show signing secret** (password and code) once the API key has a URL.
The URL's status reads **Pending** until verified, then **Active** (**Disabled** once switched off).

## Signatures (Standard Webhooks)

| Header | Value |
|---|---|
| `webhook-id` | The event id `evt_…`; same on every retry/redelivery |
| `webhook-timestamp` | Unix seconds of **this attempt** (each retry is re-signed) |
| `webhook-signature` | `v1,<base64 HMAC-SHA256 of "id.timestamp.body">`, key = base64-decoded part of the secret after `whsec_`. Space-separated when several (two during a secret roll) |

Any Standard Webhooks library works, but prefer the SDK. Timestamp tolerance is the receiver's job:
the SDK rejects >300 s skew by default (settable 1–3,600, never off). Keep the server clock synced.

## Envelope and event types

```json
{ "id": "evt_<32 hex>", "type": "order.paid", "timestamp": "…", "network": "mainnet", "data": { … } }
```

`GET /v1/events[/{id}]` returns the same envelope plus `object: "event"`. `network` is `"mainnet"` or
`"devnet"`. The devnet endpoint is set separately (dashboard, **Test mode** in the **Mode** picker) and has its own signing
secret. A merchant not approved yet cannot set one, so devnet delivers no webhooks before approval.

| Event | When |
|---|---|
| `checkout.session.completed` | Session's payment succeeded while still `OPEN` (both modes; crypto at finalized, a card once Stripe reports it paid) |
| `checkout.session.expired` | Nobody paid before `expires_at` (sweep, or replaced by a new create) |
| `checkout.session.canceled` | You or the payer cancelled; also when a subscription session's link went out of date. No order event |
| `order.paid` | Order's payment succeeded (crypto at finalized, a card once Stripe reports it paid) → **fulfil here**. Also for a late payment on an expired/cancelled session (unless a newer session exists) |
| `order.expired` | With `checkout.session.expired` from the sweep. An `EXPIRED` order can still become `PAID` |
| `order.duplicate_payment` | Crypto: another transfer with the session's reference arrived while the order was `PAID` or had another live payment; `data.duplicate` = `{ signature, amount }` and the USDC is in the merchant's wallet. Card: a card charge that cannot pay the checkout (for example on an order already paid) is refunded in full automatically; `data.duplicate` = `{ signature: null, amount, gateway: "stripe" }` |
| `payment.refunded` | A payment's `refunded_amount` moved, on either rail (see Refund totals below) |
| `payment.disputed` | A cardholder opened a dispute on a card payment, and each time its status changes |
| `subscription.created` | First period paid (crypto: subscribe transaction finalized; card: the first charge paid); `ACTIVE` → grant access |
| `subscription.renewed` | A renewal succeeded (crypto: finalized); `PAST_DUE` → `ACTIVE` |
| `subscription.payment_failed` | Every counted renewal failure; `data.failure = { reason, attempt_no, next_attempt_at }` |
| `subscription.past_due` | First counted failure of an `ACTIVE` subscription (sent once, with `payment_failed`) |
| `subscription.cancel_scheduled` | Period-end cancel scheduled (`cancel_reason` `MERCHANT_CANCELED` / `PAYER_CANCELED`) |
| `subscription.cancel_withdrawn` | Payer resumed; renewals continue |
| `subscription.ended` | `ENDED`; `end_reason` `MERCHANT_CANCELED` / `PAYER_CANCELED` / `PAYMENT_FAILED` |
| `invoice.issued` | A document (invoice or payment receipt) was issued |
| `invoice.paid` | An invoice or payment request the merchant wrote is now paid |
| `invoice.payment_recorded` | A transfer the merchant recorded was applied to an invoice or payment request |
| `invoice.voided` | The merchant voided an open invoice or payment request |
| `credit_note.issued` | A credit note was issued against an invoice |
| `test.event` | You asked for it (API, CLI, dashboard). `data` has only a message |

That is 21 types (+ `endpoint.verification`); the invoice payloads are on the live events page. There
is **no** `payment.succeeded`, `payment.completed`, `payment.failed` or `charge.*`. Answer 2xx to types
you don't recognise — more may be added.

Payload rules:

- `data.order_id` is **your** id (top level of `data`, not in `metadata`). fianto ids are prefixed:
  `fian_cs_` session, `fian_ord_` order, `fian_pay_` payment, `fian_cus_` customer, `fian_sub_`
  subscription, `fian_plan_` plan, `fian_price_` price.
- On the merchant's **Shop application** endpoint, `order_id` is fianto's: `shop_<uuid>` for a shop sale,
  `plink_<uuid>` for a payment-link sale (`metadata.source` says which), `inv_<document id>_<uuid>` for
  the Pay of an invoice the merchant wrote (references/concepts.md). The Shop application is created by
  the merchant's first shop, first payment-link checkout, first shop automation or first invoice,
  whichever comes first. It has no secret (no API keys, rename or disable: dashboard 400
  `shop_application_locked`), but its webhook URL is set like any other application's.
- A shop's **Zapier or Make** hook (shop settings) gets the shop's own events (`purchase.paid`,
  `purchase.claimed`, `subscription.ended`) only; they never reach the Shop application's endpoint and are
  not v1 webhook event types. A free shop claim makes no session or order, so it sends no webhook.
- Amounts in payloads (`amount`, `fee_amount`, `network_fee_amount`, `total_amount`, `period.amount_due`,
  `period.fee_due`, `period.network_fee_due`, `duplicate.amount`, `refunded_amount`, `refund.amount`,
  `refund.applied_amount`, `dispute.amount`) are **strings of base units of the record's `currency`, 6
  decimals**: `"25000000"` = 25 USDC, or $25.00 when `currency` is `"USD"` (card). Compare against your
  price with `usdc.toBaseUnits('25.00')` and show with `money.format(base, currency)` — never floats.
  `amount` = your price, `fee_amount` = service fee, `network_fee_amount` = the flat network fee (USDC),
  `total_amount` = `amount` + `fee_amount` + `network_fee_amount` = what the payer paid. On a card
  payment both fees are `"0"` and `total_amount` = `amount`.
  `network_fee_amount` (and `period.network_fee_due`) is missing on events created before the fee
  existed (October 2026; on `order.*`, before one-time payments carried it): treat missing as `"0"`.
- **Card or crypto.** A payment says how it was paid: `gateway` `solana` | `stripe`, `method` `crypto` |
  `card`. A card payment has `signature` null, `customer.wallet` null, fees `"0"` and `currency`
  `"USD"`. Branch with `if (x.method === 'card') … else …`, never `=== 'crypto'`: events created before
  card payments (November 2026) have no `gateway` / `method` keys, and they are crypto. An order's
  `refund_status` / `refunded_amount` are missing on those older events too (read them as `"none"` /
  `"0"`).
- Statuses are UPPERCASE; `mode` and the refund/dispute words are lowercase. Absent values are `null`, not missing keys.
- `customer.id` is `null` until a payment settles; on an expired order `customer.id` and
  `customer.wallet` are `null`.
- Order objects (`order.*`), main fields: `object`, `id`, `order_id`, `checkout_session_id`, `status`, `amount`, `fee_amount`,
  `network_fee_amount`, `total_amount`, `currency`, `refund_status`, `refunded_amount`,
  `customer { id, wallet, email, reference }`, `payment { id, signature, gateway, method }`,
  `metadata`, `created_at`, `paid_at`, `expired_at`.
- Subscription objects (`subscription.*`), main fields: `object`, `id`, `status`, `order_id`, `price_id`, `plan_id`,
  `product_name`, amounts, `interval` (`MONTH` = 30 days / `YEAR` = 365 days), `period_hours`,
  `customer`, `current_period_start/end`, `cancel_at_period_end`, `cancel_at`, `cancel_reason`,
  `end_reason`, `payment`, `metadata`, `gateway`, `method`, `card`, plus `period` or `failure` on the
  events that carry them.
- **Card subscriptions** send the same `subscription.*` events with `method: "card"`, `gateway:
  "stripe"`, `card` (`{ brand, last4 }`, the newest saved card, either half can be null),
  `currency: "USD"`, fees `"0"`, `plan_id` null and `customer.wallet` null; a charge's
  `payment.signature` is null. `failure.reason` can also be `CARD_DECLINED`, `CARD_EXPIRED`,
  `CARD_UNUSABLE`, `AUTHENTICATION_REQUIRED`, `GATEWAY_ERROR` or `GATEWAY_UNAVAILABLE`. A
  subscription event created before card subscriptions has no `gateway` / `method` / `card` keys; it
  is crypto. Branch `data.method === 'card'`, then `else`.

## Refund totals: `payment.refunded`

`data` = `{ payment, refund: { id, amount, applied_amount, status, gateway } }`; `refund` is never null.
It fires whenever the payment's `refunded_amount` moves, on both rails, and only then.

| `refund.status` | What happened | `refunded_amount` |
|---|---|---|
| `succeeded` | A refund succeeded | up by `applied_amount` |
| `dispute_lost` | A card dispute was lost, or a lost dispute's amount went up | up by `applied_amount` |
| `failed` | A refund that had succeeded failed later (a card one up to 30 days after) | down by `applied_amount` |
| `reversed` | A lost dispute was won late, or its amount went down | down by `applied_amount` |

`refund.id` is a card refund's `fian_ref_…`, a recorded crypto refund's id, or the dispute's
`fian_dsp_…` (`dispute_lost`, `reversed`); `refund.gateway` is `stripe` or `solana`. A refund or a
dispute never changes the payment's `status`: a refunded payment stays `SUCCEEDED`.

Keep a total with `refundDelta(event.data)` (`@fianto/sdk/webhooks`, 0.7.0+): `+applied_amount` for
`succeeded` / `dispute_lost`, `-applied_amount` for `failed` / `reversed`, as a `bigint`. Add it once per
event id, in the same transaction as your own write:

```ts
import { createWebhookHandler } from '@fianto/sdk/handlers';
import { refundDelta } from '@fianto/sdk/webhooks';

// Your own storage: a stand-in so this example type-checks.
declare const db: {
  transaction: (fn: (tx: {
    firstTime: (eventId: string) => Promise<boolean>;
    addRefunded: (paymentId: string, delta: bigint) => Promise<void>;
  }) => Promise<void>) => Promise<void>;
};

export const POST = createWebhookHandler({
  onPaymentRefunded: async (event) => {
    await db.transaction(async (tx) => {
      if (!(await tx.firstTime(event.id))) return; // once per event id
      await tx.addRefunded(event.data.payment.id, refundDelta(event.data)); // + or −
    });
  },
});
```

- **The current figure is `GET /v1/payments/{id}`** (`fianto.payments.retrieve(id)`). Seed a running
  total once from it (`refunded_amount`), then add each event's signed `applied_amount`, once per event
  id. A seed is exact only when none of that payment's events was in flight while you read it, so
  compare your total with `GET /v1/payments/{id}` to be sure. If your total differs from
  `refunded_amount` while none of that payment's events is in flight, re-seed it from
  `GET /v1/payments/{id}`.
- **Sum by event id; never pair or dedupe by `refund.id`.** One card refund can be two `succeeded`
  events with the same `refund.id`; count both.
- **Never sum `refund.amount`.** On `succeeded` and `dispute_lost` it is the refund's or dispute's own
  amount, which can be more than the figure moved. `applied_amount` is the move.
- **Never undo a `dispute_lost` when its `reversed` arrives.** A refund that succeeds or fails while a
  lost dispute already covers that money moves nothing and sends nothing; the dispute's later
  `reversed` carries it, so a `reversed` need not equal the `dispute_lost`.
- **Never line events up by `timestamp`.** It is when fianto wrote the event, before the change
  committed, and events arrive late, twice or out of order.
- `refundDelta` throws `AmountError` (`invalid_amount`) for an `applied_amount` that is not a positive
  integer, and `RefundStatusError` (`unknown_refund_status`) for a status your SDK version does not
  know: upgrade `@fianto/sdk`. Thrown from a callback, either answers 500, so fianto retries.

## Disputes: `payment.disputed`

`data` = `{ payment, dispute: { id, status, amount, due_by } }`, card payments only. Sent when a
cardholder opens a dispute and each time `dispute.status` changes: `needs_response`, `under_review`,
`won`, `lost`, `accepted` (the merchant accepted it, so it counts as lost) or `closed` (an inquiry
closed without a chargeback, or prevented). Disputes are answered in the dashboard (no v1 endpoint).
When it moves `refunded_amount`, a lost dispute also sends `payment.refunded` (`dispute_lost`), and a
late win `reversed`. While a
dispute is open the payment cannot be refunded outside it.

## Delivery semantics

- **At least once**: record each `event.id` in the **same database transaction** as the work it
  triggers; skip ids already seen.
- **Unordered**: when current state matters, read the order/subscription back from the API.
- **Fast**: any 2xx within **10 s** = delivered. Do slow work after answering, or in a queue.
- Each event gets up to **8 attempts** (7 retries; waits 1 min, 5 min, 30 min, 2 h, 5 h, 10 h, 10 h; ±20 %;
  ~28 h total), then `EXHAUSTED`.
- **5 exhausted deliveries in a row** suspend the endpoint (URL back to pending, reason
  `delivery_failures`). New and waiting deliveries are **held** (up to 10,000); fix the route and click
  "Verify again" → held deliveries are sent. Any success resets the count.
- Redeliver from the dashboard only (no API), same `webhook-id`, 60/hour per application. Delete the id
  from your dedupe table first if you want it processed again.
- Catch up after an outage with `GET /v1/events` (newest first, 90-day retention).

## SDK handler (recommended)

`Webhooks()` (`@fianto/nextjs`), `webhooks()` (`@fianto/express`, `@fianto/hono`), or
`createWebhookHandler()` (`@fianto/sdk/handlers`). It reads the raw body, verifies signature and
timestamp, answers `endpoint.verification`, and calls one callback per type.

| Option | Default / notes |
|---|---|
| `secret` | `FIANTO_WEBHOOK_SECRET` read per request; string or array (during a roll). `[]` throws |
| `toleranceSeconds` | 300 (1–3,600) |
| `network` | not checked. `'mainnet'` or `'devnet'`: an event from the other network (or none) → 400 `invalid_webhook`, reason `network_mismatch` |
| `maxBodyBytes` | 1 MiB → larger bodies get 413 `{"error":"payload_too_large"}` |
| `onCheckoutSessionCompleted`, `onCheckoutSessionExpired`, `onCheckoutSessionCanceled`, `onOrderPaid`, `onOrderExpired`, `onOrderDuplicatePayment`, `onPaymentRefunded`, `onPaymentDisputed`, `onSubscriptionCreated`, `onSubscriptionRenewed`, `onSubscriptionPaymentFailed`, `onSubscriptionPastDue`, `onSubscriptionCancelScheduled`, `onSubscriptionCancelWithdrawn`, `onSubscriptionEnded`, `onInvoiceIssued`, `onInvoicePaid`, `onInvoicePaymentRecorded`, `onInvoiceVoided`, `onCreditNoteIssued`, `onTestEvent` | One per type, typed `event` (the payment, dispute and invoice callbacks need 0.7.0+) |
| `onEvent` | After the type's callback, for every verified event except the challenge |
| `onVerificationError(error)` | Why a request was refused (`error.reason`). Wire it: the response never says |
| `onError(error, event)` | A callback threw → response is 500 so fianto retries |

Responses: challenge → `200 {"challenge"}`; handled → `200 {"received":true}`; failed check →
`400 {"error":"invalid_webhook"}`; callback threw → `500 {"error":"handler_failed"}`; non-POST → 405
(Express/Hono `app.post` routes answer 404 instead).

Framework rules:

- **Next.js**: a plain App Router Route Handler, `export const POST = Webhooks({...})`. No middleware may
  read or rewrite the body.
- **Express**: mount **before** `express.json()` / `express.urlencoded()` / any body reader. A global
  parser registered earlier makes the middleware fail with `BodyAlreadyParsedError` (500), and adding
  `express.raw()` to the route does **not** help. Either move fianto routes first or scope the parser
  (`app.use('/api', express.json())`).
- **Hono**: no earlier `app.use(...)` may read the body. On Cloudflare Workers build the handler inside
  the route with `secret: c.env.FIANTO_WEBHOOK_SECRET` (see sdk.md).
- Proxies must pass the body and the three `webhook-*` headers through unchanged.

## Manual verification with `verifyWebhook`

```ts
import { isWebhookVerificationError, verifyWebhook } from '@fianto/sdk/webhooks';

export async function POST(request: Request) {
  const body = await request.arrayBuffer(); // raw bytes, never request.json()
  let event;
  try {
    event = await verifyWebhook(body, request.headers, { secret: process.env.FIANTO_WEBHOOK_SECRET });
  } catch (error) {
    if (isWebhookVerificationError(error)) {
      return Response.json({ error: 'invalid_webhook' }, { status: 400 });
    }
    throw error;
  }
  switch (event.type) {
    case 'endpoint.verification':
      return Response.json({ challenge: event.data.challenge }); // you must answer this yourself
    case 'order.paid':
      // dedupe event.id + fulfil event.data.order_id in one DB transaction
      break;
    default:
      break; // 2xx for everything else, including future types
  }
  return Response.json({ received: true });
}
```

In Express use `express.raw({ type: '*/*' })` on that route (before any global JSON parser) and pass
`req.body` (a Buffer). `rawBody` may be a string, `Uint8Array` or `ArrayBuffer` — never re-serialised
JSON. Failure `reason`s: `missing_headers`, `invalid_signature_header`, `timestamp_out_of_tolerance`,
`invalid_secret`, `no_matching_signature`, `invalid_payload`, and `network_mismatch` (only when you pass
`{ network }` to `verifyWebhook` or `createWebhookHandler`: the event's `network` differs or is absent).

## Rolling the signing secret

Dashboard → **Roll signing secret**: "The old secret" is "Stop the old one now" (preselected), "Keep
the old one for 1 hour" or "Keep the old one for 24 hours". During the grace period every delivery carries two signatures. Deploy the new secret
before the old one stops; the handler accepts both meanwhile:

```ts
const secrets = [process.env.FIANTO_WEBHOOK_SECRET, process.env.FIANTO_WEBHOOK_SECRET_OLD]
  .filter((s): s is string => Boolean(s));
export const POST = Webhooks({ secret: secrets.length ? secrets : undefined, onOrderPaid: async () => {} });
```

At most two secrets are valid at once.

## Troubleshooting

| Symptom | Cause → fix |
|---|---|
| 400 `invalid_webhook`, reason `no_matching_signature` | Wrong `whsec_` (another application's?) or the body was changed before the route |
| reason `invalid_secret` | `FIANTO_WEBHOOK_SECRET` not loaded in this process (Node needs `--env-file`/`dotenv`; Workers needs `c.env`) |
| reason `timestamp_out_of_tolerance` | Server clock >300 s off → NTP |
| reason `missing_headers` | A proxy dropped `webhook-*` headers |
| Express 500 `BodyAlreadyParsedError` | A body parser ran first → mount fianto routes before it |
| "did not echo the challenge back" | Route answered 200 without `{"challenge": …}` |
| "did not answer with HTTP 200" | Wrong path (404) or wrong secret (400) |
| "answered with a redirect" | Register the exact final URL |
| 500 `handler_failed` | Your callback threw; see `onError`. fianto retries |

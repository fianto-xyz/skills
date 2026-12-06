# Webhooks

Live pages: https://docs.fianto.xyz/developers/webhooks/overview.md,
https://docs.fianto.xyz/developers/webhooks/verify.md,
https://docs.fianto.xyz/developers/webhooks/events.md (every payload in full),
https://docs.fianto.xyz/developers/webhooks/retries-and-delivery.md,
https://docs.fianto.xyz/merchants/developers-settings.md

A webhook is a signed HTTP `POST` that Fianto sends your server when something happens. It is the
only proof that you were paid. Each application has one webhook URL per network (mainnet and
devnet), each with its own signing secret `whsec_…`.

Contents: The route · The URL check · Signatures · Event types · Reading payloads · Delivery and
retries · Verify by hand · Roll the secret · My signature fails · Common mistakes

## The route

Use the SDK handler. It reads the raw body, checks the signature and timestamp, answers the URL
check, and calls one callback per event type.

| Framework | Import |
|---|---|
| Next.js | `import { Webhooks } from '@fianto/nextjs'` → `export const POST = Webhooks({...})` |
| Express | `import { webhooks } from '@fianto/express'` → `app.post(path, webhooks({...}))`, **before** any body parser |
| Hono | `import { webhooks } from '@fianto/hono'` → `app.post(path, webhooks({...}))`; on Workers pass `secret: c.env.FIANTO_WEBHOOK_SECRET` |
| Any `Request`/`Response` framework | `import { createWebhookHandler } from '@fianto/sdk/handlers'` |

| Option | Default and notes |
|---|---|
| `secret` | `FIANTO_WEBHOOK_SECRET`, read on each request. A string, or an array of two during a secret roll. An invalid given value (`[]` too) throws when the route is set up |
| `toleranceSeconds` | 300 (1 to 3,600; cannot be turned off) |
| `network` | Not checked. Set `'mainnet'` or `'devnet'` to refuse the other network's events (`network_mismatch`) |
| `maxBodyBytes` | 1 MiB. Larger bodies get 413 |
| One callback per type | `onCheckoutSessionCompleted`, `onCheckoutSessionExpired`, `onCheckoutSessionCanceled`, `onOrderPaid`, `onOrderExpired`, `onOrderDuplicatePayment`, `onPaymentRefunded`, `onPaymentDisputed`, `onSubscriptionCreated`, `onSubscriptionRenewed`, `onSubscriptionPaymentFailed`, `onSubscriptionPastDue`, `onSubscriptionCancelScheduled`, `onSubscriptionCancelWithdrawn`, `onSubscriptionEnded`, `onInvoiceIssued`, `onInvoicePaid`, `onInvoicePaymentRecorded`, `onInvoiceVoided`, `onCreditNoteIssued`, `onTransferRefundDue`, `onTestEvent` |
| `onEvent(event)` | Runs after the type's callback, for every verified event except the URL check. Also gets types your SDK version does not know |
| `onVerificationError(error)` | Why a request was refused (`error.reason`). The response never says. Always wire it |
| `onError(error, event)` | A callback threw. The response is 500, so Fianto retries |

SDK versions: the payment, dispute and invoice callbacks need 0.7.0 or later;
`onTransferRefundDue` needs 0.8.0 or later.

Responses: URL check → `200 {"challenge": "…"}`; handled → `200 {"received": true}`; failed check
→ `400 {"error": "invalid_webhook"}`; callback threw → `500 {"error": "handler_failed"}`; not a
`POST` → 405 (Express and Hono `app.post` routes answer 404).

## The URL check

The merchant sets the URL in the dashboard (setup.md). Rules: `https`, no user name, password or
`#fragment`, port 443 or 1024 and above, a public address, at most 2,048 characters.

A new URL is **Pending** until it answers a signed `endpoint.verification` request:

```json
{ "type": "endpoint.verification", "timestamp": "2026-09-28T10:00:00.000Z", "network": "mainnet", "data": { "challenge": "…" } }
```

Answer within **5 seconds** with HTTP **200** and `{"challenge": "<the value received>"}`.
Redirects are not followed. The SDK handler does this, once it has the right secret. If the check
failed because the secret was missing, fix it and click **Verify again**. Then the status reads
**Active**. Limits: 10 checks an hour per endpoint, 30 an hour per account (`too_many_probes`).

**Events published before the application's URL is first verified are stored but never
delivered.** Read them with `GET /v1/events` (kept 90 days). Before approval no URL can be set, so
no webhooks are sent.

## Signatures (Standard Webhooks)

| Header | Value |
|---|---|
| `webhook-id` | The event id `evt_…`. The same on every retry and redelivery |
| `webhook-timestamp` | Unix seconds of this attempt. Each retry is signed again |
| `webhook-signature` | `v1,<base64 HMAC-SHA256 of "id.timestamp.body">`. The key is the base64-decoded part of the secret after `whsec_`. Two values, space-separated, during a secret roll |

Your receiver checks the timestamp (300 seconds by default). Keep the server clock synced (NTP).

## Event types

22 types, plus `endpoint.verification`. Every event is `{ id, type, timestamp, network, data }`.

| Event | When |
|---|---|
| `checkout.session.completed` | The session's payment succeeded while the session was still open (both modes) |
| `checkout.session.expired` | No payment was accepted: it timed out, a new create replaced it, or a payment failed after USDC arrived |
| `checkout.session.canceled` | You or the payer cancelled. Also a subscription session whose link went out of date. No order event |
| `order.paid` | The order's payment succeeded. **Fulfil here.** Also for a late payment on an expired or cancelled session, unless a newer session exists |
| `order.expired` | Sent with `checkout.session.expired` by the expiry sweep. An expired order can still become paid |
| `order.duplicate_payment` | Another transfer for an order already paid (crypto: the USDC is in the merchant's wallet), a card charge Fianto refunded in full by itself, or a PayPal payment Fianto automatically asks PayPal to refund in full |
| `payment.refunded` | A payment's `refunded_amount` moved, for crypto, card or PayPal |
| `payment.disputed` | A cardholder or a PayPal buyer opened a dispute, and each time its status changes |
| `subscription.created` | First period paid. Grant access |
| `subscription.renewed` | A renewal was paid |
| `subscription.payment_failed` | A counted renewal failure |
| `subscription.past_due` | First counted failure of an active subscription |
| `subscription.cancel_scheduled` | A cancel at period end was scheduled |
| `subscription.cancel_withdrawn` | The payer resumed |
| `subscription.ended` | The subscription ended. Remove access |
| `invoice.issued` | A document (invoice or receipt) was issued |
| `invoice.paid` | An invoice or payment request the merchant wrote is paid |
| `invoice.payment_recorded` | A transfer the merchant recorded was applied to an invoice |
| `invoice.voided` | The merchant voided an open invoice or payment request |
| `credit_note.issued` | A credit note was issued against an invoice |
| `transfer.refund_due` | A Pay by transfer payer is owed money back. Once per refund item (https://docs.fianto.xyz/merchants/pay-by-transfer.md) |
| `test.event` | You asked for it (API, CLI or dashboard). `data` is only a message |

There is **no** `payment.succeeded`, `payment.completed`, `payment.failed` or `charge.*`. Answer 2xx
to types you do not recognise: more may be added. Details per topic: refunds and disputes in
refunds-and-disputes.md, subscriptions in subscriptions.md, invoices in invoices.md,
`transfer.refund_due` in refunds-and-disputes.md.

## Reading payloads

- **`data.order_id` is your own id**, at the top level of `data`, not in `metadata`.
- **Amounts** (`amount`, `fee_amount`, `network_fee_amount`, `total_amount`, `refunded_amount`,
  `refund.applied_amount`, `dispute.amount`, `duplicate.amount`, `period.amount_due`, …) are strings
  of base units of the record's `currency`, 6 decimals: `"25000000"` is 25 USDC, or $25.00 when
  `currency` is `"USD"`. Show them with `money.format(amount, currency)` and compare with
  `usdc.toBaseUnits('25.00')`. Never use floats.
- **One exception:** a `transfer.refund_due` item of `kind: "sol"` is in lamports (9 decimals).
- `amount` is the price, `fee_amount` the service fee, `network_fee_amount` the network fee,
  `total_amount` what the payer paid.
- **Crypto, card or PayPal:** `gateway` (`solana`, `stripe` or `paypal`) and `method` (`crypto`,
  `card` or `paypal`). Branch `method === 'card'`, then `method === 'paypal'`, then `else`. The old
  rule, `=== 'card'` then `else`, sends a PayPal payment into the crypto branch, where `signature`
  is null. A card or PayPal payment has `signature` and `customer.wallet` null, fees `"0"` and
  `currency` `"USD"`; a PayPal payment's `card` is null too (payment-methods.md).
- **Older events lack newer keys**, also when delivered again or read from `GET /v1/events`:
  `network_fee_amount` (before October 2026: read as `"0"`), the discount fields (before October
  2026), `gateway`, `method`, `refund_status`, `refunded_amount` (before November 2026: read as
  crypto, `"none"`, `"0"`).
- Statuses are UPPERCASE. Absent values are `null`, not missing keys (except the cases above, and
  `payer_email` on `transfer.refund_due`).
- `customer.id` is `null` until a payment settles. A Pay by transfer payment has
  `customer.wallet: null`.
- Ids carry their type: `fian_cs_` session, `fian_ord_` order, `fian_pay_` payment, `fian_cus_`
  customer, `fian_sub_` subscription, `fian_plan_` plan, `fian_price_` price, `fian_inv_` document,
  `fian_xpay_` recorded transfer, `fian_ref_` card refund, `fian_dsp_` card dispute, `fian_ppd_`
  PayPal dispute, `fian_tri_` transfer refund item, `evt_` event.
- **Shop, payment-link and written-invoice sales** go to the merchant's separate **Shop
  application** endpoint, with `order_id` `shop_…`, `plink_…` or `inv_…` (no-code.md). Your own
  application's endpoint never receives them.

## Delivery and retries

- **At least once.** Save each `event.id` in the **same database transaction** as its work, and
  skip ids already seen.
- **No order.** When the current state matters, read the order or subscription back from the API.
- **Answer fast.** Any 2xx within **10 seconds** counts as delivered. Do slow work after answering,
  or in a queue.
- Up to **8 attempts** per event. Waits: 1 min, 5 min, 30 min, 2 h, 5 h, 10 h, 10 h (±20 %), about
  28 hours in all. Then the delivery is "Gave up" (`EXHAUSTED`).
- **5 exhausted deliveries in a row suspend the endpoint.** The URL goes back to pending. New and
  waiting deliveries are held (up to 10,000). Fix the route and click **Verify again**: held events
  are then sent. Any success resets the count.
- **Redeliver** from the dashboard only (Deliveries → **Deliver again**), with the same
  `webhook-id`, up to 60 an hour. Delete the id from your dedupe table first if you want it
  processed again.
- **Catch up** after an outage with `GET /v1/events` (newest first, 90 days). Re-read a trailing
  window and skip ids you handled (production.md).

## Verify by hand

Only when the user cannot use the SDK handler. Pass the raw bytes, and answer the URL check yourself.

```ts
import { isWebhookVerificationError, verifyWebhook } from '@fianto/sdk/webhooks';

export async function POST(request: Request) {
  const body = await request.arrayBuffer(); // the raw bytes, never request.json()
  let event;
  try {
    event = await verifyWebhook(body, request.headers, { secret: process.env.FIANTO_WEBHOOK_SECRET });
  } catch (error) {
    if (isWebhookVerificationError(error)) {
      console.warn('fianto webhook rejected:', error.reason);
      return Response.json({ error: 'invalid_webhook' }, { status: 400 });
    }
    throw error;
  }
  switch (event.type) {
    case 'endpoint.verification':
      return Response.json({ challenge: event.data.challenge });
    case 'order.paid':
      // dedupe event.id and fulfil event.data.order_id, in one transaction
      break;
    default:
      break; // 2xx for every other type, including new ones
  }
  return Response.json({ received: true });
}
```

In Express, use `express.raw({ type: '*/*' })` on that route (before any global JSON parser) and
pass `req.body` (a Buffer). In Hono, `await c.req.arrayBuffer()` and `c.req.raw.headers`.

## Roll the signing secret

Dashboard: the API key's **Webhook** card → **Roll signing secret**. Under "The old secret" pick
"Stop the old one now" (preselected), "Keep the old one for 1 hour" or "Keep the old one for 24
hours". Pick a grace period unless the secret leaked. During the grace, deliveries carry two
signatures. Give the handler both secrets:

```ts
const secrets = [process.env.FIANTO_WEBHOOK_SECRET, process.env.FIANTO_WEBHOOK_SECRET_OLD].filter(
  (s): s is string => Boolean(s),
);
export const POST = Webhooks({ secret: secrets.length ? secrets : undefined, onOrderPaid: async () => {} });
```

## My signature fails

Read `error.reason` from `onVerificationError`:

| Reason or symptom | Cause → fix |
|---|---|
| `no_matching_signature` | Wrong `whsec_` (another application's, or the other network's), or something changed the body before the route. Copy the secret from **Show signing secret**; read the raw body |
| `invalid_secret` | `FIANTO_WEBHOOK_SECRET` is not loaded in this process (Node needs `--env-file` or `dotenv`; Workers need `c.env`), or it is not a `whsec_` value |
| `timestamp_out_of_tolerance` | The server clock is more than 300 s off → sync it. Do not raise the tolerance |
| `missing_headers` | A proxy dropped the `webhook-*` headers → pass them through |
| `invalid_payload` | The body is not a JSON event, or its `id` differs from `webhook-id` |
| `invalid_signature_header` | `webhook-signature` is over 4,096 characters or has more than 8 `v1,` values |
| `network_mismatch` | A devnet event at a mainnet route, or the other way round |
| Express 500 `BodyAlreadyParsedError` | A body parser ran first → mount the Fianto route before it |
| 400 to `fianto trigger` samples | The CLI and the route use different secrets |
| "did not echo the challenge back" | The route answered 200 without `{"challenge": …}` |
| "did not answer with HTTP 200" | Wrong path (404) or wrong secret (400) |
| "answered with a redirect" | Register the exact final URL |
| 500 `handler_failed` | Your callback threw. See `onError`. Fianto retries |

## Common mistakes

- Parsing JSON before verifying, or verifying a re-serialised body.
- Doing slow work (emails, shipping) before answering, so the 10-second limit fails.
- Returning 4xx for event types you do not handle. Answer 2xx.
- Taking payments before the URL is verified: those events are never delivered.
- Using the mainnet secret on the devnet route.

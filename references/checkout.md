# Checkout sessions

Live pages: https://docs.fianto.xyz/developers/checkout-sessions.md,
https://docs.fianto.xyz/concepts/payment-lifecycle.md, https://docs.fianto.xyz/concepts/finality.md,
https://docs.fianto.xyz/developers/idempotency.md

A checkout session is one checkout link for one of your orders. Your server creates it, the payer
pays on Fianto's page, and Fianto tells your server when the payment is final. This file covers
one-time payments (`mode: payment`). Subscriptions: subscriptions.md. Crypto, card or PayPal: payment-methods.md.

Contents: Create · The url comes back once · Send the payer · Fulfil · Reissue and cancel ·
Statuses · Discount codes · Errors · Common mistakes

## Create: `POST /v1/checkout-sessions`

SDK: `fianto.checkoutSessions.create(params, { idempotencyKey? })`. The SDK route helpers
(`Checkout()`, `checkout()`, `createCheckoutHandler`) call it for you (quickstart.md).

```ts
import { Fianto } from '@fianto/sdk';

const fianto = new Fianto(); // reads FIANTO_APP_ID and FIANTO_APP_SECRET

const session = await fianto.checkoutSessions.create(
  {
    mode: 'payment',
    order_id: 'order_1001',
    amount: '12.50',
    description: 'Coffee beans, 1 kg',
    success_url: 'https://shop.example/thank-you',
    cancel_url: 'https://shop.example/cart',
  },
  { idempotencyKey: 'checkout:order_1001:1' },
);
// Store session.id with your order. session.url is the checkout page.
```

| Field | Rules |
|---|---|
| `mode` | Required. `payment` here, or `subscription` (subscriptions.md) |
| `order_id` | Required. Your own id, up to 128 characters |
| `price_id` | An active one-time price on an active product (`fian_price_…`). Send this **or** `amount` |
| `amount` + `description` | A decimal USDC **string** from `"0.01"` to `"1000000"`, at most 6 decimals (`"12.50"`). `description` (up to 1,000 characters) is required with `amount` |
| `success_url`, `cancel_url` | Required. `https` only, up to 2,048 characters |
| `ui_mode` | `redirect` (default) or `popup`. The SDK route helpers always use `popup` |
| `expires_at` | 5 minutes to 24 hours from now. Default 30 minutes |
| `customer_email`, `customer_reference` | Your own details about the payer. `customer_reference` comes back as `customer.reference` |
| `metadata` | Up to 20 keys; key up to 40 characters, value up to 500 |
| `line_items` | Up to 50, shown to the payer only. Fianto never adds them up or checks them |
| `payment_methods` | Optional: one to three of `"crypto"`, `"card"` and `"paypal"`. Leave it out to offer every method the merchant turned on (payment-methods.md) |

Unknown fields fail with 400 `validation_failed` (`field` names the first). A JSON number for
`amount` fails too: send a string.

The amount is what the merchant receives. On a crypto payment the service fee and the network fee
are added on top and the payer pays them: `total_amount` = `amount` + `fee_amount` +
`network_fee_amount`.

## The `url` comes back once

Only **create** and **reissue** return `url`. Every read returns `url: null`. Creating again with
the same `order_id` while its session is still open returns that same session with `url: null`.

- Send the payer to `url` straight after create, and store `session.id`.
- If a create fails on the network, retry with the **same** `Idempotency-Key`. The replay returns
  the stored response, `url` included. A new key runs a new request and you get `url: null`.
- To get a fresh link for an open session, reissue it (below).

The SDK route helpers handle this: same `order_id` and same terms → they reissue; different terms →
409 `order_session_mismatch`. Give changed terms a new `order_id` (for example add a cart version).

## Send the payer to checkout

- **Redirect** (`ui_mode: redirect`): send the browser to `url`. After a payment the page shows its
  receipt ("Payment received"), and the payer leaves with **Continue to** your shop, which opens
  `success_url`. Fianto never sends them there by itself. A cancel opens `cancel_url` at once.
  Fianto adds no query parameters to either URL.
- **Popup** (`ui_mode: popup`): open `url` with `@fianto/js` or `@fianto/react`. The popup posts
  `{ type: 'fianto.checkout', session_id, status }` only to the **origin of `success_url`**, then
  closes. Serve the page with the button from that origin.
- On devnet before approval, the page uses neither URL: the payer stays on Fianto's page
  (testing.md).

## Fulfil from Fianto, never from the browser

For crypto, the page shows the payer success at **confirmed**. Fianto marks the order `PAID`, the
payment `SUCCEEDED`, and sends `order.paid` (plus `checkout.session.completed` if the session was
still open) only at **finalized**. A card payment does all of this in one step, once Stripe reports
it paid, and a PayPal payment once PayPal reports its capture completed (PayPal has taken the
money).

Fulfil from the verified `order.paid` webhook, or from a server read that shows the order `PAID`:
`fianto.orders.retrieveByOrderId(orderId)` (`GET /v1/orders/lookup?order_id=`). Before fulfilling,
compare `data.order_id` and `data.amount` with what your own order expects.

## Reissue and cancel

```ts
const fresh = await fianto.checkoutSessions.reissueLink(sessionId); // fresh.url; the old link stops working
await fianto.checkoutSessions.cancel(sessionId);
```

- **Reissue** (`POST /v1/checkout-sessions/{id}/link`) is refused with 409 `session_not_reissuable`
  (not open, or under 120 seconds left), 409 `payment_in_progress` (a payment is under way, or the
  last prepared transaction could still land) or 409 `checkout_unavailable` (retry after
  `Retry-After`; the SDK retries it).
- **Cancel** (`POST /v1/checkout-sessions/{id}/cancel`) works only on an open session with no
  payment in progress (else 409 `session_not_cancelable` or `payment_in_progress`). It sends
  `checkout.session.canceled` and no order event: the order stays `PENDING`. The payer can cancel on
  the page with the same result.

Both are POSTs and need an `Idempotency-Key` (the SDK adds one).

## Statuses

**Session:** `OPEN` → `COMPLETED`, `EXPIRED` or `CANCELED`.

**Order** (payment mode only): `PENDING`, `PAID`, `EXPIRED`.

- `PENDING → PAID` when a payment succeeds. `PENDING → EXPIRED` when its session expires.
- `EXPIRED → PAID` when a late payment still settles. **`EXPIRED` is not final.**
- A new session with the same `order_id` reopens an expired or cancelled order (`PENDING`, with the
  new terms). There is no `CANCELED` order status. Only a `PAID` order refuses a new session
  (409 `order_already_paid`).

**Payment** (crypto): `PROCESSING → CONFIRMED → SUCCEEDED`, or `FAILED`. A `FAILED` payment can go
back to `PROCESSING` if the transfer lands after all. A card payment is created `SUCCEEDED`.
`SUCCEEDED` is the last status: a refund or dispute never changes it (refunds-and-disputes.md).

What else happens:

- Every 30 seconds Fianto expires lapsed open sessions and sends `checkout.session.expired` plus
  `order.expired`. A payment in flight keeps a session open.
- A session also expires at once when a payment fails after its USDC reached the merchant's wallet
  (for example the wrong amount). Before asking the payer to pay again, check the dashboard's
  **Payments** chip "Money moved": the API does not show what arrived.
- When a new create replaces a lapsed session, it sends `checkout.session.expired` but no
  `order.expired`: the order is reopened.
- A payment that finalizes after its session expired or was cancelled still pays the order
  (`order.paid`, no `checkout.session.completed`), unless you opened a newer session for that
  order. Keep the webhook route listening.
- A second transfer for an order that is already paid sends `order.duplicate_payment`
  (refunds-and-disputes.md).

## Discount codes

Merchants make codes in the dashboard (no-code.md). The payer types one on the checkout page. No API
creates or applies a code. Your server reads three fields on sessions and orders:

- `list_amount`: the price before the discount.
- `discount_amount`: what the code took off, in base units (`"0"` when none).
- `discount`: `null`, or `{ "code": "SPRING-25", "duration": null, "periods": null }`.

`amount` is what is charged after the discount: `list_amount` = `amount` + `discount_amount`. The
payer can change the code until they press Pay, so read amounts from `order.paid`, not from the
session you created. Events created before October 2026 lack these three fields.

## Errors

| Error | Cause → fix |
|---|---|
| 400 `amount_or_price_required` | Neither or both of `price_id` / `amount`, or `amount` without `description` |
| 400 `amount_out_of_range` | Outside 0.01 to 1,000,000 |
| 400 `validation_failed`, `field: "amount"` | Not a decimal string with at most 6 decimals |
| 400 `url_insecure` | An `http` URL → use `https` |
| 400 `expires_at_out_of_range` | Not 5 minutes to 24 hours away |
| `price_not_found`, `price_ended`, `product_ended`, `price_type_mismatch` | `price_id` is not an active one-time price on an active product |
| 409 `order_already_paid` | This `order_id` is paid → use a new `order_id` to charge again |
| 409 `order_id_in_use` | The `order_id` belongs to a completed session with no order (such as a subscription) → new `order_id` |
| 422 `merchant_token_account_missing` | The receiving wallet has no USDC token account → send it any USDC once |
| 409 `checkout_wallet_required` | Devnet before approval, no test wallet set (testing.md) |
| 422 `payment_method_unavailable` | A list without `crypto` (such as `["card"]` or `["paypal"]`) that none of its methods can serve; `method` says `card` or `paypal` (payment-methods.md) |
| `url` is `null` | The order already has an open session, or you read instead of created → reissue |
| 409 `session_not_reissuable` | Not open or under 120 s left → cancel it if open, then create again with the same `order_id` |
| 409 `payment_in_progress` | Wait. Do not start a second payment for the order |
| 409 `checkout_unavailable` | Fianto could not check Solana in time → retry after `Retry-After` |
| Page shows `build_limit_reached` or `too_close_to_expiry` | Cancel the session and create a new one with the same `order_id` |

## Common mistakes

- Retrying a failed create with a new idempotency key, then losing the link (`url: null`).
- Treating `checkout.session.expired` as "the payer kept their money".
- Using `line_items` to set the price. They are display only.
- Reading the discounted price from the session you created, instead of from `order.paid`.

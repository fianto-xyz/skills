# v1 API: auth, errors, idempotency, pagination, rate limits

Live pages: https://docs.fianto.xyz/developers/overview.md,
`/developers/{authentication,errors,idempotency,pagination-and-rate-limits,invoices}.md`

Use this file when you call the API over HTTP, read an error, or plan retries. With the SDK most of
this is handled for you (sdk.md).

Contents: Basics · The 23 endpoints · Authentication · Error body · SDK error classes ·
Idempotency · Pagination and filters · Rate limits · Common mistakes

## Basics

- Base URL `https://api.fianto.xyz`; every path starts `/v1/`. Bodies are JSON, **snake_case**.
- Applications are created in the dashboard (password + 2FA). Each has an app id `fian_app_…`, an app
  secret `fian_sk_live_…` (shown once; mainnet only), and one webhook endpoint. Devnet takes a separate secret `fian_sk_test_…` (same app id)
  that you create on the dashboard in **Test mode** (sidebar **Mode** picker) → Developers → the API key → "Create test key"
  (password + code, shown once; never created automatically). A key created before approval has only a test secret; its
  live secret is added after approval ("Create live key", in Live mode). Rolling one secret never touches the other.
  Limits: 10 active / 100 total applications per merchant.
- Products and prices are merchant-wide and **read-only** in v1. Sessions, orders, payments,
  subscriptions and events are scoped to the calling application.
- Live keys work only while the merchant account is approved and active. Before approval only test keys exist; on
  devnet they reach part of the API, and the other routes answer 403 `merchant_not_approved` (testing.md).

## The 23 endpoints

| Area | Endpoints |
|---|---|
| Application | `GET /v1/application` |
| Checkout sessions | `POST /v1/checkout-sessions`, `GET /v1/checkout-sessions/{id}`, `POST /v1/checkout-sessions/{id}/cancel`, `POST /v1/checkout-sessions/{id}/link` |
| Orders | `GET /v1/orders`, `GET /v1/orders/lookup?order_id=`, `GET /v1/orders/{id}` |
| Payments | `GET /v1/payments`, `GET /v1/payments/{id}` |
| Subscriptions | `GET /v1/subscriptions`, `GET /v1/subscriptions/{id}`, `POST /v1/subscriptions/{id}/cancel` |
| Products / prices | `GET /v1/products`, `GET /v1/products/{id}`, `GET /v1/prices`, `GET /v1/prices/{id}` |
| Invoices (read-only) | `GET /v1/invoices`, `GET /v1/invoices/{id}`, `GET /v1/invoices/{id}/pdf` (no SDK method; see https://docs.fianto.xyz/developers/invoices.md) |
| Events | `GET /v1/events`, `GET /v1/events/{id}` |
| Webhooks | `POST /v1/webhook/test-event` |

Nothing else exists: no refund, dispute, balance or payout endpoint (card refunds, disputes, Stripe
balances and payouts, and PayPal refunds, disputes and balances, are dashboard only; crypto refunds
are sent from the merchant's wallet), no
customers API, no product/price writes, no redelivery API, no webhook-endpoint management API.

## Authentication: HTTP Basic

```text
Authorization: Basic base64(app_id:app_secret)
```

```bash
curl https://api.fianto.xyz/v1/application --user "$FIANTO_APP_ID:$FIANTO_APP_SECRET"
```

No bearer tokens, no `X-App-Id` header, no publishable/browser key. Every credential
problem (bad header, unknown/revoked secret, disabled app, merchant not approved/active) → 401
`invalid_api_credentials` with `WWW-Authenticate: Basic realm="fianto"`; the SDK throws
`AuthenticationError`. A valid key on the other network (live → devnet-api, test → api) → 401
`api_key_wrong_network` (fabricated/revoked keys still get `invalid_api_credentials`). On devnet, a test key of a
merchant not approved yet gets 403 `merchant_not_approved` instead on the routes that wait for approval
(`GET /v1/application`, events, `POST /v1/webhook/test-event`; testing.md).

Rolling a secret (dashboard, **Roll secret**): "The old secret" is "Stop the old one now" (preselected),
"Keep the old one for 1 hour" or "Keep the old one for 24 hours"; both work in between (max two valid
per network). Disabling an application is permanent (revokes secrets, disables
its webhook, cancels pending deliveries).

## Error body

```json
{
  "statusCode": 409,
  "error": "Conflict",
  "code": "order_already_paid",
  "message": "That order_id is already paid. Use a new order_id to charge again.",
  "request_id": "req_…",
  "field": "order_id"
}
```

Branch on `code` (open-ended: treat unknown codes by HTTP status). `details` lists every problem when
there were several. `request_id` is also the `X-Request-Id` header; send your own `X-Request-Id`
(8–64 of `[A-Za-z0-9_-]`) to correlate logs. Quote it to support@fianto.xyz.

Common codes: 400 `validation_failed` (also for unknown fields), 401 `invalid_api_credentials` / `api_key_wrong_network`,
403 `merchant_not_approved` (devnet only, before approval), 409 `checkout_wallet_required` (devnet only, before approval,
no test wallet),
400 `idempotency_key_required` / `idempotency_key_invalid`, 422 `idempotency_key_reused`,
409 `idempotency_request_in_progress`, 409 `idempotency_response_unreadable`, 400
`amount_or_price_required`, 400 `amount_out_of_range`, 400 `url_insecure`, 400
`expires_at_out_of_range`, 404 `price_not_found`, 409 `order_already_paid`, 409 `payment_in_progress`,
409 `session_not_reissuable`, 409 `session_not_cancelable`, 409 `checkout_unavailable`, 422
`merchant_token_account_missing`, 422 `payment_method_unavailable` (`field: "payment_methods"`, plus
`method: "card"` or `"paypal"`; checkout.md), 400 `price_id_required` / `amount_not_allowed`, 422
`price_not_recurring`, 429 `plan_limit_reached`, 409 `subscription_already_ended`, 409
`webhook_endpoint_not_active`, 429 `rate_limited`, 500 `internal_error`.

Codes the hosted checkout page handles (never a response to your server, but in `ErrorCode`): 422
`payer_is_merchant` (the payer connected your receiving wallet), 422 `transaction_expired` (approved
after the payment expired, about 60–90 s in the wallet; nothing sent), 422 `transaction_would_fail`
(Fianto simulated the signed payment, it would have failed on Solana; nothing sent). The session stays
open and the payer presses Pay again; your server needs no handling for them. Also 409
`gateway_not_offered` ("This checkout session does not offer that way to pay. Choose another one."),
answered on the checkout page's build, never on create. Scan to pay adds two codes answered to the
payer's wallet, never to your server: 409 `solana_pay_unavailable` (the session is a subscription)
and 404 `solana_pay_key_invalid` (a malformed or unknown code, or one from a reissued link). Both are
in `ErrorCode` from SDK 0.8.0.

### SDK error classes

All extend `FiantoError`. `APIError` (`status`, `code`, `message`, `field`, `details`, `method` (set on
`payment_method_unavailable`), `requestId`, `headers`) with subclasses `AuthenticationError` 401, `PermissionDeniedError` 403,
`InvalidRequestError` 400/422, `NotFoundError` 404, `ConflictError` 409, `RateLimitError` 429
(`retryAfterSeconds`), `ServiceUnavailableError` 503, `InternalServerError` other 5xx. Plus
`ConnectionError`, `TimeoutError` (both carry `idempotencyKey` after a failed POST), `AbortError`,
`AmountError` (`invalid_amount`, from `usd`, `money` and `refundDelta`; `UsdcError` is its subclass, code
`invalid_usdc_amount`), and `RefundStatusError` (`unknown_refund_status`, from `refundDelta` in
`@fianto/sdk/webhooks`).

Check codes with `isFiantoError(err, ErrorCode.OrderAlreadyPaid)` / `isAPIError(err)` rather than
`instanceof` (dual ESM/CJS loads break `instanceof`).

SDK retries (default `maxRetries` 2): network errors, timeouts, 408, 429, 5xx, and 409 only for
`idempotency_request_in_progress` / `checkout_unavailable`. Honours `Retry-After` (throws at once if
>10 s), else backoff 500 ms doubling to 8 s ±25 %. Every retry of a POST reuses the same key.

## Idempotency

Every v1 POST (create session, cancel session, reissue link, cancel subscription, test event) needs
`Idempotency-Key`: 1–255 printable ASCII, no spaces, per application, kept **24 h**. Same key + same
request → the stored response with `Idempotent-Replayed: true`. A failed first request releases the
key.

This matters most for creating a session, because `url` is only in the create response. **Retry with
the same key.** A new key re-runs the request: the second create finds the open session and returns it
with `url: null` (then you must `reissueLink`).

The SDK adds a `crypto.randomUUID()` key per call, reused across its own retries. If your process may
crash between create and saving `url`, derive the key from your data:

```ts
await fianto.checkoutSessions.create(params, { idempotencyKey: `checkout:${orderId}:${attempt}` });
```

When the SDK gives up on a network failure, reuse the key it used:

```ts
import { ConnectionError, Fianto, TimeoutError } from '@fianto/sdk';
import type { CheckoutSessionCreateParams } from '@fianto/sdk';

const fianto = new Fianto();

export async function createWithRecovery(params: CheckoutSessionCreateParams) {
  try {
    return await fianto.checkoutSessions.create(params);
  } catch (err) {
    if ((err instanceof ConnectionError || err instanceof TimeoutError) && err.idempotencyKey) {
      return fianto.checkoutSessions.create(params, { idempotencyKey: err.idempotencyKey });
    }
    throw err;
  }
}
```

| Error | Fix |
|---|---|
| 400 `idempotency_key_required` | Add the header (SDK does) |
| 400 `idempotency_key_invalid` | 1–255 printable ASCII, no spaces |
| 422 `idempotency_key_reused` | Same key, different request → new key for a new request (not retried) |
| 409 `idempotency_request_in_progress` | Retry with the same key in a few seconds (SDK does) |
| 409 `idempotency_response_unreadable` | Already done; read the resource (e.g. `GET /v1/orders/lookup?order_id=`) before resending under a new key |

## Pagination and filters

Lists answer `{ items, next_cursor }`; `limit` 1–100 (default 20), `cursor` = previous `next_cursor`.
Orders/payments/subscriptions/products/prices use numeric cursors (a full last page still returns a
cursor; stop on an empty page or `null`). Events use `evt_…` cursors and end with `null`. Invoices use `fian_inv_…` cursors (`null` on the last
page; an unknown one is 400 `cursor_invalid`). The SDK's `for await` handles orders to events.

| List | Filters |
|---|---|
| `GET /v1/orders` | `status` (`PENDING`, `PAID`, `EXPIRED`, `ALL`), `customer_reference`, `created_gte`, `created_lte` |
| `GET /v1/payments` | `status` (`PROCESSING`, `CONFIRMED`, `SUCCEEDED`, `FAILED`, `ALL`), `created_gte`, `created_lte` |
| `GET /v1/subscriptions` | `status` (`ACTIVE`, `PAST_DUE`, `ENDED`, `ALL`), `customer_reference`, `order_id` |
| `GET /v1/products` | `status` (`ACTIVE`, `ENDED`, `ALL`) |
| `GET /v1/prices` | `status`, `product_id`, `type` (`ONE_TIME`, `RECURRING`), `interval` (`MONTH`, `YEAR`) |
| `GET /v1/events` | `type` |
| `GET /v1/invoices` | invoices.md |

To find one order by your own id: `GET /v1/orders/lookup?order_id=…` (`fianto.orders.retrieveByOrderId`).

## Rate limits

300 req/min per IP; 120 writes + 600 reads/min per application; 300 writes/min per merchant; 10 test
events/hour per application (shared with the dashboard button). Over → 429 `rate_limited` +
`Retry-After`.

## Common mistakes

- A `Bearer` header or an `X-App-Id` header. Use HTTP Basic `app_id:app_secret`.
- A POST without `Idempotency-Key`, or a retry with a new key (the create then returns `url: null`).
- Branching on `message`. Branch on `code`, and treat unknown codes by HTTP status.
- Looking for a refund, payout, customer or payment-link endpoint. There is none.

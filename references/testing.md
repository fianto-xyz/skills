# Testing without real money, and the CLI

Live pages: https://docs.fianto.xyz/developers/devnet.md, https://docs.fianto.xyz/developers/testing.md,
https://docs.fianto.xyz/developers/cli.md, https://docs.fianto.xyz/developers/card-payments.md#test-on-devnet,
https://docs.fianto.xyz/developers/testing.md#test-paypal-payments

There are four ways to test. Use them in this order:

1. **Signed local samples** (`fianto trigger`): checks your webhook route. No account call.
2. **Devnet** (Test mode): real checkouts paid with test USDC that has no value.
3. **A real `test.event`**: checks that Fianto can reach your deployed webhook URL.
4. **`fianto events tail`**: forwards your application's real events to your machine.

Contents: Devnet · Before approval · Test card payments · Test PayPal payments · Signed samples ·
test.event · events tail · CLI reference · Common mistakes

## Devnet (Test mode)

Devnet is Fianto's sandbox: the same API, checkout page and webhooks as mainnet, on Solana devnet,
with test USDC.

**Steps:**

1. In the dashboard, choose **Test mode** in the sidebar's **Mode** picker → **Developers** → open
   the API key → **Create test key**. Copy the `fian_sk_test_…` secret (shown once). Same app id.
2. Use it on your devnet deployment:
   ```bash
   FIANTO_APP_ID=fian_app_...
   FIANTO_APP_SECRET=fian_sk_test_...
   ```
   With SDK and CLI 0.6.0 or later, a test key selects devnet by itself
   (`https://devnet-api.fianto.xyz`). With older releases set `FIANTO_NETWORK=devnet` or
   `new Fianto({ network: 'devnet' })`.
3. Give the receiving wallet a devnet USDC token account: send it any test USDC from
   https://faucet.circle.com/ once. Test USDC is its own token, so the mainnet account does not count.
   Until then, creating a session fails with 422 `merchant_token_account_missing`.
4. Still in Test mode, set the devnet webhook URL on the API key. It has its own signing secret: use
   that one as `FIANTO_WEBHOOK_SECRET` on the devnet deployment.
5. Create products and prices on devnet too (they are not copied between networks), create a
   session, open its `url`, use the "Get test USDC" link on the page, and pay.
6. Optional: refuse events from the other network with `Webhooks({ network: 'devnet', … })`.

Facts:

- A live secret is refused on devnet and a test secret on mainnet: 401 `api_key_wrong_network`.
- The SDK throws a `FiantoError` before any request when the key's prefix and `network` or the base
  URL disagree.
- Devnet charges no service fee and no network fee. It sends no email. The checkout shows a "Test
  mode" badge.
- Devnet serves the v1 API (not invoices: 404), the hosted checkout (one-time and subscriptions),
  payment links and webhooks. It does **not** serve shops, coupons, invoices, Overview, Needs
  attention, exports or the payer portal.
- Every event and API object carries `network: "mainnet"` or `"devnet"`.
- Pay by transfer works on devnet: send devnet test USDC to the address the page shows. Refund items
  appear under Payments → **Transfer refunds** in Test mode. Community access is not in Test mode.

## Before approval

While the account is being set up or reviewed, the merchant can already try devnet. In Test mode,
**Developers** → **New API key** creates a key whose only secret is a test key. Its live secret
comes after approval. On mainnet, every key of an unapproved merchant answers 401
`invalid_api_credentials`.

| Works with a test key | Answers 403 `merchant_not_approved` until approval |
|---|---|
| Checkout sessions (create, read, cancel, reissue), products, prices, orders (incl. lookup), payments, subscriptions (list, read, cancel) | `GET /v1/application` (so `fianto whoami`), `GET /v1/events`, `POST /v1/webhook/test-event` |

Until approval:

- The merchant needs a **test wallet** (dashboard, Test mode; the **New payment link** form asks for
  one). Without it, creating a session is 409 `checkout_wallet_required`.
- `success_url` and `cancel_url` are stored but not used: the payer stays on Fianto's page, and a
  popup posts no message to your page.
- **No webhooks**: no URL can be set. Follow a payment by reading the session or its order.
- At most 5 new subscription plans in 24 hours (429 `plan_limit_reached`).
- No card and no PayPal is offered (`["card"]` or `["paypal"]` → 422 `payment_method_unavailable`).
- A REJECTED merchant cannot use devnet.

## Test card payments

The merchant connects Stripe **test** keys (`pk_test_…`, `rk_test_…`) in Test mode, on
**Payment methods** → **Card** → **Settings** tab → **Cards through Stripe**. Live Stripe keys work only in Live mode. This needs an
approved merchant. Then pay with Stripe's test cards. Stripe says: "Use a valid future date, such as
**12/34**." and "Use any three-digit CVC (four digits for American Express cards)."

| Card number | What happens |
|---|---|
| `4242424242424242` | Visa, succeeds |
| `4000000000000002` | A generic decline |
| `4000000000000259` | Succeeds, then Stripe opens a fraudulent dispute |
| `4000000000000077` | Funds go straight to the available balance |

## Test PayPal payments

In Test mode (devnet) the merchant connects the **Client ID** and **Secret** of a PayPal **sandbox**
app, on **Payment methods** → **PayPal** → **Settings** tab. Live PayPal keys are refused on devnet,
and sandbox keys on mainnet. PayPal is offered on devnet only once the merchant is approved. There is
no test payment button for PayPal.

To try your route without a payment, send the PayPal form of a sample (CLI and SDK 0.9.0 or later):
`fianto trigger order.paid --method paypal --forward-to <url>`, or
`sampleEvent('order.paid', { method: 'paypal' })` in a test. Check that it reaches your PayPal
branch, not your crypto one.

## Signed samples

`fianto trigger` signs a realistic sample of an event and posts it to your local route. It makes no
API call and needs only the webhook secret.

```bash
export FIANTO_WEBHOOK_SECRET=whsec_...
npx @fianto/cli trigger order.paid --forward-to http://localhost:3000/api/webhooks/fianto
# → 200 order.paid (local sample)
npx @fianto/cli trigger order.paid --method card --forward-to http://localhost:3000/api/webhooks/fianto
# → 200 order.paid (local card sample)
npx @fianto/cli trigger order.paid --method paypal --forward-to http://localhost:3000/api/webhooks/fianto
# → 200 order.paid (local PayPal sample)
```

- Any event type works, such as `subscription.created`, `order.expired` or `payment.refunded`.
  `transfer.refund_due` needs CLI 0.8.0 or later. Sample ids are fake (`sample_order_1001`).
- `--method card` (CLI 0.7.0+) builds the card form, and `--method paypal` (CLI 0.9.0+) the PayPal
  form (the same, with `card` null). `payment.disputed` is card or PayPal only. `--method card` or
  `--method paypal` on `order.expired`, the invoice events, `transfer.refund_due` or `test.event` is
  a usage error (exit 2).
- `--forward-to` must be `localhost`, `127.0.0.0/8` or `[::1]` unless you add `--allow-remote`. Do
  not point it at production: a sample signed with the real secret looks real (security.md).
- The sample carries `network: "mainnet"` unless you pass `--network devnet`.

In unit tests, sign fixtures in code:

```ts
import { sampleEvent, signWebhook } from '@fianto/sdk/webhooks';

const { body, headers } = await signWebhook({ event: sampleEvent('order.paid'), secret: 'whsec_...' });
await fetch('http://localhost:3000/api/webhooks/fianto', { method: 'POST', headers, body });
```

`sampleEvent('order.paid', { method: 'card' })` builds the card form, and from 0.9.0
`sampleEvent('order.paid', { method: 'paypal' })` the PayPal form (a UUID refund id and a `fian_ppd_`
dispute id). `sampleVerificationEvent()` builds the URL check.

## A real `test.event`

```bash
npx @fianto/cli trigger test.event   # needs FIANTO_APP_ID and FIANTO_APP_SECRET exported
```

Fianto delivers a signed `test.event` to the verified webhook URL. It is the only event you can ask
for: business events such as `order.paid` are never sent on request. 10 per hour per application
(shared with the dashboard's **Send test event**). No verified URL → 409
`webhook_endpoint_not_active`.

## `events tail`

```bash
npx @fianto/cli events tail --forward-to http://localhost:3000/api/webhooks/fianto --since 5m
```

Polls your application's events and posts each new one to the URL, signed again with your webhook
secret. Each event is forwarded once per run, with no retry. A development aid, not delivery.

## CLI reference

The CLI reads the **shell environment, not `.env`**. Export the variables or pass flags (flags win).

| Flag | Env | Needed by |
|---|---|---|
| `--app-id` | `FIANTO_APP_ID` | `whoami`, `events …`, `trigger test.event` |
| `--app-secret` | `FIANTO_APP_SECRET` | the same |
| `--network mainnet\|devnet` | `FIANTO_NETWORK` | optional; default is the key's network |
| `--base-url` | `FIANTO_BASE_URL` | only for a self-hosted or local backend |
| `--secret` / `--secret-file` | `FIANTO_WEBHOOK_SECRET` | `trigger --forward-to`, `events tail`, `sign` |

| Command | Does |
|---|---|
| `fianto whoami` | Which application and merchant the keys belong to, and the webhook URL and status |
| `fianto events list [--type T] [--limit N]` | One page of events, newest first |
| `fianto events get <evt_id>` | One event as JSON |
| `fianto events tail --forward-to URL` | Forward real events to a URL |
| `fianto trigger <type> --forward-to URL [--method card\|paypal]` | A signed local sample |
| `fianto trigger test.event` | A real delivery to the verified URL |
| `fianto sign --payload file.json` | Sign a body and print a curl command |

Exit codes: 0 ok, 1 handled error (API errors print `code: message (request req_…)`), 2 usage
error, 130 Ctrl-C on `events tail`.

## Common mistakes

| Symptom | Fix |
|---|---|
| CLI says a variable is missing though it is in `.env` | Export it in the shell |
| Route answers 400 `invalid_webhook` to samples | The CLI and the route use different secrets |
| `trigger order.paid` without `--forward-to` exits 2 | Only `test.event` goes through Fianto |
| 401 `api_key_wrong_network` | Live key on devnet, or test key on mainnet |
| 403 `merchant_not_approved` on devnet | That route waits for approval; use the routes in the table above |
| Devnet checkout never opens `success_url` | The account is not approved yet. Read the session instead |
| Shops, coupons or Overview missing in Test mode | They are mainnet only |
| Samples refused with `network_mismatch` | Run `trigger` with the same `--network` as the route |

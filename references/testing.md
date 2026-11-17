# Testing and the CLI

Live pages: https://docs.fianto.xyz/developers/devnet.md, https://docs.fianto.xyz/developers/testing.md, https://docs.fianto.xyz/developers/cli.md,
https://docs.fianto.xyz/developers/card-payments.md

**Devnet is the sandbox.** Its own secret (`fian_sk_test_…`, same app id; valid live keys are refused with 401 `api_key_wrong_network`), same API, checkout and webhook format,
test USDC on Solana devnet. Pick it with `new Fianto({ network: 'devnet' })` or `FIANTO_NETWORK=devnet`
(SDK) and `--network devnet` or `FIANTO_NETWORK` (CLI, every command that calls the API, `events tail`
included). Needs an SDK/CLI release that has `network`; default the key's network (0.6.0+), else `mainnet`; anything else throws / exits 2.

- Base URL `https://devnet-api.fianto.xyz` (`DEVNET_BASE_URL`); an explicit `baseUrl` / `FIANTO_BASE_URL` wins.
- **Keys and approval.** Approval is decided on mainnet. Live keys exist only once the merchant is approved
  (with two-factor sign-in on). After approval: create, rename and disable keys in **Live mode**, then add the
  test secret in **Test mode** (sidebar **Mode** picker → "Test mode" → Developers → the API key → "Create test key";
  shown once). Before approval (`SETUP`, `IN_REVIEW`, `CHANGES_REQUESTED`): in Test mode, Developers → **New API
  key** creates a key whose only secret is a test key (password, plus the two-factor code only when it is on);
  its live secret comes after approval ("Create live key", Live mode). Rolling one network's secret never touches
  the other. A `REJECTED` merchant cannot use devnet (401 `invalid_api_credentials`).
- **Devnet before approval.** A test key works on checkout sessions (create, retrieve, cancel, reissue the link),
  products, prices, orders (incl. `lookup`), payments and subscriptions (list, retrieve, cancel), with test data.
  `GET /v1/application` (so `fianto.application.retrieve()` and `fianto whoami`), `GET /v1/events[/{id}]` and
  `POST /v1/webhook/test-event` answer 403 `merchant_not_approved` until approval. Until then:
  - a checkout session needs a **test wallet** (dashboard, Test mode; the **New payment link** and **New product** forms
    ask for one):
    without it `POST /v1/checkout-sessions` is 409 `checkout_wallet_required` and opens nothing;
  - `success_url` / `cancel_url` are stored but not used: the payer stays on fianto's page (no Continue button,
    a cancel opens nothing, a popup posts no `fianto.checkout` message). Once approved, the URLs are used;
  - no webhook URL can be set, so no webhook is delivered: read the session or its order instead;
  - at most 5 new subscription plans per merchant in 24 h (all not-yet-approved merchants share 200), else 429
    `plan_limit_reached`;
  - payment links work once a test wallet is set (else 409 `payment_link_wallet_required` in the dashboard), but
    cannot send payers to the merchant's site after payment.

  On mainnet nothing changes: any key of a merchant not approved (a test key too) → 401 `invalid_api_credentials`.
- Served on devnet: v1 API (except invoices: 404), hosted checkout (one-time + subscriptions), payment links,
  webhooks, dashboard Developers, Products, Checkouts, Payments, Customers, Subscriptions. **Not**
  on devnet: shops, coupons, invoices, Overview/reports/exports, payer portal, admin.
- Webhooks: set the devnet URL in the dashboard in **Test mode** (sidebar **Mode** picker); it has its own signing
  secret. Every event and every v1 object carries `network: "mainnet" | "devnet"`. Pass `{ network }` to
  `verifyWebhook` / `createWebhookHandler` to refuse the other network (`network_mismatch`; an event with no
  `network` fails too). `fianto trigger` samples carry the CLI's network (`--network`, else `FIANTO_NETWORK`, else
  `mainnet`) and `events tail` forwards each event's `network` as the API returned it.
- Devnet charges no platform fee and no USDC network fee; fianto pays the Solana transaction fees and rent, as on mainnet. No email. Checkout shows a "Test mode" badge
  and a "Get test USDC" faucet link (https://faucet.circle.com/); explorer links carry `?cluster=devnet`.
- The receiving wallet needs a devnet USDC token account too (test USDC is its own token): until it gets
  any test USDC once, creating a devnet checkout fails with 422 `merchant_token_account_missing`.
- A devnet call may answer 503 `service_busy` with `Retry-After`: retry after the delay.
- **Card payments on devnet** use Stripe test mode: the merchant picks **Test mode** in the dashboard's
  sidebar **Mode** picker and connects Stripe **test** keys (`pk_test_`, `rk_test_`) under Settings →
  Payment methods → **Cards through Stripe**, separately from the live keys in Live mode (live Stripe keys
  work only in Live mode, test keys only in Test mode). The connected card then offers **Make a test
  payment**, a one-dollar card-only checkout (https://docs.fianto.xyz/merchants/card-payments.md). Nothing
  is set per rail in your code. Forcing a card-subscription
  renewal from the dashboard works only on devnet, for an approved merchant. Connecting Stripe needs
  approval, and a card is never offered to a merchant not approved yet, so card payments cannot be tried
  before approval (`["card"]` → 422 `payment_method_unavailable`).

### Stripe test cards

Stripe says: "Use a valid future date, such as **12/34**." and "Use any three-digit CVC (four digits
for American Express cards)." (https://docs.stripe.com/testing.md)

| Card number | What happens |
|---|---|
| `4242424242424242` | Visa |
| `4000000000000002` | A generic decline (`card_declined` / `generic_decline`) |
| `4000000000000259` | "With default account settings, payment succeeds, and Stripe creates a fraudulent dispute during the payment request" |
| `4000000000000077` | "Funds are added directly to your available balance, bypassing your pending balance" |

## Other ways to test

1. **Signed local samples** — no API call, only the webhook secret:

   ```bash
   npx @fianto/cli trigger order.paid \
     --forward-to http://localhost:3000/api/webhooks/fianto \
     --secret "$FIANTO_WEBHOOK_SECRET"
   ```

   Prints `→ 200 order.paid (local sample)`. Works for any of the 21 event types
   (`subscription.created`, `order.expired`, `payment.refunded`, …). Sample ids are fake (`sample_order_1001`).
   `--forward-to` must be `localhost` / `127.0.0.0/8` / `[::1]` unless `--allow-remote`. Non-2xx → exit 1.

   **The card form** (CLI 0.7.0+): add `--method card` → US dollars, fees `'0'`, no signature, no
   wallet, a Visa ending 4242; prints `→ 200 order.paid (local card sample)`. `--method` works only
   with `--forward-to`. Default is crypto, except `payment.disputed`, which is always card. A type with
   no such form is a usage error (exit 2): `--method card` on `order.expired`, the invoice events or
   `test.event`, `--method crypto` on `payment.disputed`, and any value but `crypto` / `card`.

2. **A real `test.event`** to the verified webhook URL (needs app id + secret; 10/hour per application):

   ```bash
   npx @fianto/cli trigger test.event
   # or: curl -X POST https://api.fianto.xyz/v1/webhook/test-event \
   #   --user "$FIANTO_APP_ID:$FIANTO_APP_SECRET" -H "Idempotency-Key: test-event-1"   → 202 { "event_id": "evt_…" }
   ```

   `test.event` is the only event fianto sends on request; business events (`order.paid`, …) are never
   sent on demand. No verified URL → 409 `webhook_endpoint_not_active`.

3. **Forward real events to localhost** (development aid, not delivery; once per event per run, no retry):

   ```bash
   npx @fianto/cli events tail --forward-to http://localhost:3000/api/webhooks/fianto --since 5m
   ```

4. **Your own backend**: instead of hosted devnet, point the SDK/CLI at a self-hosted or local fianto backend
   that runs on devnet or localnet, with
   an application created on that deployment: `export FIANTO_BASE_URL=http://localhost:3000` (https
   except `localhost`, `127.0.0.1`, `[::1]`; no `/v1` suffix). Keys from another deployment → 401 `invalid_api_credentials`; a real key on the wrong network → `api_key_wrong_network`.

In unit tests, sign fixtures yourself:

```ts
import { sampleEvent, signWebhook } from '@fianto/sdk/webhooks';

const { body, headers } = await signWebhook({ event: sampleEvent('order.paid'), secret: 'whsec_...' });
await fetch('http://localhost:3000/api/webhooks/fianto', { method: 'POST', headers, body });
```

`sampleVerificationEvent()` builds the URL-check request. `sampleEvent('order.paid', { method: 'card' })`
(0.7.0+) builds the card form, with the same rules as `--method`.

## CLI reference

The CLI reads the **shell environment, not `.env`** — export the variables or pass flags (flags win).

| Flag | Env | Needed by |
|---|---|---|
| `--app-id` | `FIANTO_APP_ID` | `whoami`, `events …`, `trigger test.event` |
| `--app-secret` | `FIANTO_APP_SECRET` | same |
| `--base-url` | `FIANTO_BASE_URL` | optional; wins over `--network` |
| `--network mainnet\|devnet` | `FIANTO_NETWORK` | optional; every command that calls the API (default: the app secret's network, `fian_sk_test_` → devnet); `trigger` samples default to `mainnet` |
| `--secret` / `--secret-file` | `FIANTO_WEBHOOK_SECRET` | `events tail`, `trigger --forward-to`, `sign` |
| `--method crypto\|card` | — | `trigger <type> --forward-to` only (0.7.0+): which rail the sample is for |

| Command | Does |
|---|---|
| `fianto whoami` | Which application/merchant the keys belong to, webhook URL + status |
| `fianto events list [--type T] [--limit N]` | One page of events, newest first |
| `fianto events get <evt_id>` | One event as JSON |
| `fianto events tail --forward-to URL [--since 5m] [--type T] [--interval 2000]` | Poll + re-sign + forward |
| `fianto trigger <type> --forward-to URL [--method card]` | Signed local sample (card form with `--method card`) |
| `fianto trigger test.event` | Real delivery to the verified URL |
| `fianto sign --payload file.json [--id] [--timestamp]` | Sign a body and print a ready curl command |

Exit codes: 0 ok, 1 handled error (API errors print `code: message (request req_…)`), 2 usage error,
130 Ctrl-C on `events tail`.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Route answers 400 `invalid_webhook` to samples | CLI and route use different `whsec_` secrets |
| `trigger order.paid` without `--forward-to` exits 2 | Only `test.event` goes through fianto |
| 409 `webhook_endpoint_not_active` | Set and verify the webhook URL first |
| 401 against a self-hosted/local backend | Keys belong to another deployment, or `FIANTO_BASE_URL` unset |
| CLI says a variable is missing though it's in `.env` | Export it in the shell |

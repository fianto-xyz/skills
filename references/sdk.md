# SDK packages and framework wiring

Live pages: https://docs.fianto.xyz/developers/sdks/overview.md and the per-package pages
https://docs.fianto.xyz/developers/sdks/sdk.md, `/developers/sdks/{nextjs,express,hono,js,react}.md`,
https://docs.fianto.xyz/developers/examples.md (the SDK repo's `examples/` apps: a Next.js subscription and an
Express one-time payment; no Hono example)

Use the SDK. It gets the raw body, the signature check, the URL check, the same-origin check and the
link reissue right. A hand-written `fetch` and HMAC usually gets one of them wrong.

Contents: Packages · Versions · Fianto client · Amounts · Checkout route helper · Express · Hono ·
Browser (`@fianto/js`) · React · Common mistakes

## Packages

All packages are TypeScript, ESM and CommonJS (the CLI is ESM only), Node.js 20.3 or later. They
release together at one version.

| Package | For | Runs on | Peer |
|---|---|---|---|
| `@fianto/sdk` | API client; `/webhooks` (verify, sign, samples, `refundDelta`); `/handlers` (framework-free route handlers) | server | none |
| `@fianto/nextjs` | `Checkout()`, `Webhooks()` App Router handlers | server | `next` 15+ |
| `@fianto/express` | `checkout()`, `webhooks()` middleware | server (Node) | `express` 4+ |
| `@fianto/hono` | `checkout()`, `webhooks()` handlers | server (Node, Workers, Bun, Deno*) | `hono` 4+ |
| `@fianto/js` | `openCheckout`, `redirectToCheckout`, `fetchCheckoutSession`, `focusCheckout`, `<fianto-button>` | browser | none |
| `@fianto/react` | `FiantoButton`, `useCheckout` (re-exports `fetchCheckoutSession` and errors) | browser | `react` 19+ |
| `@fianto/cli` | The `fianto` command (testing.md) | your machine or CI | none |

\*CI tests Node.js 22 and 24 and smoke-tests 20.3.0. The other runtimes are designed for but not
tested.

Export names differ: `@fianto/nextjs` exports `Checkout` and `Webhooks` (capital letter);
`@fianto/express` and `@fianto/hono` export `checkout` and `webhooks` (lowercase).

## Versions

| Feature | Needs |
|---|---|
| A test key selects devnet by itself; key and network checks | 0.6.0 |
| Card payments: `payment_methods`, card types, `usd` / `money`, `refundDelta`, card samples, payment, dispute and invoice callbacks | 0.7.0 |
| `transfer.refund_due`: `onTransferRefundDue`, its type, `sampleEvent('transfer.refund_due')`, `fianto trigger transfer.refund_due`; `ErrorCode` gains the Scan to pay codes `solana_pay_key_invalid` and `solana_pay_unavailable` | 0.8.0 (the next release after 0.7.0) |
| PayPal: `PaypalPayment`, `sampleEvent(type, { method: 'paypal' })`, `fianto trigger … --method paypal`, the checkout handler's PayPal sentence for `payment_method_unavailable`, lists without `crypto` counted as the same terms; `ErrorCode` gains `gateway_not_found` | 0.9.0 |

Upgrading to 0.8.0 is a type-level change: an exhaustive `switch (event.type)` with a `never` check
needs a `transfer.refund_due` case or a `default:`.

Install per stack:

```bash
# Next.js
npm install @fianto/nextjs @fianto/react @fianto/sdk
# Express
npm install @fianto/express @fianto/js @fianto/sdk
# Hono
npm install @fianto/hono @fianto/js @fianto/sdk
# Any other server
npm install @fianto/sdk
```

## `Fianto` client

```ts
import { Fianto } from '@fianto/sdk';
const fianto = new Fianto(); // FIANTO_APP_ID, FIANTO_APP_SECRET, optional FIANTO_BASE_URL, FIANTO_NETWORK
// or: new Fianto({ appId, appSecret, baseUrl?, network?, timeoutMs?, maxRetries?, fetch? })
```

| Option | Env | Default |
|---|---|---|
| `appId` | `FIANTO_APP_ID` | required (`fian_app_…`) |
| `appSecret` | `FIANTO_APP_SECRET` | required (`fian_sk_live_…` mainnet, `fian_sk_test_…` devnet), server only |
| `baseUrl` | `FIANTO_BASE_URL` | `https://api.fianto.xyz` (https except `localhost`, `127.0.0.1`, `[::1]`; **without** `/v1`) |
| `network` | `FIANTO_NETWORK` | the key's network (0.6.0+; older: `'mainnet'`): a `fian_sk_test_` secret selects `'devnet'`, else `'mainnet'`; `'devnet'` = sandbox at `https://devnet-api.fianto.xyz` (`DEVNET_BASE_URL`), test USDC, takes only a test key. Other value throws `Invalid network: expected "mainnet" or "devnet".`. `baseUrl` wins |
| `timeoutMs` | none | 30000 per attempt |
| `maxRetries` | none | 2 (0–10) |
| `fetch` | none | global `fetch` |
| `dangerouslyAllowBrowser` | none | `false`; `new Fianto()` throws in a browser. Never set it: there is no publishable key |

- Key checks (0.6.0+): a `network` that contradicts the key's prefix, or a known key with the other network's host (`api.fianto.xyz` / `devnet-api.fianto.xyz`), throws a `FiantoError` locally; custom hosts are unchecked. Older SDKs: set `network: 'devnet'` for a test key. The API answers a valid key on the wrong network with 401 `api_key_wrong_network`.

Missing `appId`/`appSecret` throws at construction ("Missing appId: pass it to new Fianto({ appId })
or set FIANTO_APP_ID.").

Resources (params/fields are the API's snake_case):

```
fianto.application.retrieve()
fianto.checkoutSessions.create(params, opts?) / retrieve(id) / cancel(id) / reissueLink(id)   // params may carry payment_methods
fianto.orders.retrieve(id) / list(params?) / retrieveByOrderId(orderId)
fianto.payments.retrieve(id) / list(params?)
fianto.subscriptions.retrieve(id) / list(params?) / cancel(id, { at: 'now' | 'period_end' })
fianto.products.retrieve(id) / list(params?)     // read-only
fianto.prices.retrieve(id) / list(params?)       // read-only
fianto.events.retrieve(id) / list(params?)
fianto.webhookEndpoint.sendTestEvent()
```

There is no invoices resource: call `/v1/invoices` over HTTP (invoices.md).

Per-call options (last argument): `idempotencyKey`, `timeoutMs`, `signal`, `maxRetries`. For
`retrieve`, `checkoutSessions.cancel`, `reissueLink`, `application.retrieve`, `sendTestEvent` the
options come **after** an empty params object: `fianto.checkoutSessions.cancel(id, {}, { idempotencyKey })`.

`list()` returns a `PagePromise`: `await` → `{ items, next_cursor }`; `for await (const x of
fianto.orders.list({ limit: 100 }))` walks every item.

## Amounts

No floating point. Amounts come back as 6-decimal base units of the record's
`currency`: `"USDC"` for crypto, `"USD"` for card or PayPal.

```ts
import { money, usd, usdc } from '@fianto/sdk';
usdc.toBaseUnits('12.5');                    // '12500000'
usdc.fromBaseUnits('12500000');              // '12.5'
usdc.format('12500000');                     // '12.50 USDC'
usdc.format('12500000', { symbol: false });  // '12.50'
usd.toBaseUnits('25.00');                    // '25000000' (at most 2 decimals)
usd.format('25000000');                      // '$25.00'
money.format('25000000', 'USD');             // '$25.00'
money.format('25000000', 'USDC');            // '25.00 USDC'
```

`money.format(base, currency)` takes the payload's own `currency` (also `{ symbol: false }`).
`usdc.toBaseUnits` throws `UsdcError`; `usd.*` and `money.format` (an unknown currency too) throw
`AmountError` (`invalid_amount`), of which `UsdcError` is a subclass.

Responses are typed by rail. `Payment` is `CryptoPayment | CardPayment | PaypalPayment`
(`PaypalPayment` from 0.9.0), and `Subscription`, `Order['payment']` and `CheckoutSession['payment']`
are unions on `method` too (a card or PayPal subscription's `customer.wallet` is `null`; from 0.9.1 a
`PaypalSubscription` has `paypal_subscription_id`, PayPal's own id, absent on an older PayPal
subscription, made before PayPal ran the billing). Narrow on
`method` before reading `signature` or `card`, in this order: card, then PayPal, then `else` for
crypto. An `if card … else` sends a PayPal payment into the crypto branch, where `signature` is
`null`:

```ts
import { Fianto } from '@fianto/sdk';

declare const paymentId: string;
const fianto = new Fianto();

const payment = await fianto.payments.retrieve(paymentId);
if (payment.method === 'card') {
  console.log(payment.card?.brand, payment.card?.last4); // either half can be null
} else if (payment.method === 'paypal') {
  console.log(payment.customer.email); // no signature and no card
} else {
  console.log(payment.signature); // the Solana signature
}
```

Type-level changes from 0.6: `currency` widens to `'USDC' | 'USD'`; `interface X extends Payment` no
longer compiles (use `type X = Payment & { … }`); an exhaustive `switch (event.type)` needs the new
event types or a `default:` branch.

## Checkout route handler (`Checkout()` / `checkout()` / `createCheckoutHandler`)

| Option | Notes |
|---|---|
| `createSession(request, context)` | Required. Return session params decided **on the server**, or a `Response` to refuse. `ui_mode` is not accepted: always popup. `context` = Next route context / Express `{ req, res }` / Hono `c` |
| `fianto` | A client; default `new Fianto()` from env on first request (pass one on Workers) |
| `allowedOrigins` | Allowed `Origin`s when the browser doesn't send `Sec-Fetch-Site: same-origin` (needed behind proxies) |
| `onError(error)` | Receives the original error for every failure. **Always wire it** |

Only `POST` (else 405 `method_not_allowed`), and only same-origin: `Sec-Fetch-Site: same-origin` or an
`Origin` in `allowedOrigins` (else 403 `forbidden_origin`; a sibling subdomain is refused too). Answers 200 `{ id, url }`.
Same `order_id` with an open session and the same terms → reissues its link; different terms → 409
`order_session_mismatch` and leaves the open session alone. The handler cannot see which methods a
session offers, only whether it leaves crypto out. So from 0.9.0, the `payment_methods` lists
without `crypto` (`['card']`, `['paypal']`, `['card', 'paypal']`) all count as the same terms, and
the lists with `crypto`, or no list, all count as the same terms.

Errors reach the browser as `{ error: { code, message } }`, each with the SDK's own message, only for
an allowlist: `payment_in_progress`, `order_already_paid`, `checkout_unavailable`, `order_id_in_use`,
`rate_limited`, `session_not_reissuable`, `plan_limit_reached`, `order_session_mismatch`,
`merchant_token_account_missing`, `payment_method_unavailable` ("Card payment is not available for
this checkout.", or from 0.9.0 "PayPal payment is not available for this checkout." when the refused
method is PayPal), the 503 answers `checkout_busy`, `service_busy` and `subscriptions_paused` (with
`Retry-After`), and the validation codes for your own params (`validation_failed`, `url_insecure`,
`amount_or_price_required`, `amount_out_of_range`, `amount_not_allowed`, `expires_at_out_of_range`,
`mode_not_supported`, `price_id_required`, `price_not_found`, `price_ended`, `product_ended`,
`price_not_recurring`, `price_type_mismatch`). Everything else (401 for wrong keys or an account not
approved and active, any 403, any other 5xx) reaches the browser as 500 `internal_error`; only
`onError` shows the real cause.

## Next.js

See quickstart.md for the full checkout route, button and webhook route. Components that use
`FiantoButton` or `useCheckout` must be client components (`'use client'`).

## Express

```ts
import express from 'express';
import { checkout, webhooks } from '@fianto/express';

const app = express();
app.post('/api/checkout', checkout({ createSession: async (request, { req }) => ({ /* … */ }), onError: console.error }));
app.post('/webhooks/fianto', webhooks({ onOrderPaid: async (event) => { /* … */ } }));
app.use(express.json()); // AFTER the fianto routes, or scoped: app.use('/api/other', express.json())
app.listen(3000);
```

- Both Fianto routes need the untouched body → mount **before** any body parser. `express.raw()` on
  the route does not rescue a route behind a global parser (`BodyAlreadyParsedError`, 500).
- `createSession` gets a fetch `Request` plus `{ req, res }` (so `req.user` is available). Never send
  through `res`.
- Body cap 1 MiB (413 `payload_too_large`).
- Behind a TLS-terminating proxy: `app.set('trust proxy', 1)` and/or `allowedOrigins:
  ['https://shop.example']`, else 403 `forbidden_origin`.
- Node doesn't read `.env`: `node --env-file=.env server.js` (Node ≥20.6) or `dotenv`.

## Hono

On Node: same as Express shape with `app.post('/api/checkout', checkout({...}))`, start with
`@hono/node-server`'s `serve({ fetch: app.fetch, port: 3000 })`; `export default app` alone starts
nothing on Node.

On Cloudflare Workers (no `process.env`) build handlers **inside** the route:

```ts
import { Hono } from 'hono';
import { Fianto } from '@fianto/sdk';
import { checkout, webhooks } from '@fianto/hono';

type Bindings = { FIANTO_APP_ID: string; FIANTO_APP_SECRET: string; FIANTO_WEBHOOK_SECRET: string };
const app = new Hono<{ Bindings: Bindings }>();

app.post('/api/checkout', (c) =>
  checkout({
    fianto: new Fianto({ appId: c.env.FIANTO_APP_ID, appSecret: c.env.FIANTO_APP_SECRET }),
    createSession: async () => ({ /* … */ }),
    onError: (error) => console.error(error),
  })(c),
);
app.post('/webhooks/fianto', (c) =>
  webhooks({ secret: c.env.FIANTO_WEBHOOK_SECRET, onOrderPaid: async (event) => { /* … */ } })(c),
);
export default app;
```

## Browser: `@fianto/js`

```ts
import { fetchCheckoutSession, openCheckout } from '@fianto/js';

const status = document.querySelector('#status')!; // e.g. <p id="status" role="status">

document.querySelector('#pay')?.addEventListener('click', () => {
  // Call it directly in the click handler: no await or setTimeout before it (popup blockers).
  openCheckout({
    session: () => fetchCheckoutSession('/api/checkout', { body: { item: 'beans' } }),
    fallback: 'redirect', // default: popup blocked → full-page redirect
    }).then(
    (result) => { status.textContent = MESSAGES[result.status] ?? ''; }, // MESSAGES below
    (error) => console.error(error),
  );
});
```

- `fetchCheckoutSession(endpoint, { body })` POSTs JSON same-origin; rejects with
  `CheckoutSessionError` (`code`, `status`, `retryAfter`), e.g. `payment_in_progress`, `network_error`.
- `fallback: 'none'` → rejects `PopupBlockedError` instead. `redirectToCheckout(session)` skips the popup.
- `focusCheckout()` brings an open popup forward. A second `openCheckout()` supersedes the first
  (`closed`, reason `superseded`).
- If the page sends `Cross-Origin-Opener-Policy`, use `same-origin-allow-popups` (with `same-origin`
  the result is `closed`/`unreachable` while the payer may still be paying).

Result `status`: `succeeded` (the payer's transaction is **confirmed**: not proof of payment), `canceled`,
`expired`, `closed` (**unknown**; `reason`: `closed_by_payer`, `unreachable`, `superseded`,
`returned_from_redirect`).

Recommended payer copy:

```ts
const MESSAGES = {
  succeeded: 'Thanks! We are confirming your payment.',
  canceled: 'Checkout canceled.',
  expired: 'That checkout link expired. Check your order status before trying again.',
  closed: 'We could not tell what happened. Check your order status before paying again.',
};
```

`<fianto-button>`: with a bundler, `import '@fianto/js/button'`; without one, serve
`node_modules/@fianto/js/dist/fianto-button.global.iife.js` from your own site (from a CDN: pin the
exact version + SRI `integrity` + `crossorigin="anonymous"`).

```html
<script src="/fianto-button.js"></script>
<fianto-button session-endpoint="/api/checkout" data-item="beans" label="buy"></fianto-button>
<script>
  document.querySelector('fianto-button').addEventListener('fianto:result', (e) => { /* e.detail.status */ });
  document.querySelector('fianto-button').addEventListener('fianto:error', (e) => console.error(e.detail.code));
</script>
```

`data-*` attributes become the JSON body (`data-item="beans"` → `{ "item": "beans" }`). Attributes:
`theme` (`brand`|`dark`|`light`|`outline`|`auto`), `label` (`plain`|`pay`|`buy`|`checkout`|`subscribe`|`donate`),
`shape` (`rect`|`rounded`|`pill`), `size` (`static`|`fill`), `locale` (`en`|`vi`), `fallback`, `disabled`.
CSS vars: `--fianto-button-height` (40–55px), `--fianto-button-radius`, `--fianto-button-width`,
`--fianto-button-focus-ring`.

## React: `@fianto/react`

```tsx
'use client';
import { FiantoButton, fetchCheckoutSession } from '@fianto/react';

export function BuyButton({ orderId }: { orderId: string }) {
  return (
    <FiantoButton
      session={() => fetchCheckoutSession('/api/checkout', { body: { orderId } })}
      label="pay"
      onResult={(result) => {/* map result.status to a message */}}
      onError={(error) => console.error(error)}
    />
  );
}
```

Props: `session` (required), `theme`, `label`, `shape`, `size`, `locale`, `fallback`, `loading`,
`disabled`, `onResult`, `onError`, `className`, `style`; `ref` → the `<button>`.

`useCheckout({ session, fallback? })` → `{ open, focus, status, result, error, isOpen }`. Call `open()`
directly in `onClick` (never after an `await` or in `useEffect`). `open()` never throws: it sets
`error` and resolves `undefined`.

No provider, no key: the server creates the session.

## Common mistakes

- `new Fianto()` in browser code. It throws; never add `dangerouslyAllowBrowser: true`.
- `import { webhooks } from '@fianto/nextjs'` (lowercase). Next.js exports `Webhooks`.
- `instanceof` checks on errors in an app that loads the SDK as both ESM and CommonJS. Use
  `isFiantoError(err, ErrorCode.X)`.
- Calling `open()` after an `await` or in `useEffect`. Popup blockers stop it.
- Mixing `@fianto/*` versions. Keep them on one version.

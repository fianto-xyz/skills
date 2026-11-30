# Quickstart: accept a one-time payment

Live pages: https://docs.fianto.xyz/get-started/quickstart.md,
https://docs.fianto.xyz/developers/sdks/nextjs.md, https://docs.fianto.xyz/developers/sdks/express.md,
https://docs.fianto.xyz/developers/sdks/hono.md, https://docs.fianto.xyz/developers/webhooks/verify.md

You build three pieces:

1. **A checkout route** on your server. It decides the price and creates the checkout session.
2. **A pay button** in the page. It calls the route and opens Fianto's checkout in a popup.
3. **A webhook route** on your server. It verifies Fianto's signed event and marks the order paid.

Contents: Before you start · Next.js · Express · Hono · Register the webhook URL · Check it works ·
Common mistakes

## Before you start

- The merchant account is approved, or you test on devnet first (testing.md). Before approval
  only test keys exist.
- The receiving wallet has a USDC token account. If it has none, send it any amount of USDC once.
  Otherwise creating a session fails with 422 `merchant_token_account_missing`.
- An application exists (dashboard: **Developers** → **New API key**). You have its app id and
  secret. The secret is shown only once.
- Node.js 20.3 or later.

Environment variables (server only; never `NEXT_PUBLIC_*` or `VITE_*`):

```bash
FIANTO_APP_ID=fian_app_...
FIANTO_APP_SECRET=fian_sk_live_...   # or fian_sk_test_... for devnet: the SDK then uses devnet by itself (0.6.0+)
FIANTO_WEBHOOK_SECRET=whsec_...      # you get it after you add the webhook URL (below)
```

Next.js reads `.env.local` itself. Express and Hono on Node do not read `.env`: start with
`node --env-file=.env server.js` (Node 20.6+) or use `dotenv`.

## Next.js (App Router)

```bash
npm install @fianto/nextjs @fianto/react @fianto/sdk
```

**Checkout route.** The price comes from your server. The request body only says which item.

```ts
// app/api/checkout/route.ts
import { Checkout } from '@fianto/nextjs';

const ITEMS: Record<string, { amount: string; description: string }> = {
  beans: { amount: '10.00', description: 'Coffee beans, 1 kg' },
};

export const POST = Checkout({
  createSession: async (request) => {
    const body = (await request.json().catch(() => null)) as { item?: string } | null;
    const item = body?.item ? ITEMS[body.item] : undefined;
    if (!item) return new Response('Unknown item', { status: 400 }); // a Response refuses

    return {
      mode: 'payment',
      order_id: `order_${crypto.randomUUID()}`, // use your own order's id (up to 128 characters)
      amount: item.amount, // a decimal USDC string
      description: item.description, // required with amount
      success_url: 'https://shop.example/thank-you', // https only
      cancel_url: 'https://shop.example/cart',
    };
  },
  onError: (error) => console.error('fianto checkout failed', error),
});
```

The route accepts only same-origin `POST`s, always opens checkout as a popup, and answers
`{ id, url }`. If the order already has an open session with the same terms, it reissues that
session's link.

**Pay button.** A client component. `closed` means "we do not know", never "nothing happened".

```tsx
// app/buy-button.tsx
'use client';

import { FiantoButton, fetchCheckoutSession } from '@fianto/react';
import { useState } from 'react';

const MESSAGES: Record<string, string> = {
  succeeded: 'Thanks! We are confirming your payment.',
  canceled: 'Checkout canceled.',
  expired: 'That checkout link expired. Check your order status before trying again.',
  closed: 'We could not tell what happened. Check your order status before paying again.',
};

export function BuyButton() {
  const [message, setMessage] = useState<string | null>(null);
  return (
    <div>
      <FiantoButton
        session={() => fetchCheckoutSession('/api/checkout', { body: { item: 'beans' } })}
        label="buy"
        onResult={(result) => setMessage(MESSAGES[result.status] ?? null)}
        onError={(error) => console.error(error)}
      />
      {message ? <p role="status">{message}</p> : null}
    </div>
  );
}
```

**Webhook route.** Fulfil here. Save the event id in the same transaction as the fulfilment.

```ts
// app/api/webhooks/fianto/route.ts
import { Webhooks } from '@fianto/nextjs';
import { db } from '@/lib/db'; // your own database client

export const POST = Webhooks({
  secret: process.env.FIANTO_WEBHOOK_SECRET,
  onOrderPaid: async (event) => {
    await db.transaction(async (tx) => {
      // processed_events.id is a primary key, so a repeated delivery inserts nothing.
      const inserted = await tx.insertIgnore('processed_events', { id: event.id });
      if (!inserted) return;
      await tx.markOrderPaid(event.data.order_id, event.data.payment.id);
    });
  },
  onVerificationError: (error) => console.warn('fianto webhook rejected:', error.reason),
  onError: (error, event) => console.error('fianto webhook failed:', event.id, error),
});
```

Keep it a plain Route Handler: no middleware may read or rewrite the body.

## Express

```bash
npm install @fianto/express @fianto/js @fianto/sdk
```

```ts
// server.ts
import express from 'express';
import { checkout, webhooks } from '@fianto/express';

const ITEMS: Record<string, { amount: string; description: string }> = {
  beans: { amount: '10.00', description: 'Coffee beans, 1 kg' },
};

const app = express();

// Fianto routes FIRST: they need the untouched body.
app.post(
  '/api/checkout',
  checkout({
    createSession: async (request) => {
      const body = (await request.json().catch(() => null)) as { item?: string } | null;
      const item = body?.item ? ITEMS[body.item] : undefined;
      if (!item) return new Response('Unknown item', { status: 400 });
      return {
        mode: 'payment',
        order_id: `order_${crypto.randomUUID()}`,
        amount: item.amount,
        description: item.description,
        success_url: 'https://shop.example/thank-you',
        cancel_url: 'https://shop.example/cart',
      };
    },
    onError: (error) => console.error(error),
  }),
);

app.post(
  '/webhooks/fianto',
  webhooks({
    secret: process.env.FIANTO_WEBHOOK_SECRET,
    onOrderPaid: async (event) => {
      // dedupe event.id and mark event.data.order_id paid, in one transaction
    },
    onVerificationError: (error) => console.warn('fianto webhook rejected:', error.reason),
    onError: (error, event) => console.error('fianto webhook failed:', event.id, error),
  }),
);

app.use(express.json()); // parsers for your other routes go AFTER
app.listen(3000);
```

`createSession` also gets `{ req, res }` as its second argument (for `req.user`). Never send a
response through `res`. Behind a proxy, set `app.set('trust proxy', 1)` or pass
`allowedOrigins: ['https://shop.example']`, or the route answers 403 `forbidden_origin`.

**Pay button** (plain HTML). Serve `node_modules/@fianto/js/dist/fianto-button.global.iife.js` at
the path your `<script>` uses, or `import '@fianto/js/button'` with a bundler:

```html
<script src="/fianto-button.js"></script>
<fianto-button session-endpoint="/api/checkout" data-item="beans" label="buy"></fianto-button>
<p id="status" role="status"></p>
<script>
  var MESSAGES = {
    succeeded: 'Thanks! We are confirming your payment.',
    canceled: 'Checkout canceled.',
    expired: 'That checkout link expired. Check your order status before trying again.',
    closed: 'We could not tell what happened. Check your order status before paying again.',
  };
  var button = document.querySelector('fianto-button');
  button.addEventListener('fianto:result', function (event) {
    document.getElementById('status').textContent = MESSAGES[event.detail.status] || '';
  });
  button.addEventListener('fianto:error', function (event) {
    console.error(event.detail.code, event.detail.message);
  });
</script>
```

The button posts its `data-*` attributes as the JSON body: `data-item="beans"` arrives as
`{ "item": "beans" }`.

## Hono

```bash
npm install @fianto/hono @fianto/js @fianto/sdk
```

The routes look the same as Express, with `import { checkout, webhooks } from '@fianto/hono'` and
`app.post('/api/checkout', checkout({ … }))`. No earlier `app.use(...)` may read the body.

- **On Node**, `export default app` starts nothing. Start it with `@hono/node-server`:
  `serve({ fetch: app.fetch, port: 3000 })`.
- **On Cloudflare Workers** there is no `process.env`. Build the handlers inside the route from
  `c.env`:

```ts
import { Hono } from 'hono';
import { Fianto } from '@fianto/sdk';
import { checkout, webhooks } from '@fianto/hono';

type Bindings = { FIANTO_APP_ID: string; FIANTO_APP_SECRET: string; FIANTO_WEBHOOK_SECRET: string };
const app = new Hono<{ Bindings: Bindings }>();

app.post('/api/checkout', (c) =>
  checkout({
    fianto: new Fianto({ appId: c.env.FIANTO_APP_ID, appSecret: c.env.FIANTO_APP_SECRET }),
    createSession: async () => ({
      mode: 'payment',
      order_id: `order_${crypto.randomUUID()}`,
      amount: '10.00',
      description: 'Coffee beans, 1 kg',
      success_url: 'https://shop.example/thank-you',
      cancel_url: 'https://shop.example/cart',
    }),
    onError: (error) => console.error(error),
  })(c),
);

app.post('/webhooks/fianto', (c) =>
  webhooks({
    secret: c.env.FIANTO_WEBHOOK_SECRET,
    onOrderPaid: async (event) => {
      // dedupe event.id and fulfil event.data.order_id
    },
  })(c),
);

export default app;
```

The button is the same HTML as in Express.

## Register the webhook URL

The merchant does this in the dashboard, after the webhook route is deployed at a public `https`
address:

1. Open **Developers**, then the API key. In the **Webhook** card, click **Add** beside **URL we
   post to**, type the route's address, click **Save URL**, and confirm with password and code.
2. Click **Show signing secret**. Put the `whsec_…` value in `FIANTO_WEBHOOK_SECRET` and restart
   the server.
3. Fianto sends a signed verification request. The SDK route answers it. If the first try failed
   because the secret was missing, click **Verify again**. The status then reads **Active**.

Do this before taking payments. Events published before the URL is first verified are stored but
never delivered (you can still read them with `GET /v1/events`). Webhooks open only after approval.

## Check it works

With the server running locally, send it a signed sample. This makes no API call.

```bash
export FIANTO_WEBHOOK_SECRET=whsec_...   # the CLI reads the shell, not .env
npx @fianto/cli trigger order.paid --forward-to http://localhost:3000/api/webhooks/fianto
# prints: → 200 order.paid (local sample)
```

For Express and Hono, forward to `http://localhost:3000/webhooks/fianto`. Then pay a real checkout
with test USDC on devnet (testing.md).

## Common mistakes

| Mistake | Fix |
|---|---|
| Marking the order paid on the `success_url` page or on `succeeded` | Fulfil only in `onOrderPaid`. Those signals come at confirmed, before the money is final |
| Taking `amount` from the request body | Look the price up on the server |
| `express.json()` registered before the Fianto routes | 500 `BodyAlreadyParsedError`. Move the Fianto routes first, or scope the parser (`app.use('/api', express.json())`). Adding `express.raw()` to the route does not help |
| Page with the button on another origin than `success_url` | The popup reports only to the `success_url` origin. Serve them from the same origin |
| `Cross-Origin-Opener-Policy: same-origin` on the button page | Use `same-origin-allow-popups`, or the result is `closed` while the payer may still be paying |
| Opening checkout after an `await` or `setTimeout` | Popup blockers stop it. Open it directly in the click (the SDK button does) |
| Checkout route answers 500 `internal_error` | Read what `onError` logged: wrong keys, account not approved, and other refusals are hidden from the browser |
| Webhook route answers 400 `invalid_webhook` | Read what `onVerificationError` logged: wrong secret, a body changed by middleware, or a clock more than 300 s off (webhooks.md) |
| `http` success or cancel URL | 400 `url_insecure`. Use `https` |
| Fulfilling twice when an event is delivered twice | Save `event.id` in the same transaction as the fulfilment |

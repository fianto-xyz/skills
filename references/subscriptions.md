# Subscriptions

Live pages: https://docs.fianto.xyz/developers/subscriptions.md,
https://docs.fianto.xyz/get-started/subscriptions-quickstart.md,
https://docs.fianto.xyz/concepts/subscription-lifecycle.md,
https://docs.fianto.xyz/concepts/subscriptions-program.md,
https://docs.fianto.xyz/developers/card-payments.md#card-subscriptions,
https://docs.fianto.xyz/merchants/card-subscriptions.md,
https://docs.fianto.xyz/developers/card-payments.md#paypal-subscriptions,
https://docs.fianto.xyz/merchants/paypal-payments.md#paypal-subscriptions,
https://docs.fianto.xyz/payers/paying-with-paypal.md#subscriptions-with-paypal,
https://docs.fianto.xyz/payers/cancel-a-subscription.md

A subscription charges the payer the same price every **30 days** (`MONTH`) or **365 days**
(`YEAR`). These are counted in days, not calendar months, and there are no other intervals. Say
"every 30 days", not "monthly", when you write payer-facing text. On your own site, subscriptions
need the API. Without code, a payment link or a shop can sell a recurring price too (no-code.md).

Contents: Steps · Events · Renewals · Cancel · Discount codes · Card subscriptions · PayPal
subscriptions · Money · Errors · Common mistakes

## Steps

**1. The merchant creates a recurring price in the dashboard.** Products → New product, billing
"Every month" or "Every year". The API cannot create or edit prices. Copy the price id
(`fian_price_…`, "Copy price ID") into an env variable such as `FIANTO_PRICE_PRO`.

**2. Create a subscription session.** `mode: 'subscription'` and the recurring `price_id`. **No**
`amount` and **no** `description`: the price sets them.

```ts
// app/api/checkout/route.ts
import { Checkout } from '@fianto/nextjs';
import { getUser } from '@/lib/auth'; // your own sign-in

export const POST = Checkout({
  createSession: async (request) => {
    const user = await getUser(request);
    if (!user) return new Response('Sign in first', { status: 401 });
    const priceId = process.env.FIANTO_PRICE_PRO;
    if (!priceId) return new Response('Plan not configured', { status: 500 });
    return {
      mode: 'subscription',
      order_id: `sub_${crypto.randomUUID()}`, // a new id for every sign-up
      price_id: priceId,
      customer_reference: user.id, // comes back as data.customer.reference
      success_url: 'https://shop.example/welcome',
      cancel_url: 'https://shop.example/pricing',
    };
  },
  onError: (error) => console.error(error),
});
```

In Express or Hono, return the same object from `checkout({ createSession })` and mount the routes
as in quickstart.md. Use `label="subscribe"` on the button. The `url`, reissue, cancel, redirect and popup rules are the
same as for one-time sessions (checkout.md). In redirect mode, after a subscription starts, the page
shows "You are subscribed" with links to the payer portal and does not open `success_url`.

**3. The plan gets ready.** The first session for a price creates its plan on Solana; Fianto signs
and pays for it. Until then the page shows the plan as preparing, with no pay button. Failed plan
creation is retried after 30 s, 2 min, 10 min and 1 h. A plan is tied to the price, the receiving
wallet and the fees: if any changes, new subscribers get a new plan and existing ones keep their
terms. At most 50 new plans per merchant in any 24 hours.

**4. Follow it through webhooks.** A subscription session creates **no order**, so there is no
`order.paid`. Grant access on `subscription.created`.

```ts
// app/api/webhooks/fianto/route.ts
import { Webhooks } from '@fianto/nextjs';

export const POST = Webhooks({
  secret: process.env.FIANTO_WEBHOOK_SECRET,
  // Dedupe on event.id in the same database transaction as each change.
  onSubscriptionCreated: async (event) => { /* grant access: event.data.id, event.data.customer.reference */ },
  onSubscriptionRenewed: async (event) => { /* extend access to event.data.current_period_end */ },
  onSubscriptionPastDue: async (event) => { /* warn the user; Fianto keeps retrying */ },
  onSubscriptionEnded: async (event) => { /* remove access; event.data.end_reason */ },
  onVerificationError: (error) => console.warn('rejected', error.reason),
  onError: (error, event) => console.error('failed', event.id, error),
});
```

## Events

| Event | What to do |
|---|---|
| `subscription.created` | First period paid (crypto: subscribe transaction finalized; card: first charge paid; PayPal: PayPal reported the first charge's capture completed, that is, PayPal has taken the money). Status `ACTIVE`. Grant access |
| `subscription.renewed` | A renewal was paid. Extend access to `data.current_period_end`. A `PAST_DUE` subscription is `ACTIVE` again |
| `subscription.payment_failed` | A counted renewal failure. `data.failure` = `{ reason, attempt_no, next_attempt_at }` |
| `subscription.past_due` | First counted failure of an `ACTIVE` subscription (sent once, with `payment_failed`). Warn the user |
| `subscription.cancel_scheduled` | It ends at the period end. `cancel_reason` is `MERCHANT_CANCELED` or `PAYER_CANCELED` |
| `subscription.cancel_withdrawn` | The payer resumed it. Keep access |
| `subscription.ended` | Status `ENDED` (final). Remove access. `end_reason`: `MERCHANT_CANCELED`, `PAYER_CANCELED` or `PAYMENT_FAILED`. Treat any other value as ended too |

Statuses: `ACTIVE`, `PAST_DUE`, `ENDED`. With `subscription.created`, the session also sends
`checkout.session.completed` if it was still open. Put the user's id in `customer_reference` or `metadata`, and keep your own
`order_id` → user map.

## Renewals (crypto)

- Fianto's charging key takes each renewal from the payer's wallet, within limits the on-chain
  Solana Subscriptions program enforces (at most the plan amount per period, only to the plan's
  destinations). Fianto pays the Solana fee.
- Tries: 2 minutes after the period ends, then 1 h, 6 h and 24 h after it.
- **Counted** failures: `INSUFFICIENT_FUNDS`, `DELEGATION_REVOKED`, `ACCOUNT_FROZEN`,
  `ACCOUNT_CLOSED`. Other failures retry every 5 minutes without using a try.
- 1st counted failure → `PAST_DUE`. 4th → `ENDED` with `end_reason: PAYMENT_FAILED`. A success
  brings it back to `ACTIVE`.
- A missed period is never charged later.

## Cancel from your server

```ts
import { Fianto } from '@fianto/sdk';
const fianto = new Fianto();

await fianto.subscriptions.cancel(subscriptionId, { at: 'period_end' }); // or { at: 'now' }
```

- `at` is required. `now` ends it at once (`subscription.ended`). `period_end` sets
  `cancel_at_period_end: true` and sends `subscription.cancel_scheduled`.
- Look the id up in your own records for the signed-in user. Never take it from the request body.
- **A merchant cancel is final and cannot be undone.** For crypto it changes nothing on Solana: it
  only stops Fianto charging. With `now`, a renewal already in flight can still land. A cancel
  refunds nothing.
- 409 `subscription_already_ended`: nothing to do. 503 `subscription_busy`: retry with the same
  idempotency key (the SDK does).
- Ask the user before cancelling a real subscription (security.md).

Payers can cancel themselves at **fianto.xyz/my** (the payer portal). It takes effect at the period
end and sends `subscription.cancel_scheduled` with `PAYER_CANCELED`. A card or PayPal subscriber
signs in there by email: see PayPal subscriptions below.

**Changing a price.** Prices are never edited. Add a new price for new subscribers; existing ones
keep paying the old one. Ending a recurring price in the dashboard cancels each of its active
subscribers at the end of their paid period, and cannot be undone.

## Discount codes

The payer can type a code on the checkout page. The coupon's duration decides which charges are
discounted: the first, the first N, or every charge. On the subscription, `amount`, `fee_amount`,
`total_amount` and `list_amount` keep the full-price terms; `discount` is `null` or
`{ code, duration: "once" | "repeating" | "forever", periods }`. On renewal events,
`period.amount_due` is the discounted price while the discount lasts.

## Card subscriptions

The merchant turns them on separately from card payments: **Payment methods** (sidebar, under
Settings) → **Card** → **Settings** tab → **Card subscriptions** switch (four more Stripe key
permissions and accepting an addendum). While they are off, `payment_methods: ['card']` on a
subscription session answers 422 `payment_method_unavailable`.

- Same integration: the same session, the same `subscription.*` events, the same cancel.
- The data reads `method: 'card'`, `gateway: 'stripe'`, `card` (`{ brand, last4 }`), `currency:
  'USD'`, fees `"0"`, `plan_id` `null`, `customer.wallet` `null`. Branch `method === 'card'`, then
  `method === 'paypal'`, then `else`.
- The card is saved in the merchant's Stripe account and charged every 30 or 365 days, in US
  dollars, with no Fianto fee and no network fee.
- Extra `failure.reason` values: `CARD_DECLINED`, `CARD_EXPIRED`, `CARD_UNUSABLE`,
  `AUTHENTICATION_REQUIRED` (these use a try), `GATEWAY_ERROR`, `GATEWAY_UNAVAILABLE` (these do not).
- A card subscriber gets emails about their subscription and signs in to fianto.xyz/my with their
  email and a code.

## PayPal subscriptions

PayPal subscriptions are a separate switch, **PayPal subscriptions**, on the Settings tab of the
merchant's PayPal page. A first PayPal connection starts with it off. The payer saves their PayPal
account once, and Fianto charges it each period, every 30 or 365 days. They are not open to every
merchant: the switch turns on only when the merchant's PayPal app may save payment methods, and for
live payments PayPal must approve that. A PayPal subscription session also needs at least $1.00,
today and on the list price. While PayPal cannot serve it, `payment_methods: ['paypal']` on a
subscription session answers 422 `payment_method_unavailable` with `method: "paypal"`.

- Same integration: the same session, the same `subscription.*` events, the same
  `POST /v1/subscriptions/{id}/cancel`.
- The data reads `method: 'paypal'`, `gateway: 'paypal'`, `card` `null`, `customer.wallet` `null`,
  and a charge's `payment.signature` `null`. In `GET /v1/subscriptions/{id}`, `paypal_account` is
  `{ email, saved_at, consent }`, or `null` when none is recorded.
- A failed charge's `failure.reason` uses the card names: `CARD_DECLINED`, `CARD_UNUSABLE` (these
  use a try), `GATEWAY_ERROR` or `GATEWAY_UNAVAILABLE` (these do not). `subscription.payment_failed` is sent for
  `CARD_DECLINED` and `CARD_UNUSABLE`.
  - `CARD_DECLINED` also covers PayPal's limit on payment attempts. The next try then waits a day,
    or comes at the period's last try if that is sooner: read `failure.next_attempt_at`.
  - `CARD_UNUSABLE` also covers a payer whose saved PayPal account PayPal no longer has. Fianto
    emails the payer to update PayPal.
  - `GATEWAY_UNAVAILABLE` also covers a merchant's PayPal app that may not save payment methods,
    and a saved PayPal account Fianto could not check with PayPal.
- When Fianto cannot charge the PayPal account for a renewal, it emails the payer "Update PayPal to
  keep paying" the merchant, with an **Update PayPal** button: "Update PayPal by" the date it gives,
  "or the subscription ends." Fianto sends its subscription emails to the email of the payer's PayPal
  account.
- **Cancelling.** The payer signs in to fianto.xyz/my by email, with the address Fianto's
  subscription emails go to. The page lists their PayPal subscriptions with the PayPal account's
  email, and a subscription's page offers Cancel, Keep (after a cancel) and **Update PayPal** when
  allowed. The payer can also use the link "Manage or cancel your subscription" in one of Fianto's
  subscription emails, or ask the merchant. The merchant cancels it from its page in **Subscriptions**, or your server calls
  `POST /v1/subscriptions/{id}/cancel`. The period already paid runs to its end when the payer
  cancels.

## Money (crypto)

When subscribing, the payer pays the first period's price, plus the service fee and the plan's
network fee when above zero. Each renewal takes the same total again: `total_amount` = `amount` +
`fee_amount` + `network_fee_amount`. Fianto pays the Solana fee and the account deposits. The
payer's USDC approval is shared across every subscription on that wallet: never tell a payer to
revoke it to stop one subscription.

## Errors

| Error | Fix |
|---|---|
| 400 `price_id_required` | Send the recurring `fian_price_…` id |
| 400 `amount_not_allowed` | Remove `amount` and `description` |
| 422 `price_not_recurring` | Use a recurring price, or `mode: payment` |
| 422 `price_ended` / `product_ended` | Use an active price |
| 409 `order_id_in_use` | Use a new `order_id` for each subscription session |
| 429 `plan_limit_reached` | 50 new plans in 24 hours (5 on devnet before approval). Try later |
| 503 `subscriptions_paused` | New subscriptions are paused. Try later |
| Page shows `subscription_plan_failed` | Create a new subscription session for the price to retry the plan |

## Common mistakes

- Waiting for `order.paid` on a subscription. It never comes: use `subscription.created`.
- Sending `amount` or `description` with `mode: 'subscription'`.
- Calling the plan "monthly" to payers. It is every 30 days.
- Cancelling with `at: 'now'` when the user wanted to keep access until the end of the period.
- Ending the old price to "change" a price. That cancels every subscriber on it.

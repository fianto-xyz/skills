# Subscriptions

Live pages: https://docs.fianto.xyz/developers/subscriptions.md,
https://docs.fianto.xyz/get-started/subscriptions-quickstart.md,
https://docs.fianto.xyz/concepts/subscription-lifecycle.md,
https://docs.fianto.xyz/concepts/subscriptions-program.md,
https://docs.fianto.xyz/merchants/card-subscriptions.md,
https://docs.fianto.xyz/payers/card-subscriptions.md

A crypto subscription charges one payer wallet the same USDC price every **30 days** (`MONTH`) or **365
days** (`YEAR`) — counted in days, not calendar months, and there are no other intervals. A card
subscription (see Card subscriptions below) uses the same intervals. A crypto subscription runs on the Solana
Subscriptions program (`De1egAFMkMWZSN5rYXRj9CAdheBamobVNubTsi9avR44`). Without code, a merchant sells
a recurring price through a payment link or a shop (concepts.md): each opens a subscription checkout.
From your own site or app, subscriptions need the API (this page).

## 1. Recurring price (dashboard only)

Create a product and a recurring price in the dashboard; copy its `fian_price_…` id (e.g. into
`FIANTO_PRICE_PRO`). The v1 API can **read** products/prices (`fianto.products.list()`,
`fianto.prices.list()`) but never create or edit them.

**Changing a price: add, don't end.** Prices are never edited. To charge a different amount, add a
new price and use it for new buyers. Keep the old price active for as long as its existing subscribers
should keep paying: adding a new price does not change what they pay. Ending a recurring price
(**End price** in the dashboard, on a recurring or a one-time price; **End product**
ends every price on the product) **cancels each of its active subscribers at the end of the period
they have paid for** (one `subscription.cancel_scheduled` each, `MERCHANT_CANCELED`), and it cannot be
undone. Ending the old price is not part of a price change: end it only when you mean to stop those
subscriptions at period end.

## 2. Subscription session

```ts
import { Checkout } from '@fianto/nextjs';

export const POST = Checkout({
  createSession: async () => {
    const priceId = process.env.FIANTO_PRICE_PRO;
    if (!priceId) return new Response('Plan not configured', { status: 500 });
    return {
      mode: 'subscription',
      order_id: `sub_${crypto.randomUUID()}`, // your own id for this sign-up
      price_id: priceId, // required; NO amount, NO description
      success_url: 'https://shop.example/welcome',
      cancel_url: 'https://shop.example/pricing',
    };
  },
  onError: (error) => console.error(error),
});
```

Put the signed-in user's id somewhere you will get back: `customer_reference` (echoed as
`data.customer.reference`) and/or `metadata`, and keep your own `order_id` → user mapping.

Errors: 400 `price_id_required`; 400 `amount_not_allowed` (you sent `amount` or `description`);
422 `price_not_recurring`; 429 `plan_limit_reached` (50 new plans per merchant in any 24 hours).

The `url`/reissue/cancel/redirect/popup rules are the same as for one-time sessions (checkout.md).
Use `label="subscribe"` on the button.

**A subscription session creates no order** — no `order.*` events. Follow it only through
`subscription.*` events and reads.

## 3. Plans (on-chain, automatic)

The first subscription session for a price creates its plan on Solana; fianto signs and pays for
it. Until it is on chain, the hosted page shows the plan as preparing (no pay button). Failed plan
creation retries after 30 s, 2 min, 10 min, 1 h, then fails (`subscription_plan_failed` on the
checkout page → create a new subscription session for the price to start a fresh attempt).

A plan is tied to price + receiving wallet + fee + treasury. If the merchant's wallet or the fee
changes, **new** subscribers get a new plan; existing subscribers keep paying the old wallet and fee.
An open subscription session whose link went out of date is cancelled by fianto
(`checkout.session.canceled`, payer sees `checkout_link_outdated`).

## 4. Follow it through webhooks

| Event | Do |
|---|---|
| `subscription.created` | Grant access (subscribe tx finalized, first period already paid) |
| `subscription.renewed` | Extend access to `data.current_period_end` |
| `subscription.payment_failed` | A counted failure; `data.failure.{reason, attempt_no, next_attempt_at}` |
| `subscription.past_due` | First counted failure — warn the user; fianto keeps retrying |
| `subscription.cancel_scheduled` | Ends at period end; `cancel_reason` says who |
| `subscription.cancel_withdrawn` | Payer resumed; keep access |
| `subscription.ended` | Remove access; `end_reason` `MERCHANT_CANCELED` / `PAYER_CANCELED` / `PAYMENT_FAILED` (the type also lists `PLAN_ENDED`/`PLAN_SUNSET`, unused today — treat any unknown reason as ended) |

Statuses: `ACTIVE`, `PAST_DUE`, `ENDED` (final). The same dedupe/at-least-once/unordered rules as
every webhook apply (webhooks.md).

## Renewals (crypto)

- fianto's charging key signs each renewal and pays its Solana network fee; the payer pays price + service fee + the plan's network fee.
- Attempts: 2 min after the period ends, then 1 h, 6 h, 24 h after it.
- **Counted** failures: `INSUFFICIENT_FUNDS`, `DELEGATION_REVOKED`, `ACCOUNT_FROZEN`, `ACCOUNT_CLOSED`.
  Other failures retry every 5 min without using an attempt — except a renewal refused because the
  payer already cancelled on Solana, which is recorded as the payer's cancel and not retried.
- 1st counted failure → `PAST_DUE` (`payment_failed` + `past_due`); 2nd/3rd → `payment_failed`;
  success → `ACTIVE` (`renewed`); **4th** → `ENDED`, `end_reason: PAYMENT_FAILED` (`payment_failed` +
  `ended`).
- No back-billing: a missed period is never charged later.

## 5. Cancel from your server

```ts
import { Fianto } from '@fianto/sdk';
const fianto = new Fianto();

await fianto.subscriptions.cancel(subscriptionId, { at: 'period_end' }); // or { at: 'now' }
```

- `at: 'now'` → ends at once, `subscription.ended` (`MERCHANT_CANCELED`).
- `at: 'period_end'` → `cancel_at_period_end: true`, `subscription.cancel_scheduled`. Asking again
  while scheduled sends no second event; if the payer scheduled it, your request still sets
  `merchant_cancel_requested: true` (`cancel_reason` stays `PAYER_CANCELED`), so your cancel stands
  even if the payer resumes.
- `at` is required (`validation_failed` `field: "at"` otherwise). 409 `subscription_already_ended` if
  already ended.
- Authorise it yourself: only cancel a subscription id that belongs to the signed-in user (look it up
  from your own records, not from the request body).

**A merchant cancel is final and, for crypto, changes nothing on Solana.** It only stops fianto charging; it
cannot be undone; the payer's on-chain subscription stays live; with `now` a renewal already in
flight can still land. The v1 API has no refund endpoint: refund a crypto payer by sending USDC from
your wallet yourself. The same wallet cannot re-subscribe to the same plan until the payer uses "Cancel on Solana"
in the payer portal and waits for the on-chain end; fianto then closes the ended subscription itself.

Payers can also cancel themselves (payer portal or another wallet app): ends at period end,
`subscription.cancel_scheduled` with `PAYER_CANCELED` (picked up within ~5 min if made outside the
portal).

## Card subscriptions

Switched on separately from card payments, by the merchant: Settings → Payment methods → **Card
subscriptions** (four more Stripe key permissions, accepting the Card payments addendum `card-sub-terms-v2`, Schedule 6
of https://fianto.xyz/terms#s6, and the password and two-factor code). While they are off,
`payment_methods: ['card']` on a subscription session → 422 `payment_method_unavailable`, and every
subscription is crypto.

- **Same integration.** The same `mode: 'subscription'` session with a recurring `price_id`, the same
  `subscription.*` events and `GET /v1/subscriptions/{id}`, the same cancel. A subscription checkout
  offers a card only when, among other conditions, card subscriptions are on, the price has not
  ended, and every charge (list and discounted) is whole cents from $1.00 to $999,999.99.
- **Consent.** The payer ticks a box agreeing to a sentence fianto writes from the session's figures;
  the subscription cannot start without it.
- **Charges.** fianto saves the card in the merchant's Stripe account and charges it every 30 or 365
  days (never "monthly"), 2 min after each period ends, in US dollars, with no fianto fee and no
  network fee. The money goes into the merchant's Stripe account.
- **Data.** `method: 'card'`, `gateway: 'stripe'`, `card` (`{ brand, last4 }`, newest saved card,
  either half can be null), `currency: 'USD'`, fees `"0"`, `plan_id` null, `customer.wallet` null;
  a charge's `payment.signature` is null. Branch `data.method === 'card'`, then `else` (older events
  have no `method` key and are crypto).

| `failure.reason` | Uses up an attempt? | What happens |
|---|---|---|
| `CARD_DECLINED` | Yes | Retried 1 h, 6 h and 24 h after the period ends: four attempts in all, as for crypto |
| `CARD_EXPIRED`, `CARD_UNUSABLE`, `AUTHENTICATION_REQUIRED` | Yes | The same card is not tried again; the payer is emailed to pay through their bank or add a card, and a new card brings the held retry forward |
| `GATEWAY_ERROR` | No | Retried at about 5 min, 30 min, 2 h, 8 h, 24 h, 48 h and 72 h, at most 8 sends to Stripe per period |
| `GATEWAY_UNAVAILABLE` | No | The merchant's Stripe connection cannot charge: retried after 1 h; if it lasts the whole period, the period is written off unpaid |

- **Ends** when the payer cancels (email link or `/my`: at the period end), the merchant cancels
  (dashboard or `POST /v1/subscriptions/{id}/cancel`), or the counted attempts run out
  (`PAYMENT_FAILED`). A cancel refunds nothing. After the end fianto removes the saved card from the
  merchant's Stripe customer, unless another of the merchant's live subscriptions uses it.
- **Payers** get emails about their card subscription (a receipt, bank confirmation and its reminder, a card
  to update or about to expire, a card update quoting what they agreed to, a reminder 7 days before a 365-day
  renewal or before the first full-price charge after a discount, a scheduled cancel, the end, a charge on the
  saved card that fianto did not make, and refunds), each with a link for one purpose (view,
  cancel, keep, pay or update the card), and can sign in to fianto.xyz/my with their email and a
  6-digit code (email sign-in is not served on the devnet sandbox).
- **Automatic refunds.** fianto refunds three kinds of card charge in full by itself: a first payment
  that started no subscription, a renewal pay-link payment that pays nothing, and a renewal charge
  that succeeded late after it was recorded as failed. None moves `refunded_amount` or sends
  `payment.refunded` (or any webhook event).
- Forcing a renewal from the dashboard works only on devnet, for an approved merchant.

## Money

For a crypto subscription: when subscribing the payer pays the first period's price + service fee (when >0) + the plan's flat
network fee in USDC (fixed per plan when it is created, currently 0.01 USDC; none on plans created
before it). fianto pays the Solana network fee and the deposit for the accounts the subscribe
transaction creates. Each renewal pulls the same total again: price + fee + network fee
(`total_amount` = `amount` + `fee_amount` + `network_fee_amount`). The shared
USDC approval is one per wallet and mint, across every Subscriptions-program subscription: never tell
a payer to revoke it to stop one subscription.

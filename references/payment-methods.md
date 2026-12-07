# Payment methods: wallet, card, PayPal, transfer

Live pages: https://docs.fianto.xyz/developers/card-payments.md,
https://docs.fianto.xyz/merchants/card-payments.md, https://docs.fianto.xyz/merchants/card-subscriptions.md,
https://docs.fianto.xyz/merchants/paypal-payments.md, https://docs.fianto.xyz/payers/paying-with-paypal.md,
https://docs.fianto.xyz/get-started/how-money-moves.md, https://docs.fianto.xyz/payers/paying-with-fianto.md,
https://docs.fianto.xyz/merchants/pay-by-transfer.md,
https://docs.fianto.xyz/payers/paying-with-fianto.md (sections "Scan to pay with your phone", "Paying by transfer"),
https://docs.fianto.xyz/developers/webhooks/events.md#transfers, https://docs.fianto.xyz/developers/errors.md

Your code is the same for every method. You create one checkout session, and the payer picks how to
pay on Fianto's page. You only choose which methods to allow, with `payment_methods`.

Contents: Choosing methods · Crypto wallet · Card through Stripe · PayPal · Pay by transfer (and a
transfer that did not arrive) · Scan to pay · One handler for every method · Common mistakes

## Choosing methods

`payment_methods` on `POST /v1/checkout-sessions` is optional: one to three different values of
`crypto`, `card` and `paypal`. Leave it out to offer every method the merchant turned on. Each value
you leave out is not offered: `["card"]` is card alone, `["paypal"]` PayPal alone, `["card", "paypal"]`
both without crypto, `["crypto"]` crypto alone. On a one-time session, `crypto` covers both a wallet
payment and Pay by transfer. Card types need `@fianto/sdk` 0.7.0 or later, PayPal types 0.9.0 or
later.

Once the merchant connects PayPal, a session without `payment_methods` offers PayPal too. If the
merchant's server is not ready for PayPal payments yet, send `payment_methods: ['crypto', 'card']` to
keep PayPal off its checkouts. The dashboard warns about this when a merchant with an active API key
connects PayPal.

```ts
import { Fianto, isFiantoError } from '@fianto/sdk';

const fianto = new Fianto();

const terms = {
  mode: 'payment',
  amount: '10.00',
  description: 'Order order_1001',
  success_url: 'https://shop.example/thank-you',
  cancel_url: 'https://shop.example/cart',
} as const;

try {
  await fianto.checkoutSessions.create({ ...terms, order_id: 'order_1001', payment_methods: ['card'] });
} catch (err) {
  if (isFiantoError(err, 'payment_method_unavailable')) {
    // No card can be offered. The refused create made nothing, so retry the same order_id with crypto.
    await fianto.checkoutSessions.create({ ...terms, order_id: 'order_1001', payment_methods: ['crypto'] });
  } else {
    throw err;
  }
}
```

- **422 `payment_method_unavailable`** (`field: "payment_methods"`, extra key `method`, SDK
  `err.method`) answers a list without `crypto` when none of its methods can serve this checkout.
  `method` is `"card"` when the list holds `card`, else `"paypal"`. The refused create makes no
  session and no order, so retry the same `order_id` with a list that holds `crypto`. A list that
  holds `crypto`, or no `payment_methods`, is never refused with this code.
- To tell the payer, "Card payment is not available for this checkout." or "PayPal payment is not
  available for this checkout." is enough. From 0.9.0 the SDK's checkout handler sends the right one
  of the two, picked by `method`.
- To change the methods of an existing order, use a new `order_id`.

## Crypto wallet

The payer connects a Solana wallet that can sign (such as Phantom or Solflare) and signs **one**
transaction. It sends the price to the merchant's wallet and, when above zero, the service fee and
the network fee to Fianto's treasury. Fianto co-signs as fee payer, so the payer needs USDC only, no
SOL. The payer needs an existing, unfrozen USDC token account. An exchange account cannot sign this
payment: the payer uses Pay by transfer instead (below).

On events and API objects: `gateway: "solana"`, `method: "crypto"`, `currency: "USDC"`, and
`payment.signature` is the Solana transaction signature. A finalized crypto payment cannot be
reversed.

## Card through Stripe

The merchant connects their **own** Stripe account in the dashboard (sidebar, under Settings:
**Payment methods** → **Card** → **Settings** tab → **Cards through Stripe** → **Connect Stripe**: a
restricted key with the listed permissions, then the publishable and restricted keys), and ticks
**Card payments**. You write no Stripe code. The
payer pays in Stripe's checkout embedded in Fianto's page, in US dollars, 1:1 with the USDC price.
The money goes into the merchant's Stripe account and never passes through Fianto.

A card is offered only when all of these hold:

- the checkout is open and not limited to crypto;
- it is a one-time payment, or a subscription with card subscriptions on (subscriptions.md);
- the amount is whole cents, from $1.00 to $999,999.99 (Fianto's own limits);
- the session can still stay open the 31 minutes a Stripe checkout needs;
- the merchant is approved and not suspended, and its Stripe connection is active with card
  payments on. So a merchant not approved yet is never offered a card, on mainnet or devnet.

What a card payment looks like:

- No Fianto fee and no network fee: `fee_amount` and `network_fee_amount` are `"0"`, `total_amount`
  equals `amount`, `currency` is `"USD"`. Stripe takes its own fees in the merchant's Stripe account.
- `gateway: "stripe"`, `method: "card"`, `card: { brand, last4 }` (either half can be null),
  `signature`, `slot`, `block_time` and `customer.wallet` are `null`. Every key of `customer` is
  null when Stripe gave no email.
- It is created `SUCCEEDED` as soon as Stripe reports the checkout paid. The order is `PAID` and
  `order.paid` is sent at that moment. There is no confirmed step.
- It is not final: the merchant can refund it and the cardholder can dispute it
  (refunds-and-disputes.md).
- On a session that would offer a card or PayPal at a discounted price, the discounted `amount` is
  rounded down to whole cents and `discount_amount` grows to match.
- A card charge on an order already paid is refunded in full automatically, and
  `order.duplicate_payment` carries `duplicate: { signature: null, amount, gateway: "stripe" }`.

In the SDK, `Payment` is `CryptoPayment | CardPayment | PaypalPayment`. Narrow on `method` before
you read `signature` or `card`.

## PayPal

PayPal is a third way to pay. The merchant connects their **own** PayPal app in the dashboard
(sidebar, under Settings: **Payment methods** → **PayPal** → **Settings** tab → **Connect PayPal**),
by pasting the app's **Client ID** and **Secret** from PayPal Developer. Only the account owner can
do it, and only once the account is approved. A first connection starts with **PayPal payments**
on. Your server uses the same calls and the same events as for crypto and card. Fianto creates its
own webhook in the merchant's PayPal app when they connect. The merchant's steps are on
https://docs.fianto.xyz/merchants/paypal-payments.md.

The payer picks **PayPal** on Fianto's page and pays with their PayPal account, in PayPal's own
window, in US dollars. They need no wallet and no USDC. The money goes straight into the merchant's
own PayPal account. Fianto never holds it and takes no fee on it.

PayPal is offered only when all of these hold:

- the merchant is approved and not suspended (on devnet too: before approval, no PayPal);
- PayPal is connected and needs no fix, and **PayPal payments** is on;
- the amount is more than $0 and in whole cents;
- the checkout was not limited to other ways to pay;
- for a subscription: the merchant's **PayPal subscriptions** switch is on, the PayPal app may save
  payment methods, and the price is at least $1.00 (subscriptions.md).

Payment links, the shop and invoices offer PayPal too when these hold. A PayPal sale through a
payment link or the shop reads `payment.method: "paypal"` in its events.

What a PayPal payment looks like:

- No Fianto fee and no network fee: `fee_amount` and `network_fee_amount` are `"0"`, `total_amount`
  equals `amount`, `currency` is `"USD"`.
- `gateway: "paypal"`, `method: "paypal"`. `signature`, `slot`, `block_time`, `card` and
  `customer.wallet` are `null`. `customer.email` is the email of the payer's PayPal account.
- The payment is paid, and `order.paid` is sent, once PayPal reports its capture completed (PayPal
  has taken the money).
- PayPal can refuse a payment, for example when it is over a PayPal limit or PayPal's fraud tools
  stop it. Then no payment is recorded, and the payer can try PayPal again or pay another way.
- PayPal can hold a payment until the merchant acts in their own PayPal account. Fianto emails the
  merchant, and the payment is paid (`order.paid`) once PayPal releases it. A subscription payment
  PayPal holds the same way is emailed at most once a day for each reason PayPal gives, unless the
  merchant's PayPal connection changes, so the merchant usually gets one email a day, not one per
  payment (one-time payments still get one email each); the subscriber gets no email.
- When a refund the merchant made fails before PayPal finishes it, Fianto emails the merchant
  (refunds-and-disputes.md).
- It is not final: the merchant can refund it, and the buyer can open a dispute with PayPal
  (refunds-and-disputes.md). Refunds, disputes and the PayPal balance are dashboard only. The v1 API
  has no endpoint for them.
- When a PayPal payment arrives on an order already paid, Fianto automatically asks PayPal to refund
  it in full. `order.duplicate_payment` carries `duplicate: { signature: null, amount, gateway:
  "paypal" }`. Fianto retries that request, and a refund PayPal never makes is left for a person to
  sort out.

While the PayPal connection needs a fix (refused keys, a lost webhook), new PayPal payments pause and
the dashboard's **Needs attention** and Overview strip say "Fix PayPal", which opens PayPal's
**Settings** tab. A PayPal dispute waiting for the merchant's answer adds to the same
"1 dispute needs a response" line as a card dispute. After a disconnect, a merchant who took PayPal
payments keeps the Method column and filter on Payments.

When the merchant closes their Fianto account, a PayPal dispute waiting for their answer stops the
close, as a card dispute does. One PayPal is still deciding does not: the checklist says "Follow
them in your PayPal account after closing." Running PayPal subscriptions ("Cancel them, or wait
until they end.") and a connected PayPal ("PayPal is connected": "Disconnect PayPal in Payment
methods.") also stop the close.

If PayPal stops accepting the merchant's keys for good (PayPal shows "Needs a fix"), the merchant
can still disconnect PayPal, as long as no PayPal payment, refund, saved PayPal account or
subscription charge is left undecided and no PayPal subscription is still running. A payment PayPal
refused less than 3 hours ago counts as undecided: for those 3 hours Fianto checks that no other try
of the same payment went through.

With working keys the same rule holds: a payment PayPal refused in the last 3 hours keeps PayPal
connected until 3 hours after the refusal. Fianto first checks it with PayPal and records the payment
if it went through.

An open PayPal dispute never stops a disconnect. After the disconnect Fianto no longer follows it, so
the merchant answers it in their PayPal account. If the merchant connects the same PayPal account
again, Fianto lists its disputes at once and records what changed meanwhile. With keys of another
PayPal account they stay unfollowed.

**Test mode.** On devnet the merchant connects the keys of a PayPal **sandbox** app; on mainnet the
keys of a live PayPal app. Each refuses the other kind. There is no test payment button for PayPal.
To try your route without a payment, send a signed PayPal sample (testing.md).

## Pay by transfer

The payer sends USDC from an exchange (such as Binance or Coinbase) or from any wallet that cannot
connect to the page. The merchant turns nothing on, and your code changes nothing.

**When the checkout offers it.** The page shows **Transfer** ("From an exchange or a wallet that
can't connect") below **Crypto wallet** and **Card** when all of these hold:

- the checkout is a one-time payment (never a subscription);
- it takes crypto (`payment_methods` includes `crypto`, or is left out; `["card"]` excludes it);
- it is open, and the merchant's account can take payments;
- Fianto can pay the Solana network costs of the transfer at that moment;
- at least 20 minutes are left before the session's 24-hour limit.

It works for every one-time checkout: yours, a shop purchase, a payment link and an invoice's Pay
page. It works in Test mode too, with devnet test USDC.

**What the payer does:**

1. Chooses **Transfer**, types an email if asked (required only for a shop purchase or a link that
   requires one), and presses **Get transfer details**.
2. The page shows "Send exactly" (the total in USDC), the network (Solana), the token (USDC) and a
   one-time Solana address for this checkout, with copy buttons and a QR code.
3. Sends exactly that amount of **USDC on the Solana network** within the window: 60 minutes,
   shorter only near the session's 24-hour limit. If the exchange takes its fee from the amount,
   the payer adds the fee so the full total arrives. Anything sent on another network, or another
   token, cannot be recovered.
4. If only part arrives, the page shows "Received so far" and how much more to send to the same
   address. From the first part on, the other ways to pay are locked.
5. When the total has arrived, the page says "Transfer received. Confirming on Solana…", then shows
   the receipt, "Payment received". The payer can close the page and reopen the link to see the
   status.

If nothing arrives, the checkout ends about 5 minutes after the window does ("This payment request
expired"); the payer starts a new checkout.

**Where the money goes.** Fianto forwards the money from the one-time address. When the total arrived
in the window, the price goes to the merchant's receiving wallet and the Fianto fee and network fee to
Fianto, as in a wallet payment. Fianto pays the Solana fees of the forwards. Money that did not pay
the order is forwarded to the merchant's wallet in full, with no fee, and becomes a **refund item**.

**Outcomes:**

| What happened | What the merchant gets |
|---|---|
| The total arrived in the window | The payment, as for a wallet payment |
| More than the total arrived | The payment, and an "Overpaid" refund item for the extra |
| The window ended before the total arrived | A "Short" refund item for what arrived. The order stays unpaid |
| Money arrived after the window | A "Late" refund item. Fianto watches the address for 90 days (hourly for 7 days, then daily) |
| The order was also paid another way | A "Duplicate" refund item |
| SOL was sent to the address | A "SOL sent" refund item, counted in SOL |
| The sending wallet is one Fianto has blocked | Nothing until Fianto's staff release it. If they keep it held, the order stays unpaid |

**The merchant refunds refund items; Fianto does not.** How: refunds-and-disputes.md.

**In your code**, a payment by transfer is an ordinary crypto payment: `checkout.session.completed`
and `order.paid` as usual, `gateway: "solana"`, `method: "crypto"`, and `signature` is Fianto's
forward from the one-time address (not a transfer from the payer). `customer.wallet` is `null`;
`customer.id` is set only when the payer gave an email. There is no transfer-specific field in v1.
Each refund item sends one `transfer.refund_due` (typed callback `onTransferRefundDue` from
`@fianto/sdk` 0.8.0; with 0.7.0 it reaches `onEvent`). In the dashboard the payment reads "Crypto ·
Transfer".

### A customer says their transfer did not arrive

Work through this with the merchant. Do not promise a recovery the docs do not state.

1. **Find the checkout.** Ask for the order or the checkout link. Reopening the link shows its status:
   still waiting, part received ("Received so far"), paid, or expired.
2. **Check what was sent.** It must be **USDC on the Solana network**, to the address that checkout
   showed. Anything sent on another network (for example a BNB Smart Chain or Ethereum withdrawal
   from the exchange) or another token cannot be recovered.
3. **Check the amount.** Exchanges often take their fee from the withdrawal. If less than the total
   arrived before the window ended, the order stays unpaid and the money becomes a "Short" refund
   item.
4. **Check the timing.** Money that arrived after the window is a "Late" refund item (the address is
   watched for 90 days).
5. **Look in the dashboard.** **Payments** → **Transfer refunds** lists every item with its checkout
   and the customer's email. If an item is there, the money reached the merchant: they send it back
   and click **Mark refunded** (refunds-and-disputes.md). If the payment went through, it is in
   **Payments** as "Crypto · Transfer".
6. **Held for screening.** If the sending wallet is one Fianto has blocked, the page says "Your
   transfer window has ended. Checking what arrived…" and nothing happens until Fianto's staff
   release it. Contact support@fianto.xyz.
7. If nothing shows anywhere, ask the customer for the transaction id from the exchange and check it
   on a Solana explorer.
8. If the customer sent to the merchant's own wallet address instead of a checkout's transfer
   address, it is not a checkout payment at all. The merchant can record it in the dashboard
   (**Payments** → **Recorded transfers**) and count it toward an invoice (invoices.md).

## Scan to pay (Solana Pay)

On a one-time checkout, the page also shows a QR code under the Pay button ("or scan with your
wallet"). The payer scans it with a phone wallet that supports Solana Pay (on a phone, **Open in
wallet app**), and approves "Pay <total> USDC to <shop>" there. Fianto builds the same transaction
and co-signs it as fee payer, so the payer needs no SOL; the payer's wallet sends it to Solana, and
Fianto follows it like any other payment.

It is a checkout-page option, not an API: you create the same session and get the same `order.paid`
(`method: "crypto"`). A scan the payer never finished does not show in your payments. A
subscription has no QR code. The codes `solana_pay_unavailable` (409, the session is a
subscription) and `solana_pay_key_invalid` (404, a malformed or unknown code, or one from a link that
was reissued) are answered to the payer's wallet, never to your server; they are in the SDK's
`ErrorCode` from 0.8.0.

## One handler for every method

```ts
import { money } from '@fianto/sdk';
import { createWebhookHandler } from '@fianto/sdk/handlers';

declare function fulfil(orderId: string, note: string): Promise<void>; // your own code

export const POST = createWebhookHandler({
  onOrderPaid: async (event) => {
    const { order_id, total_amount, currency } = event.data;
    if (event.data.payment.method === 'card') {
      await fulfil(order_id, `${money.format(total_amount, currency)} by card`);
    } else if (event.data.payment.method === 'paypal') {
      await fulfil(order_id, `${money.format(total_amount, currency)} with PayPal`);
    } else {
      // Crypto, including Pay by transfer. Events stored before card payments have no `method` key.
      await fulfil(order_id, `${money.format(total_amount, currency)}, Solana ${event.data.payment.signature}`);
    }
  },
});
```

Keep the three branches in this order everywhere: `card`, then `paypal`, then `else` for crypto.
Code that still has the old rule (`=== 'card'`, then `else`) sends a PayPal payment into the crypto
branch, where `signature` is null. Add the PayPal branch before the merchant connects PayPal.

## Common mistakes

| Mistake | Fix |
|---|---|
| Testing `method === 'crypto'` | Old events have no `method`. Test `=== 'card'`, then `=== 'paypal'`, then `else` |
| A PayPal payment lands in the crypto branch with `signature: null` | Add `else if (method === 'paypal')` before the `else` |
| Writing Stripe Checkout or Stripe webhook code | Not needed. Fianto runs Stripe's checkout with the merchant's key and sends its own events |
| Writing PayPal buttons or PayPal webhook code | Not needed. Use the same Fianto session and events. Fianto creates its own webhook in the merchant's PayPal app |
| 422 `payment_method_unavailable` with `method: "paypal"` | PayPal is not connected or needs a fix, PayPal payments is off, the merchant is not approved, or the amount is not whole cents. Retry the same `order_id` with a list that holds `crypto`, or ask the merchant to check PayPal in the dashboard |
| Expecting a card for $0.50 or $12.345 | Cards need whole cents from $1.00. Leave crypto on |
| Trying cards or PayPal before approval | Never offered before approval, on devnet too |
| Reading `customer.wallet` to find who paid by transfer | It is `null`. Use your own `order_id`, `customer_reference` or the email |
| Assuming Fianto refunds a transfer overpayment | The merchant refunds it (refunds-and-disputes.md) |
| Refunding a transfer to the address the payment signature shows | That is Fianto's one-time address. Ask the payer where to send it |
| Telling a payer they can send from any network | Only USDC on Solana. Other networks or tokens cannot be recovered |

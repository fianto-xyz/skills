# Payment methods: wallet, card, transfer

Live pages: https://docs.fianto.xyz/developers/card-payments.md,
https://docs.fianto.xyz/merchants/card-payments.md, https://docs.fianto.xyz/merchants/card-subscriptions.md,
https://docs.fianto.xyz/get-started/how-money-moves.md, https://docs.fianto.xyz/payers/paying-with-fianto.md,
https://docs.fianto.xyz/merchants/pay-by-transfer.md,
https://docs.fianto.xyz/payers/paying-with-fianto.md (sections "Scan to pay with your phone", "Paying by transfer"),
https://docs.fianto.xyz/developers/webhooks/events.md#transfers, https://docs.fianto.xyz/developers/errors.md

Your code is the same for every method. You create one checkout session, and the payer picks how to
pay on Fianto's page. You only choose which methods to allow, with `payment_methods`.

Contents: Choosing methods · Crypto wallet · Card through Stripe · Pay by transfer (and a transfer
that did not arrive) · Scan to pay · One handler for every method · Common mistakes

## Choosing methods

`payment_methods` on `POST /v1/checkout-sessions` is optional: `["crypto"]`, `["card"]` or
`["crypto", "card"]`. Leave it out to offer every method the merchant turned on. On a one-time
session, `crypto` covers both a wallet payment and Pay by transfer. Card types need
`@fianto/sdk` 0.7.0 or later.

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

- **422 `payment_method_unavailable`** (`field: "payment_methods"`, extra key `method: "card"`, SDK
  `err.method`) answers `["card"]` when no card can serve this checkout. The refused create makes no
  session and no order. `["crypto", "card"]` or no `payment_methods` is never refused for card.
  "Card payment is not available for this checkout." is enough to tell the payer.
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

The merchant connects their **own** Stripe account in the dashboard (Settings → Payment methods →
**Cards through Stripe** → **Connect Stripe**: a restricted key with the listed permissions, then
the publishable and restricted keys), and ticks **Card payments**. You write no Stripe code. The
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
- On a session that would offer a card at a discounted price, the discounted `amount` is rounded
  down to whole cents and `discount_amount` grows to match.
- A card charge on an order already paid is refunded in full automatically, and
  `order.duplicate_payment` carries `duplicate: { signature: null, amount, gateway: "stripe" }`.

In the SDK, `Payment` is `CryptoPayment | CardPayment`. Narrow on `method` before you read
`signature` or `card`.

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
    } else {
      // Crypto, including Pay by transfer. Events stored before card payments have no `method` key.
      await fulfil(order_id, `${money.format(total_amount, currency)}, Solana ${event.data.payment.signature}`);
    }
  },
});
```

## Common mistakes

| Mistake | Fix |
|---|---|
| Testing `method === 'crypto'` | Old events have no `method`. Test `=== 'card'`, then `else` |
| Writing Stripe Checkout or Stripe webhook code | Not needed. Fianto runs Stripe's checkout with the merchant's key and sends its own events |
| Expecting a card for $0.50 or $12.345 | Cards need whole cents from $1.00. Leave crypto on |
| Trying cards before approval | Never offered before approval, on devnet too |
| Reading `customer.wallet` to find who paid by transfer | It is `null`. Use your own `order_id`, `customer_reference` or the email |
| Assuming Fianto refunds a transfer overpayment | The merchant refunds it (refunds-and-disputes.md) |
| Refunding a transfer to the address the payment signature shows | That is Fianto's one-time address. Ask the payer where to send it |
| Telling a payer they can send from any network | Only USDC on Solana. Other networks or tokens cannot be recovered |

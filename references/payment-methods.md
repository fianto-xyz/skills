# Payment methods: wallet, card, transfer

Live pages: https://docs.fianto.xyz/developers/card-payments.md,
https://docs.fianto.xyz/merchants/card-payments.md, https://docs.fianto.xyz/merchants/card-subscriptions.md,
https://docs.fianto.xyz/get-started/how-money-moves.md, https://docs.fianto.xyz/payers/paying-with-fianto.md,
https://docs.fianto.xyz/developers/webhooks/events.md (see "Reading the payloads" and "Transfers")

Your code is the same for every method. You create one checkout session, and the payer picks how to
pay on Fianto's page. You only choose which methods to allow, with `payment_methods`.

Contents: Choosing methods · Crypto wallet · Card through Stripe · Pay by transfer · Scan to pay ·
One handler for every method · Common mistakes

## Choosing methods

`payment_methods` on `POST /v1/checkout-sessions` is optional: `["crypto"]`, `["card"]` or
`["crypto", "card"]`. Leave it out to offer every method the merchant turned on. Card types need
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
payment.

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

This is new: the `transfer.refund_due` event and its SDK callback need `@fianto/sdk` 0.8.0 or
later (`@fianto/*` 0.8.0, which includes the CLI's `trigger transfer.refund_due`). Earlier SDKs
pass the event only to `onEvent`. What the docs state today:

- Pay by transfer is offered only on **one-time** payment sessions (`mode: payment`) whose
  `payment_methods` include crypto (or leave it out). Never on subscriptions, never on `["card"]`.
- A payment made by transfer is an ordinary crypto payment in your code: `order.paid` as usual,
  `gateway: "solana"`, `method: "crypto"`, with its `signature`. It has no payer wallet, so
  `customer.wallet` is `null`, and `customer.id` is set only when the payer gave an email. The v1 API
  has no transfer-specific `method`, `gateway` or field.
- When money of a transfer reached the merchant's wallet that the payer is owed back (they sent too
  much, too little, too late, twice, or sent SOL), Fianto sends `transfer.refund_due` once per
  refund item. **The merchant refunds the payer; Fianto does not.** Handling it:
  refunds-and-disputes.md.

The docs do not describe the payer's screens for Pay by transfer, where the transfer is sent, or
how long a payer has. Do not state any of that to a user; say it is not documented and link
https://docs.fianto.xyz/developers/webhooks/events.md#transfers.

Not the same thing: **recorded transfers**. USDC that a customer sends straight to the merchant's
wallet with no checkout at all (for example from an exchange) is not a payment in Fianto. The
merchant records it in the dashboard and can count it toward an invoice (invoices.md).

## Scan to pay (Solana Pay)

The public docs do not describe a scan-to-pay or Solana Pay option on the checkout page. The SDK's
`ErrorCode` (0.8.0) lists `solana_pay_key_invalid` and `solana_pay_unavailable`, with no
documented meaning. Do not describe this option to users or build on it. Treat any payment as the
crypto payment it reports (`method: "crypto"`).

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

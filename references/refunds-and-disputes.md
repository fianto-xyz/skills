# Refunds, disputes and money owed back

Live pages: https://docs.fianto.xyz/merchants/refunds-and-disputes.md,
https://docs.fianto.xyz/merchants/paypal-payments.md#refunds-and-disputes,
https://docs.fianto.xyz/merchants/invoices-manage.md, https://docs.fianto.xyz/merchants/orders-and-payments.md,
https://docs.fianto.xyz/merchants/recorded-transfers.md, https://docs.fianto.xyz/merchants/pay-by-transfer.md,
https://docs.fianto.xyz/developers/card-payments.md#keep-a-refund-total,
https://docs.fianto.xyz/developers/webhooks/events.md (sections "Payments", "Orders", "Transfers")

**The v1 API has no refund endpoint and no dispute endpoint.** Refunds are made by the merchant, in
the dashboard or from their own wallet. Your server only follows them through webhooks. An agent
never sends money or makes a refund: tell the merchant what to do (security.md).

Contents: Refund a card payment · Refund a PayPal payment · Refund a crypto payment · Disputes ·
Refunds Fianto makes by itself · Keep a refund total · A payer who paid by transfer is owed money ·
An overpaid invoice · Common mistakes

## Refund a card payment

The merchant does it in the dashboard:

1. **Payments** → open the payment → **Refund**.
2. Enter the **Amount** in dollars (at least $0.01, partial refunds allowed), an optional reason
   and note. Confirm with password (and code).
3. Follow it in the payment's **Refunds** rows. "Pending at Stripe" means Stripe holds it until the
   Stripe balance covers it.

Facts to tell the merchant: Stripe sends it back to the card; Stripe says the customer sees it
"approximately 5-10 business days later, depending upon the bank"; Stripe's processing fees are not
returned. While Fianto is still sending a refund, do not also refund in the Stripe Dashboard, or the
customer can be refunded twice. The Stripe key needs "Charges and Refunds: Write".

## Refund a PayPal payment

A PayPal payment is not final. The merchant refunds it in the dashboard, and the money goes back
through their PayPal account:

1. **Payments** → open the PayPal payment. Its **PayPal** section has a **Refund** button.
2. The dialog, "Refund this PayPal payment", asks for the **Amount (USD)** and a **Reason (only you
   see it)**.
3. While PayPal has not finished the refund, the page says it was "sent to PayPal, waiting for
   PayPal. Do not also refund it in PayPal."

The payment's **Refunds** list shows each refund with its status ("Waiting for PayPal", "Pending at
PayPal", "Refunded", "Taken back by PayPal", "Failed", "Cancelled", "Refunded in PayPal" or "Reversed
by dispute"), and "From PayPal" or "From a dispute" when it was not made from Fianto. "Refunded in
PayPal" (confirmed with Fianto's team) is taken off what is left to refund but not added to
`refunded_amount`.

A refund the merchant makes in PayPal's own dashboard is recorded too. With invoices on, a PayPal
refund gets a credit note. A refund made in PayPal that completes while the payment has an open, lost
or accepted dispute gets no credit note: it counts as the dispute's money. Each refund that moves the payment's `refunded_amount` sends
`payment.refunded` with `refund.gateway: "paypal"`. A PayPal refund's `refund.id` is a UUID.

A refund the merchant made that PayPal has not finished can still fail. Then `refunded_amount`
does not go up, and Fianto emails the merchant "A PayPal refund failed" so they can refund it
again or contact the customer.

## Refund a crypto payment

Fianto never holds crypto, so it cannot refund it. A refund is USDC the merchant sends from their
receiving wallet to the wallet that paid.

- On a payment with an invoice or payment request: open the document and use **Record a refund**
  → **Send it from your wallet**. Fianto builds the transfer, the merchant signs it with the
  receiving wallet, Fianto pays the Solana fee, checks it on Solana and adds a credit note.
- If the merchant already sent it: **Record a refund** → **I already sent it**, and paste the
  transaction signature.
- Otherwise the merchant sends the USDC back from their own wallet.

A recorded crypto refund moves the payment's `refunded_amount` and sends `payment.refunded` with
`refund.gateway: "solana"`, like a card refund.

## Disputes

Card and PayPal payments only. A cardholder disputes with their bank; a PayPal buyer opens a dispute
with PayPal. The merchant answers or accepts it on the dashboard's **Disputes** page, which lists
card and PayPal disputes together with a Method column (for cards, the Stripe key needs "Disputes:
Write" and "Files: Write"; for PayPal, answering here needs the Disputes feature of the merchant's
PayPal app). A merchant who already refunded a PayPal payment can answer its dispute with "I already
refunded it" and pick that refund (offered only once PayPal completed one). While PayPal waits for
the buyer, the dispute stays `under_review` and its page says "Waiting for" "The customer".
`dispute.id` starts with `fian_dsp_` for a card dispute and `fian_ppd_` for a PayPal
one. Your server gets `payment.disputed` when it opens and each time its status changes:

`data` = `{ payment, dispute: { id, status, amount, due_by } }`. `status` is `needs_response`,
`under_review`, `won`, `lost`, `accepted` (counts as lost) or `closed` (for a card dispute, an
inquiry closed without a chargeback, or prevented). While a dispute is open, the payment cannot be
refunded outside it. A lost dispute moves `refunded_amount` and sends `payment.refunded` with
`dispute_lost`; a rare late win sends it with `reversed`.

## Refunds Fianto makes by itself

- A **card** charge that cannot pay its checkout (a charge on an order already paid, the wrong
  amount, a second charge, or a replaced checkout) is refunded in full automatically.
  `order.duplicate_payment` carries `duplicate: { signature: null, amount, gateway: "stripe" }`.
- A **PayPal** payment on an order already paid: Fianto automatically asks PayPal to refund it in
  full. `order.duplicate_payment` carries `duplicate: { signature: null, amount, gateway: "paypal" }`.
  Fianto retries that request, and a refund PayPal never makes is left for a person to sort out.
- A **PayPal** subscription charge taken twice (a second PayPal charge for the same payment): Fianto
  automatically asks PayPal to refund the second charge in full. The subscription's payment is not
  touched: no `refunded_amount` move and no webhook. A dispute on the second charge is listed in
  the dashboard with no payment linked to it. When Fianto sees that PayPal made a second order for one
  period, it also looks for the other charge in the merchant's PayPal account about three hours later,
  if the merchant's PayPal app has Transaction Search on. Tell merchants to keep PayPal's "Block
  accidental payments" setting on: it stops a customer being charged twice for one period.
- Three kinds of card-subscription charge are refunded automatically too. These move no
  `refunded_amount` and send no webhook.
- A **crypto** duplicate (`order.duplicate_payment` with a `signature`) is not refunded: the USDC is
  in the merchant's wallet, and the merchant sends it back if it was a mistake.

## Keep a refund total

`payment.refunded`: `data` = `{ payment, refund: { id, amount, applied_amount, status, gateway } }`.
It fires every time the payment's `refunded_amount` moves, for crypto, card and PayPal payments, and
only then. A refund
never changes the payment's `status`: a refunded payment stays `SUCCEEDED`.

| `refund.status` | What happened | `refunded_amount` |
|---|---|---|
| `succeeded` | A refund succeeded | up by `applied_amount` |
| `dispute_lost` | A card or PayPal dispute was lost, or its amount went up | up by `applied_amount` |
| `failed` | A refund that had succeeded failed later (a card one up to 30 days after) | down by `applied_amount` |
| `reversed` | A lost dispute was won late, or its amount went down | down by `applied_amount` |

Use `refundDelta` (`@fianto/sdk/webhooks`, 0.7.0+). It returns the signed move as a `bigint`. Add it
once per event id:

```ts
import { createWebhookHandler } from '@fianto/sdk/handlers';
import { refundDelta } from '@fianto/sdk/webhooks';

declare const db: {
  transaction: (fn: (tx: {
    firstTime: (eventId: string) => Promise<boolean>;
    addRefunded: (paymentId: string, delta: bigint) => Promise<void>;
  }) => Promise<void>) => Promise<void>;
}; // your own storage

export const POST = createWebhookHandler({
  onPaymentRefunded: async (event) => {
    await db.transaction(async (tx) => {
      if (!(await tx.firstTime(event.id))) return; // once per event id
      await tx.addRefunded(event.data.payment.id, refundDelta(event.data)); // + or -
    });
  },
});
```

- The current figure is `GET /v1/payments/{id}` (`refunded_amount`, `refund_status`: `none`,
  `partial` or `full`). Seed your total from it once, then add each event. If your total differs
  while none of that payment's events is in flight, re-seed it.
- Sum by event id. Never pair or dedupe by `refund.id`: one card refund can be two `succeeded`
  events with the same `refund.id`. `refund.id` is a card refund's `fian_ref_…`, a PayPal refund's
  UUID, a recorded crypto refund's id, or the dispute's id (`fian_dsp_…` or `fian_ppd_…`) for
  `dispute_lost` and `reversed`. One exception: a refund made in PayPal while the payment has a lost
  or accepted dispute is published as `dispute_lost` with its own refund id (a UUID), but only when
  it raises `refunded_amount`; otherwise nothing is published. `refund.gateway` is `stripe`,
  `paypal` or `solana`.
- Never sum `refund.amount`. It can be more than the figure moved. `applied_amount` is the move.
- Never undo a `dispute_lost` when a `reversed` arrives; they need not be equal.
- Never order events by `timestamp`.
- `refundDelta` throws `RefundStatusError` (`unknown_refund_status`) for a status your SDK does not
  know: upgrade `@fianto/sdk`.

## A payer who paid by transfer is owed money

With Pay by transfer (payment-methods.md), money that did not pay the order (an overpayment, a short
or late transfer, a duplicate, or SOL) is forwarded to the merchant's wallet in full, with no fee.
Fianto records a **refund item** for it and sends `transfer.refund_due`. Fianto does not send this
money back. The merchant refunds the payer.

**Steps for the merchant (dashboard):**

1. **Payments** → **Transfer refunds** tab (Overview's strip says, for example, "1 transfer refund
   to make"; **Needs attention** has **Open Transfer refunds**). Filter "To refund".
2. Read the row: **Amount**, **Reason** ("Overpaid", "Short", "Late", "Duplicate" or "SOL sent"),
   the **Checkout** it came from and the **Customer**'s email when they gave one.
3. Ask the customer where to send it. The item does not name the wallet the money came from, and the
   customer may have sent it from an exchange: use the email on the item or the one they write from.
4. Send the amount back from the merchant's own wallet.
5. Click **Mark refunded** and confirm. There is no undo. It needs the Owner, Admin or Finance role;
   a Viewer has no **Action** column.

For a "Short" item the order stays unpaid: to buy, the customer pays again on a new checkout.

**In your code:**

```json
{
  "refund_item": { "id": "fian_tri_…", "kind": "overpaid", "amount": "2000000", "created_at": "2026-11-30T10:00:00.000Z" },
  "checkout_session_id": "fian_cs_…",
  "order_id": "order_1001",
  "payer_email": "ada@example.com"
}
```

| `kind` | Meaning | What it tells you |
|---|---|---|
| `overpaid` | More than the total arrived | The order is paid as usual (`order.paid`). The extra is owed back |
| `short` | The window ended before the total arrived | Nothing was paid. The amount that arrived is owed back |
| `late` | Money arrived after the window (watched for 90 days) | That money is owed back |
| `duplicate` | The order was paid another way | This transfer is owed back |
| `sol` | SOL was sent | The SOL is owed back. `amount` is in **lamports** (9 decimals) |

- `amount` is USDC base units (6 decimals) for every kind but `sol`. There is no `currency` key:
  read the unit from `kind`. Use `usdc.format(amount)` for a USDC item. The SDK has no SOL
  formatter; never pass a `sol` amount to `money.format`.
- `order_id` is your own order id. `payer_email` is present only when the payer gave one (the key is
  missing otherwise, not `null`). The payload has no payment, signature or wallet.
- Sent exactly once per item, when the item is released to the merchant. An item held for
  screening sends nothing until it is released. A redelivery repeats the same event id. Save both
  the event id and `refund_item.id`.
- It goes to the endpoint of the application the checkout session belongs to.
- Needs `@fianto/sdk` 0.8.0 or later for `onTransferRefundDue`. Older SDKs pass it to `onEvent`.

```ts
import { usdc } from '@fianto/sdk';
import { createWebhookHandler } from '@fianto/sdk/handlers';

declare const db: {
  transaction: (fn: (tx: {
    firstTime: (key: string) => Promise<boolean>;
    addRefundTask: (task: Record<string, string | null>) => Promise<void>;
  }) => Promise<void>) => Promise<void>;
}; // your own storage

export const POST = createWebhookHandler({
  onTransferRefundDue: async (event) => {
    const item = event.data.refund_item;
    await db.transaction(async (tx) => {
      if (!(await tx.firstTime(event.id)) || !(await tx.firstTime(item.id))) return;
      await tx.addRefundTask({
        orderId: event.data.order_id,
        kind: item.kind,
        amount: item.amount,
        shown: item.kind === 'sol' ? `${item.amount} lamports` : usdc.format(item.amount),
        email: event.data.payer_email ?? null,
      });
    });
  },
});
```

Record a task for the merchant; never send money from code. The v1 API has no refund endpoint and no
way to mark an item refunded: the merchant sends the money and marks it in the dashboard. Never send
a refund to the address in the payment's `signature`: that is Fianto's forward from the one-time
address, not the payer's wallet.

## An overpaid invoice (recorded transfers)

This is a different flow. When a customer sends USDC straight to the merchant's wallet (for example
from an exchange) and the merchant records it against an invoice, transfers that pay more than the
total make the invoice **Paid** with the rest shown as overpaid. The merchant sends the extra back
from their wallet to the sender's wallet, then opens the transfer and clicks **Return the excess**
with the transaction signature. No webhook event is documented for that return (invoices.md).

## Common mistakes

- Promising a refund through the API. There is none.
- Telling a payer "you were not charged" after `FAILED` or `EXPIRED`. Check the payment and the
  dashboard's "Money moved" first.
- Counting `refund.amount` instead of `applied_amount`.
- Formatting a `sol` refund item as USDC.
- Refunding a card in the Stripe Dashboard while Fianto is still sending the same refund.
- Refunding a PayPal payment in PayPal while the page says it is "waiting for PayPal".

# How Fianto works (for explaining it to people)

Live pages: https://docs.fianto.xyz/get-started/what-is-fianto.md,
https://docs.fianto.xyz/get-started/how-money-moves.md, https://docs.fianto.xyz/get-started/do-i-need-a-developer.md,
https://docs.fianto.xyz/concepts/fees.md, https://docs.fianto.xyz/concepts/finality.md,
https://docs.fianto.xyz/concepts/payment-lifecycle.md, https://docs.fianto.xyz/concepts/subscription-lifecycle.md,
https://docs.fianto.xyz/payers/what-it-costs.md, https://docs.fianto.xyz/payers/get-help.md,
https://docs.fianto.xyz/merchants/pay-by-transfer.md, https://docs.fianto.xyz/payers/paying-with-paypal.md

Use this to answer "how does it work?", "who pays what?" and "why hasn't my order updated?" for a
developer, a merchant or a payer.

Contents: Who does what · A crypto payment · A card payment · A PayPal payment · Fees ·
Subscriptions · What Fianto is not · Short answers · Ids

## Who does what

| Who | Does |
|---|---|
| Merchant | Owns the Fianto account, the receiving wallet, the products and prices, for cards their own Stripe account, and for PayPal their own PayPal app and account |
| Developer | Writes the checkout route, the pay button and the webhook route |
| Payer | Pays on Fianto's checkout page, from a Solana wallet, by card or with PayPal. Manages subscriptions at fianto.xyz/my (a card or PayPal subscription after signing in by email) |
| Fianto | Hosts the checkout, sends the payer's signed transaction to Solana and follows it, runs Stripe's checkout with the merchant's own key, offers PayPal with the merchant's own PayPal app (the money goes into the merchant's PayPal account; Fianto never moves it), sends webhooks, charges renewals |

## A crypto payment

```
Payer clicks Pay -> your server creates a checkout session -> { id, url }
        |
Fianto's checkout page: the payer's wallet signs ONE transaction
        |   price -> merchant's wallet
        |   service fee + network fee (when above zero) -> Fianto's treasury
        v
Fianto sends it to Solana -> CONFIRMED  (the payer sees "Payment received")
                          -> FINALIZED  (order PAID, webhook order.paid -> your server fulfils)
```

- **Nothing is held in between.** The money goes straight from the payer to the merchant in one
  transaction.
- **USDC on Solana only** for crypto. The payer needs USDC and an existing USDC token account, no
  SOL: Fianto pays the Solana fee.
- **Confirmed, then finalized.** A confirmed block can still be rolled back; a finalized one cannot.
  The payer is shown success at confirmed. The merchant is told at finalized. That gap is why the
  `success_url` page must say "confirming" and why fulfilment waits for `order.paid`.
- A finalized crypto payment cannot be reversed. A refund is USDC the merchant sends back.

## A card payment

Once the merchant connects their own Stripe account and turns **Card payments** on, the checkout
can offer a card (whole cents, $1.00 to $999,999.99, approved merchant). The payer pays in Stripe's
checkout inside Fianto's page, in US dollars, 1:1 with USDC. The money goes into the merchant's
Stripe account. It is paid at once (no confirmed step), and it can be refunded by the merchant or
disputed by the cardholder (refunds-and-disputes.md).

## A PayPal payment

Once the merchant connects their own PayPal app and **PayPal payments** is on, the checkout can
offer PayPal (amount more than $0.00 and in whole cents, approved merchant; for a subscription,
PayPal subscriptions on and at least $1.00). The payer pays with their PayPal account, in PayPal's
own window, in US dollars. The money goes into the merchant's own PayPal account, and Fianto never
moves it. It is paid once PayPal reports its capture completed (PayPal has taken the money). It is
not final: the merchant can refund it, and the buyer can open a dispute with PayPal
(refunds-and-disputes.md).

## Other ways to pay on one-time checkouts

On one-time checkouts a payer can also pay by **transfer** (from an exchange or a wallet that cannot
connect) or **scan to pay** with a phone wallet that supports Solana Pay (payment-methods.md).

## Fees

| When | Price | Service fee | Network fee (USDC) | Solana fee (SOL) |
|---|---|---|---|---|
| One-time crypto payment | Payer → merchant | Payer, when above zero | Payer | Fianto |
| One-time card payment | Payer → merchant's Stripe (USD) | None | None | None |
| One-time PayPal payment | Payer → merchant's PayPal (USD) | None | None | None |
| Subscribing (crypto) | Payer, first period | Payer, when above zero | Payer, when the plan carries one | Fianto, plus the account deposits |
| Each renewal (crypto) | Taken from the payer's wallet | Taken with it | Taken with it | Fianto |

- **The service fee** is a percentage of the price set by Fianto, 0 % during the beta. It is added
  on top of the price, rounded down in the payer's favour, and fixed when the session is created.
  The checkout always shows a "Fianto fee" line ("0.00" when there is none).
- **The network fee** is a flat fee in USDC, currently 0.01 USDC, paid by the payer on top. It is
  not the Solana fee, which Fianto pays.
- **The merchant receives the full price** on crypto. On a card payment, Fianto takes nothing;
  Stripe charges its own fees in the merchant's Stripe account. On a PayPal payment, Fianto takes
  nothing either; the checkout's breakdown has a "PayPal fee" row that reads "Paid by" and the
  merchant's name.
- In the API: `amount` = price, `fee_amount` = service fee, `network_fee_amount` = network fee,
  `total_amount` = what the payer paid.

## Subscriptions

- Every 30 days (`MONTH`) or 365 days (`YEAR`). Days, not calendar months.
- The payer signs once to subscribe; the first period is charged in that transaction. Fianto then
  takes each renewal, within limits the Solana Subscriptions program enforces.
- Terms never change for an existing subscriber. To charge more, add a new price for new
  subscribers.
- Crypto renewals: a renewal is tried 2 minutes after the period ends, then 1 h, 6 h and 24 h after.
  The 4th counted failure ends it. Missed periods are never billed later.
- By card (when the merchant turns card subscriptions on): the card is saved in the merchant's
  Stripe account and charged every 30 or 365 days, with no Fianto fee.
- With PayPal (when the merchant turns PayPal subscriptions on; not open to every merchant): PayPal
  runs the subscription. The payer approves it in PayPal, PayPal charges their PayPal account every
  30 or 365 days, and Fianto records each payment. Nothing is saved with Fianto.
- Payers see and cancel subscriptions at **fianto.xyz/my**. Their cancel takes effect at the period
  end. A merchant's cancel is final. A PayPal subscriber signs in to fianto.xyz/my by email (the
  address Fianto's subscription emails go to) to cancel, uses the link "Manage or cancel your
  subscription" in one of those emails, or cancels in their PayPal account (subscriptions.md).

## What Fianto is not

- **Not a custodian.** Crypto goes to the merchant's wallet, card money to the merchant's Stripe
  account, PayPal money to the merchant's PayPal account.
- **No refund endpoint** (nor for disputes, balances, payouts, customers or payment links).
- **Not live before review.** Every merchant is approved by Fianto first. Before that, only Test
  mode on devnet works, on part of the API.
- **Not one key for both networks.** The live secret works only on mainnet, the test secret only on
  devnet.
- **Not an email service for payers.** Fianto emails a shop buyer their delivery (a PayPal buyer
  too), a card or PayPal subscriber about their subscription, and a receipt for a one-time card or
  PayPal payment through a payment link. A PayPal payer's receipt goes to their PayPal account's
  email address, or else to the address they gave. It does not email documents, crypto payment-link
  receipts or invoice links, and it sends no email for any other one-time PayPal payment (one your
  own code's checkout session takes).

## Short answers

| Question | Answer |
|---|---|
| "The payer saw success but my order is not paid" | Normal for a few moments on crypto: success shows at confirmed, `order.paid` comes at finalized. If it stays pending, check the webhook URL is verified, and read the order with `retrieveByOrderId` |
| "The popup closed. Did they pay?" | Unknown. Check the order. Never say they were not charged |
| "Can I refund through the API?" | No. Crypto: the merchant sends USDC back from their wallet (the dashboard can build it for an invoiced payment). Card: refund in the dashboard; Stripe sends it to the card. PayPal: refund in the dashboard; it goes back through the merchant's PayPal account |
| "Can a card or PayPal payment be disputed?" | Yes. The merchant answers or accepts it on the dashboard's Disputes page. `payment.disputed` tells your server |
| "Why does the payer pay more than my price?" | On crypto, the service fee (when above zero) and the 0.01 USDC network fee are added on top |
| "Can I change a subscriber's price?" | No. Add a new price for new subscribers |
| "The payer paid twice" | `order.duplicate_payment`. Crypto: the USDC is in the merchant's wallet; refund it by hand. Card: Fianto refunds the duplicate in full by itself. PayPal: Fianto automatically asks PayPal to refund it in full |
| "My code treats a PayPal payment as crypto" | It branches `=== 'card'`, then `else`. Add `else if (method === 'paypal')` before the `else` (payment-methods.md) |
| "Can a customer pay from an exchange?" | Yes, on one-time checkouts: **Transfer** on the checkout page. They send USDC on Solana to a one-time address (payment-methods.md) |
| "A payer paid by transfer and sent too much" | The order is paid, and an "Overpaid" refund item (`transfer.refund_due`) appears. The merchant sends the extra back and marks it refunded (refunds-and-disputes.md) |
| "A customer sent money from an exchange and says it did not arrive" | Follow the checklist in payment-methods.md ("A customer says their transfer did not arrive") |
| "Can I test without real money?" | Yes: devnet with a test key and test USDC (testing.md) |
| "Can I sell without code?" | Yes: a payment link or a shop (no-code.md) |
| "Webhooks arrive with `order_id` `plink_…` or `shop_…`" | Payment-link or shop sales, on the Shop application's endpoint. Read `metadata.source` |
| "Who does the payer contact?" | The shop, for payments and refunds. support@fianto.xyz for the checkout page or the portal |

## Ids

`fian_app_` application · `fian_sk_live_` mainnet secret · `fian_sk_test_` devnet secret · `whsec_`
webhook secret · `fian_cs_` checkout session · `fian_ord_` order · `fian_pay_` payment ·
`fian_cus_` customer · `fian_sub_` subscription · `fian_plan_` on-chain plan · `fian_price_` price ·
`fian_inv_` document · `fian_xpay_` recorded transfer · `fian_ref_` card refund · `fian_dsp_` card
dispute · `fian_ppd_` PayPal dispute ·
`fian_tri_` transfer refund item · `evt_` event · `req_` request id. `order_id` is always the
merchant's own id.

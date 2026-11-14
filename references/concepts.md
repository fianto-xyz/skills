# How fianto works (for explaining to people)

Live pages: https://docs.fianto.xyz/get-started/what-is-fianto.md,
`/get-started/how-money-moves.md`, `/concepts/{finality,fees,payment-lifecycle,subscription-lifecycle,subscriptions-program}.md`,
`/payers/{paying-with-fianto,paying-by-card,what-it-costs,your-subscriptions,get-help}.md`,
`/merchants/{shop,payment-links,card-payments,card-subscriptions,refunds-and-disputes}.md`,
`/payers/card-subscriptions.md`,
`/developers/{shop-sales,payment-link-sales,card-payments}.md`

Use this to answer "how does it work?", "who pays what?" and "why hasn't my order updated?" for
developers, merchants and their customers (payers).

## The people involved

| Who | Does |
|---|---|
| **Merchant** | Owns the fianto account, the receiving wallet, products and prices (dashboard at merchant.fianto.xyz); for cards, their own Stripe account |
| **Developer** | Writes the three pieces: checkout route, pay button, webhook route |
| **Payer** | Pays on fianto's hosted checkout page from their own Solana wallet, or by card when the merchant takes cards; manages subscriptions at fianto.xyz/my |
| **fianto** | Hosts checkout, broadcasts the payer's signed transaction, follows it to finality, sends webhooks, charges subscription renewals; for a card, opens Stripe's checkout with the merchant's own Stripe key and records the payment once Stripe reports it paid |

## A one-time crypto payment, end to end

```
Payer clicks Pay ──► your server: POST /v1/checkout-sessions ──► { id, url }
        │
        ▼
fianto checkout page ── payer's wallet signs ONE transaction:
        │                  price ──► merchant's wallet
        │                  service fee + network fee (if > 0) ──► fianto treasury
        ▼
fianto broadcasts it ──► CONFIRMED  (payer sees "Payment complete")
                     ──► FINALIZED  (order PAID, webhook order.paid ──► your server fulfils)
```

- **Non-custodial.** The money goes straight from payer to merchant in one transaction; nothing is
  held in between. fianto only broadcasts what the payer signed.
- **USDC on Solana** for crypto: no other tokens or chains. Cards are the other rail (below).
- **Confirmed vs finalized** (crypto). The payer is shown success at *confirmed*; the merchant is told only at
  *finalized*, because a confirmed block can still be rolled back and a finalized one cannot. This
  gap is why a success page must say "confirming" and why fulfilment waits for `order.paid`.

## A card payment

Once the merchant connects their own Stripe account (Settings → Payment methods) and turns **Card
payments** on, checkout can offer a card beside the wallet. It offers one only when all of these hold:

- the checkout is open, was not limited to crypto, and is a one-time payment or, with card
  subscriptions on, a subscription (more conditions apply: see subscriptions.md);
- the amount is whole cents, from $1.00 to $999,999.99 (fianto's own limit, not Stripe's);
- the checkout can still stay open the 31 minutes a Stripe checkout needs;
- the merchant is approved and not suspended, and its Stripe connection is active with card payments on.

Then:

- The payer pays in Stripe's checkout embedded in fianto's page, with no redirect, in **US dollars,
  1:1 with USDC**. They need no wallet and no USDC.
- The money goes into the **merchant's own Stripe account** (fianto opens the card checkout with the
  merchant's Stripe key; it never passes through fianto), then Stripe's balance and payouts.
- fianto takes **no fee** on a card payment and the payer pays no network fee: `fee_amount` and
  `network_fee_amount` are `"0"`, `total_amount` = `amount`, `currency` `"USD"`. Stripe charges its
  own fees in the merchant's Stripe account, and the payer's own bank may add a fee of its own (for
  example a foreign exchange fee).
- A one-time card payment is created `SUCCEEDED` as soon as Stripe reports its checkout complete and
  paid: no `PROCESSING` or `CONFIRMED` step. The order becomes `PAID` and `order.paid` is sent at
  that moment.
- **Not final.** The merchant can refund it from the dashboard, and the cardholder can dispute it with
  their bank. Neither changes the payment's `status`: a refund that succeeds, or a lost dispute,
  counts in its `refunded_amount` (and `refund_status`), and `payment.refunded` is sent only when that
  figure moves; a dispute sends
  `payment.disputed` when it opens and each time its status changes.
- The $1.00 floor is fianto's: it sits above Stripe's 0.50 USD minimum so that it also covers the higher
  minimums Stripe sets for other settlement currencies (https://docs.stripe.com/currencies.md).

## Who pays what

| When | Price (USDC) | Service fee (USDC) | Network fee (USDC) | Solana network fee (SOL) | Account deposit (SOL) |
|---|---|---|---|---|---|
| One-time crypto payment | Payer → merchant | Payer, when > 0 | Payer, when > 0 | fianto | None |
| One-time card payment | Price in USD: payer → merchant's Stripe account | None | None | None | None |
| Starting a subscription | Payer, first period | Payer, when > 0 | Payer, when the plan carries one | fianto | fianto |
| Each renewal | Pulled from payer's wallet | Pulled with it, when > 0 | Pulled with it, when the plan carries one | fianto | None |

Crypto payers need only USDC, no SOL. fianto closes ended subscriptions itself; there is no reclaim
step. On a card payment the merchant pays nothing **to fianto**; Stripe's own fees are charged in the
merchant's Stripe account.

- On crypto, the merchant receives the **full price**; fianto's service fee (a percentage of the price set by
  fianto, 0 % during the beta; rounded down in the payer's favour) is **added on top** and paid by the
  payer. The checkout page always shows a "Fianto fee" row ("0.00" when there is none). The fee is
  fixed when the session is created.
- The **network fee** is a flat fee in USDC (a fianto setting, currently 0.01 USDC) that the payer
  pays on top, to fianto's treasury in the same transfer as the service fee. One-time payments carry
  it since 2026-10-29, fixed on the order when its checkout is created (a checkout opened earlier
  carries `"0"`); a subscription carries its plan's, fixed when the plan is created (older plans
  `"0"`). It is not the Solana network fee (SOL), which fianto pays.
- In the API: `amount` = price, `fee_amount` = fee, `network_fee_amount` = network fee,
  `total_amount` = `amount` + `fee_amount` + `network_fee_amount` = what the payer paid (base units),
  on sessions, orders, payments and subscriptions.
- The payer needs an existing, unfrozen USDC token account, and enough USDC (no SOL); the
  wallet must be able to sign a transaction without sending it.

## Subscriptions

- Every 30 days (`MONTH`) or 365 days (`YEAR`) — days, not calendar months.
- The payer signs once to subscribe (first period charged in that transaction). After that, fianto's
  charging key takes each renewal within limits the Solana Subscriptions program enforces: at most
  the plan amount per period, only to the plan's destinations, nothing after the subscription is
  cancelled on Solana or expired.
- Terms are fixed on chain: amount and interval never change for an existing subscriber, and they
  keep paying the wallet and fee they subscribed with.
- Each renewal is tried 2 min after the period ends, then 1 h, 6 h and 24 h after it; the 4th
  counted failure (insufficient funds, revoked approval, frozen or closed account) ends it. Missed periods are never billed later.
- **By card**, once the merchant switches card subscriptions on: fianto saves the card in the
  merchant's Stripe account and charges it every 30 or 365 days, in US dollars, with no fianto fee and
  no network fee. Declines are retried on the same 1 h / 6 h / 24 h schedule; an expired or unusable
  card, or one the bank wants confirmed, is not tried again and the payer is emailed a link to pay or
  add a card. Details: subscriptions.md.
- Payers see and cancel their subscriptions at **fianto.xyz/my** (sign in with the wallet; free; a
  card subscriber signs in with their email and a 6-digit code, not on the devnet sandbox).
  A payer's cancel takes effect at period end. A merchant's cancel is final and does not end the
  on-chain subscription.

## Selling without code: shops and payment links

A merchant can also sell from the dashboard, with no integration:

- a **shop**, a page of their own at `https://<name>.fianto.xyz`;
- **payment links**, made under **Tools → Payment links**: a reusable link
  `https://checkout.fianto.xyz/l/<16 characters>` that sells one catalog price (one-time or recurring).

Both are dashboard-only: no v1 endpoint, SDK call or API key creates, lists or reads them. Their checkout
sessions belong to the merchant's **"Shop" application**, made by the first shop, the first checkout a payment
link opens (opening an open link starts its checkout at once) or the first written invoice. A written
invoice's **Pay** checkouts belong to it too. It has no secret, so v1 never returns these sales; they reach code only through that application's
webhook URL (settable in Developers), with the usual event types. Tell them apart:

| Sale | `order_id` | `metadata` |
|---|---|---|
| Shop | `shop_<uuid>` | `{ "source": "shop", "shop_slug": "<name>" }` |
| Payment link | `plink_<uuid>` | `{ "source": "payment_link", "payment_link": "<the link's 16-character code>" }` |
| Written invoice's Pay | `inv_<document id>_<uuid>` | no `source` |

A handler on the merchant's own application never receives them. Payment links send the payer no email.

## What fianto is not

- Not a custodian: crypto goes straight to the merchant's wallet and card money into the merchant's own
  Stripe account.
- **No refund endpoint in the v1 API** (nor for disputes, balances or payouts). A crypto refund is USDC
  the merchant sends from their own wallet; a card payment is refunded from the dashboard, and Stripe
  sends it back to the card.
- **Test keys are per network.** Devnet is a sandbox with test USDC and its own secret `fian_sk_test_…` (same app id; created on the dashboard in Test mode). A valid live key on devnet or a valid test key on mainnet → 401 `api_key_wrong_network` (a fabricated or revoked key → `invalid_api_credentials`). With a test key and no `network` / `FIANTO_NETWORK` set, the SDK/CLI infer devnet (0.6.0+); older SDKs need `network: 'devnet'` / `FIANTO_NETWORK=devnet`. Other testing: signed samples, `test.event`, self-hosted/local backends.
- Not live before review: every merchant account is approved by an admin before it gets a live key or takes real
  payments. Before approval it can try devnet with a test key, on part of the API (testing.md).
- fianto emails a payer only in two cases: a shop sale's delivery (to the email given at checkout) and a
  card subscriber's emails about their card subscription; no mail leaves the devnet sandbox. Otherwise
  the email a payer enters is shared with the merchant. On mainnet each paid payment gets a document
  in the merchant's name (an invoice or a payment receipt; `invoice.issued`), whose PDF the payer can
  download from the checkout page's receipt when it is ready there (up to 30 days after paying) and in
  the payer portal at fianto.xyz/my.

## Common questions, short answers

| Question | Answer |
|---|---|
| "The payer saw success but my order isn't paid" | On crypto, normal for a few moments: success shows at confirmed, `order.paid` comes at finalized. If it stays pending, check the webhook URL is verified and read the order with `retrieveByOrderId` |
| "The popup closed — did they pay?" | Unknown. Check the order; never tell them they weren't charged |
| "Can I refund through fianto?" | Not through the API. Crypto: send USDC from the merchant wallet to the payer's wallet. Card: the merchant refunds from the payment's page in the dashboard (password step); Stripe sends it back to the card, and the customer sees it "approximately 5-10 business days later, depending upon the bank" (Stripe). Stripe's processing fees are not returned |
| "Can a card payment be disputed?" | Yes: the cardholder disputes it with their bank, and the merchant answers or accepts it on the dashboard's Disputes page. `payment.disputed` tells your server; a lost dispute counts in `refunded_amount` and, when it moves that figure, sends `payment.refunded` (`dispute_lost`). While a dispute is open the payment cannot be refunded outside it |
| "Why is the payer charged more than my price?" | On crypto: the service fee is added on top (when above zero), and so is a flat network fee in USDC (currently 0.01 USDC): on every one-time payment since 2026-10-29 and on every subscription charge whose plan carries one, the first included; fianto pays the Solana network fee and account deposits |
| "Can I change a subscriber's price?" | No; add a new price for new subscribers. Existing ones keep their terms |
| "The payer paid twice" | `order.duplicate_payment`. Crypto: the USDC is in the merchant's wallet — refund by hand. Card: fianto refunds the duplicate charge in full automatically (`duplicate.gateway: "stripe"`) |
| "Can I test without real money?" | Yes, on devnet: `new Fianto({ network: 'devnet' })` or `FIANTO_NETWORK=devnet`, a `fian_sk_test_…` key, test USDC (faucet link on the checkout page). Before approval too, on part of the API (testing.md). Also `fianto trigger` samples or a self-hosted/local backend |
| "Can I create a payment link through the API?" | No. Payment links are made in the dashboard only; from code, create a checkout session |
| "Webhooks arrive with `order_id` `plink_…` or `shop_…`" | Payment-link or shop sales, sent to the merchant's Shop application endpoint; read `metadata.source` |
| "Who does the payer contact?" | The shop, for payments and refunds; support@fianto.xyz for the checkout page or portal |

## Ids at a glance

`fian_app_` application · `fian_sk_live_` mainnet app secret · `fian_sk_test_` devnet app secret · `whsec_` webhook secret · `fian_cs_` checkout
session · `fian_ord_` order · `fian_pay_` payment · `fian_cus_` customer · `fian_sub_` subscription ·
`fian_plan_` on-chain plan · `fian_price_` price · `fian_ref_` card refund · `fian_dsp_` card dispute ·
`evt_` event · `req_` request id. `order_id` is
always the merchant's own id.

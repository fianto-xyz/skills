# Selling without code: payment links, a shop, communities, discount codes

Live pages: https://docs.fianto.xyz/get-started/do-i-need-a-developer.md,
https://docs.fianto.xyz/merchants/payment-links.md, https://docs.fianto.xyz/merchants/payment-links-create.md,
https://docs.fianto.xyz/merchants/shop.md, https://docs.fianto.xyz/merchants/shop-communities.md,
https://docs.fianto.xyz/merchants/shop-apps.md, https://docs.fianto.xyz/merchants/coupons.md,
https://docs.fianto.xyz/developers/payment-link-sales.md, https://docs.fianto.xyz/developers/shop-sales.md,
https://docs.fianto.xyz/merchants/paypal-payments.md#when-paypal-is-offered

A merchant does not need a developer to sell from a payment link or a Fianto shop. Code is needed
only to take payments on their own site or app (quickstart.md), or to react to these sales in their
own systems (the last section).

Contents: Which to use · Payment links · A shop · Community access · Discount codes · Getting these
sales into your code · Common mistakes

## Which to use

| Goal | Use |
|---|---|
| Sell one price, share a link in chat, email or social posts | A payment link |
| A small store page with several products, delivery messages and emails to buyers | A shop at `<name>.fianto.xyz` |
| Give buyers a Telegram or Discord seat | A shop product or a payment link with community access |
| Bill one client for work done | An invoice (invoices.md) |
| Checkout on your own site or app | The API (quickstart.md) |

None of these has a v1 endpoint or SDK method: they are made in the dashboard only.

## Payment links

A reusable address, `https://checkout.fianto.xyz/l/<16 characters>`, that sells exactly one price of
one product. A one-time price makes a one-time payment; a recurring price makes a subscription.

**Steps (merchant, dashboard):**

1. Sidebar **Tools** → **Payment links** → **New payment link**. Choose "New product" (made in the
   same dialog) or "Existing price".
2. Optional, under **Advanced options**: "Ask for email" (don't ask, optional, required), "After
   payment, send them to" (an `https` address of yours), "Ends on a date", and "Ends when full" (1 to
   10,000 paid payments).
3. Copy the link and share it. The link's page also offers a QR code ("Scan to pay.") and **Open as
   a customer**.

What to know:

- Each opening starts a fresh checkout. The payer pays from a wallet, by card when card payments
  are on, or with PayPal when PayPal payments are on. On crypto, fees are added as on any checkout.
- Statuses: Open, Closed (you closed it), Unavailable (its price or product ended), Ended (end date
  passed), Full (limit reached). Only Open takes payments. You close and reopen a link; you cannot
  delete it.
- There is no cart and no quantity. To charge another amount, make a new link.
- Fianto sends the payer no email about a crypto payment through a link. A one-time card or PayPal
  payment gets a receipt email ("Receipt: <amount> to <merchant>"). A PayPal payer's goes to their
  PayPal account's email address, or else to the address they gave.
- A link can come with community access (below).
- Payment links work on devnet too (Test mode), even before approval once a test wallet is set.
  Before approval a link cannot send payers to the merchant's site after payment.
- Limits: 1,000 links that are not closed, 10,000 in all.

## A shop

A page at `https://<name>.fianto.xyz`, built in the dashboard under **Tools** → **Shop**: one of
23 themes, sections, photos and videos, chosen products and prices, and what each buyer gets after
paying (a message and link, a code from a list, a Telegram or Discord seat). Then **publish** it.

- A buyer picks a product and price, types an email, and goes to Fianto's checkout. After paying,
  the shop's receipt page shows what the merchant set up, and Fianto emails it to the buyer if they
  gave an email. The merchant gets a "New sale:" email.
- A product can be free: the visitor types an email and gets the link by email, with no checkout.
- One shop per account. No custom HTML, CSS, code or custom domain. One price per purchase.
- A shop can be designed before approval and published after. Shops are mainnet only.
- **Zapier or Make:** the merchant can paste a Zapier or Make webhook URL in the shop's settings to
  get the shop's own events (`purchase.paid`, `purchase.claimed`, `subscription.ended`). These are
  not Fianto webhook event types and never reach your endpoint.

## Community access

A shop product or a payment link can come with a seat in a Telegram group or channel, or a Discord
role. Fianto's bot lets each paying buyer in, and takes the seat or role back when the buyer's
subscription ends (a one-time payment's access does not end unless the merchant removes the member).

**Steps (merchant, dashboard, after approval):**

1. Sidebar **Tools** → **Communities** → **Connect Telegram** (a supergroup or channel where the
   merchant is owner, or an admin who can invite and ban users) or **Connect Discord** (a server
   they can add a bot to, then the roles they sell).
2. Tick the community on each shop product that opens it, or on a payment link: **Advanced options**
   → "Community access" when creating it, or **Edit** on an existing link. At most 10 per link.
3. After paying, the buyer sees "Your communities" on the receipt with **Join on Telegram** or
   **Join Discord**. Shop buyers who gave an email get the Join line in Fianto's email; a card or PayPal
   payment through a link gets a receipt email with a Join link (only the newest one works). Wallet payers
   can also join from the purchase in the payer portal.

A checkout session your own code creates gives **no** community access. Community access is not
available in Test mode.

## Discount codes (coupons)

The merchant makes codes in the dashboard: **Products** → **Coupons** tab. A code is not tied to a
product: while any coupon is usable, every checkout shows a "Discount code" field (API checkouts,
payment links and the shop, one-time and subscriptions).

- **Percentage** (1 % to 99 %) or **fixed amount** (0.01 to 1,000,000 USDC). The payer always pays at
  least 0.01 USDC: no code makes a purchase free.
- For subscriptions, the duration is "First payment only", "Several billing periods" (1 to 120) or
  "Every payment".
- Optional limits: an expiry date, a redemption limit (paid ones only), once per wallet.
- The code, discount and duration cannot be changed after creation; archive it and make a new one.
- The service fee is worked out on the discounted price; the network fee does not change.
- No API or SDK call creates or applies a code. Your server reads `list_amount`,
  `discount_amount` and `discount` (checkout.md). Not on devnet. Not usable on an invoice.

## Getting these sales into your code

Shop sales, payment-link payments and written-invoice payments run on the merchant's hidden
**Shop application**. It appears in **Developers** but has no secret: no API key can read its sales
through v1. They reach code **only** through that application's own webhook URL, which the
merchant sets like any other (it has its own `whsec_` secret).

| Sale | `order_id` | `metadata` |
|---|---|---|
| Shop | `shop_<uuid>` | `{ "source": "shop", "shop_slug": "<name>" }` |
| Payment link | `plink_<uuid>` | `{ "source": "payment_link", "payment_link": "<16-character code>" }` |
| A written invoice's Pay | `inv_<document id>_<uuid>` | no `source` |

```ts
// app/api/webhooks/fianto-shop/route.ts
import { Webhooks } from '@fianto/nextjs';

export const POST = Webhooks({
  secret: process.env.FIANTO_SHOP_WEBHOOK_SECRET!, // the Shop application's own secret
  onOrderPaid: async (event) => {
    if (event.data.metadata?.source === 'payment_link') {
      console.log('payment link sale', event.data.metadata.payment_link, event.data.order_id);
    } else if (event.data.metadata?.source === 'shop') {
      console.log('shop sale', event.data.metadata.shop_slug, event.data.order_id);
    }
  },
});
```

A recurring price sold this way sends the usual `subscription.*` events. A free shop claim sends no
webhook. The `plink_` prefix means a link payment only on the Shop application's endpoint.

## Common mistakes

- Telling a merchant they need code to sell a single product. A payment link is enough.
- Looking for shop or link sales with your own application's keys. Use the Shop application's
  webhook.
- Promising a coupon API, a payment-link API or a custom shop domain. None exists.
- Expecting community access from an API checkout. Only shop products and payment links give it.

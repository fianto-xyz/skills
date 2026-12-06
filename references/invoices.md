# Invoices and receipts

Live pages: https://docs.fianto.xyz/merchants/invoices.md, https://docs.fianto.xyz/merchants/invoices-set-up.md,
https://docs.fianto.xyz/merchants/invoices-create.md, https://docs.fianto.xyz/merchants/invoices-manage.md,
https://docs.fianto.xyz/merchants/recorded-transfers.md, https://docs.fianto.xyz/developers/invoices.md,
https://docs.fianto.xyz/developers/webhooks/events.md#invoices

Fianto makes one document in the merchant's name for every payment that succeeds: an **invoice**
when the merchant has turned invoices on, otherwise a **payment receipt**. The merchant can also
**write and send** an invoice to a client. Corrections are **credit notes**. All documents are in
USD; USDC counts as 1.00 USD. Invoices are mainnet only.

Contents: Invoice a client (no code) · A client who pays outside the checkout · Turn invoices on ·
Refund or void · Read documents from the API · Webhook events · Common mistakes

## Invoice a client (no code)

The merchant does this in the dashboard. Before: the account is approved, the legal name and
address are in Settings → **Invoices**, and "Who issues invoices" is "Fianto creates invoices in my
name" (with the Invoicing addendum accepted). In some countries what is written becomes a payment
request (`REQ-…`), which works the same but is not a tax invoice.

1. **Invoices** → **New invoice**.
2. **Customer**: a name (required); email, wallet, address, country and tax ID are optional. If you
   add a wallet, only that wallet can pay.
3. **Terms**: the due date, and optional notes.
4. **Lines**: description, quantity (1 to 1,000) and price in USD, up to 100 lines. Prices include
   any tax.
5. **Save draft**, then **Finalize** (password and code). It gets its number, such as `INV-0042`,
   and can no longer be edited.
6. **Copy link** and send it yourself. Fianto does not email it. The link is
   `https://checkout.fianto.xyz/i/<code>`; the PDF carries it too, with a QR code.

The client opens the link and pays in USDC (or by card or with PayPal when those are on) on Fianto's
checkout. On crypto the service fee and network fee are added. No discount code can be used. When
the payment is final, the invoice is **Paid**. Fianto does not send reminders for overdue invoices.

## A client who pays outside the checkout

If the client sends USDC straight to the merchant's wallet (for example from an exchange), record
it: open the invoice → **Record a transfer**, and paste the transaction signature. Fianto checks it
on Solana and counts it toward the invoice. An invoice can be paid in parts this way (**Part paid**),
then by its link for the rest.

If transfers pay more than the total, the invoice is **Paid** and shows the rest as overpaid. The
merchant sends the extra back from their wallet to the sender's wallet, then opens the transfer and
clicks **Return the excess** with that transaction's signature. The sender's wallet may be an
exchange's, not the client's: check with the client before sending.

## Turn invoices on

Settings → **Invoices** → "Who issues invoices":

- "Fianto creates invoices in my name": every later payment gets an invoice, and the merchant can
  write invoices.
- "I issue my own (Fianto gives payment receipts)" or "Off (payment receipts)": every payment gets a
  receipt.

When a payment will get an invoice, the checkout offers "I'm buying for a business" for company
details. After paying, the payer finds the document on the receipt page (PDF for 30 days) and in the
payer portal at fianto.xyz/my. Fianto does not email documents.

## Refund or void

- **Refund a crypto payment:** on the paid invoice, **Record a refund** → **Send it from your
  wallet** (Fianto builds the transfer, the merchant signs, a credit note follows once it is found
  on Solana), or **I already sent it** with the signature. A card or PayPal payment is refunded from
  its payment page (refunds-and-disputes.md).
- **Void** an open invoice: its link stops working, and an invoice gets a full credit note (a payment request gets none).
- An issued document is never edited or deleted. A credit note corrects it.
- An invoice paid by **Pay by transfer** reads "Paid by transfer", and its refund tools refuse: the
  merchant refunds the payer directly (refunds-and-disputes.md).

## Read documents from the API

Three read-only routes. **The SDK has no methods for them**: call them over HTTP with the app id and
secret. An application sees only the documents of payments made through it. Invoices the merchant
writes in the dashboard belong to the Shop application, so no API key can read them; they reach code
only through the Shop application's webhooks (no-code.md).

```bash
curl "https://api.fianto.xyz/v1/invoices?document_type=invoice&limit=10" \
  --user "$FIANTO_APP_ID:$FIANTO_APP_SECRET"

curl "https://api.fianto.xyz/v1/invoices/fian_inv_3hQm7Rk2XbV9cTnL4pWs8d" \
  --user "$FIANTO_APP_ID:$FIANTO_APP_SECRET"

curl -OJ "https://api.fianto.xyz/v1/invoices/fian_inv_3hQm7Rk2XbV9cTnL4pWs8d/pdf" \
  --user "$FIANTO_APP_ID:$FIANTO_APP_SECRET"
```

```ts
// The same with fetch (server only).
const auth = 'Basic ' + btoa(`${process.env.FIANTO_APP_ID}:${process.env.FIANTO_APP_SECRET}`);
const res = await fetch('https://api.fianto.xyz/v1/invoices?limit=20', { headers: { Authorization: auth } });
const { items, next_cursor } = await res.json();
```

List filters: `document_type` (`invoice`, `receipt`, `payment_request`), `status` (`open`,
`overdue`, `part_paid`, `paid`, `credited`, `part_credited`, `void`, `issued`), `created_gte` /
`created_lte` (on `issued_at`), `cursor` (`fian_inv_…`; `null` on the last page), `limit` 1 to 100.
An unknown parameter is 400.

The document object: `id` (`fian_inv_…`), `object` (`invoice` or `credit_note`), `number` (`null`
for a receipt), `kind`, `document_type`, `status` (`open`, `paid`, `void`, `issued`), `source`
(`checkout`, `subscription`, `manual`, `external`), `issue_date`, `due_date`, `currency` (always
`USD`), `subtotal`, `tax_amount`, `total`, `credited_amount` (base units; `total` is the merchant's
price, without Fianto's fees), `customer`, `payment`, `order_id`, `subscription_id`, `replaces`,
`credits`, `created_at`, `network`, and `issued_at` (v1 only). The buyer's company details are only
on the PDF.

Errors: 404 `invoice_not_found` (not this application's, a written invoice, a draft or unknown),
400 `cursor_invalid` (start again), 404 with no `code` on devnet.

## Webhook events

| Event | When |
|---|---|
| `invoice.issued` | A document was issued (a payment's invoice or receipt, a finalized written invoice, a replacement, a paid request's receipt, a document for a recorded transfer) |
| `invoice.paid` | A written invoice or payment request is paid, by its link or by recorded transfers |
| `invoice.payment_recorded` | A recorded transfer (`fian_xpay_…`) was applied. Not the document object: `amount`, `amount_paid`, `amount_due` |
| `invoice.voided` | An open written invoice or payment request was voided |
| `credit_note.issued` | A credit note: after a void, a refund found on Solana, a card refund, a PayPal refund, or company details added |

They go to the endpoint of the application the document belongs to: yours for payments through
your application, the Shop application's for documents the merchant wrote. Callbacks:
`onInvoiceIssued`, `onInvoicePaid`, `onInvoicePaymentRecorded`, `onInvoiceVoided`,
`onCreditNoteIssued` (SDK 0.7.0+). Invoice event values are lowercase.

## Common mistakes

- Looking for an SDK method such as `fianto.invoices`. There is none; use HTTP.
- Expecting written invoices in `GET /v1/invoices` with your own keys. They belong to the Shop
  application.
- Promising that Fianto emails the invoice or a reminder. The merchant sends the link.
- Treating USDC sent straight to the wallet as paid automatically. The merchant must record it.

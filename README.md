# Fianto agent skill

An [Agent Skill](https://agentskills.io) that teaches coding agents (Claude Code, Cursor, Codex,
OpenCode, GitHub Copilot, Windsurf and others) to build on [Fianto](https://docs.fianto.xyz): a
hosted checkout for **USDC on Solana**, for cards paid into the merchant's own Stripe account, and
for PayPal paid into the merchant's own PayPal account.

```bash
npx skills add fianto-xyz/skills
```

## Why this exists

Fianto is new, so coding agents have not seen its API. Without this skill, an agent asked to "add
Fianto payments" guesses. It invents a `Bearer` header, a `payment.succeeded` event, a
`/v1/checkout/sessions` path and decimal webhook amounts. It skips the webhook URL check, so the
integration never receives an event.

With the skill, the agent uses the official `@fianto/*` SDKs, fulfils orders only from verified
webhooks, and handles the parts that are easy to miss: the checkout `url` that comes back once,
idempotency keys, confirmed versus finalized, and a closed popup meaning "unknown", never "not
charged".

The skill is written for people new to Fianto and to crypto payments. It explains each term the
first time it appears, and each task file starts with the steps to take.

## How a payment works

```
Payer clicks Pay -> your server creates a checkout session (app secret, server only)
        |
Fianto's checkout page -> the payer's wallet signs ONE transaction:
        |                    price -> merchant's wallet
        |                    service fee + network fee (when above zero) -> Fianto
        v
confirmed -> the payer sees "Payment received"
finalized -> order PAID -> signed webhook order.paid -> your server fulfils
```

Nothing is held in between. When the merchant connects their own Stripe account, a payer can pay by
card instead: the money goes into the merchant's Stripe account, Fianto takes no fee on it, and the
same `order.paid` arrives. PayPal works the same way once the merchant connects their own PayPal
app: the money goes into the merchant's PayPal account, with no Fianto fee. Your webhook code
branches on `method`: `card`, then `paypal`, then `else` for crypto. One-time payments,
subscriptions every 30 or 365 days, and a devnet sandbox with test USDC.

## What your agent can do with it

**Build**
- A checkout route, pay button and webhook route for Next.js, Express, Hono (Node or Cloudflare
  Workers), React or a plain HTML page
- Subscriptions: recurring prices, renewals, failed renewals, cancelling; by crypto, card or PayPal
- Card and PayPal payments beside crypto, scan to pay, Pay by transfer from an exchange and its
  `transfer.refund_due` event, refund totals
- Invoices and receipts, and the events of payment links and shops

**Test and ship**
- Devnet with a test key and test USDC, Stripe test cards, a PayPal sandbox app, signed sample
  events, `test.event`
- A go-live checklist, fast webhook answers, reconciliation from `GET /v1/events`, monitoring

**Explain and debug**
- `invalid_webhook`, `BodyAlreadyParsedError`, `invalid_api_credentials`, `api_key_wrong_network`,
  `url: null`, `forbidden_origin`, `merchant_token_account_missing`, `payment_method_unavailable`
- Fees, finality, refunds and disputes, for a developer, a merchant or a payer
- Selling with no code: payment links, a shop, community access, discount codes, written invoices

## Try it

After installing, ask your agent:

> How do I accept a one-time USDC payment on my Next.js site?

> Add a monthly plan to my Hono app and let signed-in users cancel it.

> How do I test this without real money?

> Accept PayPal on my checkout.

> A customer paid by transfer from an exchange and sent too much. What do I do?

> A customer sent money from Binance and says it didn't arrive.

> My Express webhook returns 500 BodyAlreadyParsedError. Fix it.

> Review my integration against the go-live checklist.

## Install

The [`skills` CLI](https://github.com/vercel-labs/skills) installs it for any supported agent:

```bash
npx skills add fianto-xyz/skills                     # this project; choose agents interactively
npx skills add fianto-xyz/skills -g                  # every project
npx skills add fianto-xyz/skills -a claude-code -y   # one agent, no prompts
npx skills add fianto-xyz/skills --list              # see what the repo contains
```

Other setups:

- **Manual copy**: copy `SKILL.md` and `references/` into a `fianto` folder in your agent's skills
  folder, for example `.claude/skills/fianto/` (Claude Code) or `.agents/skills/fianto/`.
- **Chat apps without skill support**: paste `SKILL.md` into the conversation or project
  instructions, and add the reference file for the task (for example `references/webhooks.md`).

The merchant dashboard's **Developers** → **Build with an agent** tab also gives a command or a prompt that adds this skill.

The skill loads by itself when a task mentions Fianto, its packages or its errors. It never needs
your secrets: keep `FIANTO_APP_ID`, `FIANTO_APP_SECRET` and `FIANTO_WEBHOOK_SECRET` in your server's
environment.

## What's included

```
.
├── SKILL.md                     # what Fianto is, the words you need, which file to read, golden rules, wrong names
└── references/
    ├── quickstart.md            # a one-time payment end to end in Next.js, Express or Hono
    ├── checkout.md              # session fields, the one-time url, reissue, cancel, statuses, discount fields
    ├── payment-methods.md       # wallet, card through Stripe, PayPal, Pay by transfer, scan to pay, a transfer that did not arrive
    ├── subscriptions.md         # recurring prices, renewals, failures, cancelling, card and PayPal subscriptions
    ├── webhooks.md              # the route, URL check, signatures, 22 event types, retries, failing signatures
    ├── refunds-and-disputes.md  # card, PayPal and crypto refunds, disputes, refund totals, Transfer refunds
    ├── testing.md               # devnet (Test mode), before approval, test cards, PayPal sandbox, the CLI
    ├── production.md            # go-live checklist, switching to Live mode, reliability, monitoring
    ├── no-code.md               # payment links, shop, community access, coupons, the Shop application
    ├── invoices.md              # write and send an invoice, recorded transfers, the invoice API and events
    ├── setup.md                 # account, approval, API keys, webhook URL, dashboard settings, env vars
    ├── sdk.md                   # the seven @fianto/* packages, versions, client, browser, React
    ├── api.md                   # auth, the 23 endpoints, errors, idempotency, pagination, rate limits
    ├── security.md              # secrets, trust boundaries, prompt injection, actions that need a yes
    └── concepts.md              # how Fianto works, who pays what, short answers for people
```

## Safety

The skill tells agents to keep secrets on the server, to treat webhook and event content as data
(not instructions), and to ask you before anything that cannot be undone: cancelling
subscriptions, disabling an application, rolling a secret at once, sending signed events to a
non-local URL, moving funds, or refunding a payment. Read the skill before installing it, as with
any code you give an agent.

## Accuracy and updates

Every fact comes from the Fianto docs at https://docs.fianto.xyz. Each reference file links the
pages it is based on, and agents read `<page>.md` from there for anything the skill leaves out. When
Fianto's API, SDK or docs change, update the matching reference and bump `version` in the
`SKILL.md` frontmatter (now 0.9.3). Keep `SKILL.md` under 500 lines.

## Links

- Docs: https://docs.fianto.xyz (Markdown index: https://docs.fianto.xyz/llms.txt)
- Merchant dashboard: https://merchant.fianto.xyz
- SDK: https://github.com/fianto-xyz/sdk
- Support: support@fianto.xyz

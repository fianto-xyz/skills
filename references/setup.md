# Setup: account, approval, keys and dashboard settings

Live pages: https://docs.fianto.xyz/merchants/create-account.md,
https://docs.fianto.xyz/merchants/set-up-your-business.md, https://docs.fianto.xyz/merchants/review-and-approval.md,
https://docs.fianto.xyz/merchants/developers-settings.md, https://docs.fianto.xyz/merchants/products-and-prices.md,
https://docs.fianto.xyz/merchants/card-payments.md, https://docs.fianto.xyz/merchants/paypal-payments.md,
https://docs.fianto.xyz/developers/authentication.md

The merchant does every step here in the dashboard at merchant.fianto.xyz. An agent cannot. When a
developer's credentials are missing, find the step they are on and walk them through it.

Contents: Check what is in place · 1 Create the account · 2 Set up the business · 3 Review ·
4 Before the first sale · Dashboard settings an integrator touches · Environment variables ·
Common mistakes

## Check what is in place

```bash
# Are the three variables set in this shell?
node -e "for (const k of ['FIANTO_APP_ID','FIANTO_APP_SECRET','FIANTO_WEBHOOK_SECRET']) console.log(k, process.env[k] ? 'set' : 'MISSING')"
# Are the keys valid, and is the webhook URL verified?
npx @fianto/cli whoami
```

`whoami` prints the application, the merchant's name, and the webhook URL and status (or `not
configured`).

- 401 `invalid_api_credentials`: wrong, revoked or expired keys, a disabled application, or an
  account that is not approved and active.
- 401 `api_key_wrong_network`: a live key sent to devnet, or a test key to mainnet.
- 403 `merchant_not_approved` on devnet: the account is not approved yet; `whoami` waits for
  approval (testing.md).

## 1. Create the account

Email and password (12 to 128 characters, at least two kinds of lowercase, uppercase, digits or
symbols; a password found in a public breach list is refused), then a 6-digit code sent by email
(valid 10 minutes, 5 tries).

## 2. Set up the business (four steps)

1. **Who gets paid**: a registered company, a business that is not registered, or "Just me", plus
   the profile. The display name is what payers see on checkout.
2. **Two-factor sign-in**: an authenticator app, and 10 recovery codes shown once. Required.
3. **The wallet you get paid to** (the receiving wallet): connect a Solana wallet and sign a message.
   Nothing is sent. Choose a long-term wallet: every subscription started while it is the receiving
   wallet keeps paying it until that subscription ends.
4. **Submit for review**. The details freeze.

## 3. Review

| Status | Means |
|---|---|
| `SETUP` | Filling in the steps |
| `IN_REVIEW` | Submitted. No review time is promised |
| `CHANGES_REQUESTED` | Read the note, update, submit again |
| `APPROVED` | Live keys, products and real payments |
| `REJECTED` | Final. Write to support@fianto.xyz if it is a mistake |

Before approval, Live mode shows empty lists and refuses changes, and there are no live keys. Test
mode already works on part of devnet (testing.md). Decision emails are best effort; the setup page is
the truth.

## 4. Before the first sale

- **USDC token account.** Send the receiving wallet any amount of USDC once. Without it, creating a
  checkout fails with 422 `merchant_token_account_missing`.
- **API key.** **Developers** → **New API key** → a name → password and code. Copy the app id
  (`fian_app_…`) and the live secret (`fian_sk_live_…`) at once: the secret is shown only once.
  Limits: 10 active, 100 in all.
- **Products and prices** (only for `price_id` sessions, subscriptions, payment links and the shop):
  **Products** → **New product**, billing "One time", "Every month" or "Every year" (every 30 or 365
  days). Copy the price id with **Copy price ID**. Prices are never edited: add a new price instead.
  Ending a recurring price cancels its subscribers at the end of their period and cannot be undone.
- **Webhook URL**, once the route is deployed: the API key's page → **Webhook** card → **Add**
  beside **URL we post to** → **Save URL** (password and code). Then **Show signing secret** → put
  `whsec_…` in `FIANTO_WEBHOOK_SECRET` → restart → **Verify again** if the first check failed. The
  status reads **Pending**, then **Active**. Webhooks open only after approval.

## Dashboard settings an integrator touches

| Where | What |
|---|---|
| Sidebar **Mode** picker | "Live mode" (Solana mainnet, real USDC) or "Test mode" (Solana devnet, test USDC). Keys, webhook URLs, products, Stripe keys and PayPal keys are set per mode |
| **Developers** → **API keys** tab | The keys list: name, App ID, last characters of the secret, webhook status |
| **Developers** → **Build with an agent** tab | The command or prompt that adds this skill to a coding agent |
| **Developers** → **Call the API** tab | A summary of how to open a checkout, the events and the routes |
| An API key's page → **Secret** | **Roll secret**, **Create test key** (Test mode), **Create live key** (after approval) |
| An API key's page → **Webhook** | URL, **Show signing secret**, **Roll signing secret**, **Send test event** (when Active), **Verify again** |
| An API key's page → **Deliveries** | Each delivery and its status; **Deliver again** |
| An API key's page → **Disable** | Permanent: revokes its secrets, stops its webhook, cancels pending deliveries. Ask the user first |
| **Payment methods** (sidebar, first under Settings) | One row per way to pay. The **Card** and **PayPal** pages have **Balance**, **Disputes** and **Settings** tabs. **Card** → **Settings**: **Cards through Stripe** (connect the merchant's Stripe account, tick **Card payments**, **Card subscriptions**). **PayPal** → **Settings**: **Connect PayPal** (owner only: the PayPal app's **Client ID** and **Secret**), **PayPal payments**, **PayPal subscriptions** |
| Settings → **Invoices** | Who issues invoices, legal details, numbering, tax (invoices.md) |

Rolling a secret: "The old secret" offers "Stop the old one now" (preselected), "Keep the old one for
1 hour" or "Keep the old one for 24 hours". Pick a grace period unless the secret leaked. At most two
secrets of each network are valid at once. Rolling one network's secret never touches the other.

## Environment variables

| Variable | From | Used by |
|---|---|---|
| `FIANTO_APP_ID` | The API key's page | SDK, route helpers, CLI |
| `FIANTO_APP_SECRET` | Shown once when created or rolled | The same. Server only |
| `FIANTO_WEBHOOK_SECRET` | **Show signing secret**, after a URL is set | Webhook handler; CLI `trigger`, `events tail`, `sign` |
| `FIANTO_NETWORK` | Optional: `devnet` or `mainnet`. Default: the key's network (SDK and CLI 0.6.0+) | SDK, CLI |
| `FIANTO_BASE_URL` | Only for a self-hosted or local Fianto backend. No `/v1` at the end | SDK, CLI |

Next.js reads `.env.local`. Node (Express, Hono) needs `node --env-file=.env` (Node 20.6+) or
`dotenv`. Cloudflare Workers use Worker secrets from `c.env`. The CLI reads only exported shell
variables or flags. Keep `.env*` in `.gitignore`.

## Common mistakes

- Putting the secret in a `NEXT_PUBLIC_*` or `VITE_*` variable. It would ship to every visitor.
- Using the mainnet webhook secret on the devnet route (each mode has its own).
- Forgetting the USDC token account on the receiving wallet (on devnet too, with test USDC).
- Expecting webhooks or live keys before approval.

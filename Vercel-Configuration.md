# Vercel Configuration

Forgeline deploys to Vercel as a standard Next.js project. Any other Next.js host works too, but crons and the region setting below are Vercel-specific.

## 1. Create the project

**Option A: Deploy button.** The README's "Deploy with Vercel" button copies the repository to your GitHub account, creates the Vercel project and asks for the commercetools clients, `SITE_URL`, `SESSION_SECRET` and `REVALIDATE_SECRET`. Add `CRON_SECRET` and the recommended variables below afterwards, then redeploy.

**Option B: Import.** Fork or push the repository to your GitHub account, then in Vercel: Add New → Project → Import the repository. Framework preset **Next.js**; leave the build command (`npm run build`), output and install settings at their defaults.

Once connected, every push to `main` deploys to production and every other branch or pull request gets a preview deployment.

## 2. Region

Every page talks to commercetools, so the functions must run next to your commercetools region. `vercel.json` pins them:

```json
{ "regions": ["cle1"] }
```

`cle1` (Cleveland) sits beside commercetools' AWS **us-east-2**. If your project is elsewhere, change it to the nearest Vercel region, for example `fra1` for europe-west1 or eu-central-1. From far away, each API call adds a few hundred milliseconds.

## 3. Environment variables

Project → Settings → Environment Variables. Copy the values from the `.env` that `npm run setup` wrote. Set them for **Production**, and for **Preview** if you use preview deployments. A change takes effect only after a **redeploy**.

### Required

Production refuses to start without any of these (`Missing configuration: …` in the logs).

| Variable | Value |
|---|---|
| `CTP_PROJECT_KEY` | Your project key |
| `CTP_AUTH_URL`, `CTP_API_URL` | Your region's URLs |
| `CTP_CLIENT_ID`, `CTP_CLIENT_SECRET` | The runtime client (see [Commercetools Configuration](Commercetools-Configuration)) |
| `CTP_STOREFRONT_CLIENT_ID`, `CTP_STOREFRONT_CLIENT_SECRET` | The storefront client |
| `SESSION_SECRET` | At least 32 random characters (`openssl rand -hex 32`). A shorter one (or a shorter `SESSION_SECRET_PREVIOUS`) also stops the server |
| `SITE_URL` | The public address, for example `https://your-shop.vercel.app`. The build fails without it |
| `SELLER_NAME`, `SELLER_ADDRESS`, `SELLER_VAT_ID`, `SELLER_EMAIL`, `SELLER_BANK_NAME`, `SELLER_IBAN`, `SELLER_BIC` | Only with `SITE_INDEXABLE=true`: the seller on invoices and bank-transfer instructions (`SELLER_ADDRESS` lines separated by `\|`). Without `SITE_INDEXABLE` demo values are used and a warning is logged |

`CTP_SCOPES`: `manage_project:<project key>` while you run on the admin client; leave it empty once you use a runtime client (the token then gets all of that client's scopes). Never add `CTP_ADMIN_CLIENT_*` to Vercel.

### Recommended for production

The server starts without these, but logs a `config_degraded` line for each one missing at every start.

| Variable | Purpose |
|---|---|
| `REVALIDATE_SECRET` | At least 32 characters. Protects `POST /api/revalidate`; same value as in your local `.env`. Without it cached pages only refresh by their lifetimes |
| `CRON_SECRET` | At least 32 random characters. Vercel Cron sends it to the cron routes as a Bearer token; without it every cron call answers 401 and nothing retries |
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | Shares rate limits and locks across instances. In Vercel, Storage → connect Upstash Redis and they are set for you (as these or as `KV_REST_API_URL`, `KV_REST_API_TOKEN`; both work) |
| `RESEND_API_KEY`, `MAIL_FROM` | Sends sign-up, password reset and approval emails. Without them no email goes out |
| `SITE_INDEXABLE=true` | Lets search engines index the catalog. Leave it out on test and preview sites: everything then sends `noindex`. Once it is on, the `SELLER_*` variables above are required |
| `BANK_TRANSFER_EXPIRY_DAYS` | With `B2C_BANK_TRANSFER=true`: days before an unpaid order is cancelled and its stock given back |

### Optional

| Variable | Purpose |
|---|---|
| `NEXT_SANITY_PROJECT_ID`, `NEXT_SANITY_DATASET`, `SANITY_API_READ_TOKEN` | Content pages, banners and the blog from Sanity (Studio at `/studio`) |
| `SANITY_WEBHOOK_SECRET`, `SANITY_WEBHOOK_CONFIGURED`, `STUDIO_URL` | Sanity publish webhook and a Studio on its own domain |
| `CTP_CHECKOUT_APPLICATION_KEY`, `B2C_CARD_PAYMENTS`, `CHECKOUT_PAYPAL`, `B2C_BANK_TRANSFER`, `CHECKOUT_BRAINTREE` | Consumer and guest payments |
| `ORDER_EVENTS_SECRET` | At least 32 characters. Order Subscription calls to `/api/order-events` (a `config_degraded` line is logged without it) |
| `CHECKOUT_PRELOAD` | URLs the payment step connects to early (card connector, payment provider) |
| `PRICE_EXTENSION_SECRET` | Company price extension (`npm run ct:nz-trade -- --extension`) |
| `ORDER_NUMBER_PREFIX` | Order number prefix (default `ORD`) |
| `SESSION_SECRET_PREVIOUS`, `SESSION_ALLOW_LEGACY` | Rotating `SESSION_SECRET` without signing anyone out; migrating cookies from before it existed |
| `PASSWORD_BREACH_CHECK=false` | Skips the check of new passwords against known breaches |
| `UNPAID_ORDER_MAX_QUANTITY` | Size cap on a guest's bank-transfer order (default 100) |
| `RESTOCK_ON_CANCEL=false` | When an ERP owns stock: cancelled orders don't add it back, and the runtime client needs `view_products` instead of `manage_products` |
| `NEXT_PUBLIC_PRODUCT_IMAGES_URL` | Your project's folder on the commercetools image CDN (see Images below) |
| `TRUSTED_PROXY=false` | When no proxy sets the client's address (rate limits then ignore it) |
| `SELLER_PAYMENT_TERMS_DAYS` | Invoice payment terms (default 30) |
| `IMAGES_UNOPTIMIZED=true` | Bypasses `/_next/image` when the image optimizer quota runs out |
| `NEXT_PUBLIC_SITE_LOCALE`, `NEXT_PUBLIC_GTM_ID` | Shop language, Google Tag Manager |
| `CSP_REPORT_URI` | CSP reports |
| `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_HEADERS`, `OTEL_SERVICE_NAME`, `OTEL_TRACES_SAMPLER_ARG` | Tracing |
| Feature flags, `ANTHROPIC_API_KEY`, `DEMO_*` | See [Feature Flags](Feature-Flags) |

`.env.example` in the repository documents every variable.

### Build-time variables

These are read during `next build`, so changing them needs a redeploy (with "Use existing build cache" off if in doubt): `SITE_URL`, `SITE_INDEXABLE`, `IMAGES_UNOPTIMIZED`, `NEXT_PUBLIC_*`, `SANITY_WEBHOOK_CONFIGURED`, `NEXT_PUBLIC_PRODUCT_IMAGES_URL` and `NEXT_SANITY_PROJECT_ID` (allowed image hosts), `STUDIO_URL` (security headers) and `AI_PO_TO_CART` (upload size limit).

### Images

The image optimizer only accepts the sample data's bucket, your project's folder on the commercetools image CDN and your Sanity project's folder. Product images you upload in Merchant Center need `NEXT_PUBLIC_PRODUCT_IMAGES_URL`: copy the start of any uploaded image's URL up to and including the folder id, for example `https://images.us-east-2.aws.commercetools.com/<folder id>/`. Unset, it is the demo project's folder, so your own uploads won't load. A value that isn't an https URL with a folder stops the build.

## 4. Cron jobs

`vercel.json` schedules four daily jobs (times in UTC). Each route answers 401 unless the request carries `Bearer <CRON_SECRET>` and the secret is at least 32 characters. Feature crons skip their work when the feature is off; the demo reset answers 404 without `DEMO_MODE`.

| Path | Schedule | Does |
|---|---|---|
| `/api/cron/demo-reset` | 02:00 | Resets the demo personas' data (only with `DEMO_MODE`) |
| `/api/cron/order-sweep` | 03:00 | Retries stuck order steps, expires unpaid bank transfers, raises orphan payments |
| `/api/cron/recurring-orders` | 04:00 | Reminders two days before a run, and the pre-run check (budget, stock, the buyer's right to order) that pauses a run that would fail (only with `RECURRING_ORDERS`) |
| `/api/cron/stock-alerts` | 05:00 | Back-in-stock emails (only with `STOCK_ALERTS`) |

The Hobby plan runs crons at most once a day. On Pro you can run the order sweep every 15 minutes (`*/15 * * * *`). Crons run on production deployments only; see them under Project → Settings → Cron Jobs.

## 5. Domain

Project → Settings → Domains → add your domain and follow the DNS steps. Then:

1. set `SITE_URL` to the new address;
2. redeploy;
3. update anything that calls the shop: the Sanity webhook URL, the EventBridge API destinations (catalog and order Subscriptions), the company price extension URL, and the PunchOut setup URLs (`/api/punchout/setup`, `/api/punchout/oci`) in your buyers' procurement systems.

## 6. After the first deploy

- [ ] Open the site and browse a category as a guest
- [ ] Sign in as a sample buyer and add to cart
- [ ] `npm run ct:revalidate -- --url https://<your shop> --scope all` answers `revalidated: true`
- [ ] Run the guest browser tests against it (`--project=chromium` keeps the signed-in tests from running when you have a `.env.demo`):

```bash
E2E_BASE_URL=https://<your shop> npm run test:e2e -- --project=chromium
```

- [ ] Functions → logs show no `insufficient_scope`, `request_error` or `config_degraded` lines

## Preview vs production

- Previews get their own URL per deployment. If they share the production commercetools project, they write to the same data.
- Keep `SITE_INDEXABLE` off for previews.
- For a separate demo or test site, use a separate Vercel project (or environment) with its own `SITE_URL` and, ideally, its own commercetools project.

# Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `next build` fails asking for `SITE_URL` | Set `SITE_URL` to the public address (locally `http://localhost:3000`) |
| Production server refuses to start with `Missing configuration: …` | The variables named are missing: any of the required ones in [Vercel Configuration](Vercel-Configuration) (often `SESSION_SECRET`, which needs at least 32 random characters), or the `SELLER_*` details once `SITE_INDEXABLE=true` |
| `config_degraded` lines at every start | The server runs, but something is weaker than it looks; the line names the variable (Redis, Resend, `CRON_SECRET`, `ORDER_EVENTS_SECRET`, `REVALIDATE_SECRET`, `BANK_TRANSFER_EXPIRY_DAYS`, payment switches, demo seller details) |
| 403 `insufficient_scope` in the logs | The runtime client lacks the named scope. Scopes can't be added to a client: create a new one and swap the ID and secret. `npm run setup -- --check` lists what's missing |
| Signed-in buyers see no company, or account pages fail | The runtime client needs **Manage** business units, or the unit's store is missing from `STORE_PRICING` |
| `store <key> is not in STORE_PRICING: its units can't be shopped` in the logs | Add the store with its currency (and country) to `STORE_PRICING` in `src/features/business-units/service.ts` |
| Products show no price | The store's channel has no standalone price in that currency and country; check `STORE_PRICING` and `npm run ct:contexts` |
| Sign-in fails for a store's buyers: "Sign-in is unavailable right now", `login_scopes_failed` in the logs | The storefront client lacks the per-store scopes for that store (`manage_my_orders`, `manage_my_shopping_lists`); `npm run setup -- --check` lists them |
| "Please confirm your email address first" at sign-in | Consumers (customers without a business unit) must confirm their email. Without Resend, development prints the link in the server log |
| A signed-in customer is sent to `/logout` | Their token lacks a scope the shop now asks for (for example after joining a unit in another store); they sign in again |
| 400 `SearchDeactivated` or 404 from search | Search APIs are off in a new project; the built-in in-memory search is used. Activate Product Search before setting `CATALOG_SEARCH=product-search` |
| Price or product change doesn't show | Prices and products are cached up to 15 minutes, categories and stores up to an hour, search results up to 5 minutes per server instance. Run `npm run ct:revalidate -- --url <site> --scope catalog` |
| Sanity change doesn't show | Content is cached up to a minute (an hour with `SANITY_WEBHOOK_CONFIGURED=true`). Check the publish webhook, or run `npm run ct:revalidate -- --url <site> --scope content` |
| `/api/revalidate` or a cron route answers 401 | `REVALIDATE_SECRET` or `CRON_SECRET` is missing, under 32 characters, or differs from what the caller sends |
| Payment step says ordering isn't available | No payment switch is on; see [Commercetools Configuration](Commercetools-Configuration), section 6 |
| No emails arrive | Set `RESEND_API_KEY` and `MAIL_FROM`; in development they are printed to the server log |
| Images stop loading on Vercel | Image optimizer quota; set `IMAGES_UNOPTIMIZED=true` and redeploy |
| Your own product images never load | Set `NEXT_PUBLIC_PRODUCT_IMAGES_URL` to your project's folder on the commercetools image CDN (see [Vercel Configuration](Vercel-Configuration)), then redeploy |
| Pages are slow from your laptop | commercetools is a few hundred ms away outside its region; on Vercel in the matching region it is a few ms |
| Client components stop working after moving files | Stale cache: stop the dev server, `rm -rf .next`, start again |
| Site not in Google | `SITE_INDEXABLE=true` is needed (build time), then redeploy. Set the `SELLER_*` details first, or the server won't start |

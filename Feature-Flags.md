# Feature Flags

Optional features are off by default. Set the variable to `true` (locally in `.env`, in Vercel under Environment Variables, then redeploy). The pages of a switched-off feature (`/punchout`, `/account/recurring-orders`, `/account/shared-carts`, `/account/company/budgets`) answer 404; the other features only hide their buttons and forms.

| Flag | Feature | Also needs |
|---|---|---|
| `PROCUREMENT_FIELDS` | Cost centre, project code, delivery date and order note at business checkout | `npm run ct:order-approval-type -- --yes` |
| `SPENDING_LIMITS` | Company and buyer budgets at `/account/company/budgets` | |
| `RECURRING_ORDERS` | Repeat an order or purchase list on commercetools Recurring Orders | Scopes `manage_recurring_orders`, `view_recurrence_policies`; `CRON_SECRET` |
| `SHARED_CARTS` | Send a cart to a colleague for review | `ct:order-approval-type`, `ct:seed-cart-review-permissions` |
| `PUNCHOUT` | cXML and OCI PunchOut for procurement systems | A connection from `npm run ct:punchout -- … --yes`, which reads the shared secret from `PUNCHOUT_SHARED_SECRET` (only when you run it) |
| `REVIEWS` | Reviews from verified buyers | `ct:review-states`; scopes `manage_reviews`, `view_states` |
| `STOCK_ALERTS` | "Email me when it's back" | Email (Resend), `CRON_SECRET` |
| `CHECKOUT_EXPRESS` | Wallet buttons on the cart | `B2C_CARD_PAYMENTS` or `CHECKOUT_PAYPAL` (bank transfer doesn't count) and an express payment integration on the Checkout Application |
| `CATALOG_SEARCH=product-search` | Search and category listings on the Product Search API | Product Search activated in Merchant Center |
| `AI_PO_TO_CART` | Signed-in buyers read a purchase order (PDF or text) into quick order with Claude | `ANTHROPIC_API_KEY` (server only); also read at build time, so redeploy after changing it |
| `DEMO_MODE` | One-click demo personas, demo banner, nightly reset | `DEMO_PASSWORD` (the value setup writes to `.env.demo`), `CRON_SECRET` for the reset; scopes `manage_quote_requests`, `manage_staged_quotes`; optional `DEMO_BUYER_EMAIL`, `DEMO_APPROVER_EMAIL`, `DEMO_ADMIN_EMAIL`. Only on a demo project |

Payment methods (`B2C_CARD_PAYMENTS`, `CHECKOUT_PAYPAL`, `B2C_BANK_TRANSFER`, and `CHECKOUT_BRAINTREE` for Braintree cards) are covered in [Commercetools Configuration](Commercetools-Configuration).

Two more optional features are switched on by a value rather than `true`, at build time: `NEXT_PUBLIC_SITE_LOCALE` (storefront language, for example `de-DE`) and `NEXT_PUBLIC_GTM_ID` (Google Tag Manager with a consent banner). Settings such as `RESTOCK_ON_CANCEL`, `PASSWORD_BREACH_CHECK` and `TRUSTED_PROXY` are in [Vercel Configuration](Vercel-Configuration).

Each feature has a detailed page under `docs/features/` in the repository.

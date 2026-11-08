# Getting Started

This page takes you from an empty machine to Forgeline running on http://localhost:3000.

## 1. Prerequisites

- **Node.js 24** (it ships with **npm 11**). With nvm or fnm, run `nvm use` in the project folder: `.nvmrc` and `engines` in `package.json` pin Node 24; npm itself isn't pinned.
- **A commercetools project.** Load the **B2B sample data** in Merchant Center when you create it: 72 industrial products, 6 business units and 5 stores. The demo accounts and prices assume it. You can use your own catalog too; see [Commercetools Configuration](Commercetools-Configuration).
- **An admin API client.** In Merchant Center → Settings → Developer settings → Create new API client, pick the template **"Admin client"**. Keep the page open: the secret is shown only once.

## 2. Clone and install

```bash
git clone https://github.com/sohelrana09/forgeline-storefront.git
cd forgeline-storefront
npm install
```

## 3. Run the setup

```bash
npm run setup
```

It asks for the project key, the admin client's ID and secret, and your region, then:

1. writes `.env` from `.env.example` (never commit it), generates `SESSION_SECRET` and `REVALIDATE_SECRET`, and sets `CTP_SCOPES=manage_project:<project key>` while the shop runs on the admin client;
2. checks the admin client and that the B2B sample data is loaded;
3. creates the **storefront** API client for customer sign-in with exactly the scopes it needs (or lists the scopes and asks for that client's ID and secret if your admin client can't create API clients);
4. checks the **runtime** client (`CTP_CLIENT_*`): with the admin client it only notes that production needs its own client; with a narrowed client it lists missing scopes and rights the shop doesn't need;
5. writes a generated demo password to the git-ignored `.env.demo` and, once you confirm, sets it on the sample users (only on a demo project: it replaces their passwords);
6. seeds what the B2B features need: purchase-list permissions and a demo approval rule;
7. loads the demo blog into Sanity, when `NEXT_SANITY_PROJECT_ID` and `SANITY_API_WRITE_TOKEN` are set.

Without the B2B sample data, steps 5 and 6 are skipped.

It is safe to run again: it never replaces a value you set and skips what is already done.

| Variant | What it does |
|---|---|
| `npm run setup -- --check` | Read-only report of what is ready and what is missing |
| `npm run setup -- --yes --demo-passwords` | No questions (for CI); fails if `.env` lacks the admin client. Without `--demo-passwords` the sample users keep their passwords. Setup also asks nothing when it doesn't run in a terminal |
| `npm run setup -- --with-pricing-demo` | Adds the quantity-break and customer-group price demos |

Check the connection at any time:

```bash
npm run ct:hello
```

## 4. Start the shop

```bash
npm run dev
```

Open http://localhost:3000. Browse as a guest, or sign in with the password from `.env.demo` as one of the sample users:

| Role | Email |
|---|---|
| Buyer | `sofia-lopez@ltsl.com` |
| Approver | `carlos-garcia@ltsl.com` |
| Company admin | `oliver-smith@ltsl.com` |

## 5. Check your work

| Command | What it checks |
|---|---|
| `npm run typecheck` | TypeScript (src and scripts) |
| `npm run lint` | ESLint |
| `npm test` | Unit tests (pure logic, no network) |
| `npm run format:check` | Prettier |
| `npm run test:e2e` | Playwright browser tests; reuses the dev server on :3000 or starts it. Guest tests are read-only. Signed-in tests (buyer, approver, admin) run when `E2E_PASSWORD` is set or `.env.demo` holds `DEMO_BUYER_PASSWORD`, and that password must be set on the sample users (setup step 5) |
| `E2E_ORDERS=1 npm run test:e2e -- --project=orders` | Opt-in: places real orders, then cancels them and puts the stock back |
| `npm run build` | Production build; needs `SITE_URL` |

## Useful commands

| Command | Purpose |
|---|---|
| `npm run -s ct:query -- <path> [where] [limit]` | Read-only GET against your project, for example `npm run -s ct:query -- stores` |
| `npm run ct:contexts` | Business unit → store → channel mapping the shop uses |
| `npm run ct:urls` | URL table, clashes and merchants' redirects |
| `npm run ct:revalidate -- --url http://localhost:3000 --scope all` | Refresh the cached data after a change (without arguments: `SITE_URL`, scope `all`) |
| `npm run ct:create-bu -- <company-key> <buyer-email>` | Create a Company business unit with a Buyer associate |
| `npm run ct:price -- <price key> [<cents> [--yes]]` | Show or set one standalone price |
| `npm run ct:quote-respond -- <quoteRequestId> [--discount N] [--valid-days N]` | Test the seller side: publish a quote for a request |
| `npm run ct:customer-group-prices [-- --yes]` | B2C customer-group price demo (also run by `setup --with-pricing-demo`) |
| `npm run ct:sanity-content [-- --yes]` | Demo blog in Sanity |
| `npm run ct:sanity-webhook [-- --site https://…]` | Prints the link that creates the Sanity publish webhook |
| `npm run ct:nz-trade` | External company pricing proof of concept (`docs/nz-trade-pricing.md`) |
| `npm run ct:demo-reset [-- --yes]` | Reset the demo personas' data (with `DEMO_MODE`; see [Feature Flags](Feature-Flags)) |
| `npm run format` | Format the code with Prettier |
| `npm run lhci` | Lighthouse budgets against a production build on :3100 |
| `CT_TRACE=1 npm run dev` | Log every commercetools call with its duration |

Most scripts that change data are dry runs until you add `--yes`. These write at once: `ct:seed-approval-rules`, `ct:seed-buyers`, `ct:seed-associates`, `ct:create-bu` and `ct:quote-respond`.

## Project layout

```
src/app/          routes only; pages are thin
src/features/<x>/ one module per business area: components/, actions.ts (Server Actions), service.ts (commercetools calls), types.ts
src/components/   shared UI
src/lib/          infrastructure: commercetools clients, cache, CSP, rate limits
scripts/          the npm run ct:* and setup scripts
e2e/              Playwright tests
```

Next: [Commercetools Configuration](Commercetools-Configuration), then [Vercel Configuration](Vercel-Configuration).

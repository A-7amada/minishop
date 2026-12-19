# Backlog - epics, features, stories, acceptance criteria, test cases

Format: every story has an id, acceptance criteria (AC) and test cases (TC). A story is done when it is implemented, tested and deployed (Ahmed's definition, 27 Nov 2026). Sprints are in [05-SPRINT-PLAN.md](05-SPRINT-PLAN.md).

Ids: `MS-<epic><nn>`, so `MS-203` is epic 2, story 3. Epics E01-E18 are in the estimate. E19 and E20 are written and excluded.

| Epic | Name | Phase | Sprints |
| --- | --- | --- | --- |
| E01 | Platform foundation | A | 1 |
| E02 | Tenancy core | A | 2 |
| E03 | Legacy data and bootstrap | A | 3 |
| E04 | Platform console | A | 3-4 |
| E05 | Provisioning and theming | A | 4-5 |
| E06 | Signup and onboarding | A | 6 |
| E07 | Catalog core | A | 7 |
| E08 | Catalog operations | A | 8 |
| E09 | Orders and fulfilment | A/B | 8-9 |
| E10 | Shipping and COD | A/B | 10 |
| E11 | Billing | B | 11-12 |
| E12 | Payments | B | 13 |
| E13 | Customers and storefront | B | 14-15 |
| E14 | Notifications | B | 16 |
| E15 | Security and operations | B | 17 |
| E16 | Design tokens (component and screen design moved to E18) | A | 1-2 |
| E17 | API spine: tokens, contracts, SSR, front-end pipeline | A | 4-6 |
| E18 | Angular front end: console, platform, storefront | A/B | 7-22 |
| E19 | Rafid ERP link | deferred | - |
| E20 | PWA and native shell | deferred | - |

---

## E01 Platform foundation

### F01.1 Runtime and data platform

**MS-101 - Upgrade to .NET 10**
AC:
- All four projects target `net10.0`; the solution builds with zero warnings.
- Every existing screen and the Playwright smoke test pass unchanged.
- `README` states the runtime version and the upgrade path.
TC:
- T1: `dotnet build` on a clean clone succeeds with warnings-as-errors on.
- T2: smoke test passes against a fresh database.
- T3: a package still on a .NET 8-only API fails the build (guard against partial upgrade).

**MS-102 - Move to PostgreSQL with EF migrations**
AC:
- `UseSqlite` replaced by `UseNpgsql`; connection string from configuration.
- A baseline migration reproduces today's schema; `EnsureCreated` is removed.
- Money columns are `numeric(18,2)`; every read and write round-trips a decimal exactly.
- CI runs `dotnet ef migrations script` and fails if the model has pending changes.
TC:
- T1: fresh database + `database update` produces the full schema.
- T2: 0.1 + 0.2 arithmetic on a price stores and reads back 0.30.
- T3: a model change without a migration fails CI.

**MS-103 - Test project and CI pipeline**
AC:
- xUnit project with unit, integration and web test layers; integration tests run against a PostgreSQL service container.
- GitHub Actions runs build, tests and the migration check on every push and PR.
- CI is green on the baseline commit.
TC:
- T1: a deliberately failing test blocks the PR.
- T2: integration tests start a database and clean up after themselves.
- T3: CI duration stays under 10 minutes on the free runner.

**MS-104 - Configuration, secrets and health**
AC:
- No secret in the repository; all secrets come from environment variables.
- `/health` and `/health/ready` return 200/503 correctly.
- The seeded admin password comes from configuration and is rotated on first login.
TC:
- T1: unset database connection fails readiness, not liveness.
- T2: a secret scanner run finds nothing.

**MS-105 - Security headers and asset locality**
AC:
- Security headers (HSTS, `X-Content-Type-Options`, `Referrer-Policy`, a CSP that permits only self-hosted assets) are set on every response.
- A test fails the build if any page references an external domain for css, js, fonts or images.
- Fonts and icons are vendored under `wwwroot/assets` with their licences.
TC:
- T1: response headers present on the storefront and the console.
- T2: adding a Google Fonts link fails the test.

## E02 Tenancy core

### F02.1 Tenant identity and resolution

**MS-201 - Tenant entity and lifecycle**
AC:
- `Tenant` with slug, status (Pending/Active/Suspended/Closed), plan reference and timestamps; unique slug, case-insensitive.
- Status transitions are guarded in the domain (no Closed → Active).
- A slug reservation list blocks platform words (`www`, `api`, `platform`, `admin`).
TC:
- T1: duplicate slug rejected with a readable error.
- T2: reserved slug rejected.
- T3: invalid transition throws a domain error.

**MS-202 - Host-based tenant resolution**
AC:
- `<slug>.rafidhq.com` resolves a tenant; unknown slug returns 404 with a neutral page; suspended tenant serves the storefront read-only.
- The apex host serves the platform and marketing pages and resolves no tenant.
- Resolution is cached for 60 s and invalidated on tenant status change.
TC:
- T1: two stores on two subdomains show different catalogs in the same browser session.
- T2: unknown subdomain does not leak a stack trace.
- T3: suspending a store disables checkout within one cache window.

### F02.2 Isolation

**MS-203 - TenantId on every tenant table**
AC:
- Every tenant entity implements `ITenantOwned`; a migration adds `TenantId` with a leading index.
- Repositories filter by the ambient tenant; no query is written with an id alone.
- A build test fails when a new `ITenantOwned` entity has no `TenantId`.
TC:
- T1: saving an entity with a null TenantId fails.
- T2: a new entity without TenantId fails the build test.

**MS-204 - Row-level security and the application role**
AC:
- RLS enabled and forced on every tenant table with policy `TenantId = current_setting('app.tenant_id')::uuid`.
- The application connects as a role without `BYPASSRLS`; migrations use the owner role.
- `app.tenant_id` is set per request and cleared at the end; no tenant means zero rows.
TC:
- T1: a raw query with no tenant set returns zero rows.
- T2: setting tenant A then querying tenant B's id returns zero rows.
- T3: the app role cannot alter a policy.

**MS-205 - Isolation test suite**
AC:
- For every tenant table: tenant A cannot read, update or delete tenant B's rows.
- HTTP-level tests request another tenant's product, order and customer ids and receive 404, never 403 with existence disclosure.
- The suite runs in CI on every PR and is required to merge.
TC:
- T1: cross-tenant read returns empty.
- T2: cross-tenant id in a URL returns 404.
- T3: deleting the policy from a table makes the suite fail.

**MS-206 - Tenant-aware seeding**
AC:
- Seed data is created per tenant on provisioning, not globally at boot.
- A pilot tenant is created from configuration for staging and production bootstrap.
- Seeding is idempotent.
TC:
- T1: running provisioning twice does not duplicate products.
- T2: two tenants get independent seed data.

## E03 Legacy data and bootstrap

**MS-301 - Import the existing demo catalog into the pilot store**
AC:
- The current seed catalog (products, prices, stock, EN/AR copy) is imported into the pilot tenant.
- Import is a console command, repeatable, and reports counts.
- No customer or order data is imported; the demo's orders are discarded.
TC:
- T1: import on an empty tenant creates the expected product count.
- T2: re-running updates rather than duplicates.

**MS-302 - Platform admin bootstrap and separate authentication**
AC:
- Platform admin is created from configuration on first boot, forced to set a password and enrol TOTP.
- Platform cookie is host-scoped to the apex and is never accepted on a tenant host.
- Merchant and customer cookies are rejected on the apex.
TC:
- T1: a platform cookie replayed on a tenant host is rejected.
- T2: a merchant cookie on the apex is rejected.

**MS-303 - Retire `EnsureCreated` and the old deployment**
AC:
- The README's "delete the database" instruction is gone; migrations are the upgrade path.
- The old Render service redirects to the pilot store once verified.
- A rollback note explains how to restore the previous deployment.
TC:
- T1: a fresh clone runs with `database update` only.
- T2: the redirect preserves deep links where a matching product exists.

## E04 Platform console

### F04.1 Store list and search
**MS-401 - Store list, search and filters**
AC:
- Paginated list of stores with name, slug, plan, status, orders this month, wallet balance.
- Search by name or slug; filter by status and plan; sort by created date and by orders.
- Each row links to the store detail.
TC:
- T1: 1,000 stores paginate in under 300 ms.
- T2: search by partial slug returns the store.
- T3: a suspended store is visually distinct and filterable.

### F04.2 Store detail, suspension and restore
**MS-402 - Store detail and status control**
AC:
- Detail page shows settings, plan, usage, recent orders, wallet and audit.
- Suspend requires a reason and writes an audit entry; the storefront stays readable with checkout disabled.
- Restore reverses the status and records who did it and when.
TC:
- T1: suspension disables checkout within the cache window.
- T2: the merchant console shows the suspension reason.
- T3: restore returns checkout without data loss.

### F04.3 Plans
**MS-403 - Plan catalogue and assignment**
AC:
- Plans carry name, monthly price, per-order fee, order cap and feature flags; editable without a deploy.
- A store can be moved between plans with an audit entry and a prorated note.
- Free store, middle flat and large flat are seeded.
TC:
- T1: changing a plan changes the fee on the next delivered order only.
- T2: an invalid plan combination is rejected.
- T3: plan changes appear in the audit log.

### F04.4 Usage and operations dashboard
**MS-404 - Operations dashboard**
AC:
- One page: orders per hour, fees accrued today and this month, wallets negative, failed jobs, failed webhooks, 5xx count.
- Every number links to the filtered list behind it.
- Loads in under 1 s on the free tier with a 30-day window.
TC:
- T1: a failed webhook appears within one minute.
- T2: numbers match the underlying tables for a seeded day.

### F04.5 Platform audit
**MS-405 - Platform audit log**
AC:
- Every platform action (create, suspend, restore, plan change, login) writes actor, action, target, before/after, timestamp.
- Filterable by actor, action and store; exportable as CSV.
- Append-only: no update or delete path exists.
TC:
- T1: an audit row cannot be modified through the UI or the repository.
- T2: CSV export matches the filtered view.

## E05 Provisioning and theming

### F05.1 Store settings and logo
**MS-501 - Store settings**
AC:
- Display name, contact phone, support email, default language, currency (EGP only in v1), and policy pages.
- Logo upload validated (type, size, aspect), re-encoded, stored in R2, with a generated fallback mark.
- Changes are visible on the storefront within one cache window.
TC:
- T1: a 10 MB PNG is rejected with a readable error.
- T2: a store with no logo shows the generated mark.
- T3: Arabic and English policy pages render RTL and LTR correctly.

### F05.2 Tokens and palette theming
**MS-502 - Accent colour and palette**
AC:
- Merchant picks an accent from a curated palette; the storefront derives its tokens from it.
- Contrast is enforced: a combination below AA is refused with an explanation.
- The console keeps the Rafid identity regardless of the merchant's palette.
TC:
- T1: a low-contrast accent is refused.
- T2: two stores show two different accents on the same layout.

### F05.3 Layout variants
**MS-503 - Three storefront layouts**
AC:
- `classic`, `editorial`, `compact`, each with home, category, product, cart and checkout.
- Layout choice is per store, switchable without data loss.
- All three pass the RTL and mobile checks.
TC:
- T1: switching layout keeps products, images and settings.
- T2: each layout renders in Arabic without horizontal scroll at 360 px.

### F05.4 Publish and setup page
**MS-504 - Publish and unpublished state**
AC:
- An unpublished store serves a "setting up" page with the merchant's name and no catalog.
- Publishing requires at least one product and one shipping zone.
- The merchant sees a checklist of what is missing before publish.
TC:
- T1: publish without a product is refused with a specific message.
- T2: unpublishing hides the catalog without deleting it.

### F05.5 Footer and legal pages
**MS-505 - Footer, contact and policies**
AC:
- Footer carries the merchant's contact, the policy pages, and a "Powered by" line removable on the top plan.
- No Rafid branding on a storefront beyond that line.
- Policy pages are editable in both languages.
TC:
- T1: the line disappears on the top plan only.
- T2: an empty policy page is not linked.

## E06 Signup and onboarding

### F06.1 Merchant signup
**MS-601 - Self-service signup**
AC:
- Email, password, store name and slug; slug is suggested from the name and checked live for availability.
- Duplicate email returns the existing account path rather than an error page.
- Rate limited per IP and per email domain; a captcha after three attempts.
TC:
- T1: 20 signups from one IP in a minute are throttled.
- T2: a taken slug suggests three alternatives.
- T3: retrying the same email does not create a second tenant.

### F06.2 Email verification
**MS-602 - Verify the merchant's email**
AC:
- Signup sends a verification link valid for 24 hours, single use.
- Unverified stores are not publicly reachable.
- Resend is rate limited.
TC:
- T1: an expired token is refused with a resend option.
- T2: a verified store becomes reachable immediately.

### F06.3 Trial subscription
**MS-603 - Trial period**
AC:
- Every new store starts on a 14-day trial of the paid feature set, then drops to the free plan automatically.
- Trial state is visible in the merchant console with days remaining.
- No card is required at signup.
TC:
- T1: after the trial, features above the free plan are disabled, not deleted.
- T2: the countdown is correct across a timezone boundary.

### F06.4 Setup wizard
**MS-604 - Five-step wizard**
AC:
- Steps: store identity, first category, first product, shipping zone, publish. Each step is skippable and resumable.
- Progress is persisted server-side; abandoning and returning resumes at the same step.
- The wizard ends on a published store with a link to the storefront.
TC:
- T1: closing the browser mid-wizard resumes at the right step.
- T2: completing the wizard produces a reachable store.
- T3: each step validates server-side, not only in the browser.

### F06.5 Demo store and sample catalog
**MS-605 - Explore before signing up**
AC:
- A read-only demo store with a sample catalog, in Arabic and English.
- The demo cannot accept orders and says so.
- A "start your store" call to action returns to signup with the chosen language.
TC:
- T1: checkout on the demo is disabled.
- T2: the demo is excluded from usage metrics and billing.

## E07 Catalog core

### F07.1 Categories
**MS-701 - Categories CRUD**
AC:
- Create, rename, reorder, deactivate; names in Arabic and English; slug per store.
- A product belongs to at most one category; uncategorised is a valid state.
- Deleting a category with products is refused; deactivation is offered instead.
TC:
- T1: duplicate slug in one store is refused; the same slug in another store is allowed.
- T2: deactivating a category hides it from the storefront but keeps products reachable by URL.

### F07.2 Products
**MS-702 - Product CRUD with SKU**
AC:
- Name, description, price, compare-at price, stock, category, weight, active flag, in both languages.
- SKU unique per store; auto-suggested if blank.
- Slug unique per store, generated from the English name.
TC:
- T1: duplicate SKU refused with a specific message.
- T2: a product with no Arabic name falls back to English on the Arabic storefront.

### F07.3 Variants
**MS-703 - Up to three variants per product**
AC:
- Variants with name, price delta and stock; the product price is the base.
- Stock is tracked per variant when variants exist, and at product level otherwise.
- The storefront shows a selector only when variants exist.
TC:
- T1: buying a variant decrements the variant, not the product.
- T2: a product with no variants behaves exactly as today.

### F07.4 Images
**MS-704 - Image upload and pipeline**
AC:
- Up to 6 images per product; validated by magic bytes, re-encoded to WebP at three sizes.
- Stored under a per-tenant path in R2 with a content hash; quota enforced before upload.
- Alt text required for the first image.
TC:
- T1: a renamed .exe is rejected.
- T2: exceeding the quota blocks the upload with the remaining allowance shown.
- T3: deleting a product removes its images.

### F07.5 Listing, filters and search
**MS-705 - Catalog listing at scale**
AC:
- Server-side pagination (24 per page), sort by price, newest, name; filter by category and availability.
- Search across name and description in both languages, with an empty state.
- 500 products per store load in under 300 ms server time.
TC:
- T1: page 21 of a 500-product store is correct and fast.
- T2: an Arabic query matches an Arabic name.

### F07.6 Stock ledger
**MS-706 - Stock movements**
AC:
- Every change (order, cancellation, return, manual edit, import) writes a movement row with reason and actor.
- Current stock is derived and reconciled nightly against the ledger.
- The console shows the last 20 movements per product.
TC:
- T1: a cancellation returns stock and records the reason.
- T2: a manual edit without a reason is refused.

## E08 Catalog operations

### F08.1 Import
**MS-801 - CSV import with a validation report**
AC:
- Upload, map columns, preview the first 20 rows, then commit; every row reports success or the reason it failed.
- Import is transactional per batch; a failed row does not roll back the successful ones, and the report says which.
- Handles 5,000 rows within two minutes on the free tier.
TC:
- T1: a file with a duplicate SKU imports the first and reports the second.
- T2: a malformed price is reported by row and column.
- T3: re-importing the same file updates rather than duplicates.

### F08.2 Export
**MS-802 - CSV export**
AC:
- Exports the full catalog in the same column shape the import accepts, so export → edit → import round-trips.
- Exports run in the background for large catalogs and email a link.
TC:
- T1: round-trip of 100 products changes nothing.
- T2: Arabic text survives the round-trip in UTF-8.

### F08.3 Bulk edits
**MS-803 - Bulk price and stock edit**
AC:
- Select products, apply a percentage or fixed change to price, or set stock, with a preview of the effect.
- Every change writes stock movements and an audit entry.
- Undo is available for 24 hours via an inverse operation.
TC:
- T1: a 10% increase applies to the selection only.
- T2: undo restores the exact previous values.

### F08.4 Low stock
**MS-804 - Low-stock alerts**
AC:
- Per-product threshold, default 5; the console lists what is low, and an email digest goes daily.
- Out-of-stock products are hidden from the storefront by default, configurable per store.
TC:
- T1: dropping below the threshold lists the product the same day.
- T2: the digest is not sent when nothing is low.

## E09 Orders and fulfilment

### F09.1 Order search
**MS-901 - Order list and filters**
AC:
- Filter by status, date range, payment method, customer, and search by order number or phone.
- Paginated, with a total count and a CSV export of the filtered set.
- Order detail shows lines, address snapshot, payment state, timeline and notes.
TC:
- T1: a filter by date range returns the right count.
- T2: search by phone finds the order.

### F09.2 Pipeline, timeline, notes
**MS-902 - Status pipeline per store**
AC:
- Confirmed → Processing → Shipped → Delivered, with cancellation and return branches; invalid transitions rejected server-side.
- Every transition writes a timeline entry with actor and time; internal notes are separate from customer-visible ones.
- Auto-close to Delivered after the configured window from Shipped.
TC:
- T1: skipping from Confirmed to Delivered is refused.
- T2: auto-close fires for a shipped order past its window and writes a timeline entry.

### F09.3 Returns and refunds
**MS-903 - Returns and refunds**
AC:
- A return references an order, a reason and a quantity per line; status Requested → Approved → Received → Refunded.
- Stock returns on Received; the fee line for that order is reversed with a credit note on Refunded.
- The customer sees the return state on their order page.
TC:
- T1: refunding reverses the platform fee exactly once.
- T2: returning a quantity restores stock and records a movement.

### F09.4 Packing slip
**MS-904 - Packing slip PDF**
AC:
- One PDF per order or in a batch for a filtered list, with lines, quantities, address and the store's logo.
- Arabic and English versions.
- Generated server-side, no external service.
TC:
- T1: a batch of 20 produces one PDF with 20 pages.
- T2: Arabic renders with correct shaping.

### F09.5 Invoice
**MS-905 - Customer invoice PDF**
AC:
- An invoice per order with the store's details, tax fields (rate configurable, zero by default), and the order total.
- Sequential numbering per store, no gaps.
- Emailed to the customer on request and downloadable by the merchant.
TC:
- T1: numbering is gapless under concurrent orders.
- T2: the total matches the order exactly.

## E10 Shipping and COD

### F10.1 Zones
**MS-1001 - Shipping zones per store**
AC:
- Create, edit, deactivate zones with Arabic and English names, fee, free-delivery threshold, min/max days.
- A deactivated zone blocks delivery to its governorates with a readable message.
- Changes affect new checkouts only; existing orders keep their snapshot.
TC:
- T1: deactivating a zone makes its governorates unselectable.
- T2: changing a fee does not alter an existing order.

### F10.2 Governorate mapping
**MS-1002 - Governorate editor**
AC:
- All 27 governorates listed, each assigned to a zone; bulk move by zone.
- A governorate can belong to exactly one zone.
- The editor warns when a governorate is unassigned.
TC:
- T1: moving a governorate updates checkout immediately.
- T2: an unassigned governorate cannot be checked out to.

### F10.3 COD settings
**MS-1003 - Cash on delivery**
AC:
- Enable/disable per store, fee, and maximum order value; a COD order above the ceiling is refused with a specific message.
- COD orders carry payment status Due on delivery until delivered, then Collected.
- The merchant can disable COD per zone.
TC:
- T1: an order above the ceiling cannot choose COD.
- T2: marking delivered sets the payment status and writes a timeline entry.

### F10.4 Delivery windows and free threshold
**MS-1004 - Delivery estimate and free-delivery nudge**
AC:
- Estimated window shown from the zone's min/max days; free-delivery threshold applied after the coupon.
- The nudge shows the remaining amount, in both languages.
- Both are computed server-side at submit, not trusted from the page.
TC:
- T1: a basket above the threshold pays zero shipping.
- T2: a tampered page total is corrected at submit.

## E11 Billing

### F11.1 Plan catalogue
**MS-1101 - Plans and pricing, both shapes**
AC:
- One plan model that carries a monthly price, a per-order fee, or both: Start 599 / Growth 1,199 / Pro 1,999 EGP a month with no per-order fee; free store at 2 EGP per delivered order; large flat at about 4,900 EGP with no per-order fee; affiliate 20% of top-ups.
- Prices in EGP, in configuration and editable in the console, versioned so an issued invoice keeps its old price.
- Feature flags per plan drive the UI, and the merchant can switch shape or tier at any time (proration on upgrade, period end on downgrade).
TC:
- T1: changing a price does not alter an issued invoice.
- T2: a feature disabled on the plan is hidden and refused server-side.

### F11.2 Subscription lifecycle
**MS-1102 - Subscription states and shape switching**
AC:
- Trial → Active → PastDue → Restricted → Cancelled, with dates and reasons.
- Switching between the per-order shape and a subscription is a plan change with a proration, not a new account; downgrade takes effect at the end of the period, upgrade immediately.
- Cancellation keeps data and makes the store read-only after the period ends.
TC:
- T1: downgrade mid-period keeps paid features until the period ends.
- T2: cancellation never deletes data.

### F11.3 Fee accrual
**MS-1103 - Per-order fee**
AC:
- A delivered order writes exactly one fee line at the plan's rate; idempotent on order id.
- Returns reverse the fee with a credit note; a fee is never edited, only reversed.
- Fees are queryable per store, per day, per invoice.
TC:
- T1: delivering the same order twice creates one fee.
- T2: a refunded order shows fee + reversal netting to zero.

### F11.4 Wallet and top-ups
**MS-1104 - Merchant wallet**
AC:
- Balance, append-only entries, and a running balance that reconciles to the sum of entries.
- Top-up by card (gateway) or manual transfer approved by the platform; minimum 100 EGP.
- Negative balance beyond -200 EGP for 7 days restricts checkout.
TC:
- T1: the running balance equals the sum of entries after 1,000 operations.
- T2: a manual top-up requires a platform approval and writes an audit entry.

### F11.5 Invoices
**MS-1105 - Monthly invoice**
AC:
- Monthly invoice per store: period, orders, fees, top-ups, balance, total due; PDF in Arabic and English.
- Issued on the 1st for the previous month; emailed to the merchant and visible in the console.
- Invoice numbering is gapless per year.
TC:
- T1: totals match the fee ledger for the period.
- T2: the PDF renders Arabic correctly.

### F11.6 Dunning
**MS-1106 - Reminders and restriction**
AC:
- Reminders at 7, 3 and 1 day before restriction; the merchant sees the amount and what to do.
- Restriction disables checkout, keeps the storefront readable, and says why on the storefront.
- Restriction is lifted automatically on top-up.
TC:
- T1: a top-up lifts restriction within one job cycle.
- T2: no reminder is sent when the balance is positive.

### F11.7 Affiliate
**MS-1107 - Affiliate programme**
AC:
- Affiliate codes, attribution on signup, 20% of the merchant's top-ups credited to the affiliate, per the post's model.
- Attribution is first-touch, valid 90 days, and cannot be self-referred.
- Payouts are recorded manually in v1 with a statement per affiliate.
TC:
- T1: a self-referral is rejected.
- T2: a 1,000 EGP top-up credits 200 EGP exactly once.

### F11.8 Public pricing and the comparison

**MS-1108 - Public pricing page with the merchant's own comparison**
AC:
- A public page listing both shapes and every tier, in Arabic and English, prices in EGP.
- A merchant signed in sees which shape is cheaper at his own order volume, with the arithmetic shown; a visitor can enter a monthly order count and see the same.
- The page states what the per-order fee and the subscription include, and the affiliate terms.
TC:
- T1: at 299 orders a month the page shows the per-order plan as cheaper; at 301 it shows Start.
- T2: the arithmetic matches the fee ledger for a seeded merchant.
- T3: the page renders correctly in Arabic with RTL numbers and currency.

## E12 Payments

### F12.1 Gateway client
**MS-1201 - Paymob/Fawry integration, test mode**
AC:
- Card payment at checkout through the gateway's hosted page; credentials per environment, never in the repo.
- Success, failure and cancellation all return to the order with the right state.
- No card data touches the application.
TC:
- T1: a declined test card leaves the order unpaid and shows a readable message.
- T2: a cancelled payment returns to checkout with the cart intact.

### F12.2 Webhook
**MS-1202 - Signed, idempotent webhook**
AC:
- HMAC verification with a per-tenant secret and a timestamp window; a bad signature returns 401 and writes an audit entry.
- Duplicate delivery is idempotent; the order moves to Paid once.
- Unknown references are logged and acknowledged without creating anything.
TC:
- T1: a replayed webhook does not double-credit.
- T2: a forged signature is rejected and audited.

### F12.3 Refunds
**MS-1203 - Gateway refunds**
AC:
- Refund from the order page, full or partial, through the gateway, with the gateway reference stored.
- A refund updates payment status and writes a timeline entry.
- Failed refunds surface the gateway's reason.
TC:
- T1: a partial refund leaves the order total intact and records the refunded amount.
- T2: a refund larger than the captured amount is refused.

### F12.4 Settlement view
**MS-1204 - Settlement and reconciliation**
AC:
- Per store: gateway settlements, fees, refunds and COD cash, with a monthly reconciliation statement.
- A discrepancy list shows orders paid but not settled, and settled but not matched.
- Exportable as CSV for the merchant's accountant.
TC:
- T1: a settled-but-unmatched order appears in the discrepancy list.
- T2: the statement total equals the sum of matched settlements.

## E13 Customers and storefront

### F13.1 Accounts
**MS-1301 - Customer accounts per store**
AC:
- Register, sign in, sign out, password reset by email; the same email can exist in two stores as two accounts.
- A shopper can check out as a guest; an account is offered after the order.
- Sessions are host-scoped so a session in one store never authenticates in another.
TC:
- T1: a cookie from store A is rejected by store B.
- T2: password reset completes end to end in Arabic.

### F13.2 Address book
**MS-1302 - Saved addresses**
AC:
- Save up to 5 addresses per customer, with a default; checkout prefills from the default.
- Editing an address does not alter past orders (snapshot).
- Governorate drives the shipping zone, as today.
TC:
- T1: changing the default address changes the next checkout only.
- T2: deleting an address used by an order is refused.

### F13.3 Reviews
**MS-1303 - Verified reviews**
AC:
- Only a customer with a delivered order for that product can review; one review per customer per product.
- The merchant can reply, not delete; moderation can hide with a reason.
- Rating average and count shown on the product page and in structured data.
TC:
- T1: a review without a delivered order is refused.
- T2: hiding a review removes it from the average.

### F13.4 Storefront search
**MS-1304 - Search, filters and sort**
AC:
- Search across name, description and category in both languages; filters by price range and availability; sort by price and newest.
- Empty state suggests categories; a search with no results logs the term for the merchant.
- Results in under 300 ms for 500 products.
TC:
- T1: a search term with no match shows the empty state and is logged.
- T2: filters and search combine correctly.

### F13.5 SEO
**MS-1305 - SEO and sharing**
AC:
- Per-product and per-category meta title and description, canonical URLs, `sitemap.xml` per store, `robots.txt` that keeps an unpublished store out of search.
- Structured data (`Product`, `Offer`, `AggregateRating`) matching the visible content.
- Open Graph tags with the product image.
TC:
- T1: the sitemap lists active products only.
- T2: structured data validates for a product with reviews.

### F13.6 Performance
**MS-1306 - Performance budget**
AC:
- Storefront home and product pages under 2.5 s first contentful paint on a throttled 3G profile with a 500-product store.
- Images served at the right size per breakpoint; CSS and JS under 100 KB uncompressed each.
- A performance test runs in CI against a seeded store.
TC:
- T1: the budget test fails a build that adds 200 KB of JS.
- T2: a product page requests no image larger than needed for its slot.

## E14 Notifications

### F14.1 Email infrastructure
**MS-1401 - Email queue and templates**
AC:
- Every email is queued in the database then sent, with retries and a per-recipient language.
- Templates in Arabic and English, with a plain-text alternative and the store's name in the from-name.
- A test mode sends to a single address regardless of recipient.
TC:
- T1: a provider outage leaves the message queued and it sends on recovery.
- T2: an Arabic recipient receives the Arabic template.

### F14.2 Order lifecycle emails
**MS-1402 - Order emails**
AC:
- Order confirmation, shipped (with tracking), delivered, cancelled and refunded, each togglable per store.
- The merchant receives a copy of new orders, batched if more than 10 an hour.
- Links in the email open the store's own domain.
TC:
- T1: disabling "shipped" email stops it without affecting others.
- T2: the confirmation total matches the order.

### F14.3 Alerts and bounces
**MS-1403 - Alerts, bounces and complaints**
AC:
- Merchant alerts for low stock, negative wallet, failed webhook and failed payment.
- Hard bounces mark the address unusable and show it in the console; complaints suppress all sending.
- A daily digest at most one email per merchant.
TC:
- T1: a bounced address is not retried.
- T2: the digest sends once a day even with many events.

## E15 Security and operations

### F15.1 Rate limiting
**MS-1501 - Rate limits**
AC:
- Limits on signup, login, password reset, checkout, search and webhook endpoints, per IP and per tenant.
- A limited request returns 429 with `Retry-After` and a readable message.
- Limits are configuration, not constants.
TC:
- T1: 10 failed logins from one IP are throttled.
- T2: normal browsing never hits a limit.

### F15.2 Audit trail
**MS-1502 - Merchant audit**
AC:
- Every merchant action that changes data writes actor, action, entity, before/after and time.
- Filterable and exportable; retained for 12 months.
- Read-only to the merchant.
TC:
- T1: a price change is visible with its old and new value.
- T2: the audit cannot be edited through the UI.

### F15.3 Backups and restore
**MS-1503 - Backup with a tested restore**
AC:
- Daily encrypted database backup to separate storage; a Neon branch before each deploy.
- A documented restore procedure, rehearsed once and recorded with a date and a result.
- Media backup policy stated (R2 versioning or a weekly copy).
TC:
- T1: a restore into a scratch database produces a working application.
- T2: the backup file cannot be read without the key.

### F15.4 Data export and deletion
**MS-1504 - Data rights**
AC:
- A merchant can export all their data (catalog, orders, customers) as CSV/JSON at any time.
- A customer can request deletion; the request is honoured within 30 days and recorded, with order records anonymised rather than deleted where accounting requires retention.
- A closed store is deleted after 90 days, with a warning at 60.
TC:
- T1: export produces a complete, re-importable catalog.
- T2: deletion anonymises the customer but keeps the order total.

### F15.5 Observability
**MS-1505 - Logs and dashboards**
AC:
- Structured logs with tenant id and request id; errors carry the order or store reference.
- The operations page from MS-404 is the operator's morning view; alerts go to the operator's email on 5xx spikes and failed jobs.
- Log retention is stated.
TC:
- T1: an error in checkout is traceable to the store and order from the log line.
- T2: a simulated 5xx spike sends one alert, not a hundred.

### F15.6 Load test
**MS-1506 - Load and oversell test**
AC:
- 50 concurrent checkouts for a product with 10 units result in exactly 10 orders.
- A 500-product store sustains 20 requests per second on the free tier without errors, with the p95 recorded.
- Results are written into the repo with the date and the configuration.
TC:
- T1: oversell test yields exactly 10.
- T2: the load test is repeatable from a documented command.

## E16 Design system

### F16.1 Tokens and fonts
**MS-1601 - Rafid tokens and self-hosted fonts**
AC:
- IBM Plex Sans Arabic and Inter self-hosted with licences; a token layer for colour, type, spacing, radius and shadow, matching Rafid HR and Rafid ERP.
- Light theme only in v1, with the token layer ready for dark.
- No external font or icon request.
TC:
- T1: the asset-locality test passes.
- T2: the same token file renders the console and the platform pages consistently.

### F16.2 Console components
**MS-1602 - Merchant console design**
AC:
- Tables, forms, empty states, dialogs and toasts follow the Rafid component patterns; every screen has an empty and an error state.
- Arabic and English layouts both correct, including RTL tables and form labels.
- Keyboard reachable, focus visible, contrast AA.
TC:
- T1: every console screen has a designed empty state.
- T2: tab order reaches every control on the product form.

### F16.3 Storefront shell
**MS-1603 - Neutral storefront shell**
AC:
- A neutral shell that carries the merchant's brand: logo, accent, layout; Rafid appears only in the "Powered by" line.
- Shared components (product card, price, stock badge, cart drawer) used by all three layouts.
- RTL mirroring tested at 360 px, 768 px and 1440 px.
TC:
- T1: two stores look like two different shops.
- T2: the shell has no hardcoded copy.

### F16.4 Accessibility and RTL audit
**MS-1604 - Audit and fixes**
AC:
- Every storefront and console page passes an automated accessibility check with no critical findings, and a manual keyboard pass.
- Arabic pages have no mixed-direction artefacts in prices, numbers or order numbers.
- Reduced motion respected; skip links and landmarks present.
TC:
- T1: the automated check is part of CI.
- T2: an Arabic order page reads correctly with a screen reader.

---

## E17 API spine (new after the 01:58 revision)

### F17.1 Authentication across the boundary

**MS-1701 - Token authentication and sessions**
AC:
- 15-minute JWT access token with tenant, user and session claims; refresh token rotated on every use, hashed at rest, in its own table with a family id.
- Access token is never persisted in the browser; refresh cookie is HttpOnly, Secure, SameSite=Lax, scoped to the API host.
- Sign-out, password change and disable revoke the session immediately (zero window); a reused revoked refresh token revokes the whole family.
TC:
- T1: a revoked session's access token is rejected on the next request.
- T2: replaying an old refresh token kills the family and forces a re-login.
- T3: a token for tenant A is rejected on tenant B's host.

### F17.2 Contracts and client generation

**MS-1702 - API conventions and a generated Angular client**
AC:
- Versioned routes, one error envelope, one pagination shape, money as a decimal string with a currency code, `Idempotency-Key` on retryable writes.
- OpenAPI is generated per environment and the Angular client is generated from it in CI.
- A changed DTO without a regenerated client fails the build.
TC:
- T1: renaming a DTO field breaks CI with a readable message.
- T2: the published OpenAPI document matches the running API.

### F17.3 Edge concerns

**MS-1703 - CORS, rate limits, health, correlation**
AC:
- CORS allow-list per environment for the two front-end origins; credentials only on the refresh route.
- Rate limits on auth, signup, checkout and webhook routes, per IP and per tenant.
- `/health`, `/health/ready`, and a correlation id echoed in the error envelope and the logs.
TC:
- T1: an origin outside the allow-list is refused.
- T2: a rate-limited request returns 429 with `Retry-After`.

### F17.4 Server-side rendering

**MS-1704 - Storefront SSR service**
AC:
- Angular SSR build served by a Node process; static routes prerendered at build, product/category/search/cart server-rendered, hydration on the client.
- Rendered HTML cached 60 s keyed by tenant and path, invalidated on catalog change.
- A crawler fetching a product URL receives the full HTML with title, meta, structured data and price.
TC:
- T1: `curl` of a product URL returns the product name and price in the HTML.
- T2: the SSR service survives the API being briefly unavailable and shows a designed error page.
- T3: p95 render under 300 ms with a 500-product catalog.

### F17.5 Front-end pipeline

**MS-1705 - Build and deploy both Angular apps**
AC:
- One workspace, two apps, one library; environment configuration injected at build, no secrets in the bundle.
- CI builds and tests both apps on every push; the console deploys as static, the storefront as SSR.
- A preview deploy per pull request.
TC:
- T1: a broken Angular build blocks the PR.
- T2: the bundle contains no secret and no external asset URL.

## E18 Angular front end (new after the 01:58 revision)

### F18.1 Foundation

**MS-1801 - Workspace, UI library and app shell**
AC:
- Angular workspace with `apps/storefront`, `apps/console`, `libs/ui`; standalone components, signals, lazy routes.
- The Rafid token layer and the component set (buttons, fields, table, dialog, drawer, toast, empty state, skeleton, money display, status chip) live in `libs/ui` and are consumed by both apps.
- Arabic and English bundles, `dir` switching, logical CSS properties, focus management on route change.
TC:
- T1: the same component renders correctly in both languages and directions.
- T2: a missing translation key fails the build.
- T3: every route has a designed loading, empty and error state.

**MS-1802 - Auth screens, guards and interceptors**
AC:
- Sign-in, sign-up, verify, forgot and reset screens for merchant and customer; platform sign-in with TOTP.
- Interceptors: token, refresh-on-401 with a single in-flight refresh, error envelope to a toast, correlation id.
- Guards per area; the API repeats every check, and a test asserts a guard-only route still returns 403 from the API.
TC:
- T1: an expired token triggers one refresh, not a storm of them.
- T2: a failed refresh redirects to sign-in and preserves the intended route.

### F18.2 Merchant console

**MS-1803 - Catalog screens**
AC:
- Categories, products, variants and image upload with drag-and-drop, progress and quota errors; list with filters, search, bulk selection and inline stock edit.
- Server-side pagination and sorting; the URL carries the filter state so a view can be shared.
- Every destructive action asks for confirmation and reports the result.
TC:
- T1: 500 products paginate and filter without a full reload.
- T2: a failed image upload shows the reason and keeps the rest of the form.

**MS-1804 - Orders, fulfilment and shipping screens**
AC:
- Order list with filters and saved views; order detail with timeline, notes, status actions, packing slip and invoice download.
- Returns flow with the same states as the API; shipping zones and governorate editor with a map-free table.
- Bulk actions on a filtered selection, with a confirmation that states the count.
TC:
- T1: an invalid status transition is impossible from the UI and refused by the API.
- T2: a batch of 20 packing slips downloads as one PDF.

**MS-1805 - Billing, wallet and pricing screens**
AC:
- Plan and shape comparison at the merchant's own order volume, with the arithmetic shown; plan change with proration preview.
- Wallet balance, top-up flow, ledger with filters, invoices list and download.
- The public pricing page in the storefront app reads the same plan configuration.
TC:
- T1: at 299 orders the comparison shows the per-order plan; at 301 it shows Start.
- T2: a top-up is reflected in the wallet without a reload.

**MS-1806 - Settings, onboarding and team**
AC:
- Store settings, branding with palette guard, policy pages, team members and roles, notification preferences.
- The five-step wizard with resumable server-side state and a publish checklist.
- Every setting shows a one-line explanation of what it changes.
TC:
- T1: closing the browser mid-wizard resumes at the right step.
- T2: a staff member cannot reach billing.

### F18.3 Platform console

**MS-1807 - Platform screens**
AC:
- Store list, detail, suspend and restore with a reason, plan assignment, usage and the operations dashboard, audit log with filters and CSV export.
- Platform area is reachable only on the apex host with a platform token.
TC:
- T1: a merchant token cannot load any platform route.
- T2: the dashboard numbers match the API for a seeded day.

### F18.4 Storefront

**MS-1808 - Storefront core**
AC:
- Home, category, product, search, cart, checkout, account, order tracking; three layout variants; per-store logo, accent and default language.
- SSR for every catalog and checkout route with hydration; cart survives a reload and a device change for a signed-in shopper.
- Checkout works at 360 px in Arabic with the COD and card paths.
TC:
- T1: a product page renders server-side and hydrates without a layout shift.
- T2: two stores with different accents and layouts look like two different shops.
- T3: checkout completes end to end in Arabic on a 360 px viewport.

**MS-1809 - Storefront extras**
AC:
- Verified reviews with rating summary, search with filters and sort, sitemap and robots per store, structured data matching visible content, Open Graph tags.
- Performance budget enforced in CI: first contentful paint under 2.5 s on a throttled profile with a 500-product catalog.
TC:
- T1: structured data validates for a product with reviews.
- T2: a 200 KB JS addition fails the budget check.


## Deferred epics (written, not estimated)

### E19 - Rafid ERP link (20 working days when taken)

**MS-1901 - Store link code and connection** - a store connects to a Rafid ERP company with a code; the connection is revocable; AC: only the ERP company admin can accept; the link shows in both consoles.
**MS-1902 - Delivered order becomes a sales invoice** - with customer mapping, tax rate and currency; idempotent on order id; a failure is retried and visible.
**MS-1903 - Stock synchronisation** - ERP stock decrements on order and restores on return, with a conflict report when the two disagree.
**MS-1904 - Cash and fees in the ledger** - COD cash posts to the ERP cash account; the platform fee posts as an expense; a monthly statement reconciles.

### E20 - PWA and native shell (12 working days when taken)

**MS-2001 - Offline storefront** - catalog and cart browse offline in the PWA, checkout online only; the API already supports it after E17.
**MS-2002 - Installable PWA** - manifest, service worker, install prompt, update flow.
**MS-2003 - Merchant mobile shell** - order list and status changes on a phone.

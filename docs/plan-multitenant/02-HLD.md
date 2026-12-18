# HLD - MiniShop on the Rafid architecture

| | |
| --- | --- |
| Version | 1.0 (draft for review) |
| Date | 19 December 2026 |
| Status | Planning only. Nothing built. |
| Companion | [BRD](01-BRD.md), [backlog](04-BACKLOG.md), [estimation](06-ESTIMATION.md) |

## 1. What this document decides

The architecture is Rafid's, not a new one. Where MiniShop has to differ, the difference is written as a decision with its cost in section 18, not left for the implementer to discover. The goal is that a builder who has worked on Rafid HR or Rafid ERP can open MiniShop and recognise every layer.

## 2. Principles inherited from Rafid

1. **Clean Architecture, four projects, one direction.** Domain has no dependencies. Application depends on Domain. Infrastructure implements Domain contracts. Web composes the graph and adapts HTTP.
2. **Controllers do not touch EF.** Every read and write goes through an Application service and a repository contract.
3. **Tenant isolation is a database guarantee**, not a coding convention: `TenantId` on every tenant table, row-level security, and an application role that cannot bypass it.
4. **The platform console is a separate area with its own identity.** Platform staff never sign in through the merchant login.
5. **Everything self-hosted.** Fonts, CSS, JS, icons in `wwwroot/assets`, no CDN, with a test that fails the build if an external reference appears.
6. **Bilingual by construction.** Every string in resources, every layout RTL-aware, Arabic and English first-class.
7. **Stories, acceptance criteria and test cases before code.** A story is done when it is implemented, tested and deployed.
8. **Free infrastructure only** until Ahmed decides otherwise, with the limits written down (section 19).

## 3. System context

```
Shopper (mobile, Arabic-first)
    |  https://<store>.rafidhq.com
    v
+---------------------------+         +----------------------------+
|  MiniShop web application | <-----> |  Paymob / Fawry (payments) |
|  storefront + merchant    |         +----------------------------+
|  console + platform admin |         +----------------------------+
+---------------------------+ <-----> |  Brevo / domain SMTP       |
    |            |                    +----------------------------+
    |            |                    +----------------------------+
    |            +------------------> |  Cloudflare R2 (images)    |
    v                               +----------------------------+
+---------------------------+
| Neon PostgreSQL (RLS)     |
+---------------------------+
    ^
    | later, not in v1
+---------------------------+
| Rafid ERP (invoices,      |
| stock, ledger)            |
+---------------------------+
```

## 4. Containers

| Container | Responsibility | Notes |
| --- | --- | --- |
| `MiniShop.Web` | MVC controllers, Razor views, areas (Storefront, Merchant, Platform), middleware, authentication, resources | The only executable |
| `MiniShop.Application` | Use cases: catalog, cart, checkout, orders, shipping, billing, wallet, onboarding, reviews | No EF, no HTTP |
| `MiniShop.Domain` | Entities, value objects, repository and gateway contracts, domain rules (money, fee accrual, order state machine) | No dependencies |
| `MiniShop.Infrastructure` | EF Core, PostgreSQL, repositories, migrations, R2 media store, gateway clients, email sender, background job store | Implements Domain contracts |
| PostgreSQL | Data, RLS, constraints | Neon free tier |
| Object storage | Product and logo images | R2 free tier |
| Background worker | Fee accrual, order auto-close, email queue, invoice generation | In-process hosted service in v1; a separate worker only if the free tier forces it |

## 5. Layering and module map

```
Domain
  Entities/        Tenant, StoreSettings, MerchantUser, Customer, Address, Category,
                   Product, ProductVariant, ProductImage, Cart, CartLine, Order, OrderLine,
                   Shipment, Return, Coupon, Review, Wallet, WalletEntry, FeeLine,
                   Plan, Subscription, Invoice, Affiliate, AffiliateCredit, AuditEntry
  ValueObjects/    Money, Quantity, OrderNumber, Sku, Slug
  Rules/           OrderStateMachine, FeePolicy, DiscountPolicy, ShippingQuote
  Interfaces/      repositories and gateways

Application
  Onboarding/      SignupService, ProvisioningService, WizardService
  Catalog/         CatalogService, VariantService, MediaService, ImportService
  Cart/            CartService, PricingService
  Checkout/        CheckoutService, ShippingService, CouponService
  Orders/          OrderService, FulfilmentService, ReturnService, DocumentService
  Billing/         PlanService, SubscriptionService, FeeLedgerService, WalletService,
                   InvoiceService, DunningService, AffiliateService
  Customers/       AccountService, AddressService, WishlistService, ReviewService
  Platform/        TenantAdminService, UsageService, AuditService
  Notifications/   EmailComposer, NotificationDispatcher

Infrastructure
  Persistence/     AppDbContext, configurations, migrations, tenant filters
  Repositories/    one per aggregate
  Media/           R2MediaStore
  Payments/        PaymobGateway, WebhookVerifier
  Email/           BrevoEmailSender
  Jobs/            HostedService + job store

Web
  Areas/Storefront  controllers and views for the shopper
  Areas/Merchant    the merchant console
  Areas/Platform    the operator console
  Middleware/       TenantResolution, TenantContext, SecurityHeaders, RateLimit
  Resources/        SharedResources.ar.resx / .resx
  wwwroot/assets    fonts, css, js, icons (self-hosted)
```

## 6. Multi-tenancy design

### 6.1 Resolution

1. Request arrives at `<store>.rafidhq.com` (or `store.rafidhq.com` in development).
2. `TenantResolutionMiddleware` extracts the subdomain, looks the tenant up in a cache (in-memory, 60 s), and puts `TenantContext` (id, slug, status, plan) into the request scope.
3. Unknown subdomain: 404 with a neutral page. Suspended tenant: storefront readable, checkout disabled. Deleted: 410.
4. The platform console runs on the apex host (`rafidhq.com/platform`), where no tenant is resolved.
5. In v1, a custom domain is not supported; the model carries a `CustomDomain` column so adding it later is a routing change, not a schema change.

### 6.2 Isolation

- Every tenant table has `TenantId uuid not null` and an index leading with it.
- RLS enabled and **forced** on every tenant table, policy `USING (TenantId = current_setting('app.tenant_id')::uuid)`.
- The application connects as `ms_app` (no `BYPASSRLS`). Migrations run as the owner role, never as `ms_app`.
- `TenantContext` sets `app.tenant_id` on the connection for the request (EF Core `DbConnectionInterceptor`), inside a transaction or at connection open.
- No tenant in session means zero rows, not all rows. This is the failure mode that must be tested.
- A build-time test enumerates every entity implementing `ITenantOwned` and fails if its table lacks a policy. A second test runs the full suite twice, once as tenant A, once as tenant B, asserting zero cross-reads.

### 6.3 Platform-level tables

`Tenant`, `Plan`, `PlatformUser`, `PlatformAudit`, `Invoice` (platform to merchant) are **not** tenant-scoped and are reachable only from the Platform area. The distinction is explicit in code: `ITenantOwned` versus `IPlatformOwned`, and a repository may not mix them.

## 7. Data model (v1)

Tenant-scoped unless marked P.

| Table | Key columns | Notes |
| --- | --- | --- |
| Tenant (P) | Id, Slug, Name, Status, PlanId, CreatedAt, TrialEndsAt, CustomDomain | Status: Active, Suspended, Closed |
| StoreSettings | TenantId, DisplayName, LogoUrl, AccentColor, Layout, DefaultLanguage, Currency, ContactPhone, PolicyPages | One row per tenant |
| MerchantUser | TenantId, Email, PasswordHash, Role (Owner/Staff), IsActive, LastLoginAt | Email unique per tenant, not globally |
| Customer | TenantId, Email, PasswordHash, FullName, Phone, IsActive | A shopper can exist in two stores as two rows |
| Address | TenantId, CustomerId, Governorate, City, Line, Phone, IsDefault | |
| Category | TenantId, Name, NameAr, Slug, SortOrder, IsActive | New entity; today categories are inferred from product names |
| Product | TenantId, Sku, Name, NameAr, Description, DescriptionAr, Price, CompareAtPrice, Stock, CategoryId, IsActive, Weight | |
| ProductVariant | TenantId, ProductId, Name, NameAr, PriceDelta, Stock, Sku | Up to 3 per product in v1 |
| ProductImage | TenantId, ProductId, Url, AltText, SortOrder | Stored in R2 |
| Cart / CartLine | TenantId, CartId, CustomerId or AnonymousId, ProductId, VariantId, Quantity | Persisted, not session |
| Order | TenantId, OrderNumber, CustomerId, Status, PaymentMethod, PaymentStatus, Subtotal, Discount, ShippingFee, CodFee, TaxTotal, Total, Currency, AddressSnapshot, PlacedAt, DeliveredAt, AutoCloseAt | Money in `numeric(18,2)` |
| OrderLine | TenantId, OrderId, ProductId, VariantId, Sku, NameSnapshot, UnitPrice, Quantity, LineTotal | Snapshots, never joins to current catalog |
| Shipment | TenantId, OrderId, CarrierName, TrackingNumber, ShippedAt, DeliveredAt | Manual in v1 |
| Return | TenantId, OrderId, Reason, Status, Amount, CreditNoteId | |
| Coupon | TenantId, Code, Percent or Amount, MinimumSpend, ExpiresAt, IsActive, MaxRedemptions | Unique per tenant |
| Review | TenantId, ProductId, CustomerId, Rating, Body, IsVerifiedPurchase, Status | |
| Wallet | TenantId, Balance, Currency | One per tenant |
| WalletEntry | TenantId, WalletId, Kind (TopUp/Fee/CreditNote/Affiliate), Amount, BalanceAfter, Ref, CreatedAt | Append-only |
| FeeLine | TenantId, OrderId, Amount, AccruedAt, ReversedAt, InvoiceId | Created when an order is delivered |
| Plan (P) | Id, Name, MonthlyPrice, PerOrderFee, OrderCap, Features | Free store, middle flat, large flat |
| Subscription | TenantId, PlanId, Status, TrialEndsAt, PeriodStart, PeriodEnd, CancelAt | |
| Invoice (P) | TenantId, Number, PeriodStart, PeriodEnd, OrdersCount, Fees, TopUps, Total, Status, PdfUrl | Platform to merchant |
| Affiliate | Code, Name, Contact, Status | |
| AffiliateCredit | AffiliateId, TenantId, TopUpId, Amount, Status | 20% of top-ups |
| AuditEntry | TenantId or Platform, Actor, Action, Entity, EntityId, Before, After, At | |
| Session | TenantId or Platform, UserId, TokenHash, ExpiresAt, RevokedAt | Zero-window revocation, Rafid's pattern |

## 8. Request pipeline

```
SecurityHeaders
  -> RequestLocalization (ar/en, cookie + tenant default)
  -> StaticFiles (assets, cached immutable)
  -> Routing
  -> TenantResolution  (subdomain -> TenantContext; skipped for /platform and apex)
  -> Session
  -> Authentication (cookie scheme per area)
  -> Authorization (policies: MerchantOwner, MerchantStaff, PlatformAdmin, Customer)
  -> RateLimiting (signup, login, checkout, webhook endpoints)
  -> Endpoints (MVC)
```

Order matters: tenant resolution must precede authentication so the cookie can be scoped per tenant, and rate limiting must precede anything that writes.

## 9. Identity and access

| Principal | Sign-in | Cookie | Claims |
| --- | --- | --- | --- |
| Merchant user | Email + password, per tenant | `ms.merchant`, scoped to the tenant host | tenant_id, user_id, role, email |
| Customer | Email + password, per tenant | `ms.customer`, scoped to the tenant host | tenant_id, customer_id |
| Platform admin | Email + password + TOTP, apex only | `ms.platform`, apex only | platform_user_id, role |

- Passwords: PBKDF2 today (`PasswordHasher` exists) upgraded to ASP.NET Core `PasswordHasher<T>` with the current iteration count; a rehash-on-login path for existing rows.
- Password reset: token in the database, 30-minute expiry, single use, sent by email. This is a v1 requirement, not a later one.
- Session revocation: Rafid's zero-window pattern - a session row per sign-in, an in-memory revoked-set, checked on every request.
- API tokens (for the later storefront API) are out of scope in v1; the session table is the same shape so the API can be mounted without a redesign.

## 10. Key flows

### 10.1 Signup to a live store

```
POST /signup  ->  create Tenant (status Pending) + Owner + Wallet + StoreSettings + Subscription(trial)
              ->  send verification email
GET  /verify  ->  Tenant status Active, store reachable at <slug>.rafidhq.com
              ->  wizard: logo, first category, first product, shipping zone, publish
POST /publish ->  StoreSettings.IsPublished = true; storefront no longer shows the "setting up" page
```

Every step is idempotent: a retried signup with the same email returns the existing tenant rather than creating a second one.

### 10.2 Checkout to order

```
GET  /checkout           -> quote shipping from the tenant's zones, apply coupon, show total
POST /checkout           -> validate address, re-price server-side, check stock conditionally
                         -> create Order + OrderLines in one transaction, decrement stock
                         -> COD: PaymentStatus = DueOnDelivery; card: redirect to gateway
```

The server never trusts the page's totals. Stock is decremented with a conditional update (`WHERE Stock >= @qty`) so two shoppers cannot oversell the last unit.

### 10.3 Delivery to fee

```
Order reaches Delivered (merchant marks it, or auto-close 14 days after shipping)
  -> FeeLine(amount = plan.PerOrderFee) created, idempotent on OrderId
  -> WalletEntry(Fee) debited from the tenant wallet
  -> if Wallet.Balance < -200 for 7 days -> Tenant.Status = Restricted (checkout disabled)
```

A return reverses the FeeLine with a `ReversedAt` and writes a compensating `WalletEntry(CreditNote)`. Nothing is deleted from the ledger.

### 10.4 Payment webhook

```
POST /webhooks/paymob
  -> verify HMAC signature against the tenant's secret
  -> look up Order by merchant reference (tenant_id + order number)
  -> if already Paid, return 200 (idempotent)
  -> set PaymentStatus = Paid, write AuditEntry, notify merchant
```

A webhook that fails verification writes an audit entry and returns 401. It never creates an order.

### 10.5 Suspension

Platform admin suspends a tenant with a reason: `Tenant.Status = Suspended`, storefront stays readable, checkout returns a neutral "store is not accepting orders" page, merchant console shows the reason. Restore reverses it. No data is deleted.

## 11. Storefront rendering and theming

- Razor views with a shared layout and three layout variants (`classic`, `editorial`, `compact`), chosen per tenant.
- Design tokens as CSS custom properties, set per tenant from `StoreSettings.AccentColor` and a curated palette list (not free-form colours, to protect contrast).
- Logo upload with a size and aspect check; a generated fallback mark from the store's initial if no logo exists.
- The Rafid identity appears in the merchant console and the platform pages, and only in the footer line "Powered by <platform name>" on the storefront, which the top plan can remove. A merchant's shop must not look like Rafid. Details in [08-DESIGN-IDENTITY.md](08-DESIGN-IDENTITY.md).

## 12. Media

- Uploads go to R2 through the application, never directly from the browser with a public key.
- Validation: content type by magic bytes, max 5 MB, dimensions max 4000x4000, re-encoded server-side to WebP at three sizes (thumb 300, card 800, full 1600).
- Path scheme: `tenants/<tenantId>/products/<productId>/<hash>.webp`, which makes per-tenant deletion and quota accounting trivial.
- A per-tenant quota (proposal: 500 MB on free, 5 GB on paid) enforced before upload.
- No CDN: images are served by the application with long cache headers and a content hash in the file name.

## 13. Background jobs

In-process hosted service in v1, with a persisted job table so a restart does not lose work:

| Job | Cadence | What it does |
| --- | --- | --- |
| Fee accrual | every 5 min | closes orders past `AutoCloseAt`, writes FeeLines |
| Dunning | hourly | restricts tenants past the negative-balance threshold, sends reminders |
| Email queue | every 30 s | sends queued mail, retries with backoff, records bounces |
| Invoice run | monthly, 1st | builds invoices for the previous month, PDF and email |
| Media cleanup | daily | deletes orphaned images |

Constraint to accept: the free Render instance sleeps, so jobs pause when the app is asleep. The dunning and invoice jobs must therefore be catch-up jobs (compute from data, not from a timer that must fire exactly once), not cron-scheduled ones.

## 14. Email

- Sender: `no-reply@rafidhq.com` once the domain exists; Brevo's HTTPS API, because Render's free tier blocks SMTP ports.
- Templates in Arabic and English, plain-text alternative, per-store display name in the "from" name.
- Every message is queued in the database first, then sent, so a provider outage does not lose an order confirmation.
- Bounce and complaint handling: a hard bounce marks the address unusable and the console shows it.

## 15. Observability

- Structured logs (Serilog or the built-in JSON console logger) with `tenant_id`, `request_id`, `user_id`, `order_number` where relevant.
- `/health` (liveness) and `/health/ready` (database reachable, storage reachable).
- One operational page in the Platform area: orders per hour, fees accrued, wallets negative, failed jobs, failed webhooks. It is the page Ahmed opens in the morning.
- Error budget awareness is manual at this scale: a simple counter of 5xx per hour on the same page.

## 16. Security model

| Threat | Control |
| --- | --- |
| Cross-tenant read/write | RLS + forced policies + `ITenantOwned` build test + isolation tests |
| IDOR on order/product ids | every query filtered by tenant through the repository, never by id alone; tests that request another tenant's id and expect 404 |
| Session theft | HttpOnly, Secure, SameSite=Lax cookies scoped per host; session row revocation on sign-out and password change |
| Signup abuse | rate limit per IP and per email domain, email verification before the store is public, a captcha on the third attempt |
| Checkout abuse | rate limit per IP and per tenant, server-side re-pricing, idempotency key per cart |
| Webhook forgery | HMAC verification with a per-tenant secret, timestamp window, replay rejection |
| Upload abuse | magic-byte validation, re-encode, size and dimension caps, no executable extensions, images served with `Content-Disposition: inline` and a strict `Content-Type` |
| Price tampering | the browser never sends a price; the server re-prices every line from the catalog |
| Coupon abuse | per-tenant unique codes, redemption caps, server-side validation at both apply and submit |
| Admin takeover | platform accounts require TOTP; platform area is apex-only and not reachable from a tenant host |

## 17. Deployment, environments and CI

| Environment | Host | Database | Purpose |
| --- | --- | --- | --- |
| Local | `dotnet run` | local PostgreSQL in Docker, or SQLite for UI work only | development |
| Staging | Render free web service | Neon branch | review before production |
| Production | Render free web service | Neon main | merchants |

- One Render service in v1; a second one only if the API epic lands.
- `Dockerfile` already exists and is kept.
- GitHub Actions on push and PR: build, unit tests, integration tests against a Postgres service container, the RLS policy test, the no-external-asset test, and a migration check (`dotnet ef migrations script` must be empty after applying).
- Deploy = merge to main after green, backup branch first, then `dotnet ef database update` as a release step. This replaces today's `EnsureCreated`.
- Secrets in Render environment variables; no secret in the repo; the platform admin bootstrap password comes from an environment variable and is rotated on first login.

## 18. Differences from Rafid, each a decision with its cost

| # | Rafid | MiniShop | Why | Cost |
| --- | --- | --- | --- | --- |
| 1 | .NET 10 | **.NET 10** (upgrade from 8) | One framework across three products; .NET 8 is out of support | 2 days: SDK, package bumps, nullable warnings, re-test of every screen |
| 2 | PostgreSQL on Neon | Same | Free, and RLS is the tenancy mechanism | 3 days: EF provider swap, `numeric` for money, `EnsureCreated` to migrations, seed rewrite |
| 3 | RLS with a non-bypassing role | Same | The only isolation guarantee worth having | 4 days: policies, interceptor, isolation tests, policy build check |
| 4 | Tenant = a company with employees | Tenant = a store with a catalog and orders | Different domain, same tenancy | none beyond the domain model |
| 5 | ASP.NET Identity-style users per tenant | Merchant users and shoppers are different principals with different cookies | A shopper must never reach a merchant screen, and one person may shop in many stores | 2 days: two authentication schemes, per-host cookie scoping |
| 6 | Session cart in memory | **Persisted cart** in the database | A shopper returns tomorrow; a free host restarts | 1 day |
| 7 | No media uploads | R2 object storage with re-encode | Product images are the product | 3 days: storage adapter, validation, resizing, quota |
| 8 | Email via Brevo, currently stopped | Brevo plus the rafidhq.com domain when it exists | Order email is not optional in commerce | 2 days |
| 9 | No payments | Paymob/Fawry integration with webhooks | The model needs card payment, and COD needs a payment status | 5 days |
| 10 | Background jobs in-process | In-process, but catch-up style | The free host sleeps | 1 day |
| 11 | Platform console already exists | Built again, smaller | Different domain objects (stores, wallets, fees) | 5 days, in the estimate |
| 12 | Shared API epic with JWT | Out of scope in v1 | A storefront does not need a mobile client yet | 0 now, 8 days when E13 lands |
| 13 | Design tokens already applied | Tokens applied from scratch | Identity, not invention | 6 days, in the estimate |

Two of these are worth arguing in the open:

- **The .NET 10 upgrade is not cosmetic.** Staying on .NET 8 would save 2 days and cost a divergence that gets more expensive every month, and would make a builder moving between the three products carry two mental models.
- **Persisted carts cost a day and earn their keep.** With a free host that sleeps and restarts, an in-memory session cart loses a shopper's basket on every cold start, which is the single most expensive bug a storefront can have.

## 19. Capacity and free-tier limits

| Limit | Free tier | What it means | Trigger to revisit |
| --- | --- | --- | --- |
| Neon storage | 1 GB | tens of thousands of orders, but images are the real weight - hence R2 | 700 MB used |
| Neon compute | shared, scales to zero | first query after idle is slow | p95 above 2 s |
| Render | free instance, sleeps after inactivity | 30-60 s cold start; background jobs pause | first paying merchant |
| R2 | 10 GB storage, no egress fee | ~10 GB of product images | 8 GB used |
| Brevo | 300 emails/day | about 100 orders a day across all stores | 200/day |
| GitHub Actions | free minutes on a private repo, or the self-hosted runner already used for PeopleHub | CI time is a budget | when minutes run out |

## 20. Testing strategy

| Layer | What | Tooling |
| --- | --- | --- |
| Unit | domain rules: order state machine, fee policy, discount rounding, shipping quote | xUnit |
| Integration | Application services against a real PostgreSQL container, per-tenant data | xUnit + Testcontainers or a CI service container |
| Isolation | every tenant table: tenant A cannot read tenant B; no tenant in session returns zero rows; a missing policy fails the build | xUnit + a schema introspection test |
| Web | signup, checkout, webhook, suspension, password reset | `WebApplicationFactory` |
| End-to-end | the existing Playwright script, extended to two tenants | `tests/smoke.py` |
| Non-functional | 500-product catalog, 50 concurrent checkouts, no oversell | k6 or a simple Locust script |

Target: the isolation and checkout suites are the ones that block a merge.

## 21. Migration and cutover from today's MiniShop

1. **Nothing is migrated in Phase A until the pilot is ready.** The existing SQLite database is a demo, and its content is not worth preserving; what matters is the shape.
2. The pilot store is created through the normal provisioning path, then the catalog is imported from the existing seed/CSV so the demo content survives in a real tenant.
3. The old `minishop-pupz.onrender.com` deployment keeps running until the pilot is verified, then redirects to the pilot store.
4. `EnsureCreated` is removed in sprint 1; the first migration is the baseline of the current schema, so future migrations have a starting point.

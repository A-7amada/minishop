# HLD - MiniShop, back and front separated, on Rafid's architecture

| | |
| --- | --- |
| Version | 2.0 (draft for review) |
| Date | 19 December 2026, revised after Ahmed's 01:58 instruction |
| Status | Planning only. Nothing built. |
| Companion | [BRD](01-BRD.md), [gap analysis](03-GAP-ANALYSIS.md), [backlog](04-BACKLOG.md), [estimation](06-ESTIMATION.md) |

## 0. What changed in version 2

Ahmed at 01:58 on 19 December: "بس خدبالك هتبقى من الاول back.front الباك زى ما هو الفرونت angular" - from the start it is back and front separated; the backend stays as it is, the front end is Angular.

Version 1 had Razor MVC views for the console and the storefront, and an API deferred to after v1. That is gone. Five consequences run through this document:

1. **The API is the spine, not a later epic.** The Angular front end talks to nothing else, so the API surface, its contracts and its authentication are Phase A work (E17).
2. **The backend keeps Rafid's architecture.** Domain / Application / Infrastructure / **Api** instead of Web, the same layering, the same tenancy rules, the same RLS guarantee. Only the view layer leaves the solution.
3. **Every screen is built in Angular** (E18): the merchant console, the platform console and the storefront. The existing Razor views are reference material for behaviour, not code to keep.
4. **The storefront is server-rendered** (section 11), because a single-page shop is close to invisible to a crawler and organic search is a main acquisition channel.
5. **Authentication crosses a boundary** that cookie auth handled for free (section 10).

## 1. Principles inherited from Rafid

1. **Clean Architecture, one direction.** Domain has no dependencies. Application depends on Domain. Infrastructure implements Domain contracts. Api composes the graph and adapts HTTP.
2. **Controllers do not touch EF.** Every read and write goes through an Application service and a repository contract.
3. **Tenant isolation is a database guarantee**: `TenantId` on every tenant table, row-level security, and an application role that cannot bypass it.
4. **The platform console is a separate area with its own identity.** Platform staff never sign in through the merchant login.
5. **Everything self-hosted.** Fonts, CSS, icons in the front end's assets folder, no CDN, with a build check that fails on an external reference.
6. **Bilingual by construction**, Arabic first in layout decisions.
7. **Stories, acceptance criteria and test cases before code.**
8. **Free infrastructure only** until Ahmed decides otherwise.

## 2. System context

```
Shopper (mobile, Arabic-first)              Merchant (desktop) / Operator
        |                                            |
        v                                            v
+---------------------------+              +---------------------------+
| Storefront Angular app    |              | Console Angular app       |
| SSR via Node on Render    |              | static on Render          |
+---------------------------+              +---------------------------+
        |  JSON over HTTPS                            |
        +---------------------+-----------------------+
                              v
                 +----------------------------+
                 | MiniShop API (.NET 10)     | <--> Paymob / Fawry
                 | Clean Architecture         | <--> Brevo / domain SMTP
                 +----------------------------+ <--> Cloudflare R2
                              |
                              v
                 +----------------------------+
                 | Neon PostgreSQL (RLS)      |
                 +----------------------------+
                              ^
                              | later, not in v1
                 +----------------------------+
                 | Rafid ERP (invoices, stock)|
                 +----------------------------+
```

## 3. Containers

| Container | Responsibility | Host |
| --- | --- | --- |
| `MiniShop.Api` | JSON API, auth, tenant resolution, rate limiting, webhooks, background jobs | Render web service (.NET) |
| `MiniShop.Application` | Use cases: catalog, cart, checkout, orders, shipping, billing, wallet, onboarding, reviews | in-process |
| `MiniShop.Domain` | Entities, value objects, contracts, domain rules | in-process |
| `MiniShop.Infrastructure` | EF Core, PostgreSQL, repositories, migrations, R2, gateways, email, jobs | in-process |
| `storefront` (Angular) | Shopper app, SSR and prerender | Render web service (Node) |
| `console` (Angular) | Merchant console and platform console | Render static site |
| `ui` (Angular library) | Rafid tokens and components, built once, consumed by both apps | build artifact |
| PostgreSQL | Data, RLS, constraints | Neon free tier |
| Object storage | Product and logo images | R2 free tier |

Two front-end apps rather than one: the storefront must be server-rendered and the console must not pay for that. Separate builds, separate deploys, one shared UI library.

## 4. Backend layering

```
Domain
  Entities/     Tenant, StoreSettings, MerchantUser, Customer, Address, Category, Product,
                ProductVariant, ProductImage, Cart, CartLine, Order, OrderLine, Shipment,
                Return, Coupon, Review, Wallet, WalletEntry, FeeLine, Plan, Subscription,
                Invoice, Affiliate, AffiliateCredit, AuditEntry, Session, RefreshToken
  ValueObjects/ Money, Quantity, OrderNumber, Sku, Slug
  Rules/        OrderStateMachine, FeePolicy, DiscountPolicy, ShippingQuote

Application
  Onboarding/ Catalog/ Cart/ Checkout/ Orders/ Billing/ Customers/ Platform/ Notifications/

Infrastructure
  Persistence/ Repositories/ Media/ Payments/ Email/ Jobs/

Api
  Controllers/v1/  Auth, Stores, Catalog, Cart, Checkout, Orders, Shipping, Billing,
                   Wallet, Customers, Reviews, Platform, Webhooks, Media, Onboarding
  Middleware/      TenantResolution, SecurityHeaders, RateLimit, ErrorEnvelope
  Contracts/       request and response DTOs, versioned
  OpenApi/         generated document, published per environment
```

The Application layer is **unchanged from version 1** by design: the use cases were never Razor-specific, so the transport swap belongs to the Api layer. That is the largest saving in this revision and the reason the backend only grows by the API work, not by a rewrite.

## 5. API surface and conventions

- Base path `/api/v1`; breaking changes go to `/api/v2`, additive changes do not.
- JSON only, camelCase, ISO-8601 UTC timestamps. Money is a string decimal plus a currency code (`"280.00"`, `"EGP"`) so no float ever touches a price.
- One error envelope: `{ code, message, messageAr, fieldErrors?, traceId }`. Codes are stable strings the front end branches on; messages are localised server-side so the front end never owns copy.
- One pagination shape: `{ items, page, pageSize, total }`, `pageSize` capped at 100.
- `Idempotency-Key` on writes that can be retried: checkout, top-up, webhook.
- The OpenAPI document is generated from the controllers and published per environment; **the Angular client is generated from it**, so a contract change breaks the build instead of production.
- CORS is allow-listed per environment to the two front-end origins; credentials allowed only on the refresh endpoint.

## 6. Multi-tenancy in a split system

1. Storefront traffic arrives on `<slug>.rafidhq.com`; console traffic on the same host under `/console`, calling the API on the same origin where possible.
2. `TenantResolutionMiddleware` resolves the tenant **before** authentication, puts `TenantContext` in the scope, and rejects unknown or suspended tenants with 404 or 423.
3. The platform console calls the API on the apex host with a platform token; no tenant is resolved, and only platform-owned tables are reachable.
4. RLS is unchanged: `TenantId` on every tenant table, forced policies, `app.tenant_id` set per request, an application role without `BYPASSRLS`, a build test that fails when a tenant table has no policy.
5. The tenant is also a claim in the access token, and the API refuses a request whose token tenant does not match the resolved host. Two independent checks, because a SPA can be pointed at any host.

## 7. Data model

Unchanged from version 1, with two additions the split forces: `Session` gains `DeviceLabel` and `LastSeenAt`, and `RefreshToken` becomes its own table (hash, family id, expiry, revoked-at) so a reused token can revoke the whole family.

## 8. API request pipeline

```
SecurityHeaders
  -> RequestLocalization (Accept-Language, ar/en)
  -> RateLimiting (auth, signup, checkout, webhook routes)
  -> TenantResolution (skipped for /api/v1/platform and /health)
  -> Authentication (JWT bearer; refresh cookie only on /api/v1/auth/refresh)
  -> Authorization (MerchantOwner, MerchantStaff, PlatformAdmin, Customer)
  -> Endpoints
```

## 9. Key flows

**Signup to a live store**: `POST /auth/signup` creates tenant + owner + wallet + settings + trial and sends verification; the console polls `GET /onboarding/state` as the wizard advances; `POST /onboarding/publish` flips the store live. Idempotent on email.

**Checkout**: the storefront posts a cart with an `Idempotency-Key`; the API re-prices every line from the catalog, quotes shipping from the tenant's zones, applies the coupon, decrements stock with a conditional update, returns the order. The client never sends a price.

**Delivery to fee**: a delivered order writes one `FeeLine`, debits the wallet; a negative balance past the threshold restricts checkout.

**Refresh**: `POST /auth/refresh` rotates the refresh token (old one revoked, family kept) and returns a new 15-minute access token; a reused revoked token revokes the family and forces a re-login.

**Webhook**: HMAC verification, idempotent on the gateway reference, never creates an order.

## 10. Identity across the boundary (decision)

| Option | What it means | Cost |
| --- | --- | --- |
| **A (recommended)** | 15-minute JWT access token held in memory (never localStorage) + rotating refresh token in an HttpOnly, Secure, SameSite=Lax cookie scoped to the API host; a `Session` row per device; zero-window revocation on sign-out or password change; double-submit CSRF token on refresh | 4 days (MS-1701); more moving parts than a cookie |
| B | Server cookie plus an antiforgery header on every write, no tokens | 2 days now, and every future client (PWA, native, partner) needs the auth rewritten |
| C | Access token in localStorage | 2 days; any XSS steals a long-lived credential from a console that holds order and payout data |

**Recommendation: A.** It is the shape Rafid already chose for its API epic (JWT plus a session table with zero-window revocation), it survives the PWA and native clients in E19, and it keeps the refresh token out of JavaScript's reach.

Route guards in Angular are a convenience, not a control: every authorisation decision is repeated on the API, and a test asserts that a guard-only protection returns 403 from the API.

## 11. Storefront rendering (decision)

A shop that cannot be crawled does not get found, and for a new platform organic search is one of the few acquisition channels that costs no money.

| Option | What it means | Cost |
| --- | --- | --- |
| **A (recommended)** | Angular SSR: prerender the static routes at build (home, about, policies, category index), server-render product, category, search and cart, hydrate on the client, cache rendered HTML in-process for 60 s keyed by tenant + path | 6 days (MS-1704) plus a Node service on Render free tier, which sleeps like the API |
| B | Prerender for crawlers only, client-side for people (user-agent switch) | 2 days; a hidden fork in behaviour, and social scrapers and link previews still get nothing |
| C | Client-side only | 0 days; product pages invisible to crawlers, structured data never ships, and the SEO work becomes pointless |
| D | Keep the storefront in Razor, Angular only for the console | 0 extra days, but contradicts the instruction and splits the front end across two technologies |

**Recommendation: A.** The console and the platform stay plain SPAs; only the storefront is server-rendered.

Consequence to accept: the SSR service is a second free Render service that sleeps, and a cold storefront is slower than a cold API. The Render Starter decision in the BRD matters more with SSR, not less.

## 12. Front-end architecture (Angular)

- One workspace, two apps, one library: `apps/storefront`, `apps/console`, `libs/ui`.
- Standalone components, signals for local state, lazy-loaded feature routes.
- State: a thin service per feature (no global store in v1); server state fetched per route with a cache and explicit invalidation after a mutation.
- HTTP: one interceptor adds the access token, one handles refresh-on-401 with a single in-flight refresh, one maps the error envelope to a toast, one adds a correlation id.
- Every route has three designed states: loading skeleton, empty, error with retry. A screen without an empty state is not done.
- Forms: typed reactive forms with the same validation rules as the API; the API remains the authority.
- i18n: `@angular/localize`, `ar` and `en` bundles, `dir` on the document, logical CSS properties throughout.
- Accessibility: focus management on route change, skip links, labelled controls, reduced motion.
- The console is a static build; the storefront is an SSR build. Same library, different output.

## 13. Media

Unchanged: uploads through the API to R2, validated by magic bytes, re-encoded to WebP at three sizes, per-tenant quota, content-hashed paths, no CDN. The Angular uploader uses the API's upload endpoint and shows progress per file.

## 14. Background jobs

Unchanged: in-process hosted service with a persisted job table, catch-up style because the free host sleeps. Fee accrual every 5 minutes, dunning hourly, email queue every 30 seconds, invoices monthly, media cleanup daily.

## 15. Email

Unchanged: queued in the database, sent through Brevo's HTTPS API or the rafidhq.com domain once it exists, Arabic and English templates, plain-text alternative, bounce handling.

## 16. Observability

- Structured logs with `tenant_id`, `request_id`, `user_id`, `order_number` where relevant, on both the API and the SSR service.
- `/health` and `/health/ready` on the API; a `/health` on the SSR service.
- The operator page in the platform console: orders per hour, fees accrued, wallets negative, failed jobs, failed webhooks, 5xx count, SSR render failures.

## 17. Security model

| Threat | Control |
| --- | --- |
| Cross-tenant read/write | RLS + forced policies + build test + isolation suite |
| IDOR | every query filtered by tenant in the repository; tests request another tenant's ids and expect 404 |
| Token theft | access token in memory only; refresh token HttpOnly, rotated, family-revoked on reuse |
| XSS in the SPA | Angular's default escaping, no `innerHTML` with server data, a CSP that forbids inline script, sanitised rich text if ever allowed |
| CSRF on refresh | double-submit token plus SameSite=Lax plus an origin check |
| Signup and checkout abuse | rate limits per IP and per tenant, email verification before a store is public, a captcha after three attempts |
| Price tampering | the server re-prices every line; the client never sends money |
| Webhook forgery | HMAC with a per-tenant secret, timestamp window, replay rejection |
| Upload abuse | magic bytes, re-encode, size and dimension caps, no executables |
| Admin takeover | platform accounts require TOTP; platform area is apex-only |

## 18. Deployment, environments and the front-end pipeline

| Environment | API | Storefront (SSR) | Console | Database |
| --- | --- | --- | --- | --- |
| Local | `dotnet run` | `ng serve` | `ng serve` | local PostgreSQL in Docker |
| Staging | Render free | Render free (Node) | Render static | Neon branch |
| Production | Render free | Render free (Node) | Render static | Neon main |

- Three deployables, one repository: the API, the storefront SSR app, the console static build.
- GitHub Actions: build and test the API, build and test both Angular apps, run the generated-client check (regenerate from OpenAPI; fail if the diff is non-empty), run the isolation suite and the no-external-asset check, then deploy.
- Migrations run as a release step, before the API starts; a Neon branch is taken first.
- Secrets in Render environment variables; the Angular apps receive only public configuration (API base URL, environment name).
- Cache headers: hashed bundles immutable; `index.html` never cached; SSR HTML cached 60 s in-process.

## 19. Differences from Rafid, each a decision with its cost

| # | Rafid | MiniShop | Why | Cost |
| --- | --- | --- | --- | --- |
| 1 | .NET 10 | .NET 10 (upgrade from 8) | one framework across three products | 2 days |
| 2 | PostgreSQL on Neon | same | free, and RLS is the tenancy mechanism | 3 days |
| 3 | RLS with a non-bypassing role | same | the only isolation guarantee worth having | 4 days |
| 4 | MVC views plus an API epic | **API only, Angular front end** | Ahmed's instruction | 55 days (E17 + E18) |
| 5 | Cookie auth for the web app | JWT + rotating refresh | a SPA cannot use a server cookie session | 4 days, inside E17 |
| 6 | No SSR | **storefront SSR** | crawlers and organic search | 6 days, inside E17 |
| 7 | Media uploads | R2 with re-encode | product images are the product | 3 days |
| 8 | No payments | Paymob/Fawry with webhooks | the model needs card payment | 6 days |
| 9 | Platform console already exists | built again as Angular screens plus API | different domain objects | 6 days (3 API + 3 UI) |
| 10 | No storefront | two apps and a UI library | the product is a storefront | inside E18 |

## 20. Capacity and free-tier limits

| Limit | Free tier | Meaning | Revisit at |
| --- | --- | --- | --- |
| Neon storage | 1 GB | tens of thousands of orders; images live in R2 | 700 MB |
| Render API | free, sleeps | 30-60 s cold start | first paying merchant |
| Render SSR | free, sleeps | slower cold start than the API | first paying merchant |
| Render static | free | no sleep | - |
| R2 | 10 GB, no egress fee | ~10 GB of images | 8 GB |
| Brevo | 300 emails/day | about 100 orders a day | 200/day |
| GitHub Actions | free minutes or the self-hosted runner | CI time is a budget; three builds per push | minutes run out |

## 21. Testing strategy

| Layer | What | Tooling |
| --- | --- | --- |
| Unit (backend) | order state machine, fee policy, discount rounding, shipping quote | xUnit |
| Integration (backend) | Application services against PostgreSQL, per tenant | xUnit + service container |
| Isolation | every tenant table, plus cross-tenant id requests returning 404 | xUnit + schema introspection |
| Contract | the generated Angular client compiles against the API's OpenAPI; a changed DTO breaks the build | CI |
| Front end unit | components and services, guards, interceptors, i18n keys present in both languages | Angular test runner |
| End-to-end | signup, checkout, webhook, suspension, SSR-rendered product page | Playwright against staging |
| Non-functional | 500-product catalog, 50 concurrent checkouts, no oversell, SSR render time | k6 or Locust |

## 22. Migration and cutover

1. Nothing migrates until the pilot store is ready; the existing SQLite database is demo content, not data worth preserving.
2. `EnsureCreated` is removed in sprint 1; the first migration is the baseline of the current schema.
3. The pilot store is created through the normal provisioning path, then the demo catalog is imported so the content survives in a real tenant.
4. The Razor views are deleted with the Web project once the Angular console covers the same screens; until then they are reference material in git history.
5. `minishop-pupz.onrender.com` keeps running until the pilot is verified, then redirects.

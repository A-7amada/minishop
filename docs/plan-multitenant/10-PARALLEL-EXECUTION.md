# Parallel execution plan

Ahmed, 19 December 2026: "حاول تشتغل parallel مش لازم sequential واعمل orchestration agent وتحت من sub agent" - work in parallel rather than sequentially, with an orchestration agent and sub-agents under it.

This document is a **calendar view on top of the same work**. The estimate does not change: **170 working days of single-builder effort**. What changes is how many calendar days that takes when more than one builder works at once, and what has to be true for that to be safe rather than merely fast.

## 1. Dependency graph

Only these edges are real. Everything else in the sprint plan is ordered for readability, not because it must wait.

```
101 .NET 10 ──> 102 PostgreSQL/migrations ──> 103 CI ──> (everything merges through CI)
                                   │
                                   ├──> 104 config/health
                                   ├──> 105 headers/assets
                                   └──> 201 Tenant ──> 202 host resolution
                                                          │
                                                          ├──> 1701 token auth ──> 1702 contracts + client
                                                          │                            │
                                                          │                            ├──> 1801 Angular workspace
                                                          │                            │        │
                                                          │                            │        ├──> 1802 auth screens
                                                          │                            │        └──> 1803..1807 console screens
                                                          │                            └──> 1808 storefront core ──> 1809 extras
                                                          └──> 203 TenantId everywhere ──> 204 RLS ──> 205 isolation suite
                                                                                     │
                                                                                     ├──> 206 seeding
                                                                                     ├──> 301/302/303 bootstrap
                                                                                     ├──> 701 categories ──> 702 products ──> 703 variants
                                                                                     │                                  ├──> 704 images
                                                                                     │                                  ├──> 705 listing/search
                                                                                     │                                  └──> 706 stock
                                                                                     ├──> 1101 plans ──> 1102 subscriptions ──> 1103 fee ──> 1104 wallet
                                                                                     │                                                        ├──> 1105 invoice
                                                                                     │                                                        ├──> 1106 dunning
                                                                                     │                                                        └──> 1201 gateway ──> 1202 webhook ──> 1203 refunds ──> 1204 settlement
                                                                                     └──> 1301 customer accounts ──> 1302 addresses ──> 1303 reviews

702/703/706 ──> 901 order list ──> 902 pipeline ──> 903 returns / 904 packing slip / 905 invoice
1001 zones ──> 1002 governorates ──> 1003 COD / 1004 delivery estimate
901 ──> 1304 search (needs order data for the no-results log)   [soft]
1704 SSR ──> 1808 storefront core   [hard: the app must be SSR-buildable first]
```

**What only looked sequential.** In the sprint plan, catalog (E07) follows onboarding (E06) and billing (E11) follows shipping (E10). Neither is a dependency: E06 and E07 both depend only on tenancy (203), and E10 and E11 both depend only on the order model (901). The list was ordered for a single reader, not for a graph.

**The four genuinely hard chains** are: foundation (101 → 102 → 103), tenancy (201 → 202 → 203 → 204 → 205), the contract chain (1701 → 1702 → every Angular screen), and the order chain (702 → 901 → 902 → 903/905).

## 2. Streams and what each one owns

Ownership is by file path, project and database object. Two streams that can write the same file are one stream.

| Stream | Owns (paths) | Owns (database) | Features | Days |
| --- | --- | --- | --- | --- |
| **A. Platform and tenancy** | `src/MiniShop.Domain/**` (shared core: Money, Tenant, ITenantOwned), `Infrastructure/Persistence/**`, `Api/Middleware/TenantResolution*`, `migrations/**` (queue owner) | `Tenant`, `Session`, `RefreshToken`, `AuditEntry`, RLS policies, seed | 101-105, 201-206, 301-303 | 27 |
| **B. API spine** | `Api/Controllers/v1/Auth*`, `Api/Contracts/**`, `Api/OpenApi/**`, `storefront/server/**` (SSR host), `.github/workflows/**` for the three builds | nothing of its own beyond `Session` reads | 1701-1705 | 15 |
| **C. Commerce backend** | `Application/{Catalog,Cart,Checkout,Orders,Customers}/**`, `Api/Controllers/v1/{Catalog,Cart,Checkout,Orders,Customers}*`, `Infrastructure/Media/**` | `Category`, `Product`, `ProductVariant`, `ProductImage`, `Cart`, `Order`, `OrderLine`, `Shipment`, `Return`, `Coupon`, `Review`, `Customer`, `Address` | 401-405, 501-505, 601-605, 701-706, 801-804, 901-905, 1001-1004, 1301-1305 | 54.5 |
| **D. Billing and payments** | `Application/Billing/**`, `Api/Controllers/v1/{Billing,Wallet,Plans}*`, `Api/Controllers/v1/Webhooks*`, `Infrastructure/Payments/**` | `Plan`, `Subscription`, `Wallet`, `WalletEntry`, `FeeLine`, `Invoice`, `Affiliate`, `AffiliateCredit` | 1101-1107, 1201-1204 | 20 |
| **E. Console and UI library** | `frontend/libs/ui/**`, `frontend/apps/console/**` | none (calls the API) | 1601, 1801-1807 | 30 |
| **F. Storefront** | `frontend/apps/storefront/**` | none | 1808, 1809 | 12 |
| **G. Ops, notifications, security** | `Application/Notifications/**`, `Infrastructure/Email/**`, `Infrastructure/Jobs/**`, `tests/**` (non-isolation), `docs/**` | `jobs` table, audit reads | 1401-1403, 1501-1506 | 11.5 |

Total: 170 days, unchanged.

Three shared things need an explicit owner or they become nobody's:

- **`AppDbContext`** is written by A, C and D. Rule: each stream owns its own `IEntityTypeConfiguration<T>` files under `Infrastructure/Persistence/Configurations/<Area>/`, and the `DbSet` registrations are added by A only, in the weekly integration merge. No stream edits `AppDbContext` directly.
- **`Api/Contracts`** is owned by B. A stream that needs a new DTO asks B for it in the same sprint; B lands it before the consumer starts.
- **`libs/ui`** is owned by E. F consumes it and may not edit it; a change F needs is a one-line request to E, not a parallel edit.

## 3. Calendar time

| Builders | Calendar (working days) | Critical path | What it means |
| --- | --- | --- | --- |
| 1 | 170 | the whole plan | the honest baseline |
| 2 | about 95 | C (commerce backend) starting at day 16, then D and E | one builder carries the chain and the console, the other carries commerce and billing |
| 3 | about 78 | C again, at 54.5 days from day 16 | the third builder clears E and G but cannot shorten C, which is the longest single stream |
| 4 | about 78 | C | the fourth builder finishes D early and then idles behind C: no calendar gain |
| 4, with C split | about 60 | C1 catalog (18) and C2 orders/shipping (20) run side by side | the only way past 70 without touching the estimate |

The arithmetic: total work 170; the chain before parallel work can start is 16 days; the longest stream is 54.5. With N builders, calendar ≈ max(16 + longest stream, 170 / N) × 1.1 for coordination. At N=3 that is max(70.5, 57) x 1.1 ≈ 78; at N=4 it is max(70.5, 42.5) x 1.1 ≈ 78, which is why the fourth builder does not help until C is split.

**Splitting C** is worth doing once there are four builders: C1 owns catalog and media, C2 owns orders, shipping and customers, and they meet at the order line (C2 reads products, C1 does not read orders). That takes the critical path from 70 to about 60.

## 4. What must stay sequential, and where the chain ends

| Window | Days | What is in it | Why it cannot be parallel |
| --- | --- | --- | --- |
| Days 1-5 | 5 | 101 .NET 10, 102 PostgreSQL and migrations | one framework and one database provider; two builders on this is two people editing the same project files |
| Days 6-9 | 4 | 201 Tenant, 202 host resolution | the tenant model is the shape every table takes |
| Days 10-16 | 7 | 203 TenantId, 204 RLS, 205 isolation suite | one schema change, one migration, one proof; parallel edits here are how a policy gets missed |
| Days 17-21 | 5 | 206 seeding, 301-303 bootstrap | they write to the same tenant model and the same seed path |
| Days 17-22 | 6 | 1701 token auth, 1702 contracts and the generated client | the contract is the interface every screen depends on; it must exist before screens are built against it |

**The chain ends on day 16 for backend streams**: once RLS and the isolation suite are proven, C and D can both start (they touch different tables). **It ends on day 22 for anything with a screen**, because the generated Angular client is the contract the UI compiles against.

Practical rule: days 1-16 are one builder on the backend, plus one builder on `libs/ui` and the Angular workspace (E) from day 3, because the design tokens (1601) depend on nothing.

## 5. Integration points

| Point | What it is | What makes it mergeable without a human |
| --- | --- | --- |
| `Api/Contracts` + OpenAPI | the interface between B and every other stream | B lands contract changes first; the generated client is rebuilt in CI and a diff fails the build, so a mismatch is caught before review |
| Migrations | one ordered queue | only A creates migrations; a stream that needs a schema change opens a request with the entity diff, and A lands it on the integration branch the same day |
| `libs/ui` | components E owns, F consumes | F never edits it; a needed change is a request with a screenshot, and E lands it in its next commit |
| `AppDbContext` | registrations for every entity | A adds them in the weekly integration merge; streams ship their `IEntityTypeConfiguration` files independently |
| Test database | integration tests | every branch runs migrations from empty in a container; no shared database, no manual state |
| i18n keys | both Angular apps | keys are namespaced per feature (`catalog.*`, `orders.*`); a stream never edits another stream's key block |
| Error envelope | one shape, used by every client | owned by B; a stream that needs a new code adds it in its own module and B reviews |

## 6. Collision risks, and the rule that prevents each

| Risk | Where it would bite | Rule |
| --- | --- | --- |
| Two migrations at once | catalog and billing both add a table in the same week | single migration queue owned by A; migrations land on the integration branch daily, never on a long-lived feature branch |
| `AppDbContext` conflicts | every stream that adds an entity | `DbSet` registrations are A's alone; streams ship configurations only |
| Shared domain types | `Money`, `OrderNumber`, `Sku` used by C and D | A owns `Domain/**`; changes are requested, not made |
| `libs/ui` fork | F needs a variant of a component E owns | F composes from existing components; a new variant is E's work |
| CI minutes | three builds per push times four builders | path filters per app, and the self-hosted runner already used for PeopleHub |
| Test data drift | seeds changed by two streams | seeds are A's, and integration tests build their own fixtures |
| Contract drift | a screen built against a DTO that changed | generated client + build failure on diff |
| Order model churn | C2 changes `Order` while D reads it for fees | `Order` is frozen once 902 lands; D reads it, never changes it, and a needed field is a request to C |

## 7. Orchestration

- One orchestrator agent holds the graph, the stream assignments and the merge queue. It does not write code.
- One sub-agent per stream, each with its own branch prefix (`a/`, `b/`, `c/`, `d/`, `e/`, `f/`, `g/`) and its own definition of done.
- A daily integration merge: every stream merges into `integration/parallel` at end of day; CI runs the full suite there; the orchestrator resolves the queue, not the builders.
- A stream that needs to touch another stream's files stops and reports, rather than editing across the line. That is the rule that keeps the parallelism from costing more than it saves.
- Ahmed reviews and merges to `main`, as his git rule requires. The parallel plan changes who writes code, not who approves it.

## 8. What this does not change

- The estimate: 170 working days of effort.
- The scope: 87 features, 18 epics, 14 decided.
- The order of value: the API spine and the storefront still come before the console's polish, because a store that cannot take an order is not a product.

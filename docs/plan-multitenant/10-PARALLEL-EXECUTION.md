# Parallel execution plan - four streams

Ahmed, 19 December 2026: "حاول تشتغل parallel مش لازم sequential واعمل orchestration agent وتحت من sub agent", then at 02:12 approving the four-stream shape: "موافق على ٤ مسارات فى ٦٠ يوم".

This is the **model of record**. It is a calendar view on top of the work, and it does not shrink the work to make the calendar look better: the split costs 6 working days that were not in the 170, so the effort is **176 working days**, and about **60 working days of calendar** with four builders - which is the number Ahmed approved and which holds only because the split cost is inside it.

Two and three streams stay documented as the fallback if a builder is lost.

## 1. Dependency graph

Only these edges are real. The sprint plan's numbering hid parallelism in four places: catalog does not wait for onboarding, billing does not wait for shipping, customers do not wait for orders, and the storefront does not wait for the console.

```
101 .NET 10 ──> 102 PostgreSQL/migrations ──> 103 CI ──> (everything merges through CI)
                                   │
                                   ├──> 104 config/health
                                   ├──> 105 headers/assets
                                   └──> 201 Tenant ──> 202 host resolution
                                                          │
                                                          ├──> 1701 token auth ──> 1702 contracts + client
                                                          │                            │
                                                          │                            ├──> 1801 UI lib + shell ──> 1803..1807 console
                                                          │                            └──> 1808 storefront core ──> 1809 extras
                                                          └──> 203 TenantId everywhere ──> 204 RLS ──> 205 isolation suite
                                                                                     │
                                                                                     ├──> 206 seeding / 301-303 bootstrap
                                                                                     ├──> 401-405 platform API
                                                                                     ├──> 601-605 onboarding
                                                                                     ├──> 701 categories ──> 702 products ──> 703 variants
                                                                                     │                                  ├──> 704 images
                                                                                     │                                  ├──> 705 listing/search
                                                                                     │                                  └──> 706 stock
                                                                                     ├──> 1101 plans ──> 1102 ──> 1103 ──> 1104 wallet
                                                                                     │                                     ├──> 1105 invoice
                                                                                     │                                     ├──> 1106 dunning
                                                                                     │                                     └──> 1201 gateway ──> 1202 webhook ──> 1203/1204
                                                                                     └──> 1301 customers ──> 1302 addresses ──> 1303 reviews

702/703/706 ──> 901 order list ──> 902 pipeline ──> 903 returns / 904 packing slip / 905 invoice
1001 zones ──> 1002 governorates ──> 1003 COD / 1004 delivery estimate
1704 SSR ──> 1808 storefront core
```

**Four genuinely hard chains:** foundation (101 → 102 → 103), tenancy (201 → 202 → 203 → 204 → 205), the contract chain (1701 → 1702 → every screen), and the order chain (702 → 901 → 902 → 903/905).

## 2. The four streams and what each owns

Ownership is by file path, project and database object. Two streams that can write the same file are one stream - which is why the commerce backend is split along a seam, not through the middle of a table.

| Stream | Owns (paths) | Owns (database) | Features | Days |
| --- | --- | --- | --- | --- |
| **A. Platform and tenancy** | `src/MiniShop.Domain/**` (shared core: Money, Tenant, ITenantOwned), `Infrastructure/Persistence/**`, `Api/Middleware/TenantResolution*`, `Api/Controllers/v1/Platform*`, `migrations/**` (queue owner) | `Tenant`, `Session`, `RefreshToken`, `AuditEntry`, platform tables, RLS policies, seed | 101-105, 201-206, 301-303, 401-405 | 33 |
| **B. API spine, auth and onboarding** | `Api/Controllers/v1/Auth*`, `Api/Controllers/v1/Onboarding*`, `Api/Contracts/**`, `Api/OpenApi/**`, `storefront/server/**`, `.github/workflows/**` | reads `Session`; owns no tables of its own | 1701-1705, 601-605 | 21 |
| **C1. Catalog and media** | `Application/Catalog/**`, `Application/Provisioning/**`, `Api/Controllers/v1/{Catalog,Stores,Media}*`, `Infrastructure/Media/**` | `Category`, `Product`, `ProductVariant`, `ProductImage`, `StoreSettings`, stock ledger | 501-505, 701-706, 801-804 | 22 |
| **C2. Orders, shipping and customers** | `Application/{Cart,Checkout,Orders,Customers}/**`, `Api/Controllers/v1/{Cart,Checkout,Orders,Customers}*` | `Cart`, `CartLine`, `Order`, `OrderLine`, `Shipment`, `Return`, `Coupon`, `ShippingZone`, `ShippingRegion`, `ShippingSettings`, `Customer`, `Address`, `Review` | 901-905, 1001-1004, 1301-1305 | 20.5 |
| **D. Billing and payments** | `Application/Billing/**`, `Api/Controllers/v1/{Billing,Wallet,Plans}*`, `Api/Controllers/v1/Webhooks*`, `Infrastructure/Payments/**` | `Plan`, `Subscription`, `Wallet`, `WalletEntry`, `FeeLine`, `Invoice`, `Affiliate`, `AffiliateCredit` | 1101-1107, 1201-1204 | 20 |
| **E. Console and UI library** | `frontend/libs/ui/**`, `frontend/apps/console/**` | none | 1601, 1801-1807 | 30 |
| **F. Storefront** | `frontend/apps/storefront/**` | none | 1808, 1809 | 12 |
| **G. Ops, notifications, security** | `Application/Notifications/**`, `Infrastructure/Email/**`, `Infrastructure/Jobs/**`, `tests/**` (non-isolation), `docs/**` | `jobs` table, audit reads | 1401-1403, 1501-1506 | 11.5 |

Work: 170 days. Split cost: 6 days (section 3). **Effort: 176 days.**

### The seam between C1 and C2, stated before either starts

- **C2 reads catalog data only through `IProductSnapshotReader`**, an interface C1 owns and both agree on in the first two days: given a product id and a variant id, return name, SKU, price and availability. C2 copies those values onto the order line as an immutable snapshot.
- **C2 never writes catalog tables.** Stock is decremented through `IStockWriter.Decrement(productId, variantId, quantity)`, which C1 implements with the conditional update that prevents oversell.
- **C1 never reads order tables.** If catalog needs order-derived data (best sellers, low-stock forecasts), it reads a projection C2 publishes, not the tables.
- **Neither touches:** `Domain/**` (A), `Api/Contracts/**` (B), `AppDbContext` registrations (A), the migration queue (A).

This seam is the reason the split is safe: the two streams share one interface file and one migration queue, and nothing else.

## 3. What the split costs, and why 60 already includes it

Splitting one 54.5-day stream into two is not free. The six days:

| Cost | Days | What it is |
| --- | --- | --- |
| Boundary contract | 1 | `IProductSnapshotReader`, `IStockWriter`, the DTOs both sides compile against, agreed before either starts |
| Two migration lanes, one queue | 1 | entity configuration split by area, plus a CI check that a migration touches only its own area's tables |
| Seam integration tests | 1.5 | order placed → stock decremented; product deleted → order line intact; variant removed → snapshot still renders |
| Two test suites and fixtures | 1 | the catalog and order suites stop sharing fixtures and each builds its own |
| Extra review and merge overhead | 1.5 | two pull-request streams where there was one, across the whole programme |
| **Total** | **6** | |

So the honest arithmetic is: **170 + 6 = 176 working days of effort**, and the four-builder calendar is computed from 176, not from 170. The 60 he approved holds, but only because the console work starts at day 22 (the UI library first, screens second) - if it slips to day 30, the calendar drifts to about 66.

## 4. Calendar

| Builders | Streams | Calendar (working days) | Critical path |
| --- | --- | --- | --- |
| **4 (chosen)** | A, B, C1, C2, D, E1 (lib), E2 (screens), F, G | **about 58-60** | E2 console screens and C1 catalog, both starting at day 22 |
| 3 (fallback) | C1+C2 merged back into one commerce stream | about 68-72 | the merged commerce stream at 48.5 days from day 16 |
| 2 (fallback) | chain + commerce on one builder, console and storefront on the other | about 95-100 | the chain, then commerce |
| 1 | everything | 176 | the whole plan |

The assignment that produces 58-60:

| Builder | Day 0-16 | Day 16-22 | Day 22 onwards |
| --- | --- | --- | --- |
| b1 | 101, 102, 103, 104, 105, 201, 202 | 203, 204, 205 | 206, 301-303, then 401-405, then G |
| b2 | 1601 (tokens, from day 1) | 1701 | 1702, 1705, 1704, then 601-605 |
| b3 | idle on backend; reviews | C1 starts | C1 to day 41, then F |
| b4 | idle on backend; reviews | C2 starts | C2 to day 39, then D, then E1 and E2 |

The two idle days at the start are real: four builders cannot all work on the foundation, and pretending otherwise is how a plan lies. They are spent on review, on the Angular workspace skeleton, and on writing the seam interface.

## 5. What stays sequential, and where the chain ends

| Window | Days | What is in it | Why |
| --- | --- | --- | --- |
| 1-5 | 5 | 101 .NET 10, 102 PostgreSQL and migrations | one framework, one provider, one project file |
| 6-9 | 4 | 201 Tenant, 202 host resolution | the tenant model is the shape every table takes |
| 10-16 | 7 | 203 TenantId, 204 RLS, 205 isolation suite | one schema change, one migration, one proof |
| 17-22 | 6 | 206, 301-303, 1701, 1702 | bootstrap and the contract every screen compiles against |

**Backend streams can start on day 16**, the day RLS and the isolation suite are proven. **Screens can start on day 22**, the day the generated Angular client exists. Four streams do not move either date: they are properties of the foundation, not of the team size.

## 6. Integration points

| Point | What it is | What makes it mergeable without a human |
| --- | --- | --- |
| `Api/Contracts` + OpenAPI | the interface between B and every other stream | B lands contracts first; CI regenerates the client and fails on a diff |
| Migrations | one ordered queue | only A creates them; a stream requests a schema change with its entity diff and A lands it the same day |
| `IProductSnapshotReader` / `IStockWriter` | the C1/C2 seam | one interface file, owned by C1, changed only by agreement, covered by seam tests |
| `libs/ui` | E owns, F consumes | F never edits it; a needed change is a request to E |
| `AppDbContext` | registrations for every entity | A adds them in the daily integration merge; streams ship configurations only |
| Test database | integration tests | every branch migrates from empty in a container |
| i18n keys | both Angular apps | namespaced per feature; no stream edits another's key block |
| Error envelope | one shape for every client | owned by B |

## 7. Collision risks and the rule that prevents each

| Risk | Where it would bite | Rule |
| --- | --- | --- |
| Two migrations at once | catalog and billing add tables the same week | one queue, A lands them daily, CI checks the area |
| `AppDbContext` conflicts | every stream adding an entity | A owns registrations; streams ship configurations |
| Shared domain types | `Money`, `Sku`, `OrderNumber` used by C1, C2 and D | A owns `Domain/**`; changes are requested |
| The C1/C2 seam drifting | C2 starts reading product tables directly for speed | the seam is a review checklist item and a test: no SQL from C2 touches a catalog table |
| `libs/ui` fork | F needs a variant of a console component | F composes; a new variant is E's work |
| CI minutes | three builds x four builders | path filters per app, plus the self-hosted runner already used for PeopleHub |
| Contract drift | a screen built against a changed DTO | generated client, build failure on diff |
| Order model churn | C2 changes `Order` while D reads it for fees | `Order` freezes once 902 lands; D reads, never writes |

## 8. Orchestration

- One orchestrator agent holds the graph, the stream assignments and the merge queue. It writes no code.
- One sub-agent per stream, branch prefixes `a/`, `b/`, `c1/`, `c2/`, `d/`, `e/`, `f/`, `g/`.
- A daily integration merge into `integration/parallel`; the orchestrator resolves the queue, not the builders.
- A stream that needs to touch another stream's files stops and reports. That rule is what keeps four streams from costing more than they save.
- Ahmed reviews and merges to `main`, as his git rule requires. Parallelism changes who writes code, not who approves it.

## 9. What this does not change

- The scope: 87 features, 18 epics, 15 decisions.
- The order of value: the API spine and the storefront before console polish.
- The foundation dates: day 16 for backend streams, day 22 for screens.
- The rule that nothing starts until Ahmed says so.

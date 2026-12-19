# Estimation - per feature

All 15 decisions are taken ([07-DECISIONS.md](07-DECISIONS.md)). The work is **170 working days**; running it in four parallel streams adds **6 working days** of split cost (D15), so the effort to deliver is **176 working days**, and the calendar at four builders is about 58-60 working days.

Unit: **working days** of one builder: implementation, tests, the story's test cases, the migration, and the documentation that goes with it, at the pace the Rafid sprints have actually run. Roughly one agent session of 4-6 hours plus review per working day.

Revised 19 Dec 2026 after the 01:58 instruction: the API spine (E17) and the Angular front end (E18) are now in the estimate, and the Razor view work and screen-level design that left the backend are deducted from E04, E05, E06, E11, E13 and E16. Version 1 was 133 working days; this is 170.

## Per feature
| # | Epic | Feature | Sprint | Working days |
| --- | --- | --- | --- | --- |
| 1 | E01 Platform foundation | MS-101 .NET 10 upgrade | S01 | 2 |
| 2 | E01 Platform foundation | MS-102 PostgreSQL and EF migrations | S01 | 3 |
| 3 | E01 Platform foundation | MS-103 Test project and CI | S02 | 3 |
| 4 | E01 Platform foundation | MS-104 Configuration, secrets, health | S01 | 1 |
| 5 | E01 Platform foundation | MS-105 Security headers and asset locality | S01 | 1 |
| 6 | E02 Tenancy core | MS-201 Tenant entity and lifecycle | S02 | 2 |
| 7 | E02 Tenancy core | MS-202 Host-based tenant resolution | S03 | 2 |
| 8 | E02 Tenancy core | MS-203 TenantId on every tenant table | S03 | 2 |
| 9 | E02 Tenancy core | MS-204 Row-level security and application role | S03 | 3 |
| 10 | E02 Tenancy core | MS-205 Isolation test suite | S04 | 2 |
| 11 | E02 Tenancy core | MS-206 Tenant-aware seeding | S04 | 1 |
| 12 | E03 Legacy data and bootstrap | MS-301 Demo catalog import into the pilot store | S04 | 2 |
| 13 | E03 Legacy data and bootstrap | MS-302 Platform admin bootstrap and separate authentication | S04 | 2 |
| 14 | E03 Legacy data and bootstrap | MS-303 Retire EnsureCreated and the old deployment | S04 | 1 |
| 15 | E04 Platform console API | MS-401 Store list, search and filters (API) | S08 | 1 |
| 16 | E04 Platform console API | MS-402 Store detail, suspension, restore (API) | S08 | 1.5 |
| 17 | E04 Platform console API | MS-403 Plans and assignment (API) | S08 | 1 |
| 18 | E04 Platform console API | MS-404 Operations dashboard data (API) | S08 | 1.5 |
| 19 | E04 Platform console API | MS-405 Platform audit log (API) | S08 | 1 |
| 20 | E05 Provisioning API | MS-501 Store settings and logo (API) | S09 | 1.5 |
| 21 | E05 Provisioning API | MS-502 Accent colour and palette guard (API) | S09 | 1.5 |
| 22 | E05 Provisioning API | MS-504 Publish and setup state (API) | S09 | 0.5 |
| 23 | E05 Provisioning API | MS-505 Footer and policy pages (API) | S09 | 0.5 |
| 24 | E06 Onboarding API | MS-601 Self-service signup (API) | S10 | 1.5 |
| 25 | E06 Onboarding API | MS-602 Email verification | S10 | 1 |
| 26 | E06 Onboarding API | MS-603 Trial period | S10 | 1 |
| 27 | E06 Onboarding API | MS-604 Five-step wizard state (API) | S10 | 2 |
| 28 | E06 Onboarding API | MS-605 Demo store and sample catalog | S10 | 0.5 |
| 29 | E07 Catalog core API | MS-701 Categories | S11 | 1.5 |
| 30 | E07 Catalog core API | MS-702 Products with SKU | S11 | 2 |
| 31 | E07 Catalog core API | MS-703 Variants | S12 | 2 |
| 32 | E07 Catalog core API | MS-704 Image upload and pipeline | S12 | 3 |
| 33 | E07 Catalog core API | MS-705 Listing, filters and search | S13 | 2 |
| 34 | E07 Catalog core API | MS-706 Stock movements | S12 | 1.5 |
| 35 | E08 Catalog operations API | MS-801 CSV import with validation report | S13 | 3 |
| 36 | E08 Catalog operations API | MS-802 CSV export | S13 | 0.5 |
| 37 | E08 Catalog operations API | MS-803 Bulk price and stock edit | S13 | 1.5 |
| 38 | E08 Catalog operations API | MS-804 Low-stock alerts | S13 | 1 |
| 39 | E09 Orders and fulfilment API | MS-901 Order list and filters | S14 | 1.5 |
| 40 | E09 Orders and fulfilment API | MS-902 Status pipeline, timeline, notes | S14 | 2 |
| 41 | E09 Orders and fulfilment API | MS-903 Returns and refunds | S14 | 2 |
| 42 | E09 Orders and fulfilment API | MS-904 Packing slip PDF | S14 | 1 |
| 43 | E09 Orders and fulfilment API | MS-905 Customer invoice PDF | S15 | 2 |
| 44 | E10 Shipping and COD API | MS-1001 Shipping zones per store | S15 | 1.5 |
| 45 | E10 Shipping and COD API | MS-1002 Governorate editor | S15 | 1 |
| 46 | E10 Shipping and COD API | MS-1003 Cash on delivery settings | S15 | 1 |
| 47 | E10 Shipping and COD API | MS-1004 Delivery estimate and free-delivery nudge | S15 | 1 |
| 48 | E11 Billing API | MS-1101 Plans and pricing, both shapes | S15 | 1 |
| 49 | E11 Billing API | MS-1102 Subscription states and shape switching | S16 | 2 |
| 50 | E11 Billing API | MS-1103 Per-order fee | S16 | 2 |
| 51 | E11 Billing API | MS-1104 Merchant wallet | S16 | 2.5 |
| 52 | E11 Billing API | MS-1105 Monthly invoice | S17 | 2.5 |
| 53 | E11 Billing API | MS-1106 Reminders and restriction | S17 | 2 |
| 54 | E11 Billing API | MS-1107 Affiliate programme | S17 | 2 |
| 55 | E12 Payments | MS-1201 Gateway integration in test mode | S18 | 2 |
| 56 | E12 Payments | MS-1202 Signed, idempotent webhook | S18 | 2 |
| 57 | E12 Payments | MS-1203 Gateway refunds | S18 | 1 |
| 58 | E12 Payments | MS-1204 Settlement and reconciliation | S18 | 1 |
| 59 | E13 Customers and storefront API | MS-1301 Customer accounts per store | S18 | 2 |
| 60 | E13 Customers and storefront API | MS-1302 Saved addresses | S19 | 1 |
| 61 | E13 Customers and storefront API | MS-1303 Verified reviews | S19 | 1.5 |
| 62 | E13 Customers and storefront API | MS-1304 Storefront search | S19 | 2 |
| 63 | E13 Customers and storefront API | MS-1305 Sitemap and metadata feed | S19 | 1 |
| 64 | E14 Notifications | MS-1401 Email queue and templates | S19 | 1.5 |
| 65 | E14 Notifications | MS-1402 Order lifecycle emails | S20 | 1.5 |
| 66 | E14 Notifications | MS-1403 Alerts, bounces and complaints | S20 | 1 |
| 67 | E15 Security and operations | MS-1501 Rate limits | S20 | 1 |
| 68 | E15 Security and operations | MS-1502 Merchant audit | S20 | 1.5 |
| 69 | E15 Security and operations | MS-1503 Backup with a tested restore | S20 | 1.5 |
| 70 | E15 Security and operations | MS-1504 Data export and deletion | S20 | 1.5 |
| 71 | E15 Security and operations | MS-1505 Logs and dashboards | S21 | 1 |
| 72 | E15 Security and operations | MS-1506 Load and oversell test | S21 | 1 |
| 73 | E16 Design tokens | MS-1601 Rafid tokens and self-hosted fonts | S02 | 2 |
| 74 | E17 API spine | MS-1701 Token authentication and sessions | S05 | 4 |
| 75 | E17 API spine | MS-1702 API conventions and a generated Angular client | S05 | 2 |
| 76 | E17 API spine | MS-1703 CORS, rate limits, health, correlation | S05 | 1 |
| 77 | E17 API spine | MS-1704 Storefront SSR service | S06 | 6 |
| 78 | E17 API spine | MS-1705 Build and deploy both Angular apps | S06 | 2 |
| 79 | E18 Angular front end | MS-1801 Workspace, UI library and app shell | S07 | 5 |
| 80 | E18 Angular front end | MS-1802 Auth screens, guards and interceptors | S07 | 3 |
| 81 | E18 Angular front end | MS-1803 Console catalog screens | S21 | 5 |
| 82 | E18 Angular front end | MS-1804 Console orders, fulfilment and shipping screens | S22 | 4 |
| 83 | E18 Angular front end | MS-1805 Console billing, wallet and pricing screens | S22 | 4 |
| 84 | E18 Angular front end | MS-1806 Console settings, onboarding and team | S11 | 4 |
| 85 | E18 Angular front end | MS-1807 Platform screens | S09 | 3 |
| 86 | E18 Angular front end | MS-1808 Storefront core | S23 | 8 |
| 87 | E18 Angular front end | MS-1809 Storefront extras | S23 | 4 |
| | | **Total** | | **170** |

## Per epic
| Epic | Features | Working days |
| --- | --- | --- |
| E01 Platform foundation | 5 | 10 |
| E02 Tenancy core | 6 | 12 |
| E03 Legacy data and bootstrap | 3 | 5 |
| E04 Platform console API | 5 | 6 |
| E05 Provisioning API | 4 | 4 |
| E06 Onboarding API | 5 | 6 |
| E07 Catalog core API | 6 | 12 |
| E08 Catalog operations API | 4 | 6 |
| E09 Orders and fulfilment API | 5 | 8.5 |
| E10 Shipping and COD API | 4 | 4.5 |
| E11 Billing API | 7 | 14 |
| E12 Payments | 4 | 6 |
| E13 Customers and storefront API | 5 | 7.5 |
| E14 Notifications | 3 | 4 |
| E15 Security and operations | 6 | 7.5 |
| E16 Design tokens | 1 | 2 |
| E17 API spine | 5 | 15 |
| E18 Angular front end | 9 | 40 |
| **Total** | **87** | **170** |

## Per sprint
| Sprint | Theme | Working days |
| --- | --- | --- |
| S01 | E01 Platform foundation | 7 |
| S02 | E16 Design tokens + E01 Platform foundation + E02 Tenancy core | 7 |
| S03 | E02 Tenancy core | 7 |
| S04 | E02 Tenancy core + E03 Legacy data and bootstrap | 8 |
| S05 | E17 API spine | 7 |
| S06 | E17 API spine | 8 |
| S07 | E18 Angular front end | 8 |
| S08 | E04 Platform console API | 6 |
| S09 | E18 Angular front end + E05 Provisioning API | 7 |
| S10 | E06 Onboarding API | 6 |
| S11 | E18 Angular front end + E07 Catalog core API | 7.5 |
| S12 | E07 Catalog core API | 6.5 |
| S13 | E07 Catalog core API + E08 Catalog operations API | 8 |
| S14 | E09 Orders and fulfilment API | 6.5 |
| S15 | E09 Orders and fulfilment API + E10 Shipping and COD API + E11 Billing API | 7.5 |
| S16 | E11 Billing API | 6.5 |
| S17 | E11 Billing API | 6.5 |
| S18 | E12 Payments + E13 Customers and storefront API | 8 |
| S19 | E13 Customers and storefront API + E14 Notifications | 7 |
| S20 | E14 Notifications + E15 Security and operations | 8 |
| S21 | E15 Security and operations + E18 Angular front end | 7 |
| S22 | E18 Angular front end | 8 |
| S23 | E18 Angular front end | 12 |
| **Total** | | **170** |

## Milestones
| Milestone | Ends at | Cumulative working days |
| --- | --- | --- |
| M1 Foundation ready | S04 | 29 |
| M2 API and auth live | S05 | 36 |
| M3 Storefront server-rendered | S06 | 44 |
| M4 Pilot store live | S11 | 78.5 |
| M5 A merchant can sell and be billed | S22 | 158 |
| M6 Sellable | S23 | 170 |

## What the number includes and excludes

Includes implementation, unit and integration tests, the story's test cases, the migration, documentation, and the component design for each screen as it is built.

Excludes the Rafid ERP link (E19, 20 working days) and the PWA and native shell (E20, 12 working days).

## The delta against version 1

| Change | Working days |
| --- | --- |
| Version 1 (Razor MVC, API deferred) | 133 |
| Removed: Razor view work and screen-level design in E04, E05, E06, E11, E13, E16 | -18 |
| Added: E17 API spine (token auth, contracts, generated client, CORS, SSR, front-end pipeline) | +15 |
| Added: E18 Angular front end (console, platform, storefront, 3 layouts, i18n) | +40 |
| **Version 2** | **170** |

The honest reading: separating the front end costs about 37 working days more than building the same screens in Razor, because the same screens are built twice over - once as an API contract, once as an Angular feature - and because authentication, error handling, loading states and a second build pipeline are work that server-rendered views got for free.

## Uncertainty

- **±15%**, so 145-196 working days. The band is asymmetric; overruns are likelier.
- Most likely to overrun, in order: MS-1704 (SSR on a free tier, where the Node service and the API both sleep), MS-1801 (the UI library is the whole design system and every screen depends on it), MS-1808 (storefront core: three layouts, eight routes, RTL), MS-1701 (token rotation and revocation have sharp edges), MS-704 (image pipeline), MS-905 (Arabic PDF).
- Most likely to come in under: MS-1002 to MS-1004 (shipping logic already exists), MS-802, MS-1501, MS-1601, MS-1703.

## Release cuts, in the order I would make them

| Cut | Days saved | What the merchant loses |
| --- | --- | --- |
| E08 catalog operations (CSV import, bulk edit, low-stock alerts) | 6 | A merchant with 300 products types them in |
| MS-1809 storefront extras (reviews, search UI, SEO, performance budget) | 4 | No reviews, weaker search ranking |
| MS-1107 affiliate programme | 2 | No affiliate channel at launch, which the post's model includes |
| MS-903 returns and refunds | 2 | Returns by phone and a manual stock edit |
| Two of the three storefront layouts (inside MS-1808) | 2 | Every store looks the same until later |
| MS-1506 load test | 1 | Unknown behaviour at 20 requests per second - I would not cut this |
| **Total available** | **17** | Gets to **153 working days** without touching tenancy, the API spine, billing, payments or security |

Below that the cuts remove things the product cannot launch without. I would not go under 153 and still call it sellable.

## The deferral question, costed

The split is decided (D14) and ships as planned. These are the two routes that were rejected, with their cost:

| Route | What ships first | Days | Risk |
| --- | --- | --- | --- |
| **A (recommended)** | As planned: API spine in Phase A, then the Angular apps | 170 | none beyond the estimate |
| B | Backend and API first, Angular console and storefront after, with the existing Razor storefront kept alive in the meantime | 115 to a working API, then 55 | the Razor storefront has to be kept working while its replacement is written, and it is a second front end to maintain for months; the pilot cannot take real merchants until the Angular storefront exists, so the "early" milestone is not actually earlier for a merchant |
| C | Angular console first, storefront later (client-side rendered) | 145 | no SEO at launch; the storefront is the product's shop window, so this delays the thing that earns |

**Recommendation: A.** Route B moves the same 55 days later without making a merchant's experience earlier, and it costs a second front end in maintenance. Route C is only defensible if the storefront can be client-rendered, and section 11 of the HLD says it should not be.

## Parallel execution

- **Sprints 1-3 are a hard chain** (29 days) for the backend, but the Angular workspace (MS-1801, 5 days) can start on day 1 because it depends only on the tokens and the API contract shape.
- After S06, three streams run in parallel: backend domain features (E04-E15), Angular console (E18), Angular storefront (E18). Two builders: about **95-105 calendar days**. Three builders: about **70-75 calendar days**.
- The rule that keeps parallel work safe: one builder per app or per backend area, and **migrations serialised** - two branches creating migrations at once is how a schema drifts.
- With parallel builders add 10% to the calendar for merge and review, not to the days.

## Effect on Rafid HR and Rafid ERP

- One builder moving from ERP to MiniShop costs ERP roughly **4-5 weeks** of progress, more than version 1's 3-4, because the programme is longer.
- Adding a fourth builder costs Rafid nothing in calendar and costs Ahmed the coordination the orchestrator already carries.
- The 29-day chain is the worst shape for a shared builder: for a month nothing can be parallelised on the backend, so that builder cannot be borrowed back.

## What could move the number from outside

| Dependency | Effect if late |
| --- | --- |
| Paymob or Fawry merchant account | MS-1201 to MS-1204 wait; billing and COD still ship |
| rafidhq.com registered | stores on a temporary host, email on a limited free provider |
| Cloudflare R2 account | MS-704 falls back to local disk, which loses images on every redeploy |
| Render Starter decision | two sleeping services (API and SSR) in front of the first paying merchant |
| Angular version and tooling | a major upgrade mid-build would cost 3-5 days; pin the version at sprint 1 |


## Parallel split cost (D15)

| Item | Days |
| --- | --- |
| Seam contract between the catalog and orders streams (`IProductSnapshotReader`, `IStockWriter`, shared DTOs) | 1 |
| Two migration lanes into one queue, with a CI check that a migration touches only its own area | 1 |
| Seam integration tests (order decrements stock; product deleted leaves the order line intact; variant removed leaves the snapshot renderable) | 1.5 |
| Two test suites with their own fixtures instead of one | 1 |
| Extra review and merge overhead across the programme | 1.5 |
| **Total** | **6** |

**170 days of work + 6 days of split cost = 176 days of effort.** The four-stream calendar is computed from 176, which is why the 60-day target holds only if the console starts at day 22. Full model: [10-PARALLEL-EXECUTION.md](10-PARALLEL-EXECUTION.md).

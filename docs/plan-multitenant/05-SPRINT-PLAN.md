# Sprint plan - 23 sprints, 170 working days

All 14 decisions were approved on 19 Dec 2026 02:08 ([07-DECISIONS.md](07-DECISIONS.md)); this plan reflects them.

Sprints are sized by content, not by a calendar week: 6-8 working days of one builder. The order is dependency-driven, and the API spine (E17) lands before the screens are built, because the Angular apps have nothing to talk to until it does.

| Sprint | Theme | Working days | Features |
| --- | --- | --- | --- |
| S01 | E01 Platform foundation | 7 | MS-101, MS-102, MS-104, MS-105 |
| S02 | E16 Design tokens + E01 Platform foundation + E02 Tenancy core | 7 | MS-1601, MS-103, MS-201 |
| S03 | E02 Tenancy core | 7 | MS-202, MS-203, MS-204 |
| S04 | E02 Tenancy core + E03 Legacy data and bootstrap | 8 | MS-205, MS-206, MS-301, MS-302, MS-303 |
| S05 | E17 API spine | 7 | MS-1701, MS-1702, MS-1703 |
| S06 | E17 API spine | 8 | MS-1705, MS-1704 |
| S07 | E18 Angular front end | 8 | MS-1801, MS-1802 |
| S08 | E04 Platform console API | 6 | MS-401, MS-402, MS-403, MS-405, MS-404 |
| S09 | E18 Angular front end + E05 Provisioning API | 7 | MS-1807, MS-501, MS-502, MS-504, MS-505 |
| S10 | E06 Onboarding API | 6 | MS-601, MS-602, MS-603, MS-604, MS-605 |
| S11 | E18 Angular front end + E07 Catalog core API | 7.5 | MS-1806, MS-701, MS-702 |
| S12 | E07 Catalog core API | 6.5 | MS-703, MS-706, MS-704 |
| S13 | E07 Catalog core API + E08 Catalog operations API | 8 | MS-705, MS-801, MS-802, MS-803, MS-804 |
| S14 | E09 Orders and fulfilment API | 6.5 | MS-901, MS-902, MS-904, MS-903 |
| S15 | E09 Orders and fulfilment API + E10 Shipping and COD API + E11 Billing API | 7.5 | MS-905, MS-1001, MS-1002, MS-1003, MS-1004, MS-1101 |
| S16 | E11 Billing API | 6.5 | MS-1102, MS-1103, MS-1104 |
| S17 | E11 Billing API | 6.5 | MS-1105, MS-1106, MS-1107 |
| S18 | E12 Payments + E13 Customers and storefront API | 8 | MS-1201, MS-1202, MS-1203, MS-1204, MS-1301 |
| S19 | E13 Customers and storefront API + E14 Notifications | 7 | MS-1302, MS-1303, MS-1304, MS-1305, MS-1401 |
| S20 | E14 Notifications + E15 Security and operations | 8 | MS-1402, MS-1403, MS-1501, MS-1502, MS-1503, MS-1504 |
| S21 | E15 Security and operations + E18 Angular front end | 7 | MS-1505, MS-1506, MS-1803 |
| S22 | E18 Angular front end | 8 | MS-1804, MS-1805 |
| S23 | E18 Angular front end | 12 | MS-1808, MS-1809 |
| **Total** | | **170** | 87 features, 18 epics |

## What each sprint leaves behind

### S01 - E01 Platform foundation (7 working days)

- **MS-101** .NET 10 upgrade (2 d)
- **MS-102** PostgreSQL and EF migrations (3 d)
- **MS-104** Configuration, secrets, health (1 d)
- **MS-105** Security headers and asset locality (1 d)

### S02 - E16 Design tokens + E01 Platform foundation + E02 Tenancy core (7 working days)

- **MS-1601** Rafid tokens and self-hosted fonts (2 d)
- **MS-103** Test project and CI (3 d)
- **MS-201** Tenant entity and lifecycle (2 d)

### S03 - E02 Tenancy core (7 working days)

- **MS-202** Host-based tenant resolution (2 d)
- **MS-203** TenantId on every tenant table (2 d)
- **MS-204** Row-level security and application role (3 d)

### S04 - E02 Tenancy core + E03 Legacy data and bootstrap (8 working days)

- **MS-205** Isolation test suite (2 d)
- **MS-206** Tenant-aware seeding (1 d)
- **MS-301** Demo catalog import into the pilot store (2 d)
- **MS-302** Platform admin bootstrap and separate authentication (2 d)
- **MS-303** Retire EnsureCreated and the old deployment (1 d)

### S05 - E17 API spine (7 working days)

- **MS-1701** Token authentication and sessions (4 d)
- **MS-1702** API conventions and a generated Angular client (2 d)
- **MS-1703** CORS, rate limits, health, correlation (1 d)

### S06 - E17 API spine (8 working days)

- **MS-1705** Build and deploy both Angular apps (2 d)
- **MS-1704** Storefront SSR service (6 d)

### S07 - E18 Angular front end (8 working days)

- **MS-1801** Workspace, UI library and app shell (5 d)
- **MS-1802** Auth screens, guards and interceptors (3 d)

### S08 - E04 Platform console API (6 working days)

- **MS-401** Store list, search and filters (API) (1 d)
- **MS-402** Store detail, suspension, restore (API) (1.5 d)
- **MS-403** Plans and assignment (API) (1 d)
- **MS-405** Platform audit log (API) (1 d)
- **MS-404** Operations dashboard data (API) (1.5 d)

### S09 - E18 Angular front end + E05 Provisioning API (7 working days)

- **MS-1807** Platform screens (3 d)
- **MS-501** Store settings and logo (API) (1.5 d)
- **MS-502** Accent colour and palette guard (API) (1.5 d)
- **MS-504** Publish and setup state (API) (0.5 d)
- **MS-505** Footer and policy pages (API) (0.5 d)

### S10 - E06 Onboarding API (6 working days)

- **MS-601** Self-service signup (API) (1.5 d)
- **MS-602** Email verification (1 d)
- **MS-603** Trial period (1 d)
- **MS-604** Five-step wizard state (API) (2 d)
- **MS-605** Demo store and sample catalog (0.5 d)

### S11 - E18 Angular front end + E07 Catalog core API (7.5 working days)

- **MS-1806** Console settings, onboarding and team (4 d)
- **MS-701** Categories (1.5 d)
- **MS-702** Products with SKU (2 d)

### S12 - E07 Catalog core API (6.5 working days)

- **MS-703** Variants (2 d)
- **MS-706** Stock movements (1.5 d)
- **MS-704** Image upload and pipeline (3 d)

### S13 - E07 Catalog core API + E08 Catalog operations API (8 working days)

- **MS-705** Listing, filters and search (2 d)
- **MS-801** CSV import with validation report (3 d)
- **MS-802** CSV export (0.5 d)
- **MS-803** Bulk price and stock edit (1.5 d)
- **MS-804** Low-stock alerts (1 d)

### S14 - E09 Orders and fulfilment API (6.5 working days)

- **MS-901** Order list and filters (1.5 d)
- **MS-902** Status pipeline, timeline, notes (2 d)
- **MS-904** Packing slip PDF (1 d)
- **MS-903** Returns and refunds (2 d)

### S15 - E09 Orders and fulfilment API + E10 Shipping and COD API + E11 Billing API (7.5 working days)

- **MS-905** Customer invoice PDF (2 d)
- **MS-1001** Shipping zones per store (1.5 d)
- **MS-1002** Governorate editor (1 d)
- **MS-1003** Cash on delivery settings (1 d)
- **MS-1004** Delivery estimate and free-delivery nudge (1 d)
- **MS-1101** Plans and pricing, both shapes (1 d)

### S16 - E11 Billing API (6.5 working days)

- **MS-1102** Subscription states and shape switching (2 d)
- **MS-1103** Per-order fee (2 d)
- **MS-1104** Merchant wallet (2.5 d)

### S17 - E11 Billing API (6.5 working days)

- **MS-1105** Monthly invoice (2.5 d)
- **MS-1106** Reminders and restriction (2 d)
- **MS-1107** Affiliate programme (2 d)

### S18 - E12 Payments + E13 Customers and storefront API (8 working days)

- **MS-1201** Gateway integration in test mode (2 d)
- **MS-1202** Signed, idempotent webhook (2 d)
- **MS-1203** Gateway refunds (1 d)
- **MS-1204** Settlement and reconciliation (1 d)
- **MS-1301** Customer accounts per store (2 d)

### S19 - E13 Customers and storefront API + E14 Notifications (7 working days)

- **MS-1302** Saved addresses (1 d)
- **MS-1303** Verified reviews (1.5 d)
- **MS-1304** Storefront search (2 d)
- **MS-1305** Sitemap and metadata feed (1 d)
- **MS-1401** Email queue and templates (1.5 d)

### S20 - E14 Notifications + E15 Security and operations (8 working days)

- **MS-1402** Order lifecycle emails (1.5 d)
- **MS-1403** Alerts, bounces and complaints (1 d)
- **MS-1501** Rate limits (1 d)
- **MS-1502** Merchant audit (1.5 d)
- **MS-1503** Backup with a tested restore (1.5 d)
- **MS-1504** Data export and deletion (1.5 d)

### S21 - E15 Security and operations + E18 Angular front end (7 working days)

- **MS-1505** Logs and dashboards (1 d)
- **MS-1506** Load and oversell test (1 d)
- **MS-1803** Console catalog screens (5 d)

### S22 - E18 Angular front end (8 working days)

- **MS-1804** Console orders, fulfilment and shipping screens (4 d)
- **MS-1805** Console billing, wallet and pricing screens (4 d)

### S23 - E18 Angular front end (12 working days)

- **MS-1808** Storefront core (8 d)
- **MS-1809** Storefront extras (4 d)

## Milestones
| Milestone | At the end of | Cumulative working days | What is true |
| --- | --- | --- | --- |
| M1 Foundation ready | S04 | 29 | PostgreSQL, migrations, CI, RLS and the isolation suite proven |
| M2 API and auth live | S05 | 36 | Token auth, contracts, generated client, CORS and rate limits in place |
| M3 Storefront server-rendered | S06 | 44 | A product page renders on the server with metadata and structured data |
| M4 Pilot store live | S11 | 78.5 | A real store on a subdomain, console and storefront, with theming |
| M5 A merchant can sell and be billed | S22 | 158 | Catalog, orders, shipping, COD, invoice, both plan shapes, wallet, dunning, affiliate, card payment, through the API and the console |
| M6 Sellable | S23 | 170 | Storefront experience, reviews, search, SEO, performance budget |

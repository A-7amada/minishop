# Sprint plan - 18 sprints, 133 working days

Sprints are sized by content, not by a calendar week: a sprint is 6-8 working days of one builder. The order is dependency-driven, not preference-driven - the tenancy chain cannot be parallelised inside itself, and billing cannot start before orders accrue fees.

| Sprint | Theme | Working days | Features |
| --- | --- | --- | --- |
| S01 | Foundation and the design token layer | 7 | MS-101, MS-102, MS-104, MS-105 |
| S02 | Test harness and tenant identity | 7 | MS-1601, MS-103, MS-201 |
| S03 | Isolation, the guarantee everything rests on | 7 | MS-202, MS-203, MS-204 |
| S04 | Bootstrap and the first console screens | 8 | MS-205, MS-206, MS-301, MS-302, MS-303 |
| S05 | Console operations and store settings | 8 | MS-401, MS-402, MS-403, MS-405, MS-404 |
| S06 | Provisioning and storefront theming | 6 | MS-501, MS-502, MS-504, MS-505 |
| S07 | Self-service onboarding | 7 | MS-503, MS-601, MS-602, MS-603 |
| S08 | Catalog core | 7.5 | MS-604, MS-605, MS-701, MS-702 |
| S09 | Images, listing and CSV import | 6.5 | MS-703, MS-706, MS-704 |
| S10 | Catalog operations and the order list | 8 | MS-705, MS-801, MS-802, MS-803, MS-804 |
| S11 | Orders, fulfilment and shipping zones | 6.5 | MS-901, MS-902, MS-903, MS-904 |
| S12 | Shipping, COD and the plan catalogue | 7.5 | MS-905, MS-1001, MS-1002, MS-1003, MS-1004, MS-1101 |
| S13 | Billing core: fee, wallet, invoice | 6.5 | MS-1102, MS-1103, MS-1104 |
| S14 | Dunning, affiliate and payments | 6.5 | MS-1105, MS-1106, MS-1107 |
| S15 | Payments close-out and customer accounts | 8 | MS-1201, MS-1202, MS-1203, MS-1204, MS-1301 |
| S16 | Storefront experience and email infrastructure | 7.5 | MS-1302, MS-1303, MS-1304, MS-1305, MS-1306 |
| S17 | Notifications, security and the accessibility audit | 8 | MS-1401, MS-1402, MS-1403, MS-1501, MS-1502, MS-1503 |
| S18 | Operations hardening and the console design pass | 9.5 | MS-1504, MS-1505, MS-1506, MS-1602, MS-1603, MS-1604 |
| **Total** | | **133** | 79 features, 16 epics |

## What each sprint leaves behind

### S01 - Foundation and the design token layer (7 working days)

- **MS-101** .NET 10 upgrade (2 d)
- **MS-102** PostgreSQL and EF migrations (3 d)
- **MS-104** Configuration, secrets, health (1 d)
- **MS-105** Security headers and asset locality (1 d)

### S02 - Test harness and tenant identity (7 working days)

- **MS-1601** Rafid tokens and self-hosted fonts (2 d)
- **MS-103** Test project and CI (3 d)
- **MS-201** Tenant entity and lifecycle (2 d)

### S03 - Isolation, the guarantee everything rests on (7 working days)

- **MS-202** Host-based tenant resolution (2 d)
- **MS-203** TenantId on every tenant table (2 d)
- **MS-204** Row-level security and application role (3 d)

### S04 - Bootstrap and the first console screens (8 working days)

- **MS-205** Isolation test suite (2 d)
- **MS-206** Tenant-aware seeding (1 d)
- **MS-301** Demo catalog import into the pilot store (2 d)
- **MS-302** Platform admin bootstrap and separate authentication (2 d)
- **MS-303** Retire EnsureCreated and the old deployment (1 d)

### S05 - Console operations and store settings (8 working days)

- **MS-401** Store list, search and filters (1.5 d)
- **MS-402** Store detail, suspension, restore (2 d)
- **MS-403** Plans and assignment (1.5 d)
- **MS-405** Platform audit log (1 d)
- **MS-404** Operations dashboard (2 d)

### S06 - Provisioning and storefront theming (6 working days)

- **MS-501** Store settings and logo (2 d)
- **MS-502** Accent colour and palette (2 d)
- **MS-504** Publish and setup page (1 d)
- **MS-505** Footer and legal pages (1 d)

### S07 - Self-service onboarding (7 working days)

- **MS-503** Three storefront layouts (3 d)
- **MS-601** Self-service signup (2 d)
- **MS-602** Email verification (1 d)
- **MS-603** Trial period (1 d)

### S08 - Catalog core (7.5 working days)

- **MS-604** Five-step setup wizard (3 d)
- **MS-605** Demo store and sample catalog (1 d)
- **MS-701** Categories (1.5 d)
- **MS-702** Products with SKU (2 d)

### S09 - Images, listing and CSV import (6.5 working days)

- **MS-703** Variants (2 d)
- **MS-706** Stock movements (1.5 d)
- **MS-704** Image upload and pipeline (3 d)

### S10 - Catalog operations and the order list (8 working days)

- **MS-705** Listing, filters and search (2 d)
- **MS-801** CSV import with validation report (3 d)
- **MS-802** CSV export (0.5 d)
- **MS-803** Bulk price and stock edit (1.5 d)
- **MS-804** Low-stock alerts (1 d)

### S11 - Orders, fulfilment and shipping zones (6.5 working days)

- **MS-901** Order list and filters (1.5 d)
- **MS-902** Status pipeline, timeline, notes (2 d)
- **MS-903** Returns and refunds (2 d)
- **MS-904** Packing slip PDF (1 d)

### S12 - Shipping, COD and the plan catalogue (7.5 working days)

- **MS-905** Customer invoice PDF (2 d)
- **MS-1001** Shipping zones per store (1.5 d)
- **MS-1002** Governorate editor (1 d)
- **MS-1003** Cash on delivery settings (1 d)
- **MS-1004** Delivery estimate and free-delivery nudge (1 d)
- **MS-1101** Plans and pricing (1 d)

### S13 - Billing core: fee, wallet, invoice (7.5 working days)

- **MS-1102** Subscription states (2 d)
- **MS-1103** Per-order fee (2 d)
- **MS-1104** Merchant wallet (2.5 d)

### S14 - Dunning, affiliate and payments (6.5 working days)

- **MS-1105** Monthly invoice (2.5 d)
- **MS-1108** Public pricing page with the merchant's own comparison (1 d)
- **MS-1106** Reminders and restriction (2 d)
- **MS-1107** Affiliate programme (2 d)

### S15 - Payments close-out and customer accounts (8 working days)

- **MS-1201** Gateway integration in test mode (2 d)
- **MS-1202** Signed, idempotent webhook (2 d)
- **MS-1203** Gateway refunds (1 d)
- **MS-1204** Settlement and reconciliation (1 d)
- **MS-1301** Customer accounts per store (2 d)

### S16 - Storefront experience and email infrastructure (7.5 working days)

- **MS-1302** Saved addresses (1 d)
- **MS-1303** Verified reviews (1.5 d)
- **MS-1304** Storefront search (2 d)
- **MS-1305** SEO and sharing (1.5 d)
- **MS-1306** Performance budget (1.5 d)

### S17 - Notifications, security and the accessibility audit (8 working days)

- **MS-1401** Email queue and templates (1.5 d)
- **MS-1402** Order lifecycle emails (1.5 d)
- **MS-1403** Alerts, bounces and complaints (1 d)
- **MS-1501** Rate limits (1 d)
- **MS-1502** Merchant audit (1.5 d)
- **MS-1503** Backup with a tested restore (1.5 d)

### S18 - Operations hardening and the console design pass (9.5 working days)

- **MS-1504** Data export and deletion (1.5 d)
- **MS-1505** Logs and dashboards (1 d)
- **MS-1506** Load and oversell test (1 d)
- **MS-1602** Merchant console design (2.5 d)
- **MS-1603** Neutral storefront shell (2 d)
- **MS-1604** Accessibility and RTL audit (1.5 d)

## Milestones

| Milestone | At the end of | What is true |
| --- | --- | --- |
| M1 Foundation ready | S03 | PostgreSQL, migrations, CI, RLS and the isolation suite in place and proven |
| M2 A real store on real infrastructure | S06 | The pilot store is live on a subdomain with the Rafid console and its own theming |
| M3 A merchant can onboard themselves | S07 | Signup to published store without a human |
| M4 A merchant can sell | S12 | Catalog, images, orders, shipping, COD and invoice |
| M5 A merchant can be billed | S14 | Per-order fee, wallet, invoice, dunning, affiliate, card payment |
| M6 Sellable | S16 | Storefront experience, search, SEO, reviews, email |
| M7 Launchable | S18 | Security, backups with a tested restore, load test, design pass, docs |

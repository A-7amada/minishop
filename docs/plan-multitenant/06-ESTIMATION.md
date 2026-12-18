# Estimation - per feature

Unit: **working days** of one builder, where a working day is a normal day of implementation, tests and the documentation that goes with it, at the pace the Rafid sprints have actually run. It corresponds to roughly one agent session of 4-6 hours plus review, so the total is about 90-100 sessions.

Where a feature was too big to estimate honestly as one number it was split - catalog and billing are 6 and 7 features rather than 2 - and nothing here is a range widened to look safe.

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
| 15 | E04 Platform console | MS-401 Store list, search and filters | S05 | 1.5 |
| 16 | E04 Platform console | MS-402 Store detail, suspension, restore | S05 | 2 |
| 17 | E04 Platform console | MS-403 Plans and assignment | S05 | 1.5 |
| 18 | E04 Platform console | MS-404 Operations dashboard | S05 | 2 |
| 19 | E04 Platform console | MS-405 Platform audit log | S05 | 1 |
| 20 | E05 Provisioning and theming | MS-501 Store settings and logo | S06 | 2 |
| 21 | E05 Provisioning and theming | MS-502 Accent colour and palette | S06 | 2 |
| 22 | E05 Provisioning and theming | MS-503 Three storefront layouts | S07 | 3 |
| 23 | E05 Provisioning and theming | MS-504 Publish and setup page | S06 | 1 |
| 24 | E05 Provisioning and theming | MS-505 Footer and legal pages | S06 | 1 |
| 25 | E06 Signup and onboarding | MS-601 Self-service signup | S07 | 2 |
| 26 | E06 Signup and onboarding | MS-602 Email verification | S07 | 1 |
| 27 | E06 Signup and onboarding | MS-603 Trial period | S07 | 1 |
| 28 | E06 Signup and onboarding | MS-604 Five-step setup wizard | S08 | 3 |
| 29 | E06 Signup and onboarding | MS-605 Demo store and sample catalog | S08 | 1 |
| 30 | E07 Catalog core | MS-701 Categories | S08 | 1.5 |
| 31 | E07 Catalog core | MS-702 Products with SKU | S08 | 2 |
| 32 | E07 Catalog core | MS-703 Variants | S09 | 2 |
| 33 | E07 Catalog core | MS-704 Image upload and pipeline | S09 | 3 |
| 34 | E07 Catalog core | MS-705 Listing, filters and search | S10 | 2 |
| 35 | E07 Catalog core | MS-706 Stock movements | S09 | 1.5 |
| 36 | E08 Catalog operations | MS-801 CSV import with validation report | S10 | 3 |
| 37 | E08 Catalog operations | MS-802 CSV export | S10 | 0.5 |
| 38 | E08 Catalog operations | MS-803 Bulk price and stock edit | S10 | 1.5 |
| 39 | E08 Catalog operations | MS-804 Low-stock alerts | S10 | 1 |
| 40 | E09 Orders and fulfilment | MS-901 Order list and filters | S11 | 1.5 |
| 41 | E09 Orders and fulfilment | MS-902 Status pipeline, timeline, notes | S11 | 2 |
| 42 | E09 Orders and fulfilment | MS-903 Returns and refunds | S11 | 2 |
| 43 | E09 Orders and fulfilment | MS-904 Packing slip PDF | S11 | 1 |
| 44 | E09 Orders and fulfilment | MS-905 Customer invoice PDF | S12 | 2 |
| 45 | E10 Shipping and COD | MS-1001 Shipping zones per store | S12 | 1.5 |
| 46 | E10 Shipping and COD | MS-1002 Governorate editor | S12 | 1 |
| 47 | E10 Shipping and COD | MS-1003 Cash on delivery settings | S12 | 1 |
| 48 | E10 Shipping and COD | MS-1004 Delivery estimate and free-delivery nudge | S12 | 1 |
| 49 | E11 Billing | MS-1101 Plans and pricing | S12 | 1 |
| 50 | E11 Billing | MS-1102 Subscription states | S13 | 2 |
| 51 | E11 Billing | MS-1103 Per-order fee | S13 | 2 |
| 52 | E11 Billing | MS-1104 Merchant wallet | S13 | 2.5 |
| 53 | E11 Billing | MS-1105 Monthly invoice | S14 | 2.5 |
| 54 | E11 Billing | MS-1106 Reminders and restriction | S14 | 2 |
| 55 | E11 Billing | MS-1107 Affiliate programme | S14 | 2 |
| 56 | E11 Billing | MS-1108 Public pricing page with the merchant's own comparison | S13 | 1 |
| 57 | E12 Payments | MS-1201 Gateway integration in test mode | S15 | 2 |
| 58 | E12 Payments | MS-1202 Signed, idempotent webhook | S15 | 2 |
| 59 | E12 Payments | MS-1203 Gateway refunds | S15 | 1 |
| 60 | E12 Payments | MS-1204 Settlement and reconciliation | S15 | 1 |
| 61 | E13 Customers and storefront | MS-1301 Customer accounts per store | S15 | 2 |
| 62 | E13 Customers and storefront | MS-1302 Saved addresses | S16 | 1 |
| 63 | E13 Customers and storefront | MS-1303 Verified reviews | S16 | 1.5 |
| 64 | E13 Customers and storefront | MS-1304 Storefront search | S16 | 2 |
| 65 | E13 Customers and storefront | MS-1305 SEO and sharing | S16 | 1.5 |
| 66 | E13 Customers and storefront | MS-1306 Performance budget | S16 | 1.5 |
| 67 | E14 Notifications | MS-1401 Email queue and templates | S17 | 1.5 |
| 68 | E14 Notifications | MS-1402 Order lifecycle emails | S17 | 1.5 |
| 69 | E14 Notifications | MS-1403 Alerts, bounces and complaints | S17 | 1 |
| 70 | E15 Security and operations | MS-1501 Rate limits | S17 | 1 |
| 71 | E15 Security and operations | MS-1502 Merchant audit | S17 | 1.5 |
| 72 | E15 Security and operations | MS-1503 Backup with a tested restore | S17 | 1.5 |
| 73 | E15 Security and operations | MS-1504 Data export and deletion | S18 | 1.5 |
| 74 | E15 Security and operations | MS-1505 Logs and dashboards | S18 | 1 |
| 75 | E15 Security and operations | MS-1506 Load and oversell test | S18 | 1 |
| 76 | E16 Design system | MS-1601 Rafid tokens and self-hosted fonts | S02 | 2 |
| 77 | E16 Design system | MS-1602 Merchant console design | S18 | 2.5 |
| 78 | E16 Design system | MS-1603 Neutral storefront shell | S18 | 2 |
| 79 | E16 Design system | MS-1604 Accessibility and RTL audit | S18 | 1.5 |
| | | **Total** | | **133** |

## Per epic

| Epic | Features | Working days |
| --- | --- | --- |
| E01 Platform foundation | 5 | 10 |
| E02 Tenancy core | 6 | 12 |
| E03 Legacy data and bootstrap | 3 | 5 |
| E04 Platform console | 5 | 8 |
| E05 Provisioning and theming | 5 | 9 |
| E06 Signup and onboarding | 5 | 8 |
| E07 Catalog core | 6 | 12 |
| E08 Catalog operations | 4 | 6 |
| E09 Orders and fulfilment | 5 | 8.5 |
| E10 Shipping and COD | 4 | 4.5 |
| E11 Billing | 8 | 15 |
| E12 Payments | 4 | 6 |
| E13 Customers and storefront | 6 | 9.5 |
| E14 Notifications | 3 | 4 |
| E15 Security and operations | 6 | 7.5 |
| E16 Design system | 4 | 8 |
| **Total** | **78** | **132** |

## Per sprint

| Sprint | Theme | Working days |
| --- | --- | --- |
| S01 | Foundation and the design token layer | 7 |
| S02 | Test harness and tenant identity | 7 |
| S03 | Isolation, the guarantee everything rests on | 7 |
| S04 | Bootstrap and the first console screens | 8 |
| S05 | Console operations and store settings | 8 |
| S06 | Provisioning and storefront theming | 6 |
| S07 | Self-service onboarding | 7 |
| S08 | Catalog core | 7.5 |
| S09 | Images, listing and CSV import | 6.5 |
| S10 | Catalog operations and the order list | 8 |
| S11 | Orders, fulfilment and shipping zones | 6.5 |
| S12 | Shipping, COD and the plan catalogue | 7.5 |
| S13 | Billing core: fee, wallet, invoice | 7.5 |
| S14 | Dunning, affiliate and payments | 6.5 |
| S15 | Payments close-out and customer accounts | 8 |
| S16 | Storefront experience and email infrastructure | 7.5 |
| S17 | Notifications, security and the accessibility audit | 8 |
| S18 | Operations hardening and the console design pass | 9.5 |
| **Total** | | **133** |


## What the number includes and excludes

Includes: implementation, unit and integration tests, the story's test cases, the migration for any schema change, documentation updates in the repo, and the design pass for each screen as it is built. It does not include the design pass for screens that already exist (that is E16, counted separately).

Excludes: the Rafid ERP link (E17, 20 working days when taken), the storefront API and PWA (E18, 12 working days), any custom domain support, and any work that depends on an external approval (see below).

## Milestones and the running total

| Milestone | Ends at | Cumulative working days | What is true at that point |
| --- | --- | --- | --- |
| M1 Foundation ready | S03 | 21 | PostgreSQL, migrations, CI, RLS, isolation suite proven |
| M2 A real store on real infrastructure | S06 | 43 | Pilot store live on a subdomain with the Rafid console and its own theme |
| M3 Self-service onboarding | S07 | 50 | A merchant can go from signup to a published store without a human |
| M4 A merchant can sell | S12 | 86 | Catalog, images, orders, shipping, COD, invoice |
| M5 A merchant can be billed | S14 | 100 | Per-order fee, wallet, invoice, dunning, affiliate, card payment |
| M6 Sellable | S16 | 115.5 | Storefront experience, search, SEO, reviews, email |
| M7 Launchable | S18 | 133 | Security, backups with a tested restore, load test, design pass, docs |

The first merchant who can be charged is at **day 100**, not day 133. That is the number to quote when asking when this earns anything.

## Uncertainty

- **The whole estimate carries ±15%**, so 112-152 working days. The band is asymmetric: overruns are likelier than savings.
- The features most likely to overrun, in order: MS-204 (RLS on a free Neon instance, where connection pooling and session settings interact badly if done carelessly), MS-704 (image pipeline and quota), MS-905 and MS-904 (Arabic PDF shaping without an external service), MS-1202 (gateway webhook behaviour in the sandbox), MS-503 (three storefront layouts is really three designs).
- The features most likely to come in under: MS-1002 to MS-1004 (the shipping logic already exists), MS-802, MS-1501, MS-1601.

## Release scenarios

If the full 133 is too long, these are the honest cuts, in the order I would make them. Each line says what the merchant loses.

| Cut | Days saved | What the merchant loses |
| --- | --- | --- |
| E08 catalog operations (CSV import, bulk edit, low-stock alerts) | 6 | A merchant with 300 products must type them in; no spreadsheet import. This is the cut that hurts a real merchant most. |
| E13.3 reviews, E13.5 SEO | 3 | No reviews, weaker search ranking. Survivable at launch. |
| E11.7 affiliate programme | 2 | No affiliate channel on day one, which the post's model includes. |
| E09.3 returns and refunds | 2 | Returns handled by phone and a manual stock edit. |
| One storefront layout instead of three (MS-503) | 1.5 | Every store looks the same until later. |
| E15.6 load test | 1 | Unknown behaviour at 20 requests per second. I would not cut this. |
| **Total available** | **15.5** | Gets to **117.5 working days** without touching tenancy, billing, payments or security. |

Below that, the cuts start removing things the product cannot launch without: the wallet, the webhook, the isolation suite. I would not go under 117 and still call it sellable.

## Parallel execution

The 133 days assume one builder. With the orchestrator already running:

- **Sprints 1-3 are a hard chain** (21 days). Nothing can run beside them except the design token layer (MS-1601), which is 2 days and can start on day 1.
- After S03, the streams are: merchant console and onboarding (E04-E06), catalog and orders (E07-E10), billing and payments (E11-E12), storefront and email (E13-E14), operations and design (E15-E16). They touch different areas and can run in parallel with one rule: **one builder per repo area, and the migrations are serialised** - two branches creating migrations at the same time is how a schema drifts.
- Two builders: about **78-85 calendar days**. Three builders: about **60-65 calendar days**, bounded by the 21-day chain plus review time.
- With parallel builders, the merge and review cost is real: add 10% to the calendar, not to the days.

## Effect on Rafid HR and Rafid ERP

- One builder moving from ERP to MiniShop costs ERP roughly **3-4 weeks** of progress across the programme, because ERP is the busier of the two lanes.
- Adding a fourth builder costs Rafid **nothing in calendar** and costs Ahmed the coordination, which the orchestrator already carries.
- The 21-day chain is the worst shape for a shared builder: for three weeks nothing can be parallelised, so that builder is fully committed and cannot be borrowed back.

## What could move the number from outside

| Dependency | Effect if it is late |
| --- | --- |
| Paymob or Fawry merchant account | MS-1201 to MS-1204 (6 days) wait; billing and COD still ship. Online payment is the only blocked part. |
| rafidhq.com registered | Stores live on a temporary host; email sends from a limited free provider; the "Powered by" line has no domain to point at. |
| Cloudflare R2 account | MS-704 falls back to local disk, which loses images on every redeploy. Not acceptable for a paying merchant, so this blocks M4. |
| Render Starter decision | No schedule effect; a cold start in front of the first paying merchant, which is a trust effect. |

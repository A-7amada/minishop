# Gap analysis - what MiniShop already has

Ahmed's rule: check the gap between the code and each story before splitting work, so nothing already built is redone. This was read from the repository at commit `fb10584` (24 Nov 2026), not from the README alone.

## 1. What exists today, by file

| Capability | Where | State |
| --- | --- | --- |
| Clean Architecture layering | `src/MiniShop.{Domain,Application,Infrastructure,Web}` | Real: Domain has no dependencies, Application holds use cases, Infrastructure implements repository contracts, controllers do not use EF |
| Entities | `Domain/Entities`: AppUser, Product, Order, OrderLine, Coupon, WishlistItem, ShippingZone, ShippingRegion, ShippingSettings | Single-shop shape, no TenantId anywhere |
| Repositories | `Infrastructure/Repositories`: Product, User, Order, Shop | Working, per aggregate |
| Persistence | `AppDbContext`, `SeedData`, `EnsureCreated` | No migrations; schema changes require deleting the database |
| Authentication | `AccountController` + `PasswordHasher` (PBKDF2), cookie scheme, `is_admin` claim, `AdminOnly` policy | Works; no password reset, no lockout, no email verification, no roles beyond a boolean |
| Admin area | `/Admin/Products`, `/Admin/Shop/{Coupons,Orders,Shipping}`, `/Admin/Users` | Real CRUD, server-side validation, antiforgery |
| Catalog | `Product` with EN/AR name and description, price, stock, emoji, category inferred from the English name, artwork chosen from six SVGs | No category entity, no variants, no image upload, no pagination |
| Cart | `CartService` + `SessionCartStore` | In-memory session; lost on restart |
| Checkout | `CheckoutController`, `OrderService`, `ShippingService` | Address validation, governorate zones, coupon, free-delivery threshold, COD and mock payment, stock checked and decremented in one transaction |
| Orders | `OrderService`, `ShopService.SetStatusAsync`, customer cancellation | Status machine enforced server-side (Confirmed → Processing → Shipped → Delivered), cancellation while Confirmed returns stock |
| Coupons | `ShopService`, `/Admin/Shop/Coupons` | Percent only, minimum spend, expiry, active flag, no redemption caps |
| Wishlist | `ShopService.ToggleWishAsync`, `WishlistItem` | Per email, single shop |
| Assistant | `AssistantService` | Deterministic keyword answers about catalog, coupons, own orders, shipping. Not generative. Useful and cheap to keep |
| Localization | `Resources/SharedResources.{resx,ar.resx}`, `CultureController`, RTL layout | Real Arabic and English, RTL handled in CSS |
| Design | `wwwroot/css/site.css`, `_Layout.cshtml` | A complete, coherent green/ivory storefront design of its own; not the Rafid identity |
| Tests | `tests/smoke.py` (Playwright, 169 lines) | End-to-end smoke only; no unit or integration tests, no CI |
| Deployment | `Dockerfile`, Render | Free tier, ephemeral disk, `ADMIN_SEED_PASSWORD` for the seeded admin |

## 2. Gap by epic

Legend: **Have** = usable as is; **Extend** = real work on something that exists; **New** = nothing there.

| Epic | Existing foundation | Gap |
| --- | --- | --- |
| E01 Platform foundation (.NET 10, PostgreSQL, migrations, CI) | Dockerfile, solution structure | **Extend**: framework upgrade, EF provider swap, baseline migration, CI pipeline, test project. Nothing reusable from `EnsureCreated` |
| E02 Tenancy core | none | **New**: Tenant entity, resolution middleware, TenantId on every table, RLS, app role, isolation tests |
| E03 Legacy data and bootstrap | `SeedData` | **Extend**: seed becomes per-tenant; the demo catalog is imported into the pilot store |
| E04 Platform console | `Admin` area as a pattern only | **New**: stores, plans, usage, audit, suspension. The admin area's layout and validation patterns are reusable |
| E05 Store provisioning and theming | `_Layout`, `site.css`, `_ProductCard` | **Extend**: layout becomes a tenant-aware shell; tokens replace the fixed palette; three layout variants are new |
| E06 Signup and onboarding | `AccountController.Register` (customer only) | **Extend**: merchant signup, verification, wizard, publish. The customer registration form and validation are reusable |
| E07 Catalog core (categories, variants, images) | `Product`, `CatalogService`, admin CRUD | **Extend**: Category entity, variants, image upload and storage, SKUs, pagination. Roughly half the CRUD is reusable |
| E08 Catalog operations (import, export, bulk) | none | **New**: CSV import/export, bulk edits, stock alerts |
| E09 Orders and fulfilment | `Order`, `OrderService`, status machine, cancellation | **Extend**: returns, refunds, packing slip, invoice PDF, order search and filters |
| E10 Shipping and COD per store | `ShippingZone/Region/Settings`, admin UI, quote logic | **Have/Extend**: the model is good; it needs TenantId, per-store editing and a multi-zone editor |
| E11 Billing (plans, fee ledger, wallet, invoices, affiliate) | none | **New** |
| E12 Payments | mock payment path | **New**: gateway client, webhook, reconciliation, refunds |
| E13 Customers and storefront experience | customer accounts, wishlist, order tracking | **Extend**: addresses book, reviews, search improvements, SEO, password reset |
| E14 Notifications | none | **New**: email queue, templates, order lifecycle mail |
| E15 Security and operations | antiforgery, password hashing, `AdminOnly` policy | **Extend**: rate limiting, security headers, audit trail, backups with restore, data export, health checks, load test |
| E16 Design system application | a complete non-Rafid design | **Extend**: tokens, fonts, components, the Rafid identity in the console; the storefront keeps a neutral shell |
| E12 (ERP link, out of v1) | none | **New** |

## 3. What this saves

- The **checkout and shipping core** is the most valuable existing asset: server-side re-pricing, conditional stock decrement, zone-based fees, free-delivery threshold, COD fee and ceiling. It is reused almost entirely, with a TenantId added. Estimated saving against building it fresh: 8-10 working days.
- The **order status machine and cancellation** are reused with returns added. Saving: 2-3 days.
- The **localization and RTL layer** is reused whole. Saving: 3-4 days.
- The **admin CRUD patterns** (validation, antiforgery, error messages in both languages) are reused for the merchant console. Saving: 3 days.
- The **assistant** is kept, not rebuilt. It costs nothing and it is a genuine differentiator against the platforms in the competitor review, none of which ships a deterministic, no-API-cost assistant.

## 4. What must be thrown away

- `EnsureCreated` and the "delete the database to upgrade" instruction in the README. Replaced by migrations.
- The session cart. Replaced by a persisted cart.
- The hardcoded categories and artwork mapping in `Product`. Replaced by entities and uploaded images.
- The single `is_admin` claim. Replaced by roles per area.
- The demo wording throughout the UI (banner, footer, admin notice). Replaced by real-product copy, per Ahmed's 6 Dec instruction.

## 5. What is not in the repository at all

Email of any kind, password reset, image upload, pagination, search beyond a name filter, reviews, returns, invoices, PDF generation, rate limiting, audit trail, backups, CI, an API, a platform console, billing, or any notion of a second store. These are the bulk of the estimate, and they are why the number is 90 days and not 20.


## 6. What the 01:58 revision changes in the gap

Ahmed moved the product to a separated back end and an Angular front end, so the gap has a second dimension: what exists on the server side is mostly reusable, and what exists on the view side is almost entirely not.

| Area | Today | Under the new architecture | Verdict |
| --- | --- | --- | --- |
| Domain model and rules | 39 C# files, entities and services in four projects | Same layering, kept | **Reuse** |
| Application services | `CatalogService`, `OrderService`, `ShippingService`, `ShopService`, `CartService`, `AccountService`, `AssistantService` | Same services, exposed through API controllers | **Reuse, then wrap** |
| Repositories and EF | Four repositories, `AppDbContext` | Same, with `TenantId` and RLS | **Reuse with tenancy** |
| Controllers | MVC controllers returning views | Replaced by API controllers returning JSON | **Rewrite** (thin, but every action changes shape) |
| Razor views and layouts | 20 `.cshtml` files, the entire storefront and admin UI | Replaced by Angular components | **Discard as code, keep as reference** for layout, copy and behaviour |
| `site.css` | A complete, coherent design of its own | Replaced by the Rafid token layer and Angular components | **Discard, keep the layout patterns** |
| Localization | `.resx` files and a culture controller | Moves to `@angular/localize` bundles and server-side localised messages | **Rewrite the plumbing, keep the translated strings** |
| Cookie authentication | Cookie scheme with an `is_admin` claim | JWT plus rotating refresh, three principals | **Rewrite** |
| Session cart | `SessionCartStore` | Persisted cart in the database, served by the API | **Rewrite** (the pricing and stock logic inside `CartService` survives) |
| The assistant | `AssistantService`, deterministic, no API cost | Exposed as an API endpoint, rendered by an Angular chat component | **Reuse the logic, rebuild the UI** |
| Smoke test | `tests/smoke.py`, Playwright against the Razor app | Same approach against the Angular app, plus API contract tests | **Rewrite** |

Net effect: the server-side logic is a real asset worth roughly 8-10 days of the estimate, and the view layer is worth nothing as code. The one thing the existing views give us is a tested behaviour reference: every rule they enforce today (stock recheck, coupon validation, address validation, status transitions) is written down in the stories and must survive the move.

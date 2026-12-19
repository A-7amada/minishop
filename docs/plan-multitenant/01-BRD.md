# BRD - MiniShop to the Rafid standard, and open to many merchants

| | |
| --- | --- |
| Document | Business requirements, MiniShop |
| Version | 2.0 (draft for Ahmed's review, revised 19 Dec 2026 01:58) |
| Date | 19 December 2026 |
| Owner | Ahmed Hamada |
| Author | Instinct |
| Status | Planning only. Nothing implemented, migrated or deployed. All 15 decisions taken (14 on 19 Dec 2026 02:08, the execution model at 02:12). |
| Supersedes | Nothing. MiniShop has never had a BRD. |
| Related | [HLD](02-HLD.md), [gap analysis](03-GAP-ANALYSIS.md), [backlog](04-BACKLOG.md), [sprints](05-SPRINT-PLAN.md), [estimation](06-ESTIMATION.md), [decisions](07-DECISIONS.md) |

## 1. What this document is for

Ahmed's instruction on 19 December 2026, 01:25 EET: take MiniShop and bring it up to the Rafid standard - same design, same architecture, planned the same way, with a BRD, an HLD, epics, features, sprints, stories with acceptance criteria and test cases, and an estimation. "متبداش فى اى حاجة خالص منها" - start none of it.

Two clarifications came minutes later and they set the frame:

- "محتاجين ننفذه بنفس الأسلوب" - implement it in the same style. Multi-tenancy is therefore **a decision inside this plan, not the assumption it is built on**. It is Ahmed's own request from 15 December, and it gets answered explicitly here: do it now, later, or not at all, with the cost of each.
- "والتزم بالموجود بالبوست مع اقتراحاتك" - follow what is in the post, with your suggestions. The commercial model is the one in the EasyOrders post he read tonight. My recommendations go on top of it, in a named suggestions section, not in place of it.

## 1a. What changed at 01:58, and why it matters

Ahmed's instruction at 01:58: "بس خدبالك هتبقى من الاول back.front الباك زى ما هو الفرونت angular" - from the start it is back and front separated, the backend stays as it is, the front end is Angular.

What that changes in this document:

1. **The API is no longer deferred.** The Angular front end talks to nothing else, so the API surface, its contracts and its authentication are Phase A work, not a later epic.
2. **The storefront and the console are Angular applications**, so every epic that was costed as Razor views is re-costed as Angular screens, routing, state and an HTTP client against the API.
3. **The storefront needs server-side rendering.** A single-page shop is close to invisible to a crawler, and organic search is a main acquisition channel for a shop. The decision, with its cost, is in [02-HLD.md](02-HLD.md) section 11, and it is decision 12 in [07-DECISIONS.md](07-DECISIONS.md).
4. **Authentication crosses a boundary** that cookie auth handled for free: token and refresh-token design, guards, error and loading states. The decision is HLD section 10 and decision 13.
5. **The estimate rises from 133 to 170 working days**, and the reason is set out in [06-ESTIMATION.md](06-ESTIMATION.md): about 37 days of net new work, because the same screens are built twice over - once as an API contract, once as an Angular feature - and because a second build and deploy pipeline exists.

What does not change: the commercial model, the tenancy decision, the Rafid architecture, the design identity, and the instruction to build nothing yet.

**Execution model (D15, 02:12).** The work runs in four parallel streams under an orchestrator, with the commerce backend split into a catalog stream and an orders stream. The split adds 6 working days of real cost, so the effort is 176 working days and the calendar at four builders is about 58-60 working days. Details: [10-PARALLEL-EXECUTION.md](10-PARALLEL-EXECUTION.md).

## 2. Background

MiniShop was built on 24 November 2026 as a bilingual (Arabic/English) e-commerce application on ASP.NET Core 8 MVC with Clean Architecture layering, SQLite, coupons, an address-based shipping model, cash on delivery and a keyword-driven assistant. It has not changed since: last commit `fb10584`, 24 Nov 2026 10:32 EET. 39 C# files, no test project, one Playwright smoke script, `EnsureCreated` instead of migrations, cookie authentication, a session cart, and every table global.

It is a good demonstration and a weak product. Against Rafid HR and Rafid ERP it is behind on every axis that matters for selling: it runs on an older framework, has no database migrations, no automated test suite, no tenant isolation, no audit trail, no billing, no email, no API, and a design language of its own rather than the Rafid identity.

On 15 December Ahmed raised making it multi-tenant, asked what it would cost the two open projects, and parked it ("سيبة عندك فى ال plan، الأولوية للمشروعين حاليا"). On 18-19 December he read a post by Momen Essam about EasyOrders - an Egyptian storefront platform, founded 2022, free store for the merchant, about 2 EGP per order - asked for an opinion, and at 01:25 EET unparked the work with the instruction above.

## 3. The commercial model from the post (the reference)

The post is the reference model. Its figures are the poster's claims, quoted as claims and not verified independently.

| Element of the post | What it says |
| --- | --- |
| Store | The merchant opens a store free: no subscription, no setup fee |
| Revenue | The platform charges about 2 EGP per order placed through the store (the poster calls it 4 cents) |
| Large merchants | A flat plan of about $100 a month, no per-order fee |
| Affiliate | Partners who bring merchants earn 20% of what those merchants top up |
| Scale claims for EasyOrders | 150k+ orders a day, 20k+ active ads, 33% of Egyptian e-commerce shipments; the poster turns that into ~4.5M orders a month and ~$180k a month, about 10M EGP |
| Smaller scenarios in the post | 1,000 stores at 5 orders/day ≈ 300k EGP/month; 5,000 stores ≈ 1.5M; 10,000 stores ≈ 3M |

What that model means for the product, stated plainly:

1. **The unit of sale is an order, not a seat or a month.** Everything in billing is per delivered order, with a flat alternative for merchants big enough to prefer it.
2. **Signup has to be self-service.** A free product cannot afford a sales call per merchant, so onboarding is software.
3. **Merchants top up a balance.** The affiliate pays 20% of top-ups, so top-ups are the money event, and the wallet is a first-class object, not a billing afterthought.
4. **Cash on delivery is the norm.** The platform never touches the shopper's cash, so the fee has to be collected from the merchant's wallet, which is why the wallet exists at all.
5. **The platform must survive on 2 EGP an order.** That sets a hard cost ceiling: no per-order third-party fee the platform absorbs, no human in the loop, no heavy per-request infrastructure.

**A competitor sweep was done after this section was first written** - 13 platforms from their own pricing pages, including Markatty (from 500 EGP, zero commission, Fawry and Vodafone Cash), Vondera (799 EGP), Shanata (550), Tijarte (up to 1,600), HalaOrders (per order or about 500/month) and EasyOrders itself. It is in [09-COMPETITORS-AND-ADVANTAGE.md](09-COMPETITORS-AND-ADVANTAGE.md). It confirms the post's model wins the small merchant and shows where it stops winning: above roughly 300 orders a month the per-order fee is dearer than the cheapest local subscription, because the market prices subscriptions at 500-800 EGP, not at the post's ~$100 flat plan. Ahmed's answer at 01:33 was to sell both shapes from launch, which is section 8.

## 4. Users

| Persona | Who | What they need |
| --- | --- | --- |
| Merchant owner | Small Egyptian retailer or home business, 20-500 orders a month, often selling through Instagram and WhatsApp today | A store live in an hour, their own brand, cash on delivery, and no bill before they sell |
| Merchant staff | Order packer, catalog editor | An order queue, printing, stock edits, no access to billing |
| Shopper | The merchant's customer, mobile-first, Arabic-first | A fast store, clear prices, COD, order tracking, no account needed to buy |
| Platform operator | Ahmed and whoever he delegates | Create, suspend and inspect merchants; see orders, fees and wallet balances; no database access |
| Affiliate | A marketer or agency bringing merchants | A link, a dashboard of the merchants they brought, and their 20% |

## 5. Objectives and success measures

1. Bring MiniShop to the Rafid standard: same architecture, same design identity, same engineering discipline (migrations, tests, CI, docs).
2. Make it sellable at the post's price point: a free store that earns 2 EGP per order, with a flat plan for large merchants and an affiliate channel.
3. Make it operable by one person without a deployment per merchant.
4. Keep the merchant's storefront theirs: their logo, their colours, later their domain, their customers.

| Measure | Target, first 90 days after launch |
| --- | --- |
| Signup to published store | under 30 minutes for 7 of 10 signups |
| Signup to first order | under 7 days for half of live stores |
| Live stores | 20 |
| Stores with a paid order in the month | 8 |
| Fee collected against fee accrued | 95% |
| Cross-tenant data incidents | 0, proven by isolation tests on every build |
| Storefront first contentful paint on a mid-range phone | under 2.5 s |

## 6. Decision 1 - multi-tenancy: now, later, or never

This is the decision the plan has to make explicit, because everything downstream depends on it.

### Option A - multi-tenant first, before anything else

Rewrite the data model around tenants, build the platform console, signup and billing, and only then harden the rest.

- Cost: about 55-65 working days before anything a merchant can use exists, and every existing screen is touched during the rewrite.
- Risk: a long stretch with no shippable artifact, and the design-system work arrives last, which is the pattern Ahmed has already pushed back on once.

### Option B - ship single-tenant first, make it multi-tenant later

Harden MiniShop as it is, sell it as a single-shop product to one merchant, and rewrite to multi-tenant when demand appears.

- Cost: the rewrite is real - every repository, every query, every admin screen, every test, plus a live-data migration from one shape to another. Estimated 15-20 working days of pure rework on top of the same feature work, done under pressure with a paying merchant on the system.
- Risk: the second build is always worse than the first, and the isolation guarantee is retrofitted rather than designed.

### Option C - one programme, two phases, tenant-ready from the first commit (recommended)

Phase A builds MiniShop to the Rafid standard **and** puts the tenancy primitives in place from the start: a `TenantId` on every table, row-level security, host-based tenant resolution, and a minimal platform console. The platform launches with one real store - the pilot - while Phase B adds self-service signup, the per-order fee, the wallet, the affiliate and the marketing surface that turns one store into many.

- Cost: about 8 working days more than Option B's Phase A, and none of Option B's 15-20 days of rework.
- Why it is the right shape: the tenancy plumbing is cheap when it is designed in and expensive when it is retrofitted; the commercial model in the post needs many merchants eventually, so the schema should assume many from the first migration; and the pilot store gives a real merchant on the platform long before the marketing machinery exists.
- What it costs in calendar terms: the first sellable artifact (a hardened, real, single store on Rafid infrastructure) arrives at about day 40 instead of day 65 in Option A.

### Option D - never: sell single-tenant deployments

Keep MiniShop single-tenant and sell a deployment per client as a project.

- Cost: no product revenue, a deployment and support burden per client, and no use of the commercial model in the post.
- Worth naming because it is the only option that produces cash from MiniShop without building a platform. If Ahmed wants revenue from it in weeks rather than months, this is the honest route, and it does not conflict with Phase A - Phase A is a prerequisite for it too.

**Decided: C (D1).** It is the only option that reaches a sellable product early without paying for the same work twice. The estimate that follows from it is 170 working days, of which Phase A is 78.5.

## 7. Scope

### Phase A - Rafid standard, tenant-ready, API spine and Angular foundation (sprints 1-11, 78.5 working days)

- .NET 10, PostgreSQL on Neon, EF Core migrations, a real test suite, CI on every push.
- Clean Architecture kept and tightened: Domain / Application / Infrastructure / Web, no EF in controllers, no business rules in views.
- Tenancy primitives: `TenantId` everywhere, RLS with a non-bypassing application role, host resolution, isolation tests.
- Platform console (minimum): create a store, suspend it, see its orders and usage.
- Rafid design system applied to every screen: tokens, fonts, components, RTL, accessibility.
- The existing feature set preserved and completed where it is thin: real categories, product images, pagination, password reset, email.
- A pilot store live on production infrastructure.

### Phase B - the platform (sprints 12-23, 91.5 working days)

- Self-service signup, store provisioning and an onboarding wizard that ends with a published store.
- The per-order fee, wallet, top-ups, invoices, the flat plan for large merchants, and the affiliate programme.
- Online payments through an Egyptian gateway, with COD reconciliation.
- Orders and fulfilment at platform scale: returns, refunds, packing slips, invoices.
- Storefront experience: search, SEO, reviews, addresses.
- Operations: rate limits, audit, backups with a tested restore, data export, observability, a load test.

### Out of scope for this programme

- Rafid ERP integration (orders to invoices and stock). Written as epic E19, excluded from the estimate.
- PWA and native shell. Epic E20, excluded.
- Merchant custom domains in v1 (subdomain only; custom domain is the first post-launch item).
- Marketplace behaviour (many sellers inside one store), digital products, shopper subscriptions, multi-currency.
- A page builder or theme marketplace. Merchants choose a layout and colours, not a page structure.
- Courier integrations. Manual fulfilment with a tracking number field.

## 8. The commercial model, adopted

Ahmed settled this on 19 December at 01:33: "تمام نخلص الخيارين متاحين" - both options available. So the model is **two shapes, both on sale at launch**, not one now and one later:

| Shape | Plan | Monthly | Per delivered order | Who it is for |
| --- | --- | --- | --- | --- |
| Subscription (lead) | Start | 599 EGP | 0 | The merchant who wants a fixed cost and a predictable bill |
| Subscription (lead) | Growth | 1,199 EGP | 0 | The merchant past a few hundred orders a month who wants more staff and features |
| Subscription (lead) | Pro | 1,999 EGP | 0 | The established merchant; custom domain and the ERP link when it exists |
| Per order (alternative) | Free store | 0 EGP | 2 EGP | The merchant who will not commit before he sells - the post's plan, unchanged |
| Per order (alternative) | Large flat | about 4,900 EGP (the post's ~$100; confirm the rate at build time) | 0 | The merchant above roughly 2,450 orders a month, where the post's flat plan beats 2 EGP an order |
| Affiliate | - | - | 20% of the top-ups of merchants the affiliate brought | Marketers and agencies |

The prices above are **approved, inside the band the competitors publish** (Markatty 500, Shanata 550, Vondera 799, Tijarte up to 1,600, HalaOrders ~500 on an annual plan), and they live in configuration so they change without a code change. The numbers were approved on 19 Dec 2026: decision 2 in [07-DECISIONS.md](07-DECISIONS.md).

Three mechanics follow from selling both shapes:

1. **One billing engine, two shapes.** A plan carries a monthly price, a per-order fee, or both; the ledger does not care which. A merchant switching from per-order to subscription mid-month is a plan change with a proration, not a migration - and it is one story, not two products.
2. **The console and the pricing page tell the merchant which shape is cheaper for his own volume.** At 2 EGP an order against 599 EGP a month, the break-even is about 300 orders: below it per-order wins, above it the subscription does. Showing that arithmetic with the merchant's real order count is the cheapest sales tool in the product, and it costs one day to build. HalaOrders already runs a slider calculator for the same reason; matching it is table stakes, and doing it with the merchant's own numbers rather than a slider is the step further.
3. **No merchant is locked into a shape.** Downgrade at period end, upgrade immediately, switch shape at any time; the fee ledger keeps the history either way.

### 8.1 Why the wallet exists

The platform never receives the shopper's money under cash on delivery, which is most of the Egyptian market. So the fee cannot be taken at checkout. The merchant tops up a balance; each delivered order debits 2 EGP from it; the affiliate's 20% is calculated on the top-up, not on the fee. When the balance goes negative past a grace threshold (proposal: -200 EGP or 7 days, whichever comes first) the storefront stays readable but checkout is disabled until the merchant tops up. Every merchant sees the balance, the fee lines and the invoices in the console.

### 8.2 What the model costs to serve

At 2 EGP an order the platform cannot absorb third-party costs. Concretely:

- Payment gateway fees are **not** absorbed: they belong to the merchant, deducted from that merchant's settlement, and shown as a separate line.
- Email, media and database must stay inside free tiers until volume justifies otherwise.
- No human touch per merchant: onboarding, plan changes, invoices and dunning are all software.

## 9. Suggestions (my additions, on top of the post, not instead of it)

The post leaves real questions open. These are the answers I would put in the plan; each is a decision Ahmed can strike out.

| # | Gap in the post | Suggestion | Why |
| --- | --- | --- | --- |
| 1 | Who pays the payment gateway fee at 2 EGP an order | The merchant does. The platform fee and the gateway fee are separate lines; the gateway fee is deducted from the merchant's settlement and shown in the console. | At typical Egyptian card rates a gateway fee on a 300 EGP order exceeds the platform's 2 EGP several times over. Absorbing it would make online payment loss-making on every order. Exact rates to be confirmed with Paymob/Fawry at build time. |
| 2 | What stops a merchant taking orders off-platform after the first one | Nothing can, and policing it would cost more than it saves. Compete with value instead: order history, COD reconciliation, verified reviews, coupons, and a store the shopper trusts. Measure it (repeat-order rate) rather than police it. | Every per-order platform in this market faces it; the ones that survive win on retention features, not enforcement. |
| 3 | Returns, refunds and chargebacks | The fee is charged on **delivered** orders only, and a return reverses it with a credit note. Chargebacks on online payments sit against the merchant's settlement, not the platform's. | Charging on placed orders means charging for orders that never happen, which is the fastest way to lose a merchant. |
| 4 | Fraud and bad merchants | No KYC at signup (it would kill self-service); KYC at the first payout or top-up; rate limits on signup and checkout; a blocked-product list (pharmaceuticals, weapons, counterfeit); suspension from the console with a reason. | Cheap to run, and it puts the friction where money moves rather than at the door. |
| 5 | How a merchant is onboarded without a human | A wizard: store name, logo, first category, first product, shipping zone, publish. Seed a sample catalog the merchant can edit or delete, and a read-only demo store to explore before signing up. | A free product cannot afford a call per merchant. The wizard is the sales team. |
| 6 | The flat plan's threshold | Make the switch explicit: the console tells a merchant when the flat plan would be cheaper ("above 2,450 orders a month"), and offers it. | At 2 EGP an order, the post's $100 plan only wins for a merchant above ~2,450 orders a month. Below that, selling them the flat plan is selling them a worse deal, and they will notice. |
| 7 | Cash-on-delivery reconciliation | Marking an order delivered is what accrues the fee, so orders auto-close as delivered 14 days after shipping if the merchant never marks them. A courier-statement import comes later. | Otherwise a merchant who never marks anything delivered never pays, and the platform cannot tell the difference between that and an honest backlog. |
| 8 | Prepaid bundles | Optional: 1,000 orders prepaid at 1.5 EGP each. Same model, cash upfront, and a reason for a merchant to top up early. | Improves cash flow without changing the price per order for anyone who does not want it. |
| 9 | What a shopper sees when a store is suspended for non-payment | The storefront stays up and readable with checkout disabled and a neutral message; the merchant sees the reason and the amount in the console. | Taking a merchant's shop offline over 200 EGP destroys the trust the platform is selling. |
| 10 | Free-tier reality | The free Render instance sleeps, and the first paying merchant will feel a 30-60 second cold start. Propose Render Starter (~$7/month) once there is one paying merchant, and say so to Ahmed before spending. | A storefront that takes a minute to wake is a storefront a shopper leaves. This is the one place the free-only rule will bite. |

## 10. Relationship with Rafid ERP (the overlap question, answered)

Rafid ERP already has sales invoices, stock and a counter/POS module, so a storefront overlaps with it at the edges: both record a sale, both hold a price and a quantity.

**Answer: a separate product, sold alone and as a bundle, with a one-way integration later. Not a front end for Rafid ERP, and not inside it.**

1. **Different buyer.** Rafid ERP is sold to a company that keeps books. A storefront is sold to a merchant who sells on Instagram and has no books. Putting the storefront behind an ERP price and an ERP setup loses the merchant who only wants a shop.
2. **Different inventory truth.** ERP stock is internal, costed, multi-warehouse and valued. A storefront shows "3 left" of a sellable item. Making one the other either exposes cost data or corrupts valuation.
3. **Different pace.** A storefront iterates weekly on conversion and checkout; an ERP iterates on accounting correctness. One codebase would slow both.
4. **The bundle still works.** A merchant who outgrows the storefront and needs books is the natural upgrade into Rafid ERP - the same strategy already chosen for HR plus ERP.

What this plan does to keep that integration cheap later, without building it now: stable public order numbers, stable SKUs, a per-store link code, and an order model that records money in a shape an invoice can be produced from (subtotal, discount, shipping, COD fee, tax placeholder, currency). No ERP code, no shared database, no ERP schema in v1.

The integration itself is epic E19, written in the backlog, 20 working days, and excluded from the 170.

## 11. Functional requirements by module

Stated here as requirements; the stories and acceptance criteria are in [04-BACKLOG.md](04-BACKLOG.md).

| Module | Requirement |
| --- | --- |
| Tenancy | Every record belongs to exactly one store. No request can read or write another store's data, including by guessing an id. A store is reachable at its own host name. |
| Platform console | Create, suspend, restore and inspect stores; assign plans; see orders, fees, wallets, usage and audit. Platform staff authenticate separately from merchants. |
| Onboarding | Public signup, email verification, store naming, a wizard that ends with a published store and one product. |
| Storefront | Per-store branding (logo, accent colour, layout choice), Arabic and English with RTL, search, categories, product pages, cart, checkout, order tracking. |
| Catalog | Products with categories, up to 3 variants, images, stock, CSV import and export, bulk price and stock edits. |
| Orders | Capture, pipeline, shopper cancellation while unfulfilled, returns and refunds recorded, packing slip and invoice PDF, COD reconciliation. |
| Shipping | Per-store zones and governorate mapping, fees, free-delivery thresholds, delivery windows, COD fee and ceiling. |
| Billing | Free store, per-order fee, flat plan, wallet and top-ups, invoices, dunning and restriction, credit notes, affiliate accrual and payout. |
| Payments | Egyptian gateway in test mode first, signed webhooks, idempotent order creation, refunds, merchant settlement view. |
| Customers | Accounts per store, address book, wishlist, verified reviews, password reset. |
| Notifications | Transactional email for signup, order lifecycle, billing and password reset, in the recipient's language. |
| Operations | Rate limiting, audit trail, backups with a tested restore, data export and deletion, health checks, structured logs, a load test. |

## 12. Non-functional requirements

| Area | Requirement |
| --- | --- |
| Isolation | RLS on every tenant table, enforced by the database, with an application role that cannot bypass it. A build fails when a new tenant table has no policy. |
| Performance | Storefront p95 under 500 ms server time for a 500-product catalog; checkout under 800 ms; no page over 200 queries. |
| Availability | Best effort on free infrastructure, with a documented cold start and a health endpoint. |
| Security | Modern password KDF; antiforgery on every write; rate limits on signup, login and checkout; signed, idempotent payment webhooks; uploads validated by type and size and served so they cannot execute. |
| Privacy | Per-store data export and deletion; shopper data export and deletion on request; documented retention; no shopper data crossing stores. |
| Localization | Full Arabic and English, RTL, per-store default language, every string in resources. |
| Accessibility | WCAG 2.1 AA on checkout and console forms; keyboard reachable; reduced motion respected. |
| Observability | Structured logs carrying the store id, health endpoint, one dashboard for orders, fees and wallet balances. |
| Data | Daily encrypted backup with a tested restore; a Neon branch before each deploy as the free-tier substitute for a snapshot. |

## 13. Constraints

1. Free infrastructure only until Ahmed says otherwise.
2. No CDN: JS, CSS, fonts and icons self-hosted, with a test that blocks external references from returning.
3. Clean Architecture, the same four projects and the same naming as Rafid HR and Rafid ERP.
4. Stories with acceptance criteria and test cases before implementation, after a gap check against the code.
5. A pull request per change for Ahmed to review and merge. Never a push to main.
6. Real-product wording, never demo wording, wherever a merchant or shopper can see it.
7. Documents live in the repo and stay in step with the sprints.
8. Nothing is built until Ahmed approves this pack.

## 14. Assumptions and dependencies

| # | Assumption | Owner | If it fails |
| --- | --- | --- | --- |
| 1 | A Paymob or Fawry merchant account can be opened for the platform | Ahmed | online payment stays in test mode; COD-only launch, survivable in Egypt |
| 2 | rafidhq.com gets registered, so stores live at `<store>.rafidhq.com` and email sends from the domain | Ahmed buys it himself | stores on a temporary host; email on a free provider with daily limits |
| 3 | A Cloudflare R2 (or equivalent) account for product images | Ahmed | images on local disk, lost on every redeploy - not acceptable for paying merchants |
| 4 | Free Render is acceptable for the first merchants | Ahmed | Render Starter, about $7/month |
| 5 | Neon free tier holds the data | - | paid Neon, about $19/month |
| 6 | Merchants accept a wallet top-up model | market | monthly invoice with card payment instead |

## 15. Risks

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Cross-tenant leak | low if RLS lands first, catastrophic if not | trust, legal | tenancy in sprints 2-3, proven by tests before any merchant feature |
| Fee leakage through COD | high | revenue | wallet, auto-close on delivery, monthly reconciliation, restriction on negative balance |
| Free-tier limits hit by product images | medium | storefront breaks | object storage from sprint 7, resize on upload, per-store quota |
| Support load from a half-built product | medium | Ahmed's time | wizard, seeded defaults, in-console guidance on every setting |
| Scope creep into a page builder or a marketplace | high | months | named as out of scope in section 7 |
| The Rafid projects slow down | high | his stated priority | capacity planned explicitly, 06-ESTIMATION section 6 |
| Gateway approval takes weeks | medium | online payment delayed | billing and COD ship without it; sprint 11 precedes 13 |

## 16. Effect on Rafid HR and Rafid ERP

Ahmed asked on 15 December what this does to the two open projects. Costed in [06-ESTIMATION.md](06-ESTIMATION.md) section 6:

- Phase A is 78.5 working days and Phase B another 91.5, of one builder. That capacity has to come from somewhere.
- The orchestrator already runs parallel builders, so the realistic model is one builder on MiniShop while HR and ERP keep their lanes. Sprints 1-3 are a hard chain; from sprint 5 the storefront, catalog and billing streams can run in parallel.
- Calendar cost to Rafid: roughly 3-4 weeks of slower ERP progress if one existing builder moves; close to zero if a fourth builder is added.

## 17. Open decisions

Fifteen decisions, taken on 19 December 2026, each recorded with the alternative that was rejected and why: [07-DECISIONS.md](07-DECISIONS.md). Nothing in this document is open.

## 18. Glossary

- **Tenant / store** - one merchant's shop. "Store" is the merchant-facing word.
- **Platform console** - the operator area, Rafid's `/Platform` equivalent.
- **Fee ledger** - the append-only record of per-order fees owed by a merchant.
- **Wallet** - the merchant's prepaid balance that the fee ledger debits.
- **RLS** - PostgreSQL row-level security; the database refuses another tenant's rows.
- **Storefront** - the shopper-facing shop at `<store>.<domain>`.
- **Flat plan** - the post's ~$100/month plan with no per-order fee.

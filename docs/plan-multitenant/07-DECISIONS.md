# Decisions

Fifteen decisions: fourteen approved by Ahmed on 19 December 2026 at 02:08 with a single "موافق" to the set, and the fifteenth at 02:12 (four streams). Each is recorded as taken, with the alternative that was rejected and why, because the reasoning is what makes this document useful in three months.

Nothing here is a proposal. If a decision is reopened, the date and the reason go under the same heading.

| # | Decision | Date |
| --- | --- | --- |
| D1 | One programme, two phases, tenant-ready from the first migration | 19 Dec 2026 |
| D2 | Both commercial shapes at launch, at the prices below | 19 Dec 2026 (shape at 01:33, numbers at 02:08) |
| D3 | Paymob first, and the merchant bears the gateway fee | 19 Dec 2026 |
| D4 | Free infrastructure until the first paying merchant | 19 Dec 2026 |
| D5 | Product images on Cloudflare R2 | 19 Dec 2026 |
| D6 | Sold as Rafid Shop, stores at `<slug>.rafidhq.com` | 19 Dec 2026 |
| D7 | .NET 10 | 19 Dec 2026 |
| D8 | Full scope: 170 working days | 19 Dec 2026 |
| D9 | Rafid ERP link after v1 | 19 Dec 2026 |
| D10 | Affiliate: 20% for 12 months, capped | 19 Dec 2026 |
| D11 | The old public demo stays until the pilot is verified | 19 Dec 2026 |
| D12 | Storefront is server-rendered; the console is a plain SPA | 19 Dec 2026 |
| D13 | JWT access token plus a rotating refresh cookie | 19 Dec 2026 |
| D14 | The split ships as planned: API spine first, then both apps | 19 Dec 2026 |
| D15 | Four parallel streams, targeting about 60 working days | 19 Dec 2026 (02:12) |

---

## D1 - One programme, two phases, tenant-ready from the first migration

**Decided:** Phase A builds MiniShop to the Rafid standard and puts the tenancy primitives in from the first migration, launching with one pilot store. Phase B opens self-service signup, the per-order fee, the wallet and the affiliate. Phase A is 78.5 working days, Phase B 91.5, 170 in total.

**Rejected:**
- *Multi-tenant first, everything else after* - about 25 more days before anything a merchant can use exists, and every screen rewritten before it is designed.
- *Single-tenant now, multi-tenant later* - 15-20 days of pure rework under live data.
- *Never: a deployment per client* - no product revenue and a support burden per client, and the post's model becomes unusable.

**Why the chosen one:** the tenancy plumbing costs about 8 days designed in and 15-20 retrofitted, and the commercial model needs many merchants eventually.

## D2 - Both commercial shapes at launch

**Decided:** two shapes on sale from day one, prices in EGP, all in configuration.

| Plan | Monthly | Per delivered order |
| --- | --- | --- |
| Start | 599 EGP | 0 |
| Growth | 1,199 EGP | 0 |
| Pro | 1,999 EGP | 0 |
| Free store | 0 | 2 EGP |
| Large flat | about 4,900 EGP (the post's ~$100) | 0 |
| Affiliate | - | 20% of the referred merchant's top-ups (see D10) |

**Rejected:**
- *Per-order only, exactly as the post* - cheapest below about 300 orders a month, dearer than Shanata or Markatty above it, so the merchant is lost exactly when he grows.
- *Subscription only* - contradicts "التزم بالموجود بالبوست" and abandons the zero-risk entry that makes the model convert.
- *Different numbers* (490/990/1,690 or 799/1,499/2,499) - the first leaves revenue on the table, the second loses the price-sensitive merchant the post was written for.

**Why these numbers:** the Egyptian entry band is 500-799 EGP (Markatty 500, Shanata 550, Vondera 799, Tijarte up to 1,600), and 599 sits inside it. The per-order plan stays at the post's 2 EGP, and the break-even between the two shapes is about 300 orders a month, which the product shows each merchant.

**Consequence:** one billing engine that carries a monthly price, a per-order fee or both, and a plan-change story with proration. Not two products.

## D3 - Paymob first, and the merchant bears the gateway fee

**Decided:** Paymob first (cards, Fawry, Vodafone Cash, valU). The gateway fee is a separate line, deducted from the merchant's settlement. The platform fee stays at 2 EGP.

**Rejected:** Fawry first (narrower card coverage); the platform absorbing the gateway fee (on a 300 EGP order that fee is several times the 2 EGP platform fee, so every online order would lose money).

**Consequence:** the console must explain two fees clearly, and the settlement view (MS-1204) is where that happens.

## D4 - Free infrastructure until the first paying merchant

**Decided:** stay on free tiers through build and pilot. When the first merchant pays, move the API and the SSR service to Render Starter (about $7/month each) and tell Ahmed before spending.

**Rejected:** staying free to ten paying merchants (a paying merchant meets a storefront that takes a minute to wake); upgrading at launch (spending before revenue).

**Why:** the free tier is fine for building and for a pilot; a paying merchant deserves a storefront that does not sleep. This is the one place the free-only rule is expected to break, and it breaks deliberately.

## D5 - Product images on Cloudflare R2

**Decided:** R2 free tier (10 GB, no egress fee), images re-encoded on upload, per-tenant quota.

**Rejected:** local disk (lost on every redeploy - a merchant's catalog images disappear); images in PostgreSQL (bloats the 1 GB free database).

**Consequence:** an R2 account is a hard dependency for the pilot, not a nice-to-have.

## D6 - Sold as Rafid Shop

**Decided:** the product is sold as **Rafid Shop / رافد شوب**, stores live at `<slug>.rafidhq.com`, the "Powered by" line on storefronts is removable on the top plan. Code and repository keep the MiniShop name.

**Rejected:** keeping MiniShop as the product name (a fourth brand to market, no umbrella benefit); a separate brand and domain (against the umbrella strategy already set for HR and ERP).

**Open dependency:** rafidhq.com is still unregistered and Ahmed buys it himself.

## D7 - .NET 10

**Decided:** upgrade in sprint 1.

**Rejected:** staying on .NET 8 (out of support, a third mental model for a builder moving between the three products, a divergence that grows monthly).

## D8 - Full scope, 170 working days

**Decided:** the full scope as estimated.

**Rejected:** a 153-day cut (no CSV import or bulk edit, no storefront extras, no affiliate, no returns, one layout instead of three). Recorded because it is the fallback if the timeline ever has to move: it removes things a real merchant notices in the first week, and it is the floor - below it the cuts reach tenancy, billing or payments.

## D9 - The Rafid ERP link ships after v1

**Decided:** E19, 20 working days, the first post-launch epic.

**Rejected:** before launch (moves launch 20 days later for a feature that needs orders to exist first); never as a product feature (gives up the one advantage no competitor can answer).

## D10 - Affiliate: 20% for 12 months, capped

**Decided:** 20% of the referred merchant's top-ups for the first 12 months, capped at 5,000 EGP per merchant.

**Rejected:** 20% forever (a partner earns indefinitely on one referral, and the cost compounds with success).

## D11 - The old public demo stays until the pilot is verified

**Decided:** `minishop-pupz.onrender.com` keeps running until the pilot store is verified, then redirects.

**Rejected:** taking it down at the first deploy (breaks the portfolio link and the demo accounts already handed to clients).

## D12 - The storefront is server-rendered

**Decided:** Angular SSR for the storefront: prerender the static routes, server-render product, category, search and cart, hydrate on the client, cache rendered HTML for 60 seconds. The console and the platform stay plain SPAs.

**Rejected:** prerender for crawlers only (a hidden fork in behaviour, and link previews still get nothing); client-side only (product pages invisible to crawlers, and the SEO work becomes pointless); keeping the storefront in Razor (contradicts the instruction and leaves two front-end technologies).

**Consequence:** a second free Render service that sleeps, which is why D4 matters more with SSR than without.

## D13 - JWT access token plus a rotating refresh cookie

**Decided:** a 15-minute JWT held in memory, a rotating refresh token in an HttpOnly, Secure, SameSite=Lax cookie scoped to the API host, a session row per device, zero-window revocation on sign-out or password change, a CSRF token on refresh.

**Rejected:** server cookie plus antiforgery on every write (blocks every future client); token in localStorage (any XSS steals a long-lived credential from a console holding payout data).

**Why:** it is the shape Rafid's own API epic chose, it survives the PWA and native clients without a rewrite, and the refresh token stays out of JavaScript's reach.

## D14 - The split ships as planned

**Decided:** API spine in Phase A, then the Angular console and storefront, both before a merchant is onboarded.

**Rejected:** backend and API first with the Razor storefront kept alive (the same 55 days moved later, plus two front ends to maintain for months, and the pilot cannot take real merchants until the Angular storefront exists); Angular console first with a client-rendered storefront (about 145 days but no SEO at launch, which delays the shop window).

## D15 - Four parallel streams, about 60 working days

**Decided:** the work runs in four parallel streams under an orchestrator, with the commerce backend split into a catalog stream (C1) and an orders/shipping/customers stream (C2). Target: about 60 working days of calendar.

**What it costs:** splitting one 54.5-day stream in two adds **6 working days** of real work - the seam contract, two migration lanes in one queue, seam integration tests, two test suites, and the extra review across the programme. So the effort is **176 working days**, not 170, and the 60-day calendar is computed from 176. It holds only if the console work starts at day 22; if it slips to day 30, the calendar drifts to about 66.

**The seam, stated:** C2 reads catalog data only through `IProductSnapshotReader` and writes stock only through `IStockWriter`; C1 never reads order tables. Neither touches `Domain/**`, `Api/Contracts/**`, `AppDbContext` registrations or the migration queue.

**Rejected:**
- *Three streams* (commerce kept whole) - about 68-72 days, and the merged stream is the critical path at 48.5 days from day 16.
- *Two streams* - about 95-100 days.
- *Four streams without the split cost counted* - a 60-day promise that would arrive at about 64 and be explained as slippage. The 6 days are counted here so the number is real.

**Fallback:** if a builder is lost, the model reverts to three streams (C1 and C2 merged) at about 68-72 days, and then to two. The stream table and both fallbacks are in [10-PARALLEL-EXECUTION.md](10-PARALLEL-EXECUTION.md).

---

## What is not decided, and does not need to be now

- The exact Render Starter plan once D4 triggers - a purchase decision for Ahmed at that moment, with the price in front of him.
- Whether the ERP link (D9) starts immediately after launch or after a stabilisation period - a scheduling decision at the time.
- The storefront's final visual treatment inside the neutral shell - a design decision taken in MS-1808, with the layout variants as the starting point.

Nothing else is open. The plan is consistent across the BRD, the HLD, the backlog, the sprint plan and the estimation as of this date.

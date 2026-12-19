# Decisions needed

Rule Ahmed set tonight: no bare question - every decision carries a recommendation, the reason, and what it costs if he picks another way. Answer with digits, e.g. "1، 2، 1، 3".

---

### 1. How multi-tenancy is sequenced

| Option | What it means | Cost |
| --- | --- | --- |
| **1 (recommended)** | One programme, two phases: harden to the Rafid standard **and** put tenancy in from the first migration, launch with one pilot store, then open signup and billing | 170 working days to launchable; a real store live at day 78.5 |
| 2 | Multi-tenant first, everything else after | about 25 more days before anything a merchant can use exists; every screen rewritten before it is designed |
| 3 | Ship single-tenant now, multi-tenant later | 15-20 days of pure rework on top of the same feature work, done later under live data |
| 4 | Never: sell a deployment per client | no product revenue, a deployment and support burden per client, and the post's model is unusable |

**Why 1:** the tenancy plumbing costs about 8 days when designed in and 15-20 when retrofitted, and the commercial model needs many merchants eventually. Option 4 is the only one that makes cash in weeks; it is not wrong, it is a different business.

---

### 2. The numbers on the plans (the shape is settled: both at launch)

| Option | Plans | Why |
| --- | --- | --- |
| **1 (recommended)** | Start 599 / Growth 1,199 / Pro 1,999 EGP a month; free store at 2 EGP per delivered order; large flat at about 4,900 EGP (the post's $100); affiliate 20% of top-ups | 599 sits between Markatty (500) and Vondera (799) and undercuts both on features per pound; 2 EGP is the post's number; the break-even between the two shapes is ~300 orders a month, which is where the market's own tiers sit |
| 2 | Start 490 / Growth 990 / Pro 1,690 | cheapest in the market, less revenue per merchant, harder to raise later |
| 3 | Start 799 / Growth 1,499 / Pro 2,499 | matches Vondera at the top of the band, loses the price-sensitive merchant the post's model was written for |

**Why 1:** the band is 500-799 at entry, and the per-order plan has to stay at the post's 2 EGP or it stops being the post's model. Whatever is chosen lives in configuration, so changing it later is an edit, not a release. What I would not change: keeping the per-order plan at 2 EGP, because that is the number Ahmed read and asked to follow.

### 3. The payment gateway, and who pays its fee

| Option | What it means | Cost |
| --- | --- | --- |
| **1 (recommended)** | Paymob first (cards, Fawry, Vodafone Cash, valU), the merchant bears the gateway fee as a separate line, platform fee stays 2 EGP | needs a merchant account and approval; the merchant sees two fees, so the console must explain both |
| 2 | Fawry first | narrower card coverage, stronger wallet reach; same approval work |
| 3 | The platform absorbs the gateway fee | on a 300 EGP order the gateway fee is several times the 2 EGP platform fee; every online order loses money |

**Why 1:** at 2 EGP an order the platform cannot absorb a percentage fee. The gateway's current published rates need confirming at build time; the decision here is who bears it, and it has to be the merchant.

---

### 4. Infrastructure: stay free, or pay for Render

| Option | What it means | Cost |
| --- | --- | --- |
| **1 (recommended)** | Stay on free until the first paying merchant, then Render Starter (~$7/month), and tell Ahmed before spending | a 30-60 second cold start in front of early visitors |
| 2 | Stay free until 10 paying merchants | a paying merchant meets a storefront that takes a minute to wake |
| 3 | Upgrade at launch | about $7/month from day one, before any revenue |

**Why 1:** the free tier is fine for building and for the pilot; the first merchant who pays deserves a storefront that does not sleep. It breaks the free-only rule by $7, which is why it is a question rather than a decision.

---

### 5. Where product images live

| Option | What it means | Cost |
| --- | --- | --- |
| **1 (recommended)** | Cloudflare R2 free tier (10 GB, no egress fee), images re-encoded on upload | needs an account; images leave the database |
| 2 | Local disk on Render | **lost on every redeploy** - a merchant's catalog images disappear. Not viable |
| 3 | Images in PostgreSQL | bloats the 1 GB free database and slows every query |

**Why 1:** it is the only free option that survives a restart.

---

### 6. What the product is called, and where stores live

| Option | What it means | Cost |
| --- | --- | --- |
| **1 (recommended)** | Sell it as **Rafid Shop / رافد شوب**, stores at `<slug>.rafidhq.com`, "Powered by Rafid" line on storefronts (removable on the top plan) | the merchant's shop carries a Rafid line until he pays for the top plan |
| 2 | Keep the MiniShop name as the product name | a fourth brand to market, and no umbrella benefit |
| 3 | Separate brand, separate domain | a new domain and a new identity, against the umbrella strategy already set for HR and ERP |

**Why 1:** the umbrella is already chosen and paid for conceptually; a storefront under it inherits trust and SEO. Naming is Ahmed's call - this is a proposal, and the code keeps the MiniShop name either way.

---

### 7. .NET 10

| Option | What it means | Cost |
| --- | --- | --- |
| **1 (recommended)** | Upgrade to .NET 10 in sprint 1 | 2 working days |
| 2 | Stay on .NET 8 | .NET 8 is out of support; a third mental model for a builder moving between the three products; a divergence that grows every month |

**Why 1:** the two Rafid products already run on 10.

---

### 8. Scope if the timeline matters

| Option | What it means | Cost |
| --- | --- | --- |
| **1 (recommended)** | Full scope: 170 working days | the longest path to launch, the strongest product |
| 2 | Cut to 153 days: no CSV import or bulk edit, no storefront extras (reviews, search UI, SEO), no affiliate, no returns module, one storefront layout instead of three | a merchant with 300 products types them in; no reviews; no affiliate at launch; returns by phone |

**Why 1:** the cuts in option 2 remove the things a real merchant notices in the first week. If launch timing matters more than polish, option 2 is defensible - but I would not go below 153.

---

### 9. When the Rafid ERP link ships

| Option | What it means | Cost |
| --- | --- | --- |
| **1 (recommended)** | After v1, as the first post-launch epic (20 working days) | the main advantage is not in the launch product; the pitch leans on it anyway |
| 2 | Before launch | launch moves 20 days later; the storefront ships later than it needs to |
| 3 | Never as a product feature, only as a manual export | gives up the one advantage no competitor can answer |

**Why 1:** the storefront has to exist and take orders before an order can become an invoice.

---

### 10. Affiliate terms

| Option | What it means | Cost |
| --- | --- | --- |
| **1 (recommended)** | 20% of the referred merchant's top-ups for the first 12 months, capped at 5,000 EGP per merchant | slightly less attractive than "20% forever" |
| 2 | 20% forever, as the post says | a partner earns on one referral indefinitely; the cost compounds with success |

**Why 1:** it keeps the post's headline number and caps the tail. If Ahmed prefers the post exactly, option 2 is his call and the difference is a configuration value, not a rebuild.

---

### 11. The old public demo

| Option | What it means | Cost |
| --- | --- | --- |
| **1 (recommended)** | Keep `minishop-pupz.onrender.com` running until the pilot store is verified, then redirect it | two things to keep alive for a few weeks |
| 2 | Take it down at the first deploy | portfolio link breaks; clients who were given the demo account lose it |

**Why 1:** the demo is on his portfolio and in his freelance profiles.


---

### 12. Storefront rendering

| Option | What it means | Cost |
| --- | --- | --- |
| **1 (recommended)** | Angular SSR for the storefront: prerender the static routes, server-render product, category, search and cart, hydrate on the client | 6 working days (MS-1704) plus a Node service on the free tier that sleeps |
| 2 | Prerender for crawlers only, client-side for people | 2 days; a hidden fork in behaviour, and link previews and social scrapers still get nothing |
| 3 | Client-side only | 0 days; product pages are invisible to crawlers, and the SEO work becomes pointless |
| 4 | Keep the storefront in Razor, Angular only for the console | 0 extra days, but contradicts the instruction and leaves two front-end technologies |

**Why 1:** for a new shop, organic search is one of the few acquisition channels that costs no money, and a client-rendered shop has nothing for a crawler to read. The console does not have this problem and stays a plain SPA.

---

### 13. How authentication works across the split

| Option | What it means | Cost |
| --- | --- | --- |
| **1 (recommended)** | 15-minute JWT in memory plus a rotating refresh token in an HttpOnly cookie, a session row per device, zero-window revocation, CSRF token on refresh | 4 days, inside MS-1701; the same shape Rafid's API epic already chose |
| 2 | Server cookie plus antiforgery header on every write | 2 days now; every future client needs the auth rewritten |
| 3 | Token in localStorage | 2 days; any XSS steals a long-lived credential from a console that holds payout data |

**Why 1:** it is the only option that survives the PWA and native clients later without a rewrite, and it keeps the refresh token out of JavaScript's reach.

---

### 14. Sequencing the split

| Option | What it means | Cost |
| --- | --- | --- |
| **1 (recommended)** | As planned: API spine in Phase A, Angular console and storefront after it, both shipped together | 170 days; nothing is built twice |
| 2 | Backend and API first, Angular later, keeping the Razor storefront alive in the meantime | 115 to a working API, then 55; two front ends to maintain for months, and the pilot cannot take real merchants until the Angular storefront exists, so the "early" milestone is not earlier for a merchant |
| 3 | Angular console first, storefront client-rendered later | about 145; no SEO at launch, which delays the shop window |

**Why 1:** option 2 moves the same 55 days later without making a merchant's experience earlier, and it costs a second front end in maintenance. Option 3 only works if you accept a storefront crawlers cannot read.

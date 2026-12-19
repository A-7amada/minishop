# MiniShop - planning pack

Status: **planning only**. Nothing here has been built, migrated or deployed. Ahmed's instruction, 19 December 2026, 01:25 EET: "متبداش فى اى حاجة خالص منها".

Owner: Ahmed Hamada. Prepared by Instinct, 19 December 2026.
Request history: raised 15 Dec 2026 20:38 ("ابقى فكرنى نعملة plan انه يكون multi tenant"), parked the same evening, unparked 19 Dec 2026 01:25 with two clarifications - "محتاجين ننفذه بنفس الأسلوب" (bring it to the Rafid standard, planned the Rafid way) and "والتزم بالموجود بالبوست مع اقتراحاتك" (follow the post's commercial model, with my suggestions on top) - a third at 01:28: "وراجع المنافسين وشوف لينا ميزة تنافسية" (review the competitors and find our advantage), a fourth at 01:33 settling both commercial shapes, and a fifth at 01:58: "هتبقى من الاول back.front ... الفرونت angular" (back and front separated from the start, the front end in Angular).

## The headline recommendation

**Bring MiniShop to the Rafid standard as a separated back end and an Angular front end, open it to many merchants as one programme in two phases, sell both commercial shapes from launch, and position it on the one advantage no Egyptian storefront platform can answer: orders that post straight into Rafid ERP as invoices, stock movements and cash entries.**

Three consequences of that sentence, each argued in its own document:

1. **Multi-tenancy is sequenced, not assumed.** Phase A hardens MiniShop to the Rafid standard and puts tenancy primitives in from the first migration; Phase B opens signup, the per-order fee, the wallet and the affiliate. Shipping single-tenant now and converting later costs 15-20 days of rework under live data. [BRD section 6](01-BRD.md).
2. **Both commercial shapes ship at launch** (Ahmed, 01:33): a subscription priced inside the market's EGP band as the lead plan, and the post's free store at 2 EGP per delivered order as the alternative for a merchant who will not commit. One billing engine, one plan-change story, and a comparison that tells each merchant which is cheaper at his own volume. [Competitors, section 3](09-COMPETITORS-AND-ADVANTAGE.md).
3. **The advantage is the ERP, not the storefront.** Zid, Salla, Shopify and ExpandCart win a feature fight; none of them owns an ERP. [Competitors, section 4](09-COMPETITORS-AND-ADVANTAGE.md).

## Size

**170 working days** of work across **23 sprints**, 18 epics, 87 features - **176 with the 6-day cost of splitting the backend into four parallel streams**, which delivers in about **58-60 working days of calendar** with four builders. Foundation and isolation proven at day 29; the API and token auth live at day 36; a server-rendered storefront at day 44; a real pilot store at day 78.5; a merchant who can sell and be billed at day 158; launchable at day 170. Fallbacks if a builder is lost: about 68-72 days with three streams, 95-100 with two. Full table: [06-ESTIMATION.md](06-ESTIMATION.md), model: [10-PARALLEL-EXECUTION.md](10-PARALLEL-EXECUTION.md).

## Files

| File | What it answers |
| --- | --- |
| [01-BRD.md](01-BRD.md) | Why, for whom, the commercial model, the multi-tenancy decision with its options and costs, scope, non-functional requirements, risks, effect on Rafid HR and ERP. |
| [02-HLD.md](02-HLD.md) | How: Rafid's architecture, the tenancy model, data model, key flows, security, deployment, and every difference from Rafid stated as a decision with its cost. |
| [03-GAP-ANALYSIS.md](03-GAP-ANALYSIS.md) | What the code already does, read from the repository at `fb10584`, so nothing built is redone. |
| [04-BACKLOG.md](04-BACKLOG.md) | 18 epics, 87 features, and every story with acceptance criteria and test cases. Two deferred epics written but not estimated. |
| [05-SPRINT-PLAN.md](05-SPRINT-PLAN.md) | The 23 sprints in dependency order, with milestones. |
| [06-ESTIMATION.md](06-ESTIMATION.md) | Per feature, per epic, per sprint, per milestone; uncertainty, release cuts, parallel execution, effect on Rafid. |
| [07-DECISIONS.md](07-DECISIONS.md) | The 15 decisions, taken 19 Dec 2026, each with the rejected alternative and the reason. |
| [08-DESIGN-IDENTITY.md](08-DESIGN-IDENTITY.md) | Rafid's identity where we work, a neutral shell where the merchant sells; tokens, components, RTL, accessibility. |
| [09-COMPETITORS-AND-ADVANTAGE.md](09-COMPETITORS-AND-ADVANTAGE.md) | 13 competitors with live pricing, what the table means, our three advantages, what we will not claim. |
| [10-PARALLEL-EXECUTION.md](10-PARALLEL-EXECUTION.md) | The four-stream model of record: dependency graph, stream ownership and the C1/C2 seam, the 6-day split cost, calendar at 4/3/2 builders, the day-16 and day-22 chain facts, integration points and collision rules. |

## The three things Ahmed should read first

1. [09-COMPETITORS-AND-ADVANTAGE.md](09-COMPETITORS-AND-ADVANTAGE.md) section 3-4 - the market split and the advantage.
2. [01-BRD.md](01-BRD.md) section 6 - the multi-tenancy decision.
3. [06-ESTIMATION.md](06-ESTIMATION.md) - the per-feature table and the day-158 milestone.

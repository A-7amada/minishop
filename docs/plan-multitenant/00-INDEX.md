# MiniShop - planning pack

Status: **planning only**. Nothing here has been built, migrated or deployed. Ahmed's instruction, 19 December 2026, 01:25 EET: "متبداش فى اى حاجة خالص منها".

Owner: Ahmed Hamada. Prepared by Instinct, 19 December 2026.
Request history: raised 15 Dec 2026 20:38 ("ابقى فكرنى نعملة plan انه يكون multi tenant"), parked the same evening, unparked 19 Dec 2026 01:25 with two clarifications - "محتاجين ننفذه بنفس الأسلوب" (bring it to the Rafid standard, planned the Rafid way) and "والتزم بالموجود بالبوست مع اقتراحاتك" (follow the post's commercial model, with my suggestions on top) - and a third at 01:28: "وراجع المنافسين وشوف لينا ميزة تنافسية" (review the competitors and find our advantage).

## The headline recommendation

**Bring MiniShop to the Rafid standard and open it to many merchants as one programme in two phases, on the post's commercial model exactly as written, and position it on the one advantage no Egyptian storefront platform can answer: orders that post straight into Rafid ERP as invoices, stock movements and cash entries.**

Three consequences of that sentence, each argued in its own document:

1. **Multi-tenancy is sequenced, not assumed.** Phase A hardens MiniShop to the Rafid standard and puts tenancy primitives in from the first migration; Phase B opens signup, the per-order fee, the wallet and the affiliate. Shipping single-tenant now and converting later costs 15-20 days of rework under live data. [BRD section 6](01-BRD.md).
2. **The post's model is kept as the headline and completed, not replaced.** Free store, 2 EGP per delivered order, a flat plan for large merchants, 20% affiliate on top-ups - plus a monthly plan at the market's actual price (500-800 EGP), because the Egyptian market sells subscriptions there and the post's ~$100 flat plan sits far above it. [Competitors, section 3](09-COMPETITORS-AND-ADVANTAGE.md).
3. **The advantage is the ERP, not the storefront.** Zid, Salla, Shopify and ExpandCart win a feature fight; none of them owns an ERP. [Competitors, section 4](09-COMPETITORS-AND-ADVANTAGE.md).

## Size

**132 working days** of one builder across **18 sprints**, 16 epics, 78 features. A real store live at day 43; self-service onboarding at day 50; a merchant who can be charged at day 99; launchable at day 132. With the orchestrator's parallel builders: roughly 78-85 calendar days with two, 60-65 with three. Full table: [06-ESTIMATION.md](06-ESTIMATION.md).

## Files

| File | What it answers |
| --- | --- |
| [01-BRD.md](01-BRD.md) | Why, for whom, the commercial model, the multi-tenancy decision with its options and costs, scope, non-functional requirements, risks, effect on Rafid HR and ERP. |
| [02-HLD.md](02-HLD.md) | How: Rafid's architecture, the tenancy model, data model, key flows, security, deployment, and every difference from Rafid stated as a decision with its cost. |
| [03-GAP-ANALYSIS.md](03-GAP-ANALYSIS.md) | What the code already does, read from the repository at `fb10584`, so nothing built is redone. |
| [04-BACKLOG.md](04-BACKLOG.md) | 16 epics, 78 features, and every story with acceptance criteria and test cases. Two deferred epics written but not estimated. |
| [05-SPRINT-PLAN.md](05-SPRINT-PLAN.md) | The 18 sprints in dependency order, with milestones. |
| [06-ESTIMATION.md](06-ESTIMATION.md) | Per feature, per epic, per sprint, per milestone; uncertainty, release cuts, parallel execution, effect on Rafid. |
| [07-DECISIONS-NEEDED.md](07-DECISIONS-NEEDED.md) | 11 numbered decisions, each with a recommendation and the cost of the alternative. Answerable with digits. |
| [08-DESIGN-IDENTITY.md](08-DESIGN-IDENTITY.md) | Rafid's identity where we work, a neutral shell where the merchant sells; tokens, components, RTL, accessibility. |
| [09-COMPETITORS-AND-ADVANTAGE.md](09-COMPETITORS-AND-ADVANTAGE.md) | 13 competitors with live pricing, what the table means, our three advantages, what we will not claim. |

## The three things Ahmed should read first

1. [09-COMPETITORS-AND-ADVANTAGE.md](09-COMPETITORS-AND-ADVANTAGE.md) section 3-4 - the market split and the advantage.
2. [01-BRD.md](01-BRD.md) section 6 - the multi-tenancy decision.
3. [06-ESTIMATION.md](06-ESTIMATION.md) - the per-feature table and the day-99 milestone.

# Design and identity - Rafid's system, a neutral storefront

## 1. The rule this document is built on

Rafid's identity is applied where the operator and the merchant work. It is **not** applied to the shopper's view, because a merchant's shop must look like the merchant's shop, not like ours. That single split decides everything below.

| Surface | Whose identity | Why |
| --- | --- | --- |
| Platform pages and the platform console | Rafid | It is our product, our sales page, our console |
| Merchant console (Angular) | Rafid | The merchant works inside our tool; consistency with Rafid HR and Rafid ERP is the point |
| Storefront (Angular, server-rendered) | The merchant's, on a neutral shell | A shopper must never think they are buying from Rafid, and two merchants must not look like the same shop |
| Transactional email | The merchant's name, our footer line | The email comes from the shop, not from the platform |

## 2. What the Rafid identity is (carried over, not reinvented)

- **Type:** IBM Plex Sans Arabic for Arabic, Inter for Latin, both self-hosted with their licences. No external font request, ever.
- **Colour:** the Nile palette. Rafid HR runs warmer with larger type; Rafid ERP cooler and denser. The platform and console here follow the cooler, denser register, because the console is an operations tool.
- **Mark:** the two tributaries meeting into one stream. The animated login - drops falling down the two branches, meeting, forming the mark, then water settling - is carried over as the login for the platform console. It respects `prefers-reduced-motion` and has a static fallback.
- **Lockups:** the product name carries the product, in the same way "Rafid HR" and "Rafid ERP" do. Proposed: **Rafid Shop / رافد شوب**, Latin "Rafid" untranslated in both languages, as decided for the other two.
- **Assets:** everything local under `wwwroot/assets`, with the existing rule that a build fails if an external reference appears.
- **Copy:** real-product wording. No "demo", no "starter", no "sample". The current demo banner, demo footer line and admin notice are removed in sprint 1.

## 3. Tokens

A single token layer (`tokens.css` + a C# `DesignTokens` map) consumed by both the console and the storefront shell:

| Group | Tokens |
| --- | --- |
| Colour | `--rf-ink`, `--rf-text`, `--rf-muted`, `--rf-line`, `--rf-surface`, `--rf-surface-alt`, `--rf-accent`, `--rf-accent-ink`, `--rf-danger`, `--rf-success`, `--rf-warning` |
| Type | `--rf-font-ar`, `--rf-font-en`, `--rf-size-1..7`, `--rf-leading-tight/normal/loose`, `--rf-weight-regular/medium/bold` |
| Space | `--rf-space-1..8` on a 4 px scale |
| Shape | `--rf-radius-sm/md/lg/pill` |
| Elevation | `--rf-shadow-1/2/3` |
| Motion | `--rf-duration-fast/base/slow`, `--rf-ease` |

Storefront tenancy changes exactly two things: `--rf-accent` and the logo. Everything else is fixed, which is what keeps 1,000 shops from looking broken in 1,000 ways.

## 4. Per-merchant branding, with a guard rail

- The merchant picks an accent from a curated palette of 8, not from a colour wheel. Each has a tested contrast pair for text on accent and accent on surface.
- If a merchant supplies a brand colour outside the palette, the console offers the nearest palette entry that passes AA and says why. Refusing a colour with a reason is better than shipping an unreadable checkout.
- Logo: PNG/SVG up to 2 MB, re-encoded, displayed at 32 px in the header and 96 px on the footer. No logo means a generated monogram from the store's initial on the accent colour.
- The "Powered by" line is one line in the storefront footer, in the merchant's language, and is removed on the top plan.

## 5. Layout variants

Three, not a builder:

1. **Classic** - image grid, category bar, product page with gallery left and buy box right. The safest default.
2. **Editorial** - a large hero, collections as rows, product page with a wide image. For fashion and home.
3. **Compact** - dense list with small thumbnails and a sticky add-to-cart. For shops with many SKUs and repeat buyers.

Each variant is a layout file plus token overrides, sharing the same components. A merchant switches in the console and nothing else changes.

## 6. Components (shared by console and storefront where sensible)

Buttons (primary, secondary, quiet, danger), inputs and field groups with inline validation, select and combobox, table with sticky header and bulk selection, pagination, badge (status, stock), card, dialog, drawer, toast, tabs, empty state, skeleton, stepper (the wizard), money display, order status chip, wallet balance chip, file drop zone.

Every component has: Arabic and English, RTL, focus-visible, disabled, loading and error states. A component without an empty state is not finished.

## 7. The creative touch

Rafid HR's touch is that every payroll number opens to show where it came from. Rafid ERP's is that every total shows its journal entry.

For MiniShop: **every order shows its money story.** One line, always available, opening into the arithmetic behind the number the merchant or the shopper is looking at: subtotal, discount, shipping, COD fee, tax, total, then for the merchant the platform fee and the net. On the storefront it explains the shopper's total; in the console it explains the merchant's payout. Same component, two audiences, and it makes the platform fee visible and therefore arguable rather than resented.

## 8. Arabic and English

- Arabic first in layout decisions: the storefront is designed at 360 px in Arabic before it is designed in English.
- Numbers, prices and order numbers stay Latin digits in both languages (the Rafid number-format decision), with the currency label localised.
- No letter-spacing on Arabic; the type scale compensates with size and weight.
- Every string in `SharedResources.resx` and `SharedResources.ar.resx`; no hardcoded copy, including error messages and empty states.
- RTL is a layout property, not a mirrored stylesheet: logical properties (`margin-inline`, `padding-inline`, `inset-inline`) throughout.

## 9. Accessibility

- WCAG 2.1 AA on checkout, product page, cart, login, and every console form.
- Keyboard reachable everywhere; visible focus; skip link; landmarks; labelled inputs.
- Colour is never the only signal for status (the order chip carries text too).
- Reduced motion respected for the login animation and every transition.
- An automated check runs in CI (MS-1604) and a manual keyboard pass is part of the sprint's definition of done.

## 10. What this document refuses

- Concept art that is not shipped. Ahmed pushed back on that once already: a design shown must exist in the product in the same sprint.
- A new palette, a new icon set, or a new typeface for MiniShop. The identity is Rafid's, and inventing a variant would fragment three products into three looks.
- A drag-and-drop page builder. It is out of scope in the BRD and it would double the storefront estimate.


## 11. How this lands in Angular

The design system is now a build artifact, not a stylesheet:

- `libs/ui` holds the tokens, the primitives (button, field, table, dialog, drawer, toast, empty state, skeleton, money display, status chip) and the layout shells, as standalone Angular components. Both apps consume the same library, so the console and the storefront cannot drift.
- Tokens are CSS custom properties in the library, overridden per tenant only for `--rf-accent` and the logo. A theme change is a token change, not a component change.
- Arabic and English are separate locale bundles with the same keys; a missing key fails the build, which is how the bilingual requirement stops being aspirational.
- RTL is handled by logical properties and `dir` on the document, so a component written once works in both directions. A component that needs a mirrored layout uses a CSS logical value, not a second component.
- The storefront's SSR pass renders the same components on the server, so the first paint and the hydrated app cannot look different. Any component that touches `window` or `localStorage` must guard for the server, and the review checklist includes it.
- Accessibility lives in the primitives: focus ring, keyboard behaviour, ARIA roles, reduced motion. A screen built from the library inherits it; a screen that hand-rolls a control is rejected in review.

## 12. What the split changes about the design work

- The design work does not shrink; it moves. In version 1 it was spread through the Razor epics (about 18 days); it is now concentrated in `libs/ui` and the Angular screen stories (MS-1801, MS-1803 to MS-1809).
- The one thing that gets cheaper: a component fixed once is fixed everywhere, because there is exactly one implementation of a table or a price display.
- The one thing that gets harder: loading, empty and error states are now a per-screen responsibility instead of a server-rendered default, so each screen's definition of done includes all three.

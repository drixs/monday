# Tokens — starting values

Defaults when the project has no design system. If it has one, keep its values and fix only how they're used. These are starting points, not a house style: let the direction move them. CSS version: [`tokens.css`](tokens.css).

*Includes material adapted from unslop by Damir Sokolovsky (@heydamir), CC BY 4.0, https://github.com/heydamir/unslop. Changed: type weights per D03.*

## Spacing

Scale: `4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128`

| Use | Value |
|---|---|
| Inside a control | 4–12 |
| Related items (list rows) | 2–8 |
| Groups (label + list, two cards) | 12–24 |
| Sections | 32–64 (landing 80–128) |
| Row heights | 32 compact · 36 default · 40–44 touch |
| Nav → hero headline | 96–128 desktop · 48–64 mobile |
| Forms | see [SPC-10](../guidelines/spacing.md#spc-10--form-spacing-system) |

## App layout

- Sidebar 240–280; content fluid, page padding 24–32, capped ~1440–1600.
- Top bar / page header 56–64.
- Nav rows 32–36, gap 2–4; group labels 24 above, 8 below.
- Main chart ≥ 2/3 content width, 280–360 tall.

## Neutral ramps

Apps and dashboards: graphite (or similarly grey). Landing pages: pick the tint that matches the world. Warm suits paper, wood, food, craft; ink suits night, sky, water, technical.

### Dark

| Role | Graphite | Warm | Ink |
|---|---|---|---|
| Deepest (sidebar) | #0f0f10 | #12110f | #07080d |
| Page | #141415 | #161513 | #0b0d14 |
| Card | #19191b | #1c1a18 | #11141c |
| Raised (active row, input) | #232325 | #262421 | #1a1e28 |
| Hairline | primary text @ 8% | same | same |
| Primary text | #ededed | #efe9de | #eef0f5 |
| Secondary text | #a1a1a6 | #aaa398 | #a3a9b8 |
| Muted text/icons | #85858b | #8a847a | #7a8296 |

### Light

| Role | Graphite | Warm | Ink |
|---|---|---|---|
| Page | #fafafa | #f7f4ee | #f5f7fa |
| Card | #ffffff | #fdfbf7 | #ffffff |
| Raised | #f4f4f5 | #efe9df | #eceff4 |
| Hairline | primary text @ 8% | same | same |
| Primary text | #171717 | #1f1b16 | #111827 |
| Secondary text | #525252 | #5e554a | #4b5565 |
| Muted text/icons | #737373 | #7b7266 | #6b7487 |

Muted is for meta and captions only; check it reaches 4.5:1 on its surface.

Semantic: positive `#4cc38a` dark / `#16a34a` light · negative `#e5484d` dark / `#dc2626` light.

## Accent

- Keep a real brand color. A hue-to-hue glow gradient isn't a brand color.
- Without one, take it from the world: warm → amber, coral, ember; cool → cobalt, teal, sky; natural → moss, sage.
- Text on accent ≥ 4.5:1. Accent covers a few percent of the screen.

## Type

Weights per [D03](../decisions/D03-type-weight.md): 400 + one step (600 default, or 500).

| Use | Size | Line height | Weight |
|---|---|---|---|
| Small labels, meta, counts | 12 | 16 | 400 (mono welcome, D01) |
| Secondary, captions | 13–14 | 20 | 400 |
| Body, nav items | 14–15 | 20–22 | 400 (active nav: step) |
| Card / section title | 15–18 | 1.3 | step (600 or 500) |
| Logo wordmark | 16–18 | 1 | step |
| Hero subhead | 18–20 | 28–30 | 400, secondary color, ≤ 36rem |
| Card figures | 28–32 | 1 | 500–600, tabular |
| Page title | 28–36 | 1.15 | 400–600 |
| Hero headline | 56–72 desktop · 36–44 mobile | 1.02–1.08 | 400–500 |

Tracking: 0 under 16px; −0.02em from 40px; −0.03em from 56px.

## Radius

| Element | Radius |
|---|---|
| Keycap, tag, small button | 4–6 |
| Row, input, button | 8–10 |
| Card | 12–16 |
| Panel, window | 14–20 |

Nested: inner = outer − padding, min 4.

## Icons

Per [D02](../decisions/D02-icons.md): project set, else Lucide · 16 (dense) or 18 · stroke 1.5 · text-role color · 8–10 gap.

## Depth

- Dark: surface steps + hairline; active row `inset 0 1px 0 rgb(255 255 255 / .12)`.
- Light: small `0 1px 2px rgb(0 0 0 / .05)`; floating `0 8px 24px rgb(0 0 0 / .06)`.

## Buttons

Hero 44–48 tall · app/nav 32–36 · padding-x 16–20. Dark buttons may carry `inset 0 1px 0 rgb(255 255 255 / .12)` for depth without glow.

## Motion

Curve: `cubic-bezier(0.22, 1, 0.36, 1)`.

| Use | Duration |
|---|---|
| Hover, press, toggle | 120–180ms |
| Menus, popovers, tooltips | 160–220ms |
| Entrances, sheets, layout | 300–500ms |
| Stagger | 40–60ms, ≤ 6 items |

Enter rise 6–12px · press scale 0.97–0.98 · animate only color, background, border, opacity, transform.

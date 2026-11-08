# AGENTS.md — Design guidelines for agents

This repository is a design reference for AI agents. Read it before you design or build any interface, so the result looks deliberate, specific to the product, and finished — not like generic AI output ("slop").

Every rule here has an ID, a source, and a confidence level. Follow them unless something with higher precedence says otherwise.

## Precedence

When rules conflict, the higher item wins:

1. **The user's explicit instruction** for this task.
2. **The target project's own design system** — its tokens, components, brand color, typeface, and icon set. Keep what is real; replace only what is slop.
3. **House decisions** in [`decisions/`](decisions/) (D01, D02, …).
4. **Guidelines** in [`guidelines/`](guidelines/), High confidence before Medium before Low.
5. **Starting values** in [`tokens/`](tokens/). These are defaults, not a house style.

## Workflow

1. **Route.** Pick the files for the task from the table below. Always read [`guidelines/00-principles.md`](guidelines/00-principles.md).
2. **Audit first** (when changing an existing screen). Go through [`anti-patterns.md`](anti-patterns.md). List every tell you find, with where it lives. If the screen is already good, say so and suggest at most three small refinements.
3. **Set a direction** before writing UI code: the five lines in [PRN-02](guidelines/00-principles.md#prn-02--set-a-direction-before-building). Show them to the user and wait for an answer, unless the user said to just build.
4. **Build in passes, in this order:** spacing → color → icons → copy → type → layout → components/details → visuals → motion. Finish each pass across the whole screen before starting the next.
5. **Verify.** Render the screen and look at it (a screenshot, not just the code). Run [`checklists/ui-review.md`](checklists/ui-review.md). Fix what fails, then re-render. Re-render at most three times.
6. **Report.** Give the direction, what changed in each pass, and any unverified claims or data you had to leave in.

## Routing

| Task | Read |
|---|---|
| Any UI work | `00-principles`, `anti-patterns`, `checklists/ui-review` |
| Dashboard / app screen | `spacing`, `color`, `typography`, `icons`, `components`, `layout` (app section), `motion` |
| Landing page / hero | `copy`, `layout` (landing section), `visuals`, `color`, `typography`, `launch-readiness` |
| Form | `spacing` (forms section), `components` (inputs/buttons), `copy`, `interaction-patterns` |
| Menus, dropdowns, hover UI | `interaction-patterns`, `motion` |
| Charts / stats | `components` (data display), `color`, `typography` |
| Marketing mockup, product shot, demo animation, bento | `faux-ui`, plus `color`, `icons`, `motion` |
| Shipping a site | `launch-readiness` |
| Need concrete values | [`tokens/tokens.md`](tokens/tokens.md), [`tokens/tokens.css`](tokens/tokens.css) |

## The short version

If you read nothing else:

- Quiet chrome, one rich moment. Neutral surfaces, one accent used once or twice per screen. Put the color and craft into the content (a chart, an object, an image), not into backgrounds, borders, and buttons.
- No purple/blue gradients, glows, gradient text, glossy blobs, ✨ sparkles, or emoji used as icons.
- Every spacing value on the 4px scale. Gaps inside a group are smaller than gaps between groups.
- Copy says what this product does for whom. No hype words, no `!!`, no greeting headlines, no claims nobody can check.
- One icon set at one size and one stroke weight. Two type weights. Tabular figures for numbers.
- Show the real product, not a decorative visual.
- Every animation has a cause. One easing curve; animate only transform, opacity, and color.

## Repository map

```
AGENTS.md              you are here
anti-patterns.md       tells → fix → rule ID (audit index)
guidelines/            rules by topic
decisions/             house decisions that settle conflicts between sources
tokens/                starting values (md + css custom properties)
checklists/            pre-handoff checks
sources/               where each rule came from, plus validation notes
templates/             formats for new rules and sources
```

## Rule format

```
### XXX-NN — Title
**Rule:** the instruction.
**Why:** one line.
**Do / Avoid:** concrete examples or values.
**Sources:** S08, S09 · **Confidence:** High
```

Confidence levels:

- **High** — at least two independent sources agree, or it is an established standard (WCAG, platform guidelines).
- **Medium** — one strong primary source, or a house decision.
- **Low** — a single heuristic; use it, but drop it when context argues otherwise.

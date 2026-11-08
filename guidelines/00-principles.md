# Principles

Read this before anything else. The other files are the details.

### PRN-01 — Quiet chrome, one rich moment
**Rule:** Keep the chrome quiet (navigation, backgrounds, borders, buttons, labels) and put the color, material and craft into one or two moments of content: a carefully drawn chart, a rendered object, an image from the product's world.
**Why:** Slop spreads color and effects over the chrome. Craft keeps the chrome calm so the one thing that matters reads instantly.
**Do:** neutral surfaces, one accent, one bright element per screen.
**Avoid:** gradients on cards and buttons, glows on pills, a visual in every section.
**Sources:** S08, S09, S01 · **Confidence:** High

### PRN-02 — Set a direction before building
**Rule:** Before writing UI code, write five lines, derived from what the product does and for whom, never from what's trending:
1. **Product** — what it does and for whom, one plain sentence.
2. **Character** — two or three concrete words (`calm, exact, a little warm`). Banned: clean, modern, sleek, minimal, premium (they describe every template).
3. **World** — the place or material the product belongs to (a notes app near paper and ink; a monitoring tool near instruments and night shifts). It sets the neutral tint, the accent and the visual.
4. **Moments** — one or two places that get rich color and detail.
5. **Signature** — one small detail only this product would have, used consistently (a live status dot, keycaps, a route line). One, not five.

**Why:** Removing slop yields a clean screen that could belong to any product, the next template. The direction makes it this product's screen.
**Sources:** S08 · **Confidence:** Medium

### PRN-03 — It reads as a real product
**Rule:** The result should read as a real, shipped product: plausible data, real names, real proportions, simplified to what the viewer needs. Every motion has a cause.
**Why:** Fake numbers, lorem ipsum, toy proportions and decorative motion read as generated.
**Sources:** S09, S08, S01 · **Confidence:** High

### PRN-04 — Know the five failure modes
**Rule:** Check the result against these:
- **Too much** — real words in every cell, packed tight, everything detailed.
- **Too little** — a wireframe; gray blobs and a button; doesn't read as a product.
- **Boxed** — a whole app shrunk into a card with even margins, like a pasted screenshot.
- **Flat** — everything the same weight in the same bordered card; the eye has nowhere to land.
- **Bland** — the brand's style and the brief's energy never show up.

**Sources:** S09 (via S03) · **Confidence:** Medium

### PRN-05 — Keep the product, fix the craft
**Rule:** When improving a screen, keep its features, content and order of sections. Change how they're made, not what they are. Don't invent features, claims or data. Don't rename the product.
**Why:** The job is to make every size, color, word and image deliberate, not to redesign the product.
**Sources:** S08 · **Confidence:** Medium

### PRN-06 — Don't swap one trend for another
**Rule:** Don't replace removed decoration with new decoration (glass, grain, noise, neon, bento grids by reflex). Don't give every product the same "tasteful" look (graphite + Inter + one blue button). Let the direction choose.
**Sources:** S08 · **Confidence:** Medium

### PRN-07 — Judge what people see
**Rule:** Render the screen and look at it at the size it will be seen, including a phone width. Fix the largest visible fault first: framing/layout, then hierarchy, then spacing, then polish.
**Why:** Many faults (text overflow, touching edges, one-frame jumps) only show in the rendered output.
**Sources:** S08, S09 · **Confidence:** High

### PRN-08 — Small details compound
**Rule:** Invisible behaviors (submenu safe areas, focus rings, loading states, number formatting) are part of the design. Ship them by default.
**Sources:** S07, S02, S09 · **Confidence:** High

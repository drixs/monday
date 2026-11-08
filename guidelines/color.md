# Color

Values: [`tokens/tokens.md`](../tokens/tokens.md#neutral-ramps).

### COL-01 — One neutral ramp for every surface
**Rule:** Build backgrounds, surfaces, borders and text from one neutral ramp, tinted slightly toward the product's world (graphite, warm or ink, or your own at very low saturation). In apps and dashboards keep surfaces near-grey. Landing pages may tint further.
**Why:** People stare at app chrome for hours; content has to carry the color. A background that reads as orange or blue has gone too far.
**Sources:** S08 · **Confidence:** Medium

### COL-02 — One accent, used rarely
**Rule:** One accent color in the chrome, covering a few percent of the screen: the primary action, the selection, the one figure that matters. If the brand has a real color, it's the accent. If not, take it from the world (warm worlds: amber, coral, ember; cool: cobalt, teal, sky; natural: moss, sage).
**Avoid:** every element highlighted so nothing stands out; the purple-to-blue family unless the brand really is purple.
**Sources:** S01, S08, S09 · **Confidence:** High

### COL-03 — No hue-to-hue gradients, gradient text or glows
**Rule:** Remove purple→blue / violet→pink gradients on backgrounds, cards, buttons and active nav items; gradient text; colored glows and colored shadows; radial washes and blurred blobs behind content; neon borders. A gradient is allowed only as a small tone shift inside one neutral (an active row from `#2b2b2b` to `#1f1f1f`).
**Why:** These are the most recognizable tells of AI-generated UI.
**Sources:** S01, S08, S09, S05 · **Confidence:** High

### COL-04 — Three text roles
**Rule:** Primary, secondary and muted text, all from the ramp. Muted is for meta and captions only. Not ten slightly different lavenders.
**Sources:** S08 · **Confidence:** Medium

### COL-05 — Contrast
**Rule:** Body and UI text reaches 4.5:1 against its surface (WCAG 2.2 AA); large text (24px+, or 18.66px+ bold) and UI component boundaries reach 3:1. Text on the accent reaches 4.5:1; darken the accent or use dark text if it doesn't. Accent used as text on a light surface needs a darker shade.
**Sources:** S08, EXT-WCAG · **Confidence:** High

### COL-06 — Hairlines, not borders
**Rule:** Borders are hairlines: the primary text color at 6–10% opacity. Add a border only for separation, state, or because the product draws one; try the fill alone first.
**Sources:** S08, S09 · **Confidence:** High

### COL-07 — Depth by theme
**Rule:** Dark themes: depth from lighter surface steps plus hairlines, not shadows; an active row may carry `inset 0 1px 0 rgba(255,255,255,.12)`. Light themes: small neutral shadows only (`0 1px 2px rgb(0 0 0 / .05)`, floating `0 8px 24px rgb(0 0 0 / .06)`). Never colored shadows.
**Sources:** S08, S09 · **Confidence:** High

### COL-08 — Semantic color means status
**Rule:** Green/red/amber carry meaning only (positive change, error, warning) and are toned to sit inside the palette. Don't use them as decoration.
**Sources:** S08, S09 · **Confidence:** High

### COL-09 — Rich color lives inside the moments
**Rule:** Inside a chosen moment (a chart, a rendered object, an image) color can be rich, as long as each color means something and stays in the world. Charts: one accent on the thing that matters, the rest in neutral steps; several hues only when series must be told apart.
**Sources:** S08 · **Confidence:** Medium

### COL-10 — Check every theme you ship
**Rule:** A light pass doesn't prove dark. Render each theme you ship. Keep identical spacing in both.
**Sources:** S09, S06 · **Confidence:** High

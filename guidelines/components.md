# Components and details

Values: [`tokens/tokens.md`](../tokens/tokens.md).

## Shape

### CMP-01 — Radius by size, nested radius math
**Rule:** Radius scales with the element: keycap/tag/small button 4–6, row/input/button 8–10, card 12–16, panel/window 14–20. Nested: **inner radius = outer radius − padding**, never below 4 (a 16px card with 8px padding holds 8px-radius items). Not everything is a pill.
**Sources:** S08, S09, S04 · **Confidence:** High

### CMP-02 — Pills only where pills belong
**Rule:** Full pills for tags, segmented controls and small status chips. Search fields, cards and most buttons aren't pills. When a pill radius has to animate, write it as half the height (e.g. 18px), not 9999px.
**Sources:** S08 · **Confidence:** Medium

## Buttons and inputs

### CMP-10 — Button sizes
**Rule:** Hero buttons 44–48 tall; app/nav buttons 32–36; horizontal padding 16–20. Touch targets at least 44×44 (Apple) / 48×48 (Material); WCAG 2.2 minimum 24×24.
**Sources:** S08, EXT-WCAG, EXT-DS · **Confidence:** High

### CMP-11 — Button styles
**Rule:** Primary on light: primary-text color fill with white text, or the accent. Primary on dark: an off-white from the ramp with dark text, or the accent. Secondary: raised surface + hairline + primary text. A filled button keeps its color on hover (one step of its own color, never a gray swap).
**Sources:** S08, S09 · **Confidence:** Medium

### CMP-12 — States exist
**Rule:** Every interactive element has hover, active/pressed, focus-visible, disabled, and where relevant loading states, all inside the palette. Keyboard focus shows a visible ring (WCAG 2.2: focus not obscured, sufficient contrast).
**Sources:** S08, S02, EXT-WCAG · **Confidence:** High

### CMP-13 — Labels above inputs
**Rule:** Every input has a visible label (not placeholder-only). Placeholders show format examples (`name@company.com`), not instructions. Helper text sits 4px under the input.
**Sources:** S06, EXT-NNG · **Confidence:** High

## Badges, counts, shortcuts

### CMP-20 — Quiet meta
**Rule:** Counts and meta become quiet text, muted and often mono, not glowing pills. Keyboard shortcuts become small keycaps (`⌘` `K`). Status gets a small dot, not a colored pill.
**Sources:** S08, S05 · **Confidence:** Medium

### CMP-21 — Active state
**Rule:** The active nav/row state is a small surface step with a hairline highlight, not a gradient with a glow.
**Sources:** S08, S05 · **Confidence:** High

## Data display

### CMP-30 — Stat cards are numbers
**Rule:** A stat card is a label, one big figure and a change with its reference. No sparklines, tallies, mini bars or icons added to fill it. Exception: a real-looking object when it's the very thing the number counts (bank cards next to spend).
**Sources:** S08, S05 · **Confidence:** Medium

### CMP-31 — Charts have hierarchy
**Rule:** One main chart, clearly the biggest thing on the screen and drawn with care. Other data blocks are smaller and different in kind (a ranked list with thin bars, a short table), never a second chart of the same size.
**Sources:** S08 · **Confidence:** Medium

### CMP-32 — Chart styling
**Rule:** Muted grid, muted mono axis labels in sentence case, one accent on the thing that matters. No rainbow bars within one series, no glowing or pill-shaped bars, no uppercase day labels. Pick the chart for the data: trend → line, comparison → bars, share → one stacked bar or a list with bars, goal → progress bar.
**Sources:** S08, S05 · **Confidence:** High

### CMP-33 — Tables
**Rule:** Numbers right-aligned with tabular figures, text left-aligned, one row height, hairline row dividers or zebra (not both), header in secondary text at the body's weight step.
**Sources:** S08, S09 · **Confidence:** Medium

## States beyond the happy path

### CMP-40 — Loading, empty and error states
**Rule:** Every data view has a loading state (a skeleton at the content's real geometry, rows resolving top to bottom), an empty state (what's missing plus one action), and an error state (what happened plus how to fix it). Loading skeletons keep the real chrome.
**Sources:** S02, S09 · **Confidence:** High

### CMP-41 — Brand mark
**Rule:** The logo is the product name in the interface family plus a simple flat mark if one exists. No gradient wordmark, sparkle tile or glossy orb.
**Sources:** S08, S09, S05 · **Confidence:** High

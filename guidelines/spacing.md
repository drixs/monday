# Spacing

Values: [`tokens/tokens.md`](../tokens/tokens.md#spacing).

### SPC-01 — Everything on the 4px scale
**Rule:** Margins, paddings, gaps and fixed heights are multiples of 4 (scale: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 128; multiples like 28 or 104 are fine). A 2px nudge inside small controls is fine. Replace one-off values like `mt-[13px]`, `py-[11px]`, `h-[31px]`.
**Avoid:** eyeballing; "close enough" values like 17, 21, 23.
**Sources:** S08, S06, S04 (counterexample) · **Confidence:** High

### SPC-02 — Space encodes grouping
**Rule:** Space inside a group is smaller than space between groups, so a list reads as one block and sections read as separate ones. A section label sits closer to its own content than to the section above (e.g. 24 above, 8 below).
**Avoid:** one uniform gap everywhere. "24 between everything" is consistent, but it erases hierarchy (see S04's after-state).
**Sources:** S06, S08, S09, S04 · **Confidence:** High

### SPC-03 — Same thing, same size
**Rule:** All rows in a list share one height and one gap; sibling cards share one padding; equal elements have equal dimensions.
**Sources:** S08, S04 · **Confidence:** High

### SPC-04 — Things line up
**Rule:** Icons sit in one column, labels start on one line, numbers right-align in one column. Every row shares one grid template. Nothing is nudged off the line with a stray translate.
**Sources:** S08, S09, S05 · **Confidence:** High

### SPC-05 — Padding follows density
**Rule:** Compact panels and sidebars ~16, cards 20–24, page edges 24–32 (16 on phones). Text keeps at least a 12px inset from any card, panel or row edge. Carry the inset all the way round; a roomy top doesn't excuse a cramped bottom.
**Sources:** S08, S09 · **Confidence:** High

### SPC-06 — App navigation is the densest part
**Rule:** Nav rows 32–36 tall, 2–4 apart, icons in one column, labels on one line; group labels 24 above, 8 below. Measure the sidebar after every pass; it's where spacing breaks most often.
**Sources:** S08, S05 · **Confidence:** Medium

### SPC-07 — No near-tangents
**Rule:** Edges 1–3px apart read as an accident. Align them exactly, or separate them by at least 8px. Text never touches a neighboring box: use a fixed gap of 8–12px, not leftover `space-between`.
**Sources:** S09 · **Confidence:** Medium

## Forms

### SPC-10 — Form spacing system
**Rule:** Starting values for a vertical form:

| From → to | Gap |
|---|---|
| Title → subtitle/caption | 8 |
| Header block → first field group | 24 |
| Label → input | 8 |
| Input → helper/error text | 4 |
| Field → next field's label | 20 |
| Last field (or helper) → primary button | 20–24 |
| Primary button → divider ("or continue with") | 24 |
| Divider → secondary buttons | 24 |
| Between stacked secondary buttons | 8 |

The form gets generous padding inside its card or screen; it's never cramped to the container edge. Same values in light and dark mode.
**Why:** Label↔input pairs read as units, fields read as a group, and the action separates from the inputs without drifting away.
**Sources:** S06, S08 (4px scale), S09 (button 8–12px from the line above in small cards) · **Confidence:** Medium
**Note:** S06's narration says 24 for input → button but its overlay shows 20; both are within range.

### SPC-11 — Reserve space for helpers and errors
**Rule:** A 20px gap between fields leaves room for a one-line helper (4 + ~16) without the layout jumping. Errors appear under the field that caused them and clear when that field is fixed.
**Sources:** S06, S09 · **Confidence:** Medium

# Typography

Values: [`tokens/tokens.md`](../tokens/tokens.md#type). Decisions: [D01 monospace](../decisions/D01-monospace.md), [D03 weights](../decisions/D03-type-weight.md).

### TYP-01 — Choose the family for the character
**Rule:** Keep the project's typeface if it's part of a real brand. Otherwise pick for the direction's character: one interface family, plus at most one partner (a mono for figures and meta, or a display face for large headlines only). A default nobody chose (Inter on everything) may be replaced when another family fits better.

| Character | Interface | Optional partner |
|---|---|---|
| Precise, technical, calm | Geist, Inter, IBM Plex Sans | Geist Mono, IBM Plex Mono, JetBrains Mono |
| Warm, friendly, human | Instrument Sans, DM Sans, Figtree | Instrument Serif or Newsreader (hero only) |
| Editorial, crafted | Inter or Instrument Sans | Newsreader, Instrument Serif, Fraunces (headlines) |
| Playful, bold | Space Grotesk, Bricolage Grotesque | a mono for small labels |

**Sources:** S08 · **Confidence:** Medium

### TYP-02 — Two weights: regular plus one step
**Rule:** 400 for body and most UI. One emphasis step, 600 by default, 500 if the family's semibold looks heavy. Never both 500 and 600. Display and hero headlines 400–500. No 700–900 in UI chrome. Hierarchy comes from size and color first.
**Sources:** D03, S08, S09, EXT-DS · **Confidence:** Medium (house decision)

### TYP-03 — Sentence case, normal tracking
**Rule:** Sentence case everywhere. Uppercase labels with wide tracking (`NAVIGATION`, `PAID THIS MONTH`) become `Navigation`, `Paid this month`. Letter spacing 0 under 16px (+0.01em is fine for small muted text); display text may go to −0.02em from 40px and −0.03em from 56px. Never negative tracking on small text.
**Sources:** S08, S09, S05 · **Confidence:** High

### TYP-04 — Monospace for figures and meta only
**Rule:** Per D01: mono for figures, counts, timestamps, meta/comparison lines, small dense-chrome section labels, code and shortcuts. Not for body, headings, buttons, nav items or form text. One mono at most.
**Sources:** D01, S08 · **Confidence:** Medium (house decision)

### TYP-05 — Numbers: one format, tabular figures
**Rule:** `font-variant-numeric: tabular-nums` on every figure that sits in a column or changes. One format per screen: if one figure is `$48,210`, the next isn't `$124,860.40`. A change says what it compares to (`+12% vs last month`).
**Sources:** S08, S05 · **Confidence:** High

### TYP-06 — A small scale
**Rule:** Use a few sizes from a scale (see tokens): 12 meta, 13–14 secondary, 14–15 body, 28–32 card figures, 28–36 page title, 56–72 hero desktop / 36–44 mobile. Small text line height ≥ 1.3. Never below 11px in UI.
**Sources:** S08, S09 · **Confidence:** High

### TYP-07 — No emphasis tricks
**Rule:** No gradient text, no italic for emphasis (use color or weight), no emoji in headings.
**Sources:** S01, S08 · **Confidence:** High

### TYP-08 — Optical centering of labels
**Rule:** A label beside an icon, inside a pill, or in a button should center on its letters, not its line box. Where supported use `text-box: trim-both cap alphabetic`; otherwise check it visually. A centered currency amount centers its digits, with the sign hanging outside.
**Sources:** S09 · **Confidence:** Medium

### TYP-09 — Readable line length and alignment
**Rule:** Hero subheads and paragraphs at most ~36rem (about 60–75 characters). Long headlines align left; centered text only for one or two short lines.
**Sources:** S08 · **Confidence:** High

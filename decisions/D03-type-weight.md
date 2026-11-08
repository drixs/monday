# D03 — Type weights

**Status:** Accepted · 2026-11-08 · chosen by majority practice, per the repo owner's instruction

## Context

- **unslop (S08):** two weights, 400 and 500; 600 only for rare emphasis; hierarchy from size and color, not weight.
- **Stageshow (S09):** hierarchy from spacing and one weight step.

The owner asked for whichever is most common in real apps and websites. Survey of widely used design systems (from published docs as known in 2026; re-check against current docs before citing externally):

| System | Body | Headings / titles |
|---|---|---|
| Apple HIG (iOS text styles) | Regular | Semibold for Headline; Regular for most others |
| GitHub Primer | 400 | 600 |
| IBM Carbon | 400 | 600 (productive headings) |
| Microsoft Fluent 2 | 400 | 600 |
| Tailwind UI (common practice) | 400 | 600 (`font-semibold`) |
| Google Material 3 | 400 | 400 for display/headline, 500 for titles and labels |

Most of these use **regular plus one step**, and the most common step is **600**. Almost none use 700+ in product UI.

## Decision

- **Body and most UI text: 400.**
- **One emphasis step above regular, 600 (semibold) by default.** Use it for headings, card titles, the active nav item, table headers, button labels where needed.
- **Use 500 instead of 600** when the family's semibold looks heavy at the sizes used (often Geist, Inter and SF at 14px and below). Pick one: never 500 and 600 together.
- **Large display and hero headlines: 400–500.** At 40px+ size alone carries hierarchy.
- **No 700–900 in UI chrome.** A brand display face that's only shipped heavy is the exception.
- Hierarchy still comes from **size and color first**. Weight is the last lever, not the first.

## Consequences

- Overrides S08's "600 at most for rare emphasis". TYP-02 and the type scale in `tokens/` reflect this.
- The audit item "headings at 800/900" in `anti-patterns.md` stays.

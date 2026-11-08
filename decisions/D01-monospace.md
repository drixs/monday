# D01 — Where monospace is allowed

**Status:** Accepted · 2026-11-08 · decided by repo owner

## Context

- **unslop (S08):** a mono partner is welcome for small labels, meta, counts and figures (12px, weight 400). Its own before/after (S05) puts section labels like "Navigation" and change lines like "+12% vs last month" in mono.
- **Stageshow (S09):** monospace only for code, identifiers and aligned numbers, never for a technical product's labels.

## Decision

Follow unslop unless the user or the project's design system says otherwise.

Mono is **allowed** for:
- Figures, counts, amounts, percentages and timestamps (with tabular figures).
- Meta lines and comparisons (`+12% vs last month`, `14 open invoices`).
- Small section labels in dense chrome (sidebar group labels), at 12px, sentence case.
- Code, identifiers, keyboard shortcuts.

Mono is **not** used for:
- Body text, headings, buttons, navigation items, form labels and input text.

Pair one mono with one interface family (Geist + Geist Mono, IBM Plex Sans + IBM Plex Mono, Inter + JetBrains Mono). Never more than one mono.

## Consequences

- TYP-04 in [`guidelines/typography.md`](../guidelines/typography.md) encodes this.
- `faux-ui.md` follows this too; the stricter Stageshow rule applies only if the user asks for it.

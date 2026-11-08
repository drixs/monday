# D02 — Default icon set and sizing

**Status:** Accepted · 2026-11-08 · decided by repo owner

## Context

- **unslop (S08):** use the project's existing icon set, otherwise Lucide, at 16 or 18px with a 1.5 stroke, colored with the muted or secondary text role, 8–10px from the label.
- **Stageshow (S09):** choose a set on purpose (Phosphor, Iconoir, Radix, Tabler, Heroicons; Lucide only deliberately, never by reflex); filled icons at 14px and under; SF Symbols-style glyphs for Apple chrome, Material Symbols for Android.

## Decision

Follow unslop unless the user or the project's design system says otherwise:

1. The project's existing icon set, if it has one.
2. Otherwise **Lucide** (`lucide-react`, `lucide-vue-next`, `lucide-svelte`, or the static SVGs).
3. **16px** in dense UI (nav, tables, inputs), **18px** in roomier UI. One size per context.
4. **Stroke 1.5** everywhere. No mixing outline and filled styles.
5. Color = the text role of the label next to it (secondary or muted). Icons never get their own colors.
6. Gap to the label: 8–10px, fixed. Icon box width identical in every row.

Platform exception (kept from S09): native-looking iOS/macOS mockups use SF Symbols-style glyphs; Android mockups use Material Symbols.

## Consequences

- ICN rules in [`guidelines/icons.md`](../guidelines/icons.md) encode this.
- The S09 "filled under 14px" rule isn't adopted. If 14px outlines look wiry, go up to 16px rather than switch styles.

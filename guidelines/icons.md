# Icons

Decision: [D02](../decisions/D02-icons.md).

### ICN-01 — One set, one size, one stroke
**Rule:** The project's existing icon set, else Lucide. 16px in dense UI, 18px in roomier UI, stroke 1.5, one style (outline). Never mix sets or outline with filled.
**Sources:** D02, S08, S09 · **Confidence:** High

### ICN-02 — Icons take the text's color
**Rule:** An icon uses the color of its label's text role (usually secondary or muted). Icons don't get their own colors. Categories that need color get a small status dot instead.
**Sources:** S08, S05 · **Confidence:** High

### ICN-03 — Fixed icon column
**Rule:** The icon box is the same width in every row, with a fixed 8–10px gap to the label, so labels align. Icon buttons get `flex: none` so they never squeeze.
**Sources:** S08, S09 · **Confidence:** High

### ICN-04 — No emoji as icons or decoration
**Rule:** Emoji never stand in for icons, status or label decoration (🏠 📥 🚀 💰 ⚠️ 📈 🔥, or `18 👤` in a count). Emoji are content: they may appear in user-generated text and reactions.
**Sources:** S01, S08, S09, S05 · **Confidence:** High

### ICN-05 — No sparkle for AI
**Rule:** No ✨, wand or star to mean "AI", and no purple as the AI color. Name the action ("Summarize notes", "Draft follow-up email") and show what the AI produces. A product's own real icon is fine even if it happens to be a sparkle.
**Sources:** S01, S08, S09 · **Confidence:** High

### ICN-06 — Drop icons that add nothing
**Rule:** No icon in every card title or before every section label. An icon earns its place by helping recognition or scanning.
**Sources:** S08, S01 · **Confidence:** High

### ICN-07 — Never hand-draw icons or logos
**Rule:** Icons come from a set, not hand-written SVG paths. No invented logo (a letter in a colored square, a gradient tile with a sparkle, a glossy orb). Use the real mark, or the product name as a text wordmark plus a simple flat glyph in one solid color.
**Sources:** S09, S08, S05 · **Confidence:** High

### ICN-08 — Platform glyphs for platform chrome
**Rule:** Native-looking iOS/macOS mockups use SF Symbols-style glyphs; Android uses Material Symbols.
**Sources:** S09 · **Confidence:** Medium

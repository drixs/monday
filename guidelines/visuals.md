# Visuals and imagery

### VIS-01 — Show the real product
**Rule:** The best visual is the product itself: a preview built in code of what the page already promises, with plausible data. Pick the one moment that proves the headline (a scheduling tool shows one week with a booked slot; a code review tool shows one diff with a comment), not the whole app.
**Avoid:** a fake terminal hero (`$ npx lumina init`) for a product non-developers use.
**Sources:** S01, S08, S09, S05 · **Confidence:** High

### VIS-02 — No decorative AI filler
**Rule:** Remove glossy 3D blobs, orbs, liquid chrome, purple nebulas, floating cubes, glowing grids, neon circuits, holograms, glowing brains, robots, rockets and crystals, unless the product is literally about them.
**Sources:** S08, S05 · **Confidence:** High

### VIS-03 — One idea, one sentence
**Rule:** Before making or generating a visual, write its subject as one plain sentence drawn from the product's world (a backup tool: a small lighthouse on a dark rocky coast, its beam reaching into fog). If you can't say it in one sentence, it isn't clear yet. One subject, not a collage.
**Sources:** S08 · **Confidence:** Medium

### VIS-04 — Where visuals belong
**Rule:** Landing heroes and empty states usually need a visual; dashboards, settings and app screens almost never do. Their moments come from the product (a chart drawn with care, real avatars, a physical object the product deals with, built in code). One visual where it helps, not one per section.
**Sources:** S08 · **Confidence:** Medium

### VIS-05 — Styles that tend to work
**Rule:** Pick one and keep it for the whole page:
- Painted background art (one subject, soft light, open sky left for text).
- A cinematic photo of one object on a plain field.
- Soft stylized 3D (matte materials, one small scene).
- A product object render (a payment card, a phone, a parcel) used inside the UI.
- Light and optics on a dark field (technical or data products).
- Engraving/print, only if the whole brand lives in it.
- A code treatment over an image (glyphs, dots, duotone in the page palette).

**Sources:** S08 · **Confidence:** Low

### VIS-06 — Images blend into the page
**Rule:** Match the image background to the page color and soften its edges with a mask. No hard-edged rectangles with a different black. No text, fake buttons or logos baked into images; real text lives in the page.
**Sources:** S08 · **Confidence:** Medium

### VIS-07 — Alt text
**Rule:** Every meaningful image has alt text describing what it shows; decorative images get `alt=""`.
**Sources:** S02, EXT-WCAG · **Confidence:** High

### VIS-08 — Ask before paid generation
**Rule:** When generating images through a paid service, show the prompt and ask before each generation. Without an image tool, build what you can in code and leave correctly sized slots with prompts for the rest.
**Sources:** S08 · **Confidence:** Medium

# UI review checklist

Run this before handing over any screen. Render it first and judge the rendered result, at desktop width and at ~390px.

## Direction
- [ ] The five direction lines are written (PRN-02) and every pass follows them
- [ ] The screen could only belong to this product (swap the name: does it still fit another product?)
- [ ] One rich moment; the chrome is quiet (PRN-01)

## Spacing
- [ ] Every spacing value is on the 4px scale (SPC-01)
- [ ] Gaps inside groups are smaller than gaps between groups (SPC-02)
- [ ] Equal things have equal sizes, rows, padding (SPC-03)
- [ ] Icons, labels and numbers each sit in one aligned column (SPC-04)
- [ ] Text keeps ≥ 12px inset from every edge; nothing touches or near-touches (SPC-05, SPC-07)

## Color
- [ ] One neutral ramp, three text roles, one accent (COL-01, COL-02, COL-04)
- [ ] No hue gradients, gradient text, glows, colored shadows or blobs (COL-03)
- [ ] Text contrast ≥ 4.5:1, large text and UI boundaries ≥ 3:1 (COL-05)
- [ ] Every shipped theme checked (COL-10)

## Icons
- [ ] No emoji in the interface (ICN-04)
- [ ] One icon set, one size, one stroke, text-role color (ICN-01, ICN-02)
- [ ] No ✨ or purple standing for AI (ICN-05)

## Copy
- [ ] No exclamation marks, hype words, greeting headlines, or trailing periods on short strings (CPY-03 to CPY-05)
- [ ] Every delta has a reference; mock data is plausible (CPY-08, CPY-09)
- [ ] Unverified claims are removed or listed in the report (CPY-07)
- [ ] Spell-checked (CPY-11)

## Type
- [ ] 400 + one weight step; nothing at 700+ in UI (TYP-02)
- [ ] Sentence case; no negative tracking on small text (TYP-03)
- [ ] Numbers in one format with tabular figures (TYP-05)
- [ ] Mono only for figures, meta, small labels, code (TYP-04)

## Layout and components
- [ ] Apps fill the viewport with real proportions; nothing boxed (LAY-01)
- [ ] One element clearly leads; no grid of equal cards (LAY-02, LAY-14)
- [ ] Hero has one primary and at most one secondary action (LAY-11)
- [ ] Nested radii add up (CMP-01)
- [ ] Hover, focus-visible, pressed, disabled, loading, empty and error states exist (CMP-12, CMP-40)
- [ ] Floating elements don't cover content (LAY-21)
- [ ] Mobile is a redesign: stacked, simplified, ≥ 11px text, no horizontal scroll (LAY-20)

## Motion and interaction
- [ ] Every animation has a cause; nothing loops idly (MOT-01)
- [ ] One curve; only transform, opacity and color animate; no `transition-all` (MOT-02, MOT-03)
- [ ] Reduced motion respected (MOT-07)
- [ ] Submenus use a safe triangle; hover content reachable by keyboard and tap (INT-01, INT-02)

## Shipping a site
- [ ] [`launch-readiness.md`](../guidelines/launch-readiness.md) items checked

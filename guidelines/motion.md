# Motion

Values: [`tokens/tokens.md`](../tokens/tokens.md#motion).

### MOT-01 — Every motion has a cause
**Rule:** Keep motion that explains something: a hover changes color or surface, a press scales down slightly, a menu fades and rises a few pixels from where it opens, a changed number tweens. Remove motion that loops for no reason: `animate-pulse`/`animate-ping` on things that aren't live, shimmer on headings, breathing glows, floating elements, parallax.
**Sources:** S08, S09, S03 · **Confidence:** High

### MOT-02 — One curve, few durations
**Rule:** One easing curve everywhere (default `cubic-bezier(0.22, 1, 0.36, 1)`). Durations: hover/press/toggle 120–180ms; menus/popovers/tooltips 160–220ms; entrances, sheets and layout changes 300–500ms; stagger 40–60ms for at most six items. No bouncy springs or overshoot on simple UI.
**Sources:** S08 · **Confidence:** Medium

### MOT-03 — Animate cheap properties only
**Rule:** Transition color, background, border, opacity and transform, and name them (`transition-colors`, `transition-[transform,opacity]`), never `transition-all`. Never animate width, height, top, left, margins or large blurs.
**Sources:** S08 · **Confidence:** High

### MOT-04 — Small, purposeful movement
**Rule:** Enter rise 6–12px. Press scale 0.97–0.98. No `hover:scale` on cards; nothing moves more than a few pixels on hover.
**Sources:** S08 · **Confidence:** Medium

### MOT-05 — One entrance on load
**Rule:** At most one entrance: a short fade-and-rise for the main content with a small stagger. Not every card flying in from a different side.
**Sources:** S08 · **Confidence:** Medium

### MOT-06 — Content moves, it doesn't swap
**Rule:** When a value or label changes, roll or crossfade it in place (digits roll; a button's label changes on the same button). A new row pushes the rows below it; a resizing surface never stretches its text.
**Sources:** S09, S03 · **Confidence:** Medium

### MOT-07 — Respect reduced motion
**Rule:** Under `prefers-reduced-motion: reduce`, replace movement with opacity changes or none; never auto-play loops. The resting frame must tell the story on its own.
**Sources:** S09, EXT-WCAG · **Confidence:** High

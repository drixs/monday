# Interaction patterns

Small, often invisible behaviors that separate polished UI from generated UI. Prefer well-tested primitives (Radix, React Aria, Floating UI, Headless UI) over hand-rolled versions.

### INT-01 — Submenu safe triangle ("menu aim")
**Rule:** When a hovered menu item opens a submenu beside it, keep the submenu open while the pointer moves inside the triangle formed by the pointer's position and the near edge of the submenu (its top and bottom corners). Outside that triangle, switch immediately.
**Why:** Users take the shortest, diagonal path to the submenu. That path crosses the items below, so a naive menu keeps switching submenus under them. A fixed hover delay fixes that but makes every other hover feel slow.
**How:** Floating UI `useHover({ handleClose: safePolygon() })`; Radix `DropdownMenu.Sub` / `Menubar` (pointer grace area built in); jQuery-menu-aim for legacy. Don't hand-roll unless no primitive fits. On touch, open submenus on tap.
**Sources:** S07, EXT-MENUAIM · **Confidence:** High

### INT-02 — Hover is an enhancement
**Rule:** Anything revealed on hover is also reachable by keyboard focus and by tap. Hover-revealed row actions also appear on focus-within.
**Sources:** EXT-WCAG · **Confidence:** High

### INT-03 — Popovers open from their trigger
**Rule:** A menu or popover fades and rises a few pixels from its trigger, aligned to the trigger's edge. The trigger keeps its pressed look while the popover is open. Escape closes it and returns focus to the trigger.
**Sources:** S09, S08, EXT-WCAG · **Confidence:** High

### INT-04 — Selected state persists
**Rule:** Dropdowns and segmented controls show the current selection: a checked item in the open menu, a sliding highlight that moves to the selected segment.
**Sources:** S03 · **Confidence:** Medium

### INT-05 — Validation at the right moment
**Rule:** Validate on blur or submit, not on every keystroke. Show the error under the field that caused it; clear it as soon as the field is valid; after a successful submit, the button confirms on itself (label or icon change) instead of a separate alert.
**Sources:** S09, EXT-NNG · **Confidence:** High

### INT-06 — Destructive actions are undoable
**Rule:** Prefer undo (a toast with Undo after archive or delete) over a confirm dialog for reversible actions. Use a confirm dialog only for irreversible ones, and name the object in it.
**Sources:** S09, EXT-NNG · **Confidence:** Medium

### INT-07 — Feedback within 100ms
**Rule:** Every action shows a response within ~100ms (pressed state, optimistic update, spinner in the button). Anything over ~1s shows progress.
**Sources:** S02, EXT-NNG · **Confidence:** High

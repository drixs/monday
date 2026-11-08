# S09 — benjitaylor/skills: Stageshow (agent skill)

| Field | Value |
|---|---|
| URL | https://github.com/benjitaylor/skills/tree/main/stageshow |
| Author | Benji Taylor |
| Format | Agent skill v1.1.1: SKILL.md, 15 reference files, a React kit, a playground with ~40 gold examples, film/rehearse scripts |
| Install | `npx skills add benjitaylor/skills --skill stageshow` |
| Analyzed | 2026-11-08 |
| Tier | A (for its scope) |
| License | MIT (app icons and brand assets under their own terms; see its NOTICE.md) |

## What it says

Builds faux product UI (stills and animated demos for marketing pages, feature cards, docs heroes, bento grids). One idea: a real product, simplified to what the viewer needs, framed with intent, every motion with a cause. Five failure modes. A seven-step workflow where most quality is decided before code. Start from the closest gold example; frame with bleed rather than floating windows; a word budget of 3–7 real strings; rehearse by filming a contact sheet and passing an automated gate.

`references/craft.md` holds still-frame rules that transfer to real UI: 12px text inset, button 8–12px from the line above, title/subtitle 4–6px apart, nested radius math, no near-tangents, icons from one set at one size, emoji never as icons, no sparkle or purple for AI, no invented logos, one neutral family, five inks and one accent, depth from surface steps on dark, sentence case.

## Validation

| Claim | Holds up? | Notes |
|---|---|---|
| Craft rules | ✅ | Agree with S08 where they overlap |
| Scope | ⚠️ | Marketing illustrations, not product UI; transferable rules adopted, the rest kept in `faux-ui.md` |
| Mono only for code/numbers | ⚠️ | Not adopted; D01 follows S08 |
| Filled icons ≤ 14px, Lucide "never by reflex" | ⚠️ | Not adopted; D02 follows S08 |

## Rules derived

PRN-03, PRN-04, PRN-07, SPC-05, SPC-07, TYP-06, TYP-08, ICN-07, ICN-08, COL-06, COL-07, MOT-06, MOT-07, INT-03, INT-05, CMP-01, CMP-40, all FUI rules

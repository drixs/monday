# S08 — heydamir/unslop (agent skill)

| Field | Value |
|---|---|
| URL | https://github.com/heydamir/unslop |
| Author | Damir Sokolovsky (@heydamir) |
| Format | Claude Code / Codex skill: SKILL.md + references (signs, tokens, visuals, effects, refs) + scripts |
| Analyzed | 2026-11-08 (main branch) |
| Tier | A |
| License | CC BY 4.0, attribution required (see NOTICE.md) |

## What it says

Turns AI-looking UI into a designed interface with its own character. Core idea: slop spreads color and effects over the chrome; craft keeps the chrome quiet and puts richness into one or two content moments.

Workflow: look at the rendered screen → audit against a list of ~60 tells → decide how much to change (heavy slop, light slop/polish, none) → write a five-line direction (product, character, world, moments, signature) and wait for the user → nine passes in order (spacing, color, icons, copy, type, layout, details, visuals, motion) → checklist → report. Optional story video of the screen unslopping itself.

`tokens.md` gives concrete starting values: 4px scale, three neutral ramps (graphite, warm, ink) light and dark, accent guidance, button sizes, type families and scale, radius table with nested-radius math, icon spec, depth, one easing curve with durations.

## Validation

| Claim | Holds up? | Notes |
|---|---|---|
| Tells and fixes | ✅ | Agree with S01, S09 and the S05 before/afters |
| Values (spacing, radius, type scale, motion) | ✅ | Consistent with S06 and common design-system practice |
| Contrast guidance (4.5:1) | ✅ | WCAG 2.2 AA |
| Weights 400/500, 600 rare | ⚠️ | Overridden by D03 (majority practice is 400 + 600) |
| Mono for labels/meta | ⚠️ | Conflicts with S09; adopted by D01 |
| Lucide default | ⚠️ | Conflicts with S09; adopted by D02 |

## Rules derived

Most rules across `guidelines/`, `anti-patterns.md` and `tokens/`.

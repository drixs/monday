# S06 — Zander Whitehurst: form spacing system

| Field | Value |
|---|---|
| URL | https://www.instagram.com/reel/DfFFnkBOllG/ |
| Author | Zander Whitehurst |
| Format | 37s narrated reel: Figma redlines on a sign-up card, light then dark |
| Published | 2026 (exact date not captured) |
| Tier | A |

## What it says

Don't eyeball form spacing; use a system. The most common mistake is cramming the form against its container or the screen edge. Values given:

| From → to | Value |
|---|---|
| Header → caption | 8 |
| Between content groups | 24 |
| Label → input | 8 |
| Input → next field | 20 (leaves room for helpers) |
| Helper text | 4 |
| Input → button | 24 narrated, 20 on the overlay |
| Button → divider → social buttons | 24, 24 |
| Between remaining buttons | 8 |

Keep the same spacing in dark mode.

## Validation

| Claim | Holds up? | Notes |
|---|---|---|
| Group-based spacing | ✅ | Same principle as S08 (space shows grouping) |
| Values on the 4px grid | ✅ | Matches S08's scale |
| Input → button value | ⚠️ | Narration and overlay differ; encoded as 20–24 |

## Rules derived

SPC-01, SPC-02, SPC-10, SPC-11, CMP-13, COL-10

# S07 — Oversight Studio: the hidden triangle in every menu

| Field | Value |
|---|---|
| URL | https://www.instagram.com/reel/DeHWUs4K-u_/ |
| Author | Oversight Studio |
| Format | 40s narrated, animated explainer |
| Published | 2026 (exact date not captured) |
| Tier | A |

## What it says

Hovering a category opens its submenu. Reaching for the submenu, the pointer takes the shortest path, a diagonal, which crosses the item below, so a naive menu keeps switching. Designers draw a triangle from the pointer to the submenu's edges; while the pointer moves inside it, the submenu stays open; outside it, the menu reacts instantly. Users never see it, they just never get annoyed.

## Validation

| Claim | Holds up? | Notes |
|---|---|---|
| Safe-triangle technique | ✅ | Documented by Ben Kamens (2013) from Amazon's mega dropdown; built into Floating UI (`safePolygon`) and Radix menus |
| Better than a hover delay | ✅ | Delay slows every hover; the triangle only holds when heading to the submenu |

## Rules derived

INT-01, PRN-08

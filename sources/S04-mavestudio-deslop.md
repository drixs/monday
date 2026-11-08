# S04 — mavestudio: de-slopping a vibecoded app

| Field | Value |
|---|---|
| URL | https://x.com/mavestudiox/status/2116452933810221465 |
| Author | mavestudio (@mavestudiox), a design studio |
| Format | 24s silent before/after video of a mobile app (skin-analysis) |
| Published | 2026-10-31 |
| Tier | C (example only) |

## What it shows

- Before: inconsistent vertical gaps (16/20/16/17/21), mixed radii (9/12/12/10), a five-column insights row of tiny cards, a busy header.
- After: every gap 24, every radius 23, insights as a 2×2 grid of larger cards with segmented meters, header trimmed to greeting + avatar + bell, floating pill tab bar with a separate scan button.

## Validation

| Claim / change | Holds up? | Notes |
|---|---|---|
| Normalize spacing and radius | ✅ | Consistency is the right instinct (SPC-03) |
| 24 between everything | ⚠️ | Erases grouping: section heading as close to the card above as to its own content (SPC-02) |
| Radius 23 | ⚠️ | Off the 4px scale (SPC-01) |
| Floating nav | ⚠️ | Covers the last list row (LAY-21) |
| Copy | ❌ | Typos in the after-state: "Hydrogren", "rountitne", "Goodmoring" (CPY-11) |

Useful as a demonstration format and as a counterexample, not as a reference result. Studio promo.

## Rules derived

SPC-01, SPC-02, SPC-03, LAY-21, CPY-11, CMP-01 (all as counterexamples or supporting evidence)

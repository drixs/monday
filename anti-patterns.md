# Anti-patterns — the audit index

Go through every group when auditing a screen. Note each tell you find and where it lives, then fix it with the linked rule.

*Includes material adapted from unslop by Damir Sokolovsky (@heydamir), CC BY 4.0, https://github.com/heydamir/unslop.*

## Surfaces and color

| Tell | Fix | Rule |
|---|---|---|
| Purple→blue / violet→pink gradients on backgrounds, cards, buttons, active nav | One neutral surface; accent only where it means something | COL-03 |
| Gradient text in headings, numbers or logo | Solid primary text color | COL-03, TYP-07 |
| Colored glows, `drop-shadow` on emoji, glowing pills | Remove; depth from surface steps and hairlines | COL-03, COL-07 |
| Radial washes or blurred blobs behind content | Remove | COL-03 |
| Neon or high-contrast colored borders | Hairline at 6–10% opacity | COL-06 |
| Five near-identical tints for text | Three text roles from one ramp | COL-04 |
| Everything highlighted | One accent, once or twice per screen | COL-02 |
| Glass cards with white inner highlight and colored shadow | Plain raised surface + hairline | COL-07 |

## Type

| Tell | Fix | Rule |
|---|---|---|
| Headings at 800–900 | 400 + one step (600/500), size for hierarchy | TYP-02 |
| `UPPERCASE TRACKED` labels | Sentence case, normal tracking | TYP-03 |
| Many sizes and weights on one screen | A few sizes from the scale | TYP-06 |
| `$48,210` next to `$124,860.40`, `07` | One format, tabular figures | TYP-05 |
| Negative letter spacing on small text | 0 or slightly positive | TYP-03 |
| Italic for emphasis | Color or weight | TYP-07 |

## Icons

| Tell | Fix | Rule |
|---|---|---|
| Emoji as nav icons, label decoration or status | One line icon set, or nothing | ICN-04 |
| Emoji in pills and counts (`18 👤`) | Plain number | ICN-04, CMP-20 |
| Icons in many sizes and colors | One size, one stroke, text-role color | ICN-01, ICN-02 |
| Icons off the column | Same icon box width every row | ICN-03 |
| ✨ for anything AI | Remove; name the action | ICN-05 |

## Spacing

| Tell | Fix | Rule |
|---|---|---|
| `mt-[13px]`, `h-[31px]`, 17/21/23px gaps | 4px scale | SPC-01 |
| Rows in one list with different heights or gaps | One height, one gap | SPC-03 |
| One uniform gap everywhere | Smaller inside groups, larger between | SPC-02 |
| Groups closer to neighbors than to their own items | Re-group with space | SPC-02 |
| Uneven padding in sibling cards | One padding | SPC-03 |
| Form cramped to its container | Generous padding, SPC-10 values | SPC-10 |

## Copy

| Tell | Fix | Rule |
|---|---|---|
| `Welcome back, Damir! 👋` | Page or period as title | CPY-05 |
| `!` and `!!` | Plain statement | CPY-04 |
| `+12%!!`, `3 less!!` | `+12% vs last month`, `3 fewer vs last month` | CPY-08 |
| `Search anything...` | `Search` | CPY-06 |
| Supercharge, seamless, unlock, magic, revolutionize | What it actually does | CPY-03 |
| "It's not X. It's Y." | What it does for them | CPY-02 |
| Em dashes three to a paragraph | Short sentences, ≤ 1 dash | CPY-04 |
| `10x faster`, `99.9% uptime`, `Loved by 10,000+` with no source | Verify, make specific, or remove | CPY-07 |
| `$123,456`, `[X]`, `John Doe`, lorem ipsum | Plausible data | CPY-09 |
| Typos | Proofread | CPY-11 |

## Components

| Tell | Fix | Rule |
|---|---|---|
| Glowing pills for counts, plans, shortcuts | Quiet mono text, keycaps, status dots | CMP-20 |
| `PRO`, `New ✨`, `Beta 🚀` everywhere | Remove, or one quiet text badge | CPY-10 |
| Everything a full pill | Radius by size, nested radius math | CMP-01, CMP-02 |
| Rainbow, glowing or pill bars; uppercase day labels | One series color, muted grid, mono labels | CMP-32 |
| Every chart in shades of the accent | Neutral steps; accent on the one that matters | COL-09 |
| Sparklines and mini bars in every stat card | Number, label, change | CMP-30 |
| Equal cards side by side with the same layout | One main block, compact stats, varied widths | LAY-02, LAY-14 |
| Gradient tile + sparkle logo, glossy orb mark | Wordmark + flat glyph | CMP-41, ICN-07 |
| Gradient + glow active nav item | Surface step + hairline | CMP-21 |
| No hover/focus/loading/empty/error states | Add them | CMP-12, CMP-40 |

## Landing pages

| Tell | Fix | Rule |
|---|---|---|
| `✨ Introducing X 2.0 →` pill above headline | Remove, or quiet text link if real | CPY-10 |
| Headline that fits any product | Say what it does for whom | CPY-01 |
| Everything stacked and centered | Scene, asymmetric split, or text over product | LAY-10 |
| 3+ buttons, avatar rows, stars under the CTAs | One primary, ≤ 1 secondary | LAY-11 |
| Three equal feature cards (icon, title, two lines) | Main feature gets more room | LAY-14 |
| Fake terminal hero for non-developers | Show the real product | VIS-01 |
| Floating blobs, orbs, glowing lines behind hero | Plain background or one real product visual | VIS-02 |

## Visuals

| Tell | Fix | Rule |
|---|---|---|
| Glossy 3D blob, liquid chrome, purple nebula hero | The product, or one concrete metaphor | VIS-01, VIS-02 |
| Robots, glowing brains, circuits for AI | Show what the AI produces | VIS-02, ICN-05 |
| Text or fake UI baked into images | Real text in the page | VIS-06 |
| Hard-edged image with a different black | Match background, soft mask | VIS-06 |
| A visual in every section | One, where it helps | VIS-04 |

## Motion

| Tell | Fix | Rule |
|---|---|---|
| `animate-pulse` / `animate-ping` on things that aren't live | Static | MOT-01 |
| `transition-all`, `hover:scale` on cards | Named properties; color/surface on hover | MOT-03, MOT-04 |
| Bouncy springs, overshoot | One ease-out curve | MOT-02 |
| Everything flying in from different directions | One fade-and-rise, small stagger | MOT-05 |
| Parallax, floating loops | Static layout | MOT-01 |
| Animating width/height/top/left | Transform and opacity | MOT-03 |

## Interaction

| Tell | Fix | Rule |
|---|---|---|
| Submenu switches when moving diagonally toward it | Safe triangle (`safePolygon`, Radix Sub) | INT-01 |
| Hover-only actions | Also on focus and tap | INT-02 |
| Errors in a banner far from the field | Under the field, cleared on fix | INT-05 |

## The template fallback

Not slop, but what a cleaned-up screen falls back to when nobody made a decision. Check after the passes:

- Pure grey page, Inter, white text, the old brand color on one button, for a product whose world is warm or bright → tint the ramp toward the world, take the accent from it (PRN-02, COL-01).
- A headline that would fit another product if you swapped the name (CPY-01).
- A hero visual that's an empty box or a generic picture (VIS-01).
- Every product getting the same layout, type and palette (PRN-06).

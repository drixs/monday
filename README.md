# monday — design guidelines for AI agents

A curated, source-backed library of UI/UX and design-engineering rules that agents (Claude Code, Codex, Cursor, …) read before they build interfaces. The goal is distinctive, polished output instead of the repetitive patterns of AI-generated UI.

Agents start at [`AGENTS.md`](AGENTS.md). Humans start here.

## What's inside

| Path | What it is |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Entry point: precedence, workflow, routing by task |
| [`anti-patterns.md`](anti-patterns.md) | Index of AI-UI tells, each with its fix and rule ID |
| [`guidelines/`](guidelines/) | Rules by topic: principles, color, typography, spacing, icons, copy, layout, components, motion, interaction patterns, visuals, faux UI, launch readiness |
| [`decisions/`](decisions/) | House decisions that settle conflicts between sources |
| [`tokens/`](tokens/) | Starting values as a table and as CSS custom properties |
| [`checklists/`](checklists/) | Pre-handoff review checklist |
| [`sources/`](sources/) | Every source, what was extracted, and how it was validated |
| [`templates/`](templates/) | Formats for new rules and sources |

## Using it in a project

Point your agent at it. A few ways:

- Add this repo as a git submodule (e.g. `design/`) and add one line to the project's `AGENTS.md` or `CLAUDE.md`: `Before UI work, read design/AGENTS.md and follow it.`
- Or reference the absolute path from your global agent instructions.

## Adding a source

1. Copy [`templates/source.md`](templates/source.md) to `sources/SNN-short-name.md` and fill it in: what the source says, then whether each claim held up.
2. Add a row to [`sources/README.md`](sources/README.md) with its tier and license.
3. Turn validated claims into rules (see [`templates/rule.md`](templates/rule.md)), cite the source ID, and set a confidence level.
4. If it contradicts an existing rule, write a house decision in [`decisions/`](decisions/).

## Status

v0.1 — built from 9 sources (7 social posts, 2 open-source agent skills) on 2026-11-08. See [`sources/README.md`](sources/README.md).

Third-party credits: [`NOTICE.md`](NOTICE.md).

# Dyestopia

A mobile-web match-3 where tiles are pigments: mix colours to build a
multiplier, then cash it in with a swap. Phaser 4 · TypeScript · Vite ·
Playwright. Deployed to GitHub Pages on push to `main`.

## Commands

- `npm run dev` — dev server. `npm run dev:host` to reach it from a phone.
- `npm run build` — runs `wiki:check`, then `tsc --noEmit`, then the Vite build.
- `npm run typecheck` — types only.
- `npm test` — Playwright. There is no unit-test runner.
- `npm run wiki` — regenerate the wiki. `npm run wiki:check` to verify it.

## Invariants

These are not style preferences. Breaking one is a bug.

- **Every scene extends `BaseScene`, and all text goes through `addText`.**
  Phaser 4 has no HiDPI support; `BaseScene` cancels the density scaling by hand.
  Bypassing it renders at the wrong size on every retina device.
- **The content modules must stay Phaser-free** — `src/colors.ts`,
  `src/stages.ts`, `src/tool-stages.ts`, `src/tutorials.ts`,
  `src/stage-catalog.ts`. `scripts/wiki.ts` imports them under Node. A Phaser
  import in any of them breaks `npm run build`.
- **Colours are ideas, not pixel values.** Never hardcode a hex against a colour
  id outside `src/themes.ts` / `src/palette.ts`.
- **Refills only ever drop `seed` colours.** Every deeper colour on a board is
  either authored into the opening deal or player-made.
- **Imports are extensionless**; no enums, no namespaces.

## Editing the wiki

Full rules in `docs/wiki/tech/conventions.md` — read it before changing docs.

- **Never edit between `<!-- generated:name -->` and `<!-- /generated:name -->`.**
  Those blocks come from source data via `scripts/wiki.ts`. Change the data or
  the generator.
- **A `<!-- pin:path sha=… -->` marker** means the prose below it describes that
  file. If the check reports the pin is stale, re-read the section against the
  file, correct it if it is now wrong, then run `npm run wiki` to re-pin.
- **Paths in prose are checked for existence.** Do not write a `src/…` path you
  have not confirmed.
- Run `npm run wiki` after changing game data, adding a module, or touching a
  task, and commit the result.

## Concepts and decisions

Prose that is not a description of the code has two homes, neither of them the
wiki and neither of them a lane. Full reasoning in `D-001`.

- **Concepts** (`C-0xx`) — a design worked out before it is built. Living
  until the code lands, then marked Implemented. The wiki takes over describing
  what the game does; the concept remains the record of why. Since 2026-12-03
  they are attachments of the workshop project `Dyestopia` (`workshop` skill);
  `docs/concepts/` keeps the earlier copies so existing citations resolve.
- **`docs/decisions/`** (`D-0xx`) — one choice each, ADR-style. **Immutable once
  accepted**: supersede, never edit.
- The order is research card → concept → decisions and implementation cards →
  wiki. Small designs stay in the card that implements them; this is for the
  ones that do not fit.
- Nothing here is ever deleted. A rejected record stops the idea coming back.

## Editing tasks

Tasks, ideas and concepts live in the workshop project `Dyestopia`, through the
`workshop` MCP; the `workshop` skill has the rules. `docs/planning/tasks/` is an
archive since 2026-12-03 — read it for history, never add or move a card there.

## Conventions

- Two-space indent, single quotes, no semicolons — match the file you are in.
- British spelling in docs and prose; the code uses `color` for identifiers
  because that is what the source already does.

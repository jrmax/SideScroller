# Working on Wolkenhüpfer

This file is the repository entry point for AI coding agents and contributors. It applies to the entire repository. Read it before editing.

## Read in this order

1. [README.md](README.md): player-facing introduction, controls, local launch, hosting, license.
2. [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md): consolidated user requirements, including superseded requests. Preserve these behaviors unless the user explicitly changes them.
3. [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): implementation map, state transitions, physics, and data shapes.
4. [docs/TESTING.md](docs/TESTING.md): regression checks, browser acceptance scenarios, and coverage limits.

The documentation baseline was reviewed against the source and this project's development conversation on **2026-11-29**. Do not rely on access to the original chat or temporary image attachments; their relevant design intent is recorded in the requirements.

## Project constraints

- Keep this a kid-friendly, colorful browser platformer with a German game interface. Repository documentation is in English.
- Preserve direct launch by opening `index.html`, relative asset paths, and static GitHub Pages compatibility. No build step, backend, package installation, or framework is currently needed to play.
- Retain the MIT license and existing copyright notice. Do not introduce third-party assets without recording their origin and license.
- Keep changes focused. Read existing code before refactoring; a monolithic `game.js` is the current implementation, not a requirement to retain that structure forever.
- Do not introduce new dependencies, tracking, remote services, or save systems as incidental parts of unrelated changes.

## Critical gameplay invariants

- Start a new game with five lives; extra-life pickups can increase this number beyond five.
- Level 1 has **no solid obstacle blocks**. Later levels increase their number and use theme-specific graphics.
- Ordinary obstacle stacks must be clearable with a normal jump. Advanced walls may require an elevated takeoff, but no mandatory route may require a temporary power-up.
- Missing an elevated jump must never trap the player. Verify recovery **from the ground**, including leftward jumps, not only ideal platform-to-platform traversal.
- Preserve distinct late-game endings and the facing L ledges / central T in Kristallhöhle. Do not duplicate one finale across all later levels.
- Collision geometry must follow visible geometry. Use `obstacleParts()` and `spikeTriangles()` as shared geometry sources. Never restore rectangular spike hitboxes or early loss of ground support at a pit edge.
- Spikes use theme colors, have no floating exclamation mark, and animate the outer pair opposite the center. Their hitboxes move with them.
- Power-up collectibles display icons without floating names. The explanatory guide and temporary pickup messages are separate UI.
- Preserve Enter on the initial, level-complete, and game-over screens. Ignore held-key repeat for these transitions.
- Keep simultaneous touch movement and repeated jumping working. Selection/callout/context-menu suppression must remain scoped to the touch controls.

## Verification and completion

For gameplay, input, rendering, or state changes, run:

```sh
node --check game.js
node tests/collision.cjs
git diff --check
```

There is no `npm test`, build script, or CI workflow in this baseline. Do not invent a command or claim checks were run when they were not.

Add focused regression cases for meaningful behavior changes. The Node suite stubs DOM/canvas and does **not** verify actual pixels, browser gestures, or complete playthroughs. Perform the relevant browser scenarios in [docs/TESTING.md](docs/TESTING.md), or explicitly report what remains unverified.

Before changing level geometry, physics, or input, review the associated requirement IDs and regression history. After making an intentional behavior change, update the relevant requirements, architecture notes, tests, and player README together. Keep stable requirement IDs; mark replaced behavior as superseded rather than silently deleting its rationale.

In the final handoff, state what changed, which checks passed, and any material limitations. Do not publish, push, or deploy merely because local development was requested.

# Verification and regression guide

Baseline: **2026-11-29**. Read [REQUIREMENTS.md](REQUIREMENTS.md) for the product contract and [ARCHITECTURE.md](ARCHITECTURE.md) for function/data names.

## Automated checks

From the repository root, with Node.js available:

```sh
node --check game.js
node tests/collision.cjs
git diff --check
```

No dependency installation is needed. The repository does not pin a minimum Node version; use a modern version supporting CommonJS, `node:` built-ins, and the JavaScript syntax in `game.js`. Record the actual version if compatibility matters. No CI workflow or browser automation suite is included in this baseline.

### What the existing suite verifies

The single `tests/collision.cjs` script loads `game.js` into a Node `vm` context. It provides a minimal DOM, event-handler registry, and no-op Canvas API proxy. Tests access game globals and invoke `update()`, input handlers, and drawing functions directly.

| Area | Existing assertions | Requirement IDs |
| --- | --- | --- |
| Ground and damage | Safe pit edges, actual falls, safe triangle corners, animated tip contact, enemy near miss versus side hit, slow downward stomp, respawn protection | R15, R24–R25 |
| Life-loss sequence | One deduction, gameplay/input frozen during animation, pause/resume, delayed respawn or game over, Enter after game over | R07, R11–R12 |
| Power-ups | Shield collection and consumption, fall bypass, stronger jump, boost expiration/pause, extra lives including a count of 26, carry-over to next world | R11, R13, R15–R16 |
| Progression | Ten themes, HUD numbering, generated platform bounds and safe enemy patrols, next-world transitions, final victory, restart reset | R03, R07, R15 |
| Ordinary obstacles | No blocks in world 1, increasing basic counts thereafter, per-world types, clearance from holes/patrols, side blocking, normal jumps, top landings, mushroom cap/stem geometry | R17–R19, R24 |
| Ice and automatic running | Gradual acceleration, short coasting, reversal, regular movement elsewhere, automatic running, leftward override | R06, R26 |
| Late endings | Five distinct ending names, cave T crossbar/stem, normal jumps up recovery footholds and left onto solid elevated geometry without boosts | R16, R21–R23 |
| Spikes | Multiple animation phases, synchronized outer tips, opposing center, safe space above tips, actual hits at the same location when extended, frozen hazard clock during pause | R24–R25 |
| Cloud dragon | Final-world placement, arena bounds, health HUD, timed fire, shield and life loss, normal-jump combat, respawn, and victory gating | R03, R13, R16, R27 |
| Touch handlers | Scoped prevention of native gestures, non-passive listeners, multiple fingers on a button, cancellation/lost capture, held movement while jumping repeatedly | R09 |
| Drawing smoke check | Calls drawing paths for every world and the life-loss sequence using a no-op canvas | R01, R03, R12, R18, R25 |

### What a passing run does not prove

- Pixel appearance, contrast, animation quality, CSS sizing, or visible collisions on a real canvas.
- That iOS Safari or Android browsers actually suppress native selection/callouts; invoking a mock handler only verifies our event registration and `preventDefault()` call.
- A complete, uninterrupted playthrough of every level. Progression tests place the player at the flag; ordinary jump tests isolate individual obstacles; recovery tests position the player at designated footholds.
- That every possible landing/fall position is recoverable. Existing tests cover the generated recovery ladders, not a global reachability proof of every ground pocket or the entire forward route.
- All keyboard and layout behavior. Initial-screen Enter, expanded-view geometry, live focus, actual Web Audio, hidden-tab events, and reduced-motion behavior still need browser review.
- Broad compatibility with every device or a minimum supported browser version. The game uses Pointer Events, `roundRect`, optional chaining, and other modern browser features.

Do not replace these limitations with claims such as “all levels fully play-tested” merely because Node checks pass.

## Browser acceptance scenarios

Run the scenarios relevant to the change. For a broad release or major geometry/physics change, exercise the full list on desktop and touch devices. Use a real browser and report which browser/device was actually checked. Temporary DevTools state setup can help inspect later levels, but also test normal progression and never commit a modified starting level or temporary invulnerability.

| Scenario | Steps and acceptance |
| --- | --- |
| B01 — Start and input | Open `index.html` directly. Press Enter without clicking first: world 1 starts with five lives and canvas focus. Move with arrows, jump with Space and Up. Hold Enter at a transition: it must not skip another level. Confirm next-world and game-over screens with Enter and Numpad Enter. |
| B02 — Window-filling view | Toggle the toolbar expansion button and F. Resize; check wide, narrow, and short landscape layouts. The full world viewport must remain proportional and toolbar, overlays, automatic-run toggle, and touch buttons reachable. Escape restores the page. Browser chrome may remain visible. |
| B03 — Mobile long press | On a phone/tablet, hold each movement button for several seconds, then rapidly tap Jump while holding Right with another finger. No label selection, callout, context menu, unintended zoom, or stuck movement. Slide a finger off, release, and interrupt the gesture. Normal scrolling/selection outside the controls should remain available in normal page mode. |
| B04 — Pause and focus | Pause/resume while running, during a boost, and during the life-loss animation. Switch tabs or app focus, then return. No duplicated life loss, giant elapsed-time step, unexpected level reset, or immediate gameplay before resuming. Check moving platform behavior on resume. |
| B05 — Lives and setbacks | Collect hearts beyond five: count increases, does not become stars, and the HUD stays compact. Touch an enemy or spike: one life is lost, the brief friendly effect completes, then respawn with temporary protection. With one life remaining, game over follows the effect. Falls/lava bypass shield protection. |
| B06 — Power-up presentation | Items have recognizable symbols and no floating item names. Shield absorbs a single eligible hit, jump boost expires after 15 seconds of active play, and power status remains understandable. Optional audio is silent initially and toggles on/off. |
| B07 — Themed obstacles | Check every world. No solid blocks in world 1; increasing basic obstacles from world 2. Mushrooms read as mushrooms, ice as ice, etc. Ordinary stacks are visually separate layers and remain clearable using a normal jump. Check both sides and top/underside contact. |
| B08 — Pit and enemy fairness | Stand partially over a pit while a foot remains on the floor, leave it completely, brush near an enemy, and land on it near the jump apex. Only actual unsupported falls and real damage contacts should lose a life; a valid top landing defeats the enemy. |
| B09 — Spike animation | In bright and dark worlds, observe several cycles. Outer tips move together and center alternates. Theme colors remain distinct from ground; no floating exclamation mark. Test actual tip contact and safe space revealed by retraction. Toggle reduced motion: tips stay stationary with matching collisions. |
| B10 — Frostfunkeln | Run, release, reverse, jump, and use automatic running on ice. Drift is gentle, eventually stops, and does not change movement in the other worlds. Try jumping from a standstill and with a running start. |
| B11 — Endings and recovery | Play the different finales in worlds 6–10 without jump boost. Deliberately fall on **both sides** of tall walls, beneath ledges, beside the T stem, and between supports. Recover from the ground using the footholds and leftward jumps. Repeat with auto-run enabled; Left must override it. No restart should be necessary to escape a nonlethal missed jump. |
| B12 — Cave and underworld | World 8 visibly uses facing L ledges and a central broad T. World 9 reads as an enclosed, dark lava cavern with ceiling/stalactites, glow, embers, lavafalls, and foreground lava pools. Background art must not look like invisible collision or obscure safe landings. |
| B13 — Complete campaign | Finish all ten levels through normal play. Lives and powers carry across transitions; the victory screen occurs only after world 10. Replay resets lives, score, powers, and level. Review the world overview and final UI at narrow widths. |
| B14 — Static delivery | Open the game directly and under a static host/repository subpath. Relative CSS/JS loads, browser console has no uncaught errors, and the game works with font loading unavailable. Follow the README hosting route when deployment is actually requested. |
| B15 — Cloud dragon | Enter the arena after Wolkenkrone. Check that the HUD appears, moving left cannot cross the gate, and the dragon signals each shot. Dodge fire and land three head stomps without a boost. Check that health updates, the flag opens, and a life loss mid-fight preserves damage and respawns inside the arena. |

## Regression history and why these checks exist

1. **Unexpected life loss:** early collision used a pit-overlap test and rectangular spike envelopes. Preserve solid-floor support until both feet leave it, true spike triangles, fair enemy insets, and downward-crossing stomps.
2. **Keyboard after starting:** the canvas must be focusable; merely calling `focus()` on a non-focusable canvas left the start button in control.
3. **Overly uniform endings / softlocks:** ideal platform-to-platform jump tests missed a player trapped below the route. Distinct endings and recovery testing from the ground are necessary, not just screenshots or maximum-jump calculations.
4. **Life cap:** an older five-life limit converted hearts to stars. New heart logic and HUD must handle larger counts without negative string-repeat counts or overflow.
5. **Animated spike mismatch:** moving art with a stationary hitbox is not acceptable. Geometry and collision share `spikeTriangles()`; test retracted space and extended contact at the same coordinates.
6. **Touch callouts:** `touch-action: none` alone did not address text selection/context menus. Preserve CSS and scoped event prevention together, plus pointer capture/cancellation and multiple-pointer state.

## Adding or changing tests

- Test observable behavior, including negative cases (near miss, safe corner, no repeated damage), rather than just repeating the new implementation formula.
- For geometry changes, test normal-jump progression **and recovery after failure**, with real fixed-step integration and no jump boost. Keep the generated world and finish position consistent with test coordinates.
- Do not weaken collision assertions simply to make a new drawing pass. First decide whether the visible shape or the collision logic is wrong.
- The current `reset()` fixture clears collections and sets a grounded player in world 1. When testing another world or later coordinates, explicitly restore the right `level`, `world`, `length`, `flag`, input state, and power state. Its HUD checkbox and animation clocks are shared across cases; do not assume they reset automatically.
- Adapt the VM harness deliberately if refactoring script scope or event registration. Its canvas proxy does not restore Canvas state like a real browser; pixel-sensitive changes require browser checks.
- Documentation-only changes need link/content checks, not new gameplay tests. Running the existing suite can establish a baseline but does not imply additional browser verification.

## Handoff record

For each future change, report the relevant requirement IDs, exact automated checks run, any browser/device scenarios actually performed, and what remains unverified. Keep this document current when a new regression test or a new limitation changes the verification story.

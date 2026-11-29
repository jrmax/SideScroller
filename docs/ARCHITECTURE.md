# Architecture and implementation notes

Baseline inspected: **2026-11-29**. These notes describe current code, not an obligation to freeze its structure. [REQUIREMENTS.md](REQUIREMENTS.md) describes behavior to preserve.

## Runtime and file map

| File / area | Responsibility |
| --- | --- |
| `index.html` | German page copy, toolbar, focusable `#game` canvas, overlays, automatic-run checkbox, touch buttons, power-up guide, world overview. |
| `style.css` | Responsive page styling, 5-column world grid, touch-control styling and native-gesture suppression, viewport-filling layout. Many existing rules are compact single lines; inspect specificity when editing. |
| `game.js` | Plain strict-mode browser script: shared state, deterministic level generation, input, physics, collision, Canvas drawing, Web Audio tones, animation loop. No imports or public module exports. |
| `tests/collision.cjs` | Node CommonJS script using built-in `assert`, `fs`, `path`, and `vm`; evaluates the game with DOM/canvas stubs. |
| `README.md`, `LICENSE` | Player/developer entry point and MIT license. |

No backend, bundler, package manifest, asset pipeline, or runtime JavaScript dependency exists. Optional Google Fonts are loaded by CSS, with system font fallbacks. All game artwork is currently Canvas drawing; sound is synthesized. Keep relative paths so direct file launch and a GitHub Pages repository subpath work.

## Coordinates, timing, and state

- Logical canvas: `W = 1100`, `H = 520`; ground surface: `G = 440`. Positive Y points down.
- `camera` is a horizontal world-space offset. World rendering uses `ctx.translate(-camera, 0)`; HUD and DOM overlays do not.
- `frame(now)` uses `requestAnimationFrame`, caps elapsed time at 0.05 seconds, and integrates `update()` in **1/120-second steps** before drawing.
- `time` advances even outside active play. `hazardTime` advances only in `playing`, so animated spike geometry freezes on pause or life loss. Moving platform heights and some cosmetic animations currently use `time`; do not assume every animation shares the pause behavior of `hazardTime`.
- `level` is zero-based. Use `themes.length` for campaign completion and HUD totals; adding a theme also requires reviewing index-based logic and tests.
- Main globals: `player`, `world`, `level`, `lives`, `score`, `mode`, `camera`, `checkpoint`, `keys`, `shield`, `jumpBoost`, `invulnerable`, `jumpBuffer`, `coyote`, `deathAnimation`, `resumeMode`.

### Modes and transitions

| Mode | Meaning / exit |
| --- | --- |
| `ready` | Initial screen. Start button or Enter calls `startAction()`. |
| `playing` | Physics, pickups, damage, progression, effect timers, and hazard clock run. |
| `paused` | Overlay; `resumeMode` records whether to restore `playing` or `dying`. Resume through P or overlay button. |
| `dying` | Only the life-loss timer progresses. The run resumes via `spawn()` or becomes `gameover` after `finishDeath()`. |
| `leveldone` | Next-world overlay. Button or a fresh Enter press increments `level` and loads it. |
| `gameover` | No lives remain, after animation. Button or Enter starts a new five-life run. |
| `won` | Final world completed. Replay button starts a new run. Enter is not currently wired for this screen. |

`loseLife()` is guarded by mode and invulnerability. A shield absorbs a non-fall hit and grants brief protection; otherwise one life is deducted immediately, powers are cleared, input is cleared, and `dying` begins. Animation duration is 1 second, or 0.45 seconds with reduced motion. `drawDeath()` uses a copied player pose; it does not move the physics body. Falls are drawn from a clamped visible Y position.

`spawn()` retains the current world and its collected/defeated state, places the player at the checkpoint, and grants **1.7 seconds** of protection. `loadLevel()` constructs a fresh world, resets the checkpoint to X=60 and clears the death animation. Active power-ups, score, and lives survive next-world transitions; new/restarted runs reset them.

## Level generation and data shapes

`makeLevel(n)` returns:

```text
{
  length, flag,
  holes, platforms, enemies, stars, spikes,
  obstacles, jumpRoutes, powerups, dragon
}
```

| Collection | Fields and interpretation |
| --- | --- |
| `holes` | `{x, w}` ground intervals with no floor. Generated in ascending X order; ground drawing and `hasGroundSupport()` depend on that order. |
| `platforms` | `{x, y, w, h, baseY, moving?, phase?}` one-way landings from above. Moving platforms oscillate by ±35 logical pixels. Recovery platforms add `recovery: true` and `forSurface`. |
| `obstacles` | `{x, y, w, h, type, layers?, role?}` solid collision shapes. `layers` renders/expands a stack; `role: 'route'` marks advanced ending geometry. |
| `enemies` | `{x, y, w, h, min, max, dir, speed, alive}` patrols constrained to a safe interval. `min`/`max` are bounds for the enemy's left edge. |
| `stars` | `{x, y, taken}` collectible centers. |
| `spikes` | `{x, y, w, h}` envelope for three animated triangles, not a rectangular damage hitbox. |
| `powerups` | `{type, x, y, taken}` centers; types: `shield`, `jump`, `life`. |
| `dragon` | Final-world boss state, including arena gate, patrol bounds, health, shot timer, and live fireballs. Other worlds use `null`. |
| `jumpRoutes` | Metadata from `makeEnding()`: `{kind, pieces, surfaces, recoveries}`. Tests use it to reason about return routes. |

The base layout uses `5 + n` repeated segments at stride 520. World 1 has zero solid obstacles; later worlds have `n + 2` basic obstacle objects, plus separate advanced route pieces. Basic stacks contain up to three layers, with a maximum current height of 90. These are implementation values, not independent product requirements.

`makeEnding(n, x, type)` constructs **one distinct finale for worlds 6–10**. Its `top()` helper takes a height above the ground and optionally a thinner slab thickness. Do not confuse an obstacle's absolute height above ground with its slab thickness. The generated route extends total level length by 1100.

Recovery footholds sit to the right of high surfaces, at 64 and, where necessary, 136 pixels above ground. The player can jump up through these one-way platforms and then jump left onto solid geometry. `forSurface` references the corresponding surface object; duplicate footholds at the same `(x,y)` are removed when added to `world.platforms`. Metadata still retains the relationships used by tests.

The arrays `themes`, `spikePalettes`, and the obstacle-type lookup in `makeLevel()` are aligned by world index. Background, ending, and enemy rendering also contain index/kind conditions. Search all of them before reordering worlds.

## Physics and collision

Current tuning:

| Parameter | Value |
| --- | --- |
| Player collision body | 30 × 42 pixels |
| Running speed | 245 pixels/second |
| Normal jump velocity | -625 pixels/second |
| Boosted jump velocity | -770 pixels/second |
| Gravity | 1650 pixels/second² |
| Jump buffer / coyote time | 0.14 / 0.11 seconds |
| Jump boost | 15 seconds of active play |

A continuous normal jump rises about `625² / (2 × 1650) ≈ 118` pixels. Fixed-step integration, horizontal clearance, and landing widths still need simulation; this formula alone does not prove a route playable.

Frostfunkeln (`kind === 'ice'`) approaches the requested velocity gradually: acceleration 1100 on the ground, reversal braking 850, no-input deceleration 650, and directional air acceleration 2000. Other worlds set horizontal velocity directly. Left input takes priority over right input and automatic running.

Collision order in `update()` matters:

1. Update effect timers, choose movement, consume buffered jump.
2. Apply horizontal movement and resolve obstacle sides.
3. Apply vertical movement; resolve obstacle tops/undersides, then one-way platforms.
4. Resolve floor support outside holes; detect falls and foreground lava.
5. Collect power-ups; move/check enemies, then spikes; collect stars.
6. Update a safe checkpoint, camera, and finish flag transition.

Use shared geometry:

- `overlaps()` is strict rectangle overlap; touching edges alone are not overlap.
- `obstacleParts()` expands stack layers and gives mushrooms a separate broad cap and narrow stem. `drawObstacle()` renders corresponding layers/forms.
- `hasGroundSupport()` checks overlap with **solid ground intervals**, with a five-pixel foot inset. A partial overlap with a hole is not sufficient to remove all support.
- `playerHitbox()` is inset for fair enemy, spike, and power-up checks; obstacle collision uses the main body.
- Enemy collision uses an inset body and downward crossing of its upper surface for stomps; a stomp bounces at -410 and awards three stars. A damage event returns from the tick.
- `spikeTriangles(s, at)` supplies both drawing and collision. Bases remain at `s.y + s.h`; tips retract by up to `min(16, s.h × 0.55)`. The outer pair share a sine phase; the center is shifted by π. `touchesSpikes()` calculates the triangle width at the player's contact height using the **current** triangle height. Do not divide by the original envelope height after animation.
- General fall loss occurs below `H + 80`; underworld holes also lose a life when the player's feet cross the visible lava surface at `H - 27`. Shield protection is bypassed for these losses.

The current checkpoint is a safe grounded location beyond X=1750, set once per level. It excludes nearby spikes and solid obstacles; do not respawn inside a route support or a hole.

The world 10 arena starts on solid ground after Wolkenkrone and its recovery platforms. Crossing the entrance activates the dragon, clamps movement between the gate and the flag, centers the camera on the arena, and sets the respawn point inside. Normal jumps can reach the head. Stomps bounce the player and remove one of three health points, with a short cooldown. The dragon stops to aim for 0.7 seconds before firing horizontally. Fireball collision uses the visible circular core and the inset player body. Respawns retain boss health and clear shots. The final flag appears once the dragon is defeated.

## Input, layout, and browser behavior

- `handleKeyDown()` centralizes keyboard actions. Enter/NumpadEnter only confirm `ready`, `leveldone`, and `gameover`, and ignore `event.repeat`.
- `canvas` has `tabindex="0"`; `startAction()` and `setExpanded()` restore its focus. Removing this can leave keyboard interaction attached to the start button.
- Each touch button tracks captured pointer IDs in a `Set`. Releasing one pointer must not cancel a second finger still holding that same button. Pointer cancellation and lost capture release the associated key when no pointers remain.
- `contextmenu`, `selectstart`, `dragstart`, and `touchstart` prevent their native default only on touch-control buttons, using non-passive handlers. CSS adds `user-select: none`, `-webkit-user-select: none`, `-webkit-touch-callout: none`, and `touch-action: none` to that control area.
- Normal touch controls appear at the current width breakpoint of 760px. Wide tablets/landscape devices therefore need real-device checks; this baseline does not detect coarse pointers independently of viewport width.
- `setExpanded()` toggles `body.game-expanded`; the shell becomes fixed to the viewport, retains toolbar/bottom/touch controls, and fits the canvas with `object-fit: contain`. It does not call `requestFullscreen()`.
- `prefers-reduced-motion` is read through `matchMedia`; animated tips remain fully extended when reduced motion is requested. The life-loss effect becomes shorter and avoids the hop. Preserve readability without relying solely on motion.

## Extension guidance

Keep update/state logic distinct from drawing. Pair new solid geometry with a corresponding collision definition. For changes to jump parameters, level layouts, or route metadata, rerun obstacle and recovery simulations and manually check complete progression. Avoid temporarily changing production starting levels or exposing debug shortcuts as player features to speed up testing.

There is currently no persistence, network game state, localization system, or module boundary. A future refactor must preserve the static/local launch contract and either retain the test harness entry points or deliberately adapt the harness; `vm.runInContext()` currently depends on top-level names.

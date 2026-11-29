# Product requirements and decision history

Baseline: **2026-11-29**. Source: the user's requests throughout the project's development, reconciled with the current repository. This document is the durable product context for future contributors; it is not a claim that every behavior has been verified on every browser.

Current requirements below take precedence over the historical alternatives at the end. The user can intentionally change them in a later task. Implementation details and numerical tuning live in [ARCHITECTURE.md](ARCHITECTURE.md); verification guidance lives in [TESTING.md](TESTING.md).

## Game identity and delivery

| ID | Requirement |
| --- | --- |
| R01 | A colorful, child-friendly side-scrolling platformer in the spirit of classic jump-and-run games. The project is called **Wolkenhüpfer**. Keep the presentation friendly, including setbacks; dark levels can feel dangerous without graphic violence. |
| R02 | Playable as an HTML browser game on desktop, phone, and tablet. Preserve static hosting and direct local launch. |
| R03 | Ten sequential, thematically varied worlds, with a finish flag, level overview, and victory after world 10. World names and game UI are currently German; README and contributor documentation are English. |
| R04 | GitHub should provide a useful entry point: an English README with game introduction, controls, features, launch instructions, hosting guidance, and development checks. The project uses the MIT license, copyright 2026 Julian Ronge. |

## Controls and interface

| ID | Requirement |
| --- | --- |
| R05 | Arrow keys move the player; Space jumps. Up Arrow also jumps in the current game. |
| R06 | Optional automatic rightward running, so the player can focus on jumping. Left Arrow must still override automatic movement to permit backtracking and recovery. |
| R07 | Enter confirms **“Los geht’s”**, the transition to the next level, and restarting after all lives are lost. Numpad Enter works as well. Held Enter must not skip screens or levels. This does not imply Enter must act on every possible overlay. |
| R08 | A toggle expands the game area to fill the **browser window**, retaining accessible controls and the game's proportions. Current shortcuts: F toggles; Escape restores normal view. This is a page layout mode, not a requirement to hide browser chrome using the browser Fullscreen API. |
| R09 | On-screen left, right, and jump controls for small-screen play. Long presses and repeated taps on these controls must not select their labels or open the browser context menu/callout. Running while repeatedly jumping and cancellation/release must work with multiple touches. Do not disable normal interaction across the entire page. |
| R10 | Preserve pause/resume (P and the pause button), optional sound, automatic pause on lost focus/hidden document, and usable focus when starting or returning to the game. These are established supporting features. |

## Lives, power-ups, and progression

| ID | Requirement |
| --- | --- |
| R11 | Each new game starts with five lives. Life pickups can raise the total above five; **there is no five-life cap**. The HUD must remain usable with larger counts. |
| R12 | On life loss, show a short child-friendly animation before respawning or showing game over. Current effect: a gentle hop/fade and golden stars. Deduct one life only, suspend gameplay damage during the animation, and support pausing/resuming it. |
| R13 | Collectible power-ups: a shield absorbing one enemy, fireball, or spike hit, a 15-second higher-jump boost, and an extra life. Shield protection does not prevent a fall or lava loss. |
| R14 | Power-up items in the world show **only their symbol**, with no floating title. Explanatory text in the guide, active-effect HUD, and temporary pickup messages remains allowed. |
| R15 | Preserve stars, enemies that can be defeated by landing on top of them, checkpoints, and temporary respawn protection. Lives, score, and active powers carry across world transitions; starting over resets the run. |
| R16 | Mandatory jumps must be possible **without** collecting a temporary jump boost. A boost can help, but cannot be a prerequisite for completing or escaping a section. |

## Obstacles and fairness

| ID | Requirement |
| --- | --- |
| R17 | World 1 has no solid obstacle blocks. Solid obstacles start in world 2 and become more numerous in subsequent worlds. This exclusion does not remove world 1's enemies, holes, stars, or ordinary platforms. |
| R18 | Obstacles must visually belong to their world: mushrooms in Pilzwald, ice in Frostfunkeln, crystal in Kristallhöhle, volcanic stone in the underworld, and corresponding materials elsewhere. Avoid generic crates reused everywhere. |
| R19 | Increase difficulty by visibly stacking ordinary blocks. Even a full ordinary stack must remain traversable using a normal jump. Players can land and stand on it; it is solid rather than a decorative image or damaging enemy. |
| R20 | Higher levels include taller obstacles requiring the player to first gain height on another platform. Preserve solid walls, usable intermediate landings, and coherent collision at sides, tops, and undersides. |
| R21 | Falling from an elevated route must not leave the player trapped between structures or forced to restart. Provide reachable return footholds so the player can jump back **left** onto a block/platform from the ground and resume. |
| R22 | Level endings must differ in layout as well as graphics. In particular, do not repeat the same entry ledge / narrow tall column / exit ledge across most later worlds. |
| R23 | Incorporate the user's second sketch in the cave: **two facing L-shaped side ledges and a broad central T with a vertical stem**. The L–T–L arrangement belongs in Kristallhöhle, rather than merely being described as implemented elsewhere. |
| R24 | Avoid false life loss: nearby enemies, empty spike corners, and a player still supported by solid ground at a pit edge must not count as hits/falls. Landing on an enemy from above should reliably count as a stomp, including slow downward contact. |
| R25 | Spikes must be visible and contrast with their surroundings, while using theme-appropriate colors. No exclamation mark above them. Animate the **two outer thorns together** up/down and the **middle thorn in opposite phase**. The collision shape must follow the animated tips. |
| R26 | Frostfunkeln alone has gentle ice-like acceleration, coasting after release, and braking before reversing direction. Retain controllable jumps and automatic running. |
| R27 | In Himmelsreich, a large, child-friendly cloud dragon guards the final flag. Three head stomps defeat it, with no jump boost required. The dragon visibly prepares and shoots dodgeable fireballs. Show its health at the top of the game, prevent leaving the arena while the fight is active, and respawn inside it with damage to the dragon preserved. |

## World design reference

World numbers are one-based here; `level` and theme array indices in code are zero-based.

| World | Name | Required / established identity | Solid obstacle theme | Advanced ending in the baseline |
| --- | --- | --- | --- | --- |
| 01 | Sonnenwiese | Friendly introductory meadow | None | No dedicated advanced ending |
| 02 | Pilzwald | Mushroom forest | Mushrooms | No dedicated advanced ending |
| 03 | Wolkeninseln | Floating cloud islands | Cloud blocks | No dedicated advanced ending |
| 04 | Wüstenzauber | Desert and ruins | Sandstone | No dedicated advanced ending |
| 05 | Sternental | Starry night valley | Moonstone | No dedicated advanced ending |
| 06 | Frostfunkeln | Snow, ice, gentle sliding | Ice blocks | Eisgrat: stepped ridge |
| 07 | Korallenküste | Sea, palms, coral | Coral | Korallenbögen: supported shelves/arches |
| 08 | Kristallhöhle | Dark cave with luminous crystals | Crystal | Kristall-L-T-L: facing L ledges and a central T |
| 09 | Glut-Unterwelt | Enclosed dark rock cavern, ceiling, stalactites, lavafalls, embers, glowing fissures, dangerous lava pools | Volcanic rock | Basalttreppe: asymmetric stepped climb |
| 10 | Himmelsreich | Bright sky, clouds, rainbow, cloud platforms | Cloud structures/columns | Wolkenkrone: elevated cloud sequence |

The underworld should read as a **cave**, not a recolored outdoor level. Its background lava is scenery; the visible lava pools in actual ground holes are lethal. Foreground danger and background decoration must be distinguishable.

## Durable interpretation of the sketches

The original sketches were supplied as temporary clipboard images; they are not committed assets and future work must not depend on those filesystem paths.

- **Sketch 1:** red floor, purple elevated L-shaped structure, and a separate tall upright to its right. Intent: gain elevation before clearing the tall barrier, instead of relying on a larger jump power-up.
- **Sketch 2:** red floor; a tall outer wall and inward shelf on each side; a central T-shaped obstacle rising from the ground. Intent: a multi-stage platform route, with a broad T crossbar and meaningful side ledges. The later explicit instruction assigns this to the cave.
- **Later screenshot:** the player stood on the ground between a ledge support and a tall column with no way back up. This was reported as a softlock. Treat accessible return routes as part of the layout, not as an optional visual detail.

## Superseded decisions — do not reintroduce by accident

| Earlier behavior / request | Current decision | Reason |
| --- | --- | --- |
| Five levels | Ten worlds (R03) | User requested a larger, more varied campaign. |
| Solid obstacles in world 1 | No solid obstacle blocks in world 1 (R17) | Explicit later request for an easier introduction. |
| Single, low obstacle blocks only | Stacks plus separate elevated-takeoff routes (R19–R20) | Difficulty should increase through level geometry. |
| One repeated late-game L/column ending, with extra T routes only near the end | Distinct endings; cave L–T–L; return footholds (R21–R23) | Repetition and an unrecoverable fall were reported. |
| Five-life cap, surplus hearts converted to stars | Every heart adds a life beyond five (R11) | Explicit user request. |
| Floating names above power-ups | Icons only on the collectible (R14) | Explicit user request. |
| Orange spikes in all worlds, floating “!”, mostly stationary tips | Theme colors, no “!”, opposing outer/inner motion with synchronized hitboxes (R25) | Explicit later visual and animation request. |
| Mouse-only confirmation screens | Enter on start, next-world, and game-over screens (R07) | Requested incrementally for all three screens. |

## Scope and future decisions

No request has established multiplayer, accounts, saved progress, leaderboards, monetization, a level editor, an English game translation, or a build framework. These are not implied TODOs. No deployed URL, automatic deployment workflow, or remote publishing state is recorded by this documentation.

Numerical tuning and counts in the implementation can change while preserving the acceptance criteria. For intentional product changes, update the relevant requirement ID and its verification notes; distinguish newly requested behavior from assumptions.

# [G0727] Fresnel Periscope

**Fresnel Periscope** (`v1.0.0`) is a 3D first-person coastal lighthouse horror puzzle game built with Three.js (WebGL2), custom Fresnel volumetric beam & sea-fog refraction shaders, procedural Web Audio synthesis, and vanilla ES Modules.

## Gameplay Objective
Stranded at **Blackwater Point Lighthouse**, you must explore the storm-battered headland, calibrate rotating Fresnel beacon-prism arrays, outmaneuver an armored patrolling Sentry inside lantern-lit safe corridors, survive a **trailing shadow entity** that replays your exact movement path with a strict **3.0-second delay**, restore the final lighthouse beacon across three sequential prism chambers, and escape through the Northern Overlook.

---

## Controls

| Action | Input |
|---|---|
| Move / Strafe | `W` `A` `S` `D` |
| Camera Look | Mouse (Click viewport for Pointer Lock) |
| Run | Hold `Shift` (consumes Stamina) |
| Jump | `Space` |
| Crouch | Hold `Ctrl` (stays crouched under low clearance) |
| Interact / Enter or Exit Prism | `E` |
| Rotate Selected Prism | `A` (Anticlockwise) / `D` (Clockwise) or Arrow Left/Right |
| Reset Selected Prism Angle | `R` |
| Reset Active Chamber Puzzle | `Backspace` (or Pause → Reset Chamber Puzzle) |
| Pause / Exit Prism Mode | `Esc` |
| Toggle Developer Telemetry | `F9` |

---

## Five-Level Campaign Progression

1. **Level 1 – Lighthouse Entrance** (`Low`): Coastal arrival, first-person movement exploration, and reaching the lighthouse entrance hall.
2. **Level 2 – Beacon Prism Mechanism** (`Moderate`): Interactive Fresnel prism rotation (`E`, `A`/`D`, `R`), directional beams, mirror reflection, and solving the first central beacon alignment puzzle to unlock the North Exit Door.
3. **Level 3 – Sentry Patrol** (`Elevated`): Waypoint-patrolling Sentry AI with vision-cone & wall-occluded line-of-sight detection, balanced by safe corridor sanctuary zones leading north.
4. **Level 4 – Trailing Shadow Horror** (`High`): Dynamic coastal sea fog and optical refraction bands paired with the Sentry and the 3.0-second delayed Trailing Shadow following your recorded trajectory.
5. **Level 5 – Final Lighthouse Escape** (`Extreme`): Three sequential North Wing prism chambers (`The Refraction Vault`, `The Cross-Lens Gallery`, `The Fresnel Sanctuary`), final lighthouse beacon ignition, coastal illumination, escape route guidance (`REACH THE LIGHTHOUSE EXIT`), cinematic overlook camera sequence, and game completion.

---

## Main Gameplay Mechanics
- **Interactive Optical Prism Relays**: Multi-prism alignment with real-time `BeamTracer` occlusion, bronze reflectors, sequential relay power propagation (`AdvancedPuzzleManager`), and chamber checkpoints.
- **Sentry Patrol & Detection AI**: Configurable waypoint patrol (`loop` / `pingpong`), `PATROLLING` / `ALERT` / `RETURNING_TO_PATROL` states, raycast line-of-sight wall blocking, and smooth animations.
- **Safe Corridors**: Edge-triggered safe corridor trigger zones (`SafeZoneManager`) blocking Sentry detection without halting patrol AI, accompanied by soft beacon illumination and audio cues.
- **3.0-Second Delayed Trailing Shadow**: Timestamped polyline path buffer (`PlayerPathRecorder`, capped at 240 samples) driving a non-graphic translucent shadow entity with corner-accurate interpolation and pause anchoring.
- **Dynamic Sea-Fog Refraction**: Layered coastal sea fog and drifting refraction bands distorting beam shaders and diffusing shadow visibility smoothly.
- **Central Horror Audio (`HorrorAudioManager`)**: Procedural Web Audio engine with independent Master, Music, Environment, SFX, and Mute settings persisted in `localStorage`, positional `StereoPannerNode` entity cues, puzzle SFX, and beacon restoration harmony.
- **Save/Load Progression (`ProgressionManager`)**: Validates and persists unlocked/completed levels, active level, and puzzle checkpoints across sessions with confirmation-gated `New Game`.

---

## Installation & Running Locally

No external package manager or build step is required (Three.js r160 is vendored in `vendor/three/`).

### Prerequisites
- Python 3.10+ (for the local static ES module server & verification script)
- A WebGL2-capable modern browser (Chrome, Edge, or Firefox)

### Run the Game
1. Start the local HTTP server from the repository root:
   ```powershell
   python scripts/serve.py --port 8080
   ```
2. Open **`http://127.0.0.1:8080/`** in your browser.
3. Click **`01 PLAY GAME`** (or **`02 LEVEL SELECT`**) to begin.

---

## Testing Summary
- **Python Verification Suite**:
  ```powershell
  python -m unittest discover -s tests -p "run_tests.py" -v
  ```
- **Browser Test Suite** (Phases 1–20):
  Open **`http://127.0.0.1:8080/tests/test-runner.html`** in a browser to execute all 20 phase suites.
- Detailed QA execution metrics, viewport checks, bug fixes, and disposal observations are recorded in [FINAL_TEST_REPORT.md](FINAL_TEST_REPORT.md).

---

## Known Issues & Limitations
- Pointer Lock requires an explicit user click inside the gameplay canvas per browser security rules; automated test runners exercise camera/movement APIs directly without OS pointer capture.
- Web Audio synthesis unlocks only after an initial pointer or keyboard gesture in the browser (`AudioContext` autoplay policy).
- Local progression, audio/graphics settings, and puzzle checkpoints rely on browser `localStorage`; clearing site data or running in private/incognito sessions resets progress to defaults.
- No production bundler (`vite` / `webpack`) is configured; the application runs directly via native ES modules and vendored Three.js.

---

## Development Architecture
- **Tech Stack**: Vanilla ES Modules + Three.js (`vendor/three/three.module.min.js`), WebGL2 GLSL shaders, Web Audio API, Python `http.server` dev server.
- **Methodology**: 20 incremental phases following `Phase → Develop → Run → Test → Fix → Commit`.

## 20-Phase Roadmap & Progress

| Phase | Title | Status | Summary |
|------:|-------|--------|---------|
| 1 | Project Foundation, Test Harness & 3D Boot Scene | Completed | Git init, folder structure, README roadmap, dev server, automated test harness, and minimal coastal night 3D viewport |
| 2 | Main Menu Interface & Coastal Storm Backdrop | Completed | Cinematic horror Main Menu (Play, Level Select, Settings, Credits, Exit), animated storm ocean, sweeping lighthouse beam, procedural Web Audio |
| 3 | First-Person Player Controller & Collision Physics | Completed | Pointer-lock mouse look with adjustable sensitivity, WASD movement, sprint/stamina, jump/gravity, crouch with overhead clearance, AABB wall/floor collisions, footstep SFX, and ESC pause menu |
| 4 | Coastal Lighthouse Entrance Environment & Horror Atmosphere | Completed | Stone lighthouse exterior with windows/stairs/ajar door, keeper's outbuilding, entrance hall, dark stone corridors, furniture/barrels/crates, rocky cliffs, ocean/fog, shadows & flickering entrance lights |
| 5 | Interactive Fresnel Beacon-Prism Assemblies | Completed | 3 unique Fresnel prism pedestals (`prism-courtyard`, `prism-hall`, `prism-corridor`) with transparent glass lens/facets, metallic frame, rotatable stalk hierarchy, internal glow, proximity highlighting & `PRESS E TO INTERACT` prompt |
| 6 | Interactive Rotating Beacon-Prism Controls | Completed | Nearest-prism selection (`[E]`), smooth `A`/`D` anticlockwise/clockwise rotation (`±135°` limits), `[R]` angle reset, `[ESC]` exit, independent per-prism angles, Rotation UI readout & mechanical ratchet SFX |
| 7 | Directional Light Beam, Reflection & Volumetric Fog System | Completed | Per-prism directional SpotLights, deterministic AABB wall occlusion raytracer (`BeamTracer`), angled mirror reflectors (`ReflectorSurface`), custom GLSL volumetric fog beams (`BeamSystem`) with dirty-flag caching, and HUD beam telemetry |
| 8 | First Lighthouse Prism Alignment Puzzle | Completed | Central `BeaconReceiver` with 3 alignment indicators, `BeaconPuzzleManager` dual raycast+angular validation, North Exit Door unlock + next-area landing, session completion lock, puzzle HUD & completion audio |
| 9 | Sentry Enemy Character & Movement Controller | Completed | Tall humanoid 3D Sentry rig (`SentryCharacter`) with dark oilskin coat, gunmetal armor, shadowed hood & visor slit, smooth idle/walk/turn/stand animations, Sentry Corridor placement + 4 Phase 10 waypoints, collision-aware `SentryController`, and footstep/idle audio |
| 10 | Sentry Enemy Waypoint Patrol AI | Completed | 4 unique-ID patrol waypoints in Sentry Corridor, configurable `sentryPatrol` settings (`walkSpeed`, `waitDuration`, `mode`: `'loop'` / `'pingpong'`, `startWaypointIndex`, `enabled`), smooth turning, obstacle-blocked recovery, footstep/idle sync, and hidden-by-default `PatrolDebugVisuals` |
| 11 | Sentry Player Detection System | Completed | Configurable detection radius & forward vision cone (`SentryDetection`), `CollisionWorld` raycast line-of-sight wall occlusion, throttled checks (`checkInterval`), `PATROLLING` / `ALERT` / `RETURNING_TO_PATROL` state machine, smooth player-facing alert turn, `'alert'` animation & visual/audio cue, HUD alert indicator, and `F9` debug cone/radius/LOS overlay |
| 12 | Safe Corridor Mechanics | Completed | 4 configurable walkable safe corridor zones (`safe-vestibule`, `safe-east-corridor`, `safe-west-alcove`, `safe-north-sanctuary`), edge-triggered `SafeZoneManager`, Sentry detection protection without stopping patrol AI, beacon corridor lighting & reflective floor trims, auto-hiding `SAFE CORRIDOR` HUD cue, smooth ambient audio transition, preserved prism beams & puzzle, and `F9` debug zone bounds & ID labels |
| 13 | Trailing Shadow Horror Hazard | Completed | Non-graphic semi-transparent `TrailingShadow` entity (`id: 'trailing_shadow'`) with animated shader distortion aura and dark fog wisps, fixed-capacity `PlayerPathRecorder` skipping stationary duplicates, framerate-independent 3.0s delayed tracking (`TrailingShadowController`), smooth gliding/cornering without teleportation, low-volume ambient/movement audio, and full preservation of Sentry & Safe Corridor rules |
| 14 | Refined 3-Second Delayed Shadow Tracking | Completed | Chronological polyline cursor corner tracking in `TrailingShadowController` (no corner-cutting/sideways sliding), stationary pause anchor preservation in `PlayerPathRecorder`, jump/run/crouch/revisit stability across 20/30/60/120fps, and hidden-by-default `F9` developer shadow path, target marker, delta line, and HUD telemetry |
| 15 | Dynamic Sea-Fog Refraction Effects | Completed | Multi-layered drifting sea fog & 4 animated refraction bands (`SeaFogSystem`), optical beam bending/scattering inside bands without altering puzzle raytracing (`BeamSystem`), fog-responsive shadow diffusion & restoration preserving 3.0s delay (`TrailingShadow`), quality scaling, and hidden-by-default `F9` developer fog/refraction controls |
| 16 | Integrated Shadow & Sentry Horror Systems | Completed | Unified horror loop integrating Sentry AI, 3.0s Trailing Shadow, Safe Corridors, Sea-Fog attenuation on both entities (`SentryCharacter` & `TrailingShadow`), prism beams, deduplicated/pause-ducked audio cues (`MenuAudioEngine`), full `dispose()` cleanup, and unified `F9` developer telemetry |
| 17 | Advanced Lighthouse Prism Puzzles | Completed | Three sequential North Wing puzzle chambers (`adv-puzzle-1..3`: The Refraction Vault, Cross-Lens Gallery, and Fresnel Sanctuary) with relay-powered prisms (`R1-A -> R1-B`, `R2-A -> R2-B -> R2-C`, `R3-A -> R3-B -> R3-C -> Sanctuary Mirror`), stone baffle anti-shortcut geometry, locked chamber doors, per-room `Backspace`/Pause reset, and saved completion checkpoints |
| 18 | Five-Level Game Progression | Completed | Central `ProgressionManager` linking 5 main levels (`Lighthouse Entrance`, `Beacon Prism Mechanism`, `Sentry Patrol`, `Trailing Shadow Horror`, `Final Lighthouse Escape`), locked/unlocked/completed Level Select cards, `Continue Game` & confirmed `New Game` reset, animated level transitions with cleanup & duplicate-load guard, per-level system isolation, completion/game-complete screens, and validated `localStorage` persistence |
| 19 | Horror Audio & Final Escape Sequence | Completed | Central `HorrorAudioManager` with independent `musicVolume`, `environmentVolume`, `sfxVolume`, `masterVolume`, and mute controls, level-reactive horror score, mechanical/fog/room/creak environmental layers, positional `StereoPannerNode` entity audio for Sentry & Trailing Shadow, door/beam/beacon SFX, plus `FinalSequenceController` beacon ignition, coastal illumination, sea-fog reaction, escape route guidance (`REACH THE LIGHTHOUSE EXIT`), cinematic camera ending, and `LIGHTHOUSE RESTORED` / `GAME COMPLETED` completion screen with Replay, Main Menu, Credits, and total time |
| 20 | Final Testing, Bug Fixes, Optimization & Release Preparation | Completed | Full QA audit across Phases 1–20, E2E 5-level regression verification, DOM HUD string caching optimization, full geometry/material/texture/listener disposal fixes, responsive viewport verification (`1280x720`, `1024x768`, `768x640`), documentation update, and `FINAL_TEST_REPORT.md` release sign-off |

---

## Commit History
| Commit | Phase | Description |
|--------|-------|-------------|
| `ef162cc` | Phase 1 | Initialize project scaffold, vendored Three.js, and 20-phase roadmap |
| `bff41ff` | Phase 1 | Implement 3D boot viewport (`SceneBoot`), local server, and Phase 1 test suite |
| `67e6761` | Phase 2 | Add storm atmosphere, settings store, and procedural horror menu audio |
| `8785917` | Phase 2 | Implement cinematic Main Menu UI, sub-screens, and Phase 2 tests |
| `7b14861` | Phase 3 | Implement first-person player controller and movement mechanics. |
| `c1b63fe` | Phase 4 | Create atmospheric coastal lighthouse entrance environment. |
| `0dd143e` | Phase 5 | Add interactive Fresnel beacon prism assemblies. |
| `5898b1f` | Phase 6 | Implement interactive beacon prism rotation controls. |
| `148d8ae` | Phase 7 | Implement directional lighthouse light beam and reflection system. |
| `ff714a4` | Phase 8 | Implement first interactive lighthouse prism alignment puzzle. |
| `1f73382` | Phase 9 | Create 3D lighthouse sentry enemy character and movement controller. |
| `bb31a43` | Phase 10 | Implement sentry enemy waypoint patrol AI and debug visuals. |
| `f7bb22f` | Phase 11 | Implement sentry player detection and alert system. |
| `efe186f` | Phase 12 | Implement safe corridor mechanics and sanctuary zones. |
| `27613b9` | Phase 13 | Implement trailing shadow horror hazard with 3-second delayed tracking. |
| `956f232` | Phase 14 | Refine three-second delayed shadow tracking, corner following, and debug path telemetry. |
| `7057be0` | Phase 15 | Implement dynamic sea-fog system, refraction bands, and beam/shadow fog effects. |
| `a4103e4` | Phase 16 | Integrate shadow, sentry, safe corridor, sea-fog, and audio horror systems. |
| `3884839` | Phase 17 | Implement three sequential advanced North Wing lighthouse prism puzzle chambers. |
| `f5b07cb` | Phase 18 | Implement five-level game progression and save/load system. |
| `e854686` | Phase 19 | Implement horror audio manager and final lighthouse escape sequence. |
| Phase 20 | Phase 20 | Final QA audit, optimizations, disposal fixes, release documentation, and test report. |

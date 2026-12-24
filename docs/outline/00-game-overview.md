# Sideways — complete game outline

This is the map of the whole game, written for a new developer or a new Claude session picking the project up. It was produced by reading every file in `src/`, `tests/`, `tools/`, `index.html`, `css/style.css` and `sw.js` in full, driving the game headlessly to screenshot every screen (`docs/screens/`), and running the stage generator on 375 seeds. Deep detail per area:

| File | Covers |
|---|---|
| `01-ui-main.md` | Screen flow, every DOM id, `main.js` section map, localStorage keys, CSS, `window.__sideways`, UI bugs |
| `02-car-physics-audio.md` | Physics model, all six car specs, loft bodies and liveries, input, cameras, audio, retro rendering |
| `03-stages-terrain-weather.md` | Seed → stage pipeline, themes and seed ranges, editor codes, terrain and cliffs, street/country, hazards, weather |
| `04-modes-online-tests.md` | Career, podium, school, ghosts, leaderboard, achievements, multiplayer protocol, service worker, every test, tooling |

## 1. The game in one paragraph

Point-to-point rally time trials on procedurally generated stages, in a deliberately retro low-poly style (faceted meshes, low-res render target, Bayer dither, vertex wobble, scanlines). Every stage is a number: the same seed gives the same road for everyone, so times are comparable. Around that core sit modes (daily, classics, random, endurance, weekly championship and event, career seasons, practice, driving school, multiplayer), a garage with six made-up cars and liveries, a track editor with shareable `SW-` codes, ghosts, medals, achievements, a replay director, and a PWA shell so it installs and runs offline.

## 2. Tech shape

- **Runtime:** one `index.html`, `css/style.css`, ~40 ES modules in `src/` (~13k lines). Three.js 0.160 via an import map from jsDelivr. No bundler, no framework, no transpile. `python3 -m http.server` is the dev server.
- **Entry:** `src/main.js` (3,409 lines) owns the renderer, the frame loop, all DOM wiring, mode logic, collisions, replay, multiplayer flow and the `window.__sideways` test hook. Everything else is a library module that takes data and returns data or a `THREE.Group`.
- **Persistence:** `localStorage` under `sideways.*` keys. Shared data (leaderboard, ghosts) only exists on the claude.ai artifact copy via its `db` capability; on GitHub Pages everything is local.
- **Builds:** `tools/make-single.sh` → `dist/sideways.html` (esbuild bundle, inlined CSS, 436 KB). `tools/make-artifact.py` → claude.ai artifact files. `.github/workflows/pages.yml` deploys the raw repo to GitHub Pages on push.
- **Tests:** `tests/run.js`, 36 Playwright checks driven through `window.__sideways` with mocked gamepad, claude.ai room, PeerJS and db. `tests/bot.js` is an autopilot used for car balance.

## 3. Screen by screen (with what the screenshots show)

Screenshots: `docs/screens/desktop-*.png` (1280×720) and `docs/screens/phone-*.png` (844×390 landscape, touch).

| # | Screen | Desktop notes | Phone notes |
|---|---|---|---|
| 01 | **Title** (`#start`) | Logo, lede, big amber "Today's stage" tile, 2×4 + 3 mode tiles (Career, Classics, Random, Endurance / Multiplayer, Practice loop, Driving school), two rows of small buttons (Garage, Championship, Weekly event, Track editor, Past stages, Stats / Achievements 0/28, Settings, stage-code box + Paste + Drive), "How to drift" accordion. Fills the 720 px height exactly; no headroom. 3D start-gate scene behind. | Compact tier: logo and Today's stage on the left, mode buttons as a 3-column grid on the right with descriptions dropped. Fits 390 px. Dense but readable. |
| 02 | **Garage** | Car list left (locked car shown with padlock and unlock hint), 3D preview, four stat bars, Drive type, paint swatches (locked ones padlocked), wheel chips, style chips (locked padlocked), Custom chip opens the livery row. Back/Continue top right. | Car list becomes a chip row above the preview; everything still fits. Padlocks are the only "locked" signal; no "new" badge is visible. |
| 03 | **Career** | Season calendar (4 rallies, type, stage count, Next marker), championship table (You + 7 rivals with car), Service park with four upgrade cards and credits. Page scrolls below the fold at 720 px. | Same, scrolls. |
| 03c | **Classics** | Table of five fixed stages with best and medal. | Table. |
| 03 (champ) | **Championship** | Week label with weather theme ("Fog week"), 5 stages with Drive buttons, total, Continue. | Table. |
| 04 | **Settings** | Accordion groups: Driving (open), Display, Sound, Retro look, Controls. This is the same `.pause-settings` panel physically moved from the pause menu. | Same. |
| 05 | **Achievements** | 28 tiles, count in header. | Grid. |
| 06 | **Track editor** | Piece buttons (14), Undo/Clear, Scenery/Weather/Hills chips, live map, code with Copy, paste box with Load, Drive it. | Fits, chips wrap. |
| 07 | **Weekly event** | Week, stage, ends-in, top 20 table (empty on Pages). | |
| 08 | **Past stages** | Month calendar of daily seeds. | |
| 09 | **Stats** | Grid of lifetime numbers. | |
| 10 | **Multiplayer** | Status line ("Connecting players directly…"), diagnostic readout, racing name, Create private lobby, Lobby code + Join. On Pages it falls back to direct PeerJS connections after the 12 s claude.ai room timeout. | Fits. |
| 11 | **Random setup** | Type / scenery / weather / hills chips, Go. | |
| 13 | **Loading** | Stage name and a tip; progress bar is decorative (stage build blocks the main thread). | |
| 14–15 | **HUD** | Top-left stage name · code · car. Top-centre timer card with best/gold target and S1–S5 sector chips. Top-right minimap. Bottom-left key help (fades). Bottom-right gear + RPM bar + speed. Pace-note tiles appear under the timer. | Minimap moves top-left, CAM/RESET/pause buttons top-right, speedo top-right, steer buttons bottom-left, HB/BRAKE/GO bottom-right. Crowded but nothing overlaps (test 32 enforces). |
| 16 | **Pause** | Left column: Copy code, Resume, Back to checkpoint, Restart, Change car, Menu. Right: the settings accordion. | Settings column dominates; buttons column narrow. |
| 17 | **Finish** | Stage, FINISH, time, NEW BEST sticker, medal + next target, notes, Retry, Watch replay, Copy result, Copy code, Random stage, Change car, Menu; sector table right. Achievement banner overlays buttons when earned. | Stacks. |
| 18 | **Replay** | TV director with speed/camera/clip controls at the bottom. | |
| 19 | **Stage types** | Street circuit (dusk, buildings, palms, barriers, gantry), Mountain edge (rock wall + retaining wall left, parapet and drop right), Countryside (hedge and dry-stone wall lanes, telegraph poles), Night forest (headlight cone, beam dust). | Same. |

**Visual verdicts from the screenshots:** the art direction is consistent and strong (amber on near-black, Bungee headings, faceted world). The title screen has no spare vertical room on desktop and the pause menu is a long right column; the garage only signals "locked" (padlocks) and never "new"; the finish screen's achievement banner sits on top of the buttons; the loading bar lies. These match the pain points already listed in the UI/UX brief.

## 4. Systems map

```
seed ──► themes.pickTheme ─► weather.pickWeather ─► stagegen.generateStage ─► track.Road
                                                                                  │
   terrain.buildTerrain ◄── scenery.buildScenery ◄───────────────────────────────┤
   street / country / ledge dressing, tunnels, harbour, hazards, gates, trackside ┤
   surfaces.planSurfaces, pacenotes.buildPaceNotes, minimap.build ◄──────────────┘
                                                                                  │
 input.Input ─► main.stepPhysics (1/120 s) ─► car.CarPhysics.step ─► collide/hitBarriers/hitCars
                     │                                   │
                     ▼                                   ▼
            carModel / loftcar (body, dents)     audio.AudioEngine (engine, tyres, world)
            particles, tyremarks, camera.CameraRig, drone, retro.RetroPass
                     │
            run state ─► finishRun ─► best/ghost ─► stats ─► unlocks ─► leaderboard ─► career ─► mp ─► medal ─► achievements
```

Key invariants:
- **Seed is identity.** Same seed = same road, name, weather, surfaces, hazards, crowd. Changing any RNG draw order in generation changes every stage.
- **Road samples every 2 m** are the spine: physics, placement, pace notes, minimap and barriers all index into `road.px/py/pz/tx/tz/cum`.
- **Fixed-step physics** at 120 Hz with an accumulator; rendering runs as fast as it can (and keeps running behind menus).
- **Everything is a group under `stage.group`**; `loadStage` disposes the previous one.

## 5. Modes and how they differ

| Mode | Seed | Kind | Special behaviour |
|---|---|---|---|
| Daily | YYYYMMDD | `daily` | Launch date 2026-09-01; "Past stages" calendar |
| Classics | 5 fixed seeds | `classic` | Fixed medal distances; medals here unlock cars/paints |
| Random | 100000–999999 or a special range | `random` | Generator page picks type/theme/weather/hills |
| Endurance | 3e6+ | `endurance` | 5–8 km, sky/weather story changes along the stage, zoomed minimap |
| Championship | 1e6 + week | `champ` | 5 stages/week, total of bests, weather-themed weeks |
| Weekly event | special range from week number | `random` | One special-type stage per week, shared leaderboard |
| Career | special ranges per rally type | `random` + `careerRun` | Seasons of 4 rallies × 3 stages vs 7 simulated rivals, credits, upgrades, podium |
| Practice | fixed loop | `practice` | No clock, car hot-swap 1–6, driving school runs here |
| Multiplayer | host's choice | any | Grid start, live positions, optional collisions, standings |
| Editor | 7e6 + hash | `random` | `SW-` code registers the layout on this device |

## 6. Known bugs and debt (consolidated, found by reading — confirm before fixing)

**Dead or wrong logic**
1. `run.state === 'racing'` is never assigned (real value is `'running'`), so the hairpin handbrake assist pull, rough-ground rumble and endurance weather call-outs never fire. Tests set it by hand and so pass.
2. `car.shifted` stays true for the whole 0.16 s shift, so `gearPop`/`crackle` fire ~10× per shift.
3. `crash()` emits sparks then calls `dust.clear()`, wiping them.
4. Replays (and saved clips) have no engine or tyre audio.
5. Shared ghost colour is sent as `rgb(...)`; the uploader only accepts hex, so every shared ghost is the fallback blue.
6. Career upgrades leak into personal bests, leaderboard times and medals.
7. Career restart penalty is skipped by reload, DNF, or driving another stage first.
8. Championship medal targets ignore the week's weather override.

**Multiplayer**
9. "Change car" in the lobby opens the garage behind the lobby overlay.
10. Leaving a race via Menu leaves `mp.race` set: others never get your result and you skip the host's next race.
11. DNF in a race is a dead end (restart is blocked).
12. Host can start before a slow joiner registers; grid slots are computed per page and can clash.
13. Failed DirectNet join leaves `inLobby` true; `host_left` leaves you "in" a dead lobby.
14. Remote cars may stutter on DirectNet (position identity check vs value).
15. `mp_win` achievement can fire while others are still loading.

**UI**
16. Stale `careerRun` after Menu: "Next stage" on a later non-career finish runs career logic.
17. Enter on the title always starts today's stage regardless of focus.
18. Arrow keys can't move settings sliders (input.js preventDefault).
19. Esc on the welcome card doesn't mark it seen.
20. Driving school lessons 8–9 hard-code "C"/"T" even for rebound keys and touch.

**Stages**
21. Hazards can land inside tunnels or fords.
22. Cliff barrier has no distance limit: a car on an open bank gets snapped to the edge when a walled section begins.
23. Hills step abruptly at the `nearestRoad` search limit (64–96 m out).
24. Very long editor stages (80 long straights) coarsen the terrain grid until ground can cover the road.
25. River stages can exceed `maxGrade` because ford levelling runs after the clamp.
26. Retro mode adds a terrain `lump` that slightly changes off-road physics vs non-retro.

**Structure**
27. `main.js` holds all wiring; `finishRun` has nine jobs; page list duplicated in three places; `TYPE_BASE`, points table, `fmt`, `esc`, headlight constants, seed ranges all duplicated.
28. Adding a stage type, car, page, achievement or source file each touches 5–12 places (checklists in the deep outlines).
29. `rig.update` throws in drone camera mode if `rig.drone` is unset.
30. Tests default to a Chromium path that no longer exists here; use `CHROME_PATH=/opt/pw-browsers/chromium`.

## 7. Where things stand

- **Done and live:** everything in §1. All 36 tests passed at the last full run before this outline; the run after it is recorded in the commit message.
- **Unverified in the real world:** two people racing each other over PeerJS on the Pages link (the test mocks PeerJS).
- **Stale:** the claude.ai artifact copy (version 82) lacks direct-connection multiplayer; republishing it needs the artifact tools and was blocked last time by the permission classifier.
- **Backlog (BACKLOG.md):** more cars (buggy, Baja pickup, 90s saloon, safari 911-style coupé, Group B supercar), rally-raid open desert stage type, ElevenLabs co-driver voice (needs a key via environment secret), "crash-out" abusive co-driver pack (clean + explicit, explicit off by default), UI/UX overhaul, app-store packaging.

## 8. Owner's brief for the next session

**The owner's decision: the engine is good; redo the graphics.** The reason: "retro low-poly rally" has become a crowded look (the owner has seen around ten games like it), so the new visual direction must be distinctive, not a nicer version of the same thing. Start by proposing two or three clearly different directions with mock screenshots (e.g. PS1-era dithered textures and affine wobble pushed hard; a bold flat-colour poster/screen-print look with heavy outlines and halftone; a dusk-and-dust photographic look with real materials, volumetric light and film grain; or a hand-drawn/risograph look), and let the owner pick before touching code. Whatever is chosen, the cars and the HUD should carry a signature that is recognisable in a single frame.

The owner's read on the competition: they run worse engines but some look better. The gap is in four places, all cheap relative to what exists, and each should be a measurable step in the redo:
1. **Lighting and atmosphere.** Scenes are evenly lit under a flat sky dome. Add a low sun with long shadows (cascaded shadow map or at least a shadow camera that follows the car), real depth fog, time-of-day colour grading, and an HDR-ish exposure. This alone changes every stage.
2. **Materials and surface.** Everything is flat vertex colour. Add subtle gradients and grain, road ruts and a wet sheen in rain, dust and mud accumulating on the car body, a slight specular on paint.
3. **Camera and motion feel.** FOV kick under throttle, camera lag and roll on slides, lingering dust, edge speed lines or radial blur at high speed, a landing jolt.
4. **Post-processing.** Bloom on lamps, tail lights, fireworks and the sun; vignette; film grain; optional chromatic aberration; a proper colour LUT. Today `retro.js` only does dither and wobble.
Keep the retro pipeline as one selectable look rather than the only one, so the new look and the old one can be compared on the same stage.

**Cars first, and use Blender for as much as possible.** The owner's view is that the car models are the biggest single gap, and that a Blender MCP in the new session makes them cheap to fix. Anything that is geometry today (cars, wheels, trees, rocks, buildings, barriers, crowd, gantries, the armchair rider, the podium) is a candidate for modelling in Blender and loading as glTF; keep code generation only for what must be procedural (the road, terrain, hedges and walls that follow the road). Today every body is lofted in code (`src/loftcar.js`, driven by per-car profile tables in `src/carModel.js`); that was the best option without a modelling tool, and it is why the cars read as blocky. Plan:
1. Model each of the six cars in Blender via the MCP (low-poly but with real silhouettes, ~2–6k tris, flat-shaded, separate objects for body, each wheel, glass, lamps, spoiler), export glTF. **Wheels need the same treatment**: today they are extruded cylinders with a painted rim (`src/carModel.js` wheel styles Spoke/Dish/Mesh/Tarmac/Gold); model each wheel style in Blender as a real rim with depth, spokes and a tyre with a sidewall and tread, as separate glTF files so `setWheelStyle` can swap them on any car, and let them spin, steer and compress on their own axes. Rally tyres should visibly differ by surface (gravel block tread vs tarmac slick vs snow stud). with a vertex-colour or small palette texture, and keep the files in `assets/cars/`. Still no real brand names or logos on anything visible, and keep the made-up names.
2. Load with `GLTFLoader` from the same CDN as Three.js, inside a new `src/gltfcar.js` that returns the exact object `buildCarModel` returns today (`root body wheels paint setGlow setCockpit setColor dent repair setWheelStyle update dispose`), so physics, cameras, ghosts, multiplayer and the garage preview don't change. Dents can become a vertex displacement on the body mesh; liveries become a palette texture swap or per-material colour, so the livery editor keeps working.
3. Add the glTF files to `SHELL` in `sw.js` and to `tools/make-single.sh` (base64 inline for the single-file build), and preload them on the loading screen.
4. Then lighting, materials, camera feel and post-processing as above.
Tests 2 and 24 cover the car API; keep them green at each step. The physics, stage generator, modes and content stay. The target is a new visual layer: how the world, cars, lighting, materials, post-processing and HUD look. Treat the plan in §8b as background, not the task.

Where the look lives today (so the new session knows what to replace and what to keep):
- `src/retro.js`: the retro pipeline (low-res target, Bayer dither, vertex wobble, faceting, pixel textures). Swapping or extending this is the single biggest visual lever.
- `src/scenery.js`, `src/terrain.js`, `src/street.js`, `src/country.js`, `src/trackside.js`: all world geometry, vertex colours and tree/rock kits. Materials are mostly `MeshLambertMaterial`/`MeshStandardMaterial` with flat shading.
- `src/carModel.js`, `src/loftcar.js`: car bodies are lofted meshes; liveries are per-triangle material choices.
- `src/weather.js`, `setupWorld` in `scenery.js`: sky dome, sun, fog, rain and snow.
- `src/particles.js`, `src/tyremarks.js`: dust, sparks, splashes, marks.
- `css/style.css`, `index.html`: HUD and menus (fonts, colours, scanlines).
- Interfaces to keep so nothing else breaks: `buildScenery` returns `{group, terrain, obstacles}`; `terrain.heightAt`/`nearestRoad`; `buildCarModel(spec, opts)` API (`root body wheels paint setGlow setCockpit setColor dent repair setWheelStyle update dispose`); `stage.walls`/`wallSide`; `retro.render`/`setSize`; `window.__sideways` members. Tests 2, 10, 24 and 32 guard most of these.
- The `threejs-aaa-graphics-builder` and `threejs-3d-generator` skills in `.claude/skills/` exist for this kind of work.

## 8b. Background plan (lower priority than the graphics redo)

Do not rewrite the game. The engine, generator and content are sound and tested; a rewrite would throw away ~13k lines that work and every saved best/ghost keyed to the current generator. Continue the repo on the same branch, in this order:

1. **Stabilise (1 session).** Reproduce and fix the dead-logic bugs 1–8 and the multiplayer flow bugs 9–13. Add a test for `run.state` and for leaving a race. Fix the test Chromium path.
2. **Untangle `main.js` incrementally (ongoing, never as one big-bang refactor).** Pull `finishRun` into a `finish.js` pipeline, pages into a `pages.js` registry (one list, not three), multiplayer flow into `mpflow.js`, replay into `replay.js`. Each extraction is its own commit with the suite green.
3. **UI/UX pass** per the brief: compact title (two-tier menu), tabbed pause (Game / Settings), garage "new" badges and clearer locks, phone HUD spacing, real loading feedback (build the stage in chunks across frames), crash/DNF messages as cards not toasts.
4. **Content** from the backlog, cars first (cheapest, highest visible value), then the rally-raid stage (biggest change: needs a non-centreline progress model).
5. **Voice** once an ElevenLabs key exists as an environment secret.
6. **Republish** the claude.ai artifact so shared leaderboards match.

Why this order: fixes are cheap and make every later change safer; extraction before UI work keeps the UI pass from fighting a 3,400-line file; content last because it is additive.

How to work with Opus 5.6 on this repo (from Anthropic's Opus 5.6 prompting guidance, applied here): give it the whole task up front with the acceptance test named; let `CLAUDE.md` carry the standing rules and keep them short and non-prescriptive; ask for a plan sentence before tool calls; treat its own bug list as claims to verify, not instructions; use `medium` effort for routine fixes and `high`/`xhigh` only for the refactor and the rally-raid generator.

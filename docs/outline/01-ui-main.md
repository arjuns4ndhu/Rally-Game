# Sideways: UI and main.js technical outline

Files, all under the repo root:

| File | Lines | Notes |
|---|---|---|
| `index.html` | 554 | |
| `css/style.css` | 912 | |
| `src/main.js` | 3409 | One module scope, no exports |
| `src/menus.js` | 310 | HTML builders, garage preview, unlocks, classics and medals, championship weeks |

Line numbers are for commit b77f23e. Written from a full static read; bugs in section 7 are not reproduced.

## 1. State machine and screen flow

There is no single state variable. State is spread over five layers:

| Layer | Where | Values |
|---|---|---|
| Screen visibility | `hidden` attribute on each overlay | Source of truth for what shows |
| `document.body.dataset.ui` | `syncUI()` 1514, MutationObserver 1519-1523 | `loading, replay, pause, finish, menu, page, race`. Derived, in that priority order. Read by CSS only |
| `running`, `paused` | 971 | Booleans |
| `run.state` | 564 | `idle, countdown, running, free, finished, dnf`. `ready` is tested at 700 but never assigned |
| Mode context | `stage.kind`, `careerRun`, `mp.race`, `mp.hold`, `replay.on`, `flyover.on`, `school.active`, `pendingStart`, `starting`, `riderFall.on` | |

`stage.kind` values: `practice, daily, random, endurance, champ, classic`. Career, weekly event, editor and special-type stages all run as `random`; other checks tell them apart (`inCareerStage()`, `eventInfo().seed`, `CUSTOM_STAGES`, `specialOf()`).

### Flow

```
boot: loadStage('daily', today) 2504 -> rAF(frame) 2505 -> #start visible
      first visit only (no sideways.welcomed, stats.runs == 0): openPage('welcome') 3405

title #start
  +- modes -> pickThenStart(kind, seed) 3195
  |     toMenu() if running -> hidePages() -> pendingStart -> openGarage('pick') 3171
  |     #garage-go 3203 -> hidePages() -> launchStage(p) 3215
  |        needs building: #loading + tip, 2 rAFs, then start()
  |        same kind and seed: start() at once
  |     start() 973 -> loadStage() 215 (fresh) or restartRun() 642
  |        -> startPreview() 2571 (fresh, not practice, not mp) -> HUD on
  +- pages -> openPage(id) 3083 + renderX()
              closePages() 3095 (any [data-back], or Esc) -> #start

race: countdown -(cd<=0, updateRun 680)-> running -(5th checkpoint)-> finishRun() 725
      -> #finish after a 900 ms setTimeout (781)
```

`loadStage` always ends in `restartRun()`.

### Transitions

| Transition | Driver |
|---|---|
| Title to daily, endurance, practice | `btn-daily` 1182, `btn-endurance` 1242, `btn-practice` 1269 |
| Title to random | `btn-random` 1241 -> `renderGen()` 1202 -> `gen-go` 1235 -> `genSeed()` 1212 |
| Title to classics | `renderClassics()` 3352, table click 3369 |
| Title to weekly championship | `renderChamp()` 3330, `champ-continue` 3343, table click 3345 |
| Title to past stages | `renderCalendar()` 3307, `shiftMonth()` 3313, grid click 3322 |
| Title to weekly event | `eventInfo()` 2695, `renderEvent()` 2702, `event-go` 2720 |
| Title to driving school | `btn-school` 1273: `pickThenStart('practice')`, then `schoolNext = true`; `start()` calls `school.start()` |
| Stage code | `code-form` submit 1258 -> `parseStageCode`/`registerStage` or number -> `kindOfCode()` 1244 |
| Garage only | `openGarage('browse')` 3202. "Continue" with no `pendingStart` -> `closePages()` |
| Pause, resume | `setPaused()` 1007. Esc, touch II, pad Start, `btn-resume` |
| Restart | `restartKey()` 1176: blocked in MP, `resetCar()` in practice, otherwise `restartRun()` |
| Checkpoint reset | `resetCar()` 1014 -> `respawn()` 669 (+5 s). Also automatic when >50 m off road (80 m in practice) or stuck 4 s |
| Any to title | `toMenu()` 995 |
| Change car mid-stage | `changeCar()` 1292 -> garage -> same stage restarts |
| Finish buttons | `btn-next` 1280 (mp -> career -> champ), `btn-retry` 1278, `btn-new` 1289, `btn-replay` 1287, `btn-fmenu` 1290 |
| Replay | `startReplay()` 2340, `stopReplay()` 2359, `updateReplay()` 2399 (auto-ends 2 s after the run). Clips: `toggleClip()` 2288, 30 s maximum |
| Fly-over skip | `skipPreview` 2594: any keydown, pointerdown or pad event |
| DNF | `ejectRider()` 1992 (crash with a passenger) sets `dnf` -> `banner('PASSENGER LOST!')` -> `restartKey`. No finish card |

### Career

- `btn-career` 3060 -> `renderCareer()` 2968 -> `career-go` 3061 -> `startCareerStage()` 2998.
- Stage 0 of a rally goes through the garage. Stages 1 and 2 go straight to `launchStage`.
- `finishRun` -> `careerFinish()` 3007 (first finish only: `recordStage`, save) -> `showCareerFin()` 3019.
- `btn-next` -> `careerNext()` 3027 -> next stage, rally results (`#career`), or `showPodium()` 3034.
- `podium-go` commits `finishSeason().next`, saves, and opens `#career`.
- New career: `career-reset` 3065, two-tap confirm within 4 s.

### Multiplayer

- `btn-mp` 2937 -> `mpConnect()` 2758. Tries `Net` (claude.ai rooms), else swaps `net` for `DirectNet` (PeerJS).
- `mpCreate()` 2772 or `mpJoin()` 2780 -> `renderLobby()` 2903. Host edits setup through `mpPick()` 2728 and `mpSetSetup()` 2790.
- `mpStartRace()` 2791 publishes `race` in the host's presence. `net.onChange` 2852 on every page calls `mpEnter()` 2798.
- `restartRun` -> `mpOnGrid()` 2813 sets `st:'ready'` and holds the countdown via `mp.hold`.
- Host sets `race.go` when all are ready or after 15 s. `mpGo()` 2822 releases the hold.
- `mpFrame()` 2870 sends pose about every 66 ms, renders remote cars, and refreshes P1/P2 every 250 ms.
- Finish: `mpShowFin()` 2840 -> `btn-next` "Lobby" -> `mpToLobby()` 2826. Leave: `mpLeave()` 2789.
- Player `st`: `lobby, loading, ready, racing, done, dnf`.

### Editor, settings, achievements

- Editor: `renderEditor()` 2633 rebuilds, draws the map and saves on every change. `ed-go` 2683 -> `registerStage` -> `pickThenStart('random', seed)`. Needs 3 or more pieces and no self-crossing; 80-piece cap.
- Settings: `btn-settings` 2624 physically moves `.pause-settings` into `#settings-body`. `settingsHome()` 2623, called by `hidePages()`, puts it back.
- Achievements: `btn-ach` 2617 -> `checkAch()` + `renderAch()` 2608. Moments use `ach.earn(id)`.

### Keyboard and pad

- Keyboard handler 1469-1502: Esc, replay keys, then `?` tuning, N map, M mute. Off-track: Enter. Driving: C, G, R, T, 1-6 (car, practice only).
- Bound drive keys win over hotkeys (`isDriveKey`).
- Pad handler 1600-1634, with spatial focus in `padMove()` 1580 over the top layer from `menuLayer()` 1574 (`MENU_LAYERS` order).

## 2. DOM ids and dependants

All ids are looked up with `$()` in main.js. No other `src` module looks up ids; they receive elements from main.js. Every `$('literal')` in main.js exists in the HTML except `err-box`, which is created at runtime. `#gen-type/theme/weather/hills` are looked up dynamically as `'gen-' + k`.

| Area | Ids | Used by |
|---|---|---|
| Canvases | `game`, `minimap`, `garage-view`, `podium-canvas`, `ed-map` | Renderer 72, `MiniMap` 88, `GaragePreview` 3082, `Podium` 2964, `renderEditor` |
| Overlays | `start, loading, pause, finish, podium, rotate, debug` + 13 pages: `garage, past, champ, statsview, classics, randomgen, welcome, career, mp, event, editor, settings, ach` | `syncUI`, `hidePages`, `menuLayer`, `resize` (`rotate`) |
| HUD root | `hud`, `hud-timing`, `hud-help`, `help-drive` | `start`, `toMenu`, `refreshStageHud`, `flashHelp`, `renderKeys` |
| HUD live | `hud-speed, hud-gear, hud-rpm, hud-time, hud-gap, hud-drift, hud-drift-val` | `updateHud` 891 (30 Hz). Builds 20 `<i>` in `hud-rpm` |
| HUD stage | `hud-stage, hud-best, hud-sectors, hud-car, hud-assist` | `refreshStageHud` 866, `setCar`, `setAssist`. `hud-sectors` must have 5 children (`SECTORS`) |
| HUD messages | `hud-note, hud-split, hud-count, hud-banner(-text,-btn), toast, hud-mp, hud-fps` | `CoDriver` callback 173, `showSplit`, `showCount`, `banner`, `toast`, `mpFrame`, `countFrame` |
| School | `school, school-step, school-text, school-bar` | Passed to `DrivingSchool` 1271 |
| Replay | `hud-replay, replay-time, rp-slow/play/fast/speed/auto/cam/clip, btn-replay-exit, clip-panel/video/save/share/close` | 2238-2413 |
| Touch | `touch, tc-drag, tc-knob, tc-tilt` | `input.bindTouch` (`[data-ctl]`, `[data-act]`), `input.bindDrag`, `setSteerMode` |
| Title | `btn-daily, daily-name, btn-career, career-sub, btn-classics, btn-random, btn-endurance, btn-mp, mp-sub, btn-practice, btn-school, btn-garage, btn-champ, btn-event, btn-editor, btn-past, btn-stats, btn-install, btn-ach, ach-count, btn-settings, code-form, code-in, btn-paste` | Listeners in each mode's section. `btn-school` and `btn-daily` are also `.click()`ed by the welcome card |
| Garage | `garage-for/back/go/cars/stats/paint/color/wheels/skin/skin-row/livery-row/peek/peek-why`, `liv-pattern/c1/c2/num` | `openGarage`, `renderGarage` 3128, peek functions 3234-3270. Delegated on `[data-car|paint|wheels|skin|liv]` |
| Random | `gen-*`, `gen-go` | `renderGen`; `[data-gen][data-v]` |
| Tables | `classics-table, champ-table/week/total/continue, cal-grid/month/prev/next, stats-grid, event-week/stage/ends/table/you/go, ach-grid, ach-sub` | Matching `renderX`; `[data-classic]`, `[data-champ]`, `[data-seed]` |
| Career | `career-eyebrow/last/cal/table/credits/shop/reset/go`, `podium-eyebrow/title/list/note/go` | `renderCareer`, `showPodium`; `[data-buy]` |
| Editor | `ed-pieces/undo/clear/theme/weather/hills/info/code/copy/load/in/go` | `renderEditor`; `[data-piece|edt|edw|edh]` |
| Multiplayer | `mp-status, mp-diag, mp-off, mp-entry, mp-nick, mp-create, mp-joinform, mp-code, mp-open, mp-lobby, mp-codeval, mp-copy, mp-players, mp-hostctl, mp-stage, mp-seedform, mp-seed, mp-coll, mp-setup, mp-leave, mp-car, mp-start` | `renderLobby`, `mpStatus`, listeners 2937-2961; `[data-joinlb|mps|coll]` |
| Pause | `pause-code, btn-pcopy, btn-resume, btn-reset, btn-restart, btn-pcar, btn-pmenu` | 1075, 1274-1298 |
| Settings | `opt-*` (+ `-val` outputs), `keybinds, keys-reset, settings-body` | 1304-1467, 1534-1559, 2510, 2566. Classes `.pause-settings`, `.set-group`, `.retro-sub` are JS hooks too |
| Finish | `fin-stage/time/newbest/medal/career/mp/unlock/prev/pen/splits`, `btn-next/retry/replay/share/fcopy/new/fcar/fmenu` | `finishRun`, `showCareerFin`, `mpShowFin` |
| Leaderboard | `fin-board, board-list, board-rank, board-name, board-nick, board-note` | `renderBoard` 1105 |
| Tuning | `dbg-read, dbg-sliders, dbg-reset` | `updateHud`, `buildSliders`, `resetTuning` |
| CSS only | `scanlines` | Toggled by `body.scanlines` |

`[data-back]` buttons all bind to `closePages` at 3100, once at load. Any added later need their own listener.

Order dependence: CSS `#btn-next[hidden] + #btn-retry` and `.picks .btn:nth-child(...)` rely on DOM order.

## 3. main.js, section by section

| Lines | Section |
|---|---|
| 1-46 | Imports, `$`. Retro settings read and `enableWobble()` (32-36) before any material compiles |
| 48-68 | `showError` and global error handlers (own-code errors only). `STEP = 1/120` |
| 70-109 | Renderer, scene, camera, long-lived helpers, headlights, `career`, `careerRun`, `mp`, `net`, `remote` |
| 111-162 | Graphics quality: `QUALITY`, `qualityLevel`, `watchFrameRate` (auto step-down below 40 fps over 4 s), `applyQuality` |
| 163-185 | Dust, tyre marks, audio, input, voice, pace-note callback |
| 187-392 | Stage: materials, `stage`, `disposeGroup`, `loadStage` (theme, weather, road, scenery, shortcuts, surfaces, gates, hazards, crowd, street/country/cliff, tunnels, minimap, notes) |
| 394-440 | Endurance sky: `planSky`, `updateSky` |
| 442-464 | Echo |
| 466-480 | Handbrake assist |
| 482-509 | Racing line assist |
| 510-561 | Car and garage state, livery, `placeOnRoad` |
| 563-578 | Timing: `run`, best load/save, `fmt`, `fmtDelta` |
| 580-640 | Ghost: `refreshGhost`, `ghostToLift`, `updateGhost` |
| 642-796 | Run lifecycle: `restartRun`, `respawn`, `updateRun`, `passCheckpoint`, `finishRun` |
| 798-816 | `setCar` |
| 818-918 | HUD: rpm, banner, toast, `stageLabel`, `stageMedal`, `refreshStageHud`, `updateHud` |
| 920-968 | Tuning sliders |
| 970-1090 | Game state: `start`, `toMenu`, `setPaused`, `resetCar`, countdown, share text, clipboard, stage codes |
| 1092-1174 | Shared leaderboard, race someone's ghost, live ghost gap |
| 1176-1303 | Mode buttons, random generator, stage codes, finish and pause buttons, daily label |
| 1304-1467 | Settings bindings (assist, mute, volume, feel, music, keys, touch size, co-driver, ghost, map, quality, retro, drone, scanlines) |
| 1469-1507 | Keyboard and touch actions |
| 1509-1537 | `syncUI`, key-help fade, settings accordion |
| 1539-1567 | Touch, tilt and drag steering |
| 1569-1634 | Controller and menu focus |
| 1636-1654 | Retro pass, `resize` |
| 1656-1724 | Dust, splash, tyre marks |
| 1726-2025 | Collisions, barriers, car-to-car, dents, knockable rocks and cacti, sparks, crash, passenger |
| 2027-2236 | `stepPhysics`, ground height, surfaces, landings |
| 2238-2413 | Replay, director, clip recording |
| 2415-2505 | `frame` loop, then boot |
| 2507-2523 | FPS readout |
| 2525-2540 | Service worker and install |
| 2542-2597 | Tips and fly-over |
| 2599-2624 | Achievements, settings page |
| 2626-2688 | Track editor |
| 2690-2720 | Weekly event |
| 2722-2961 | Multiplayer |
| 2963-3079 | Career and podium |
| 3081-3375 | Menu pages: open/close, unlock badges, garage, livery, `pickThenStart`, `launchStage`, peek, calendar, championship, classics, stats |
| 3377-3397 | `stepSim`, `window.__sideways` |
| 3398-3409 | Garage dot, welcome card |

`frame()` order: clamp dt to 0.1 s -> fps watch -> replay or fixed 120 Hz physics -> school -> dust and marks -> co-driver -> car model, ghost, world -> camera (replay, fly-over or rig) -> particles, crowd, echo, sky, fireworks -> `mpFrame` -> tunnel lights -> weather -> headlights -> audio -> HUD -> minimap -> `retro.render`. It also runs behind the menus.

### menus.js

- Unlocks 14-60: `SPECIAL_PAINTS`, `LOCKS`, `unlockState`.
- `GaragePreview` 77-157: its own WebGL renderer.
- HTML builders: garage, calendar, champ, stats, classics.
- Week logic 216-247. Classics and medals 283-300 (78/66/54 km/h average × `k`).

## 4. localStorage keys

| Key | Contents | Owner |
|---|---|---|
| `sideways.best.<seed>` | `{time, splits, car, date}` | main; read by menus |
| `sideways.ghost.<seed>`, `sideways.ghosts` | Encoded run; index, capped at 40 | ghost.js |
| `sideways.stats` | Lifetime totals | stats.js; also read raw at main 516 |
| `sideways.ach` | `{got, types}` | achievements.js |
| `sideways.career` | Career, `v: 1` | career.js |
| `sideways.garage` | `{car, color, wheels, skins, livery}` | main |
| `sideways.seen` | Unlock keys already seen | main |
| `sideways.editor`, `sideways.gen` | Editor draft; random-stage choices | main |
| `sideways.nick` | Racing name | leaderboard.js |
| `sideways.welcomed` | `'1'` | main |
| `sideways.keys`, `sideways.feel` | Bindings; `{sens, dead, rumble, hbAssist}` | input.js |
| `sideways.retro` | `{on, pixels, dither, wobble}` | main |
| `sideways.quality`, `sideways.autoq` | Choice; level learned by Auto | main |
| `sideways.assist` | `{on, level}` | main |
| `sideways.muted, volume, music, musicvol, codriver` | Sound | main |
| `sideways.ghostOn, map, drone, fps, preview, bigtouch, steer` | Toggles, steering mode | main |

The scanlines toggle (`opt-scan`, 1467) is not saved. Nearly all access is wrapped in try/catch; `renderChamp` 3338 is an unguarded read.

## 5. CSS architecture

- **Tokens** (`:root`, 5-27): `--ink #0b0d12`, `--panel`, `--hud-panel`, `--line`, `--text #f1e9da`, `--muted #9a958a`, `--accent #ffb000`, `--hot #ff5a36`, `--good #47e08a`, `--bad #ff4d5e`, `--pad`, `--gap`, `--page-logo`, `--safe-t/r/b/l`.
- **Fonts**: Bungee (`--font-display`), Chakra Petch (`--font-ui`), from Google Fonts.
- **Shared**: `.btn/.btn-primary/.btn-sm/.btn-danger`, `.eyebrow`, `.logo` (skewed, hard shadow), `.lede`, `.hint`, `.check`, `.chip`, `.lbl`.
- **Layout**: `.overlay` (fixed, 100dvh, z 30) holds `.title-card`, `.panel(.narrow)`, `.pause-card` or `.fin-card`. Tables use `.champ-table`. Button rows use `.champ-foot`.
- **z-index**: HUD 10, touch 20, tuning 25, overlays 30, mute 40, toast 45, scanlines 50, error box 100. All overlays tie at 30, so DOM order decides.
- **Body hooks**: `data-ui`, `data-steer`, `.touch`, `.pad`, `.big-touch`, `.scanlines`, `.replaying`.
- **HUD**: `.hud-stack` stacks timer, school, pace note and split. `:has()` hides notes, splits and toast behind the banner or countdown (265-267).
- **Breakpoints**: compact tier `max-height: 500px` (634, plus 799 and 894); very short `max-height: 360px` (738); widths 860, 760, 700 and 640 px. Two-column title foot needs min 701 × 501.
- **Phone**: `body.touch` rules 341-351 and 752-759 (map top-left, HUD column scaled 0.74, speedo top-right at 0.56, at most 3 pace-note children). `#rotate` shows for touch in portrait, set in `resize()`.
- **Compact tier side effects**: hides `.page .hint`, tips box and title-pick descriptions. Hides the mute button on page, finish, pause and loading.
- **Retro look**: CSS does only scanlines and a slight canvas filter. The rest is WebGL in `retro.js`: low-res target (360/240 lines), Bayer dithering, faceted meshes, blocky textures, vertex snap to 200 × 112. Retro and wobble toggles reload the page.
- Later feature blocks (761-912) are appended after the compact tier, so at equal specificity they override it.

## 6. window.__sideways (3390-3397)

Set at the end of module evaluation. `tests/run.js` waits for it.

- **Control**: `start, loadStage, stepSim(seconds, inp), placeOnRoad, finishRun, setAssist, updateSky, auto, forceWeather`. `auto` is a function returning input; it replaces the player. `forceWeather` is read by `loadStage`.
- **State**: `run, stage, road, terrain, surface, best, weather, skyPlan, surfPlan, shortcuts, onShortcut, sharpCorners, hazards, trackside, harbour, obGrid, obstacleCount, flying, lineMesh, riderFall, echo`.
- **Objects**: `renderer, scene, camera, rig, drone, car, model, ghostModel, input, marks, assist, recorder, codriver, board, FEEL, TUNE, CARS, HAZARD_DEBUG`.
- **Physics**: `collide, hitBarriers, crash, onLanding, handbrakeAssist, measureEcho, worldGround, inTunnelAt`.
- **Replay**: `replay, startReplay, stopReplay, replayCam, toggleClip, clip, flyover, loadGhost, raceGhostOf`.
- **Multiplayer**: `net, mp, mpActive, mpCreate, mpJoin, mpStartRace, mpToLobby, remote`.
- **Career**: `career` (get/set), `careerRun, startCareerStage, careerNext, showPodium, renderCareer`.

It ships in production builds. Fly-over and service worker are off under `navigator.webdriver`, so tests do not cover them by default.

## 7. Fragile, duplicated, hard to extend

### Likely bugs (from reading, not reproduced)

1. **`run.state === 'racing'` is never true** (416, 471, 2079). `'racing'` is a multiplayer `st` value; the run state is `'running'`. As a result the hairpin handbrake assist never fires (only `car.spinCatch` still works), endurance weather call-outs never show, and off-road rumble never plays.
2. **"Change car" in the lobby opens behind the lobby.** `mp-car` 2949 calls `openGarage('browse')`, which hides only `#start`. `#mp` stays open, has the same z-index and comes later in the DOM. "Continue" then lands on the title.
3. **Stale `careerRun`.** Only `careerNext()` and `mpEnter()` clear it. Finish a career stage, choose Menu, then finish a championship stage: "Next stage" (1283) runs `careerNext()` instead.
4. **Leaving a multiplayer race through Menu does not end it.** `toMenu()` leaves `mp.race` set, so `mpFrame` keeps sending `racing`. Others never see a final result, and line 2858 makes that player skip the host's next race.
5. **Multiplayer DNF is a dead end.** The banner's action is `restartKey()`, which refuses in a race. The only way out is pause -> Menu, which leads to item 4.
6. **Career restart penalty can be avoided.** It applies only when `run.state === 'running'` and `run.liveSeed` matches (645). A DNF, loading another stage first, or reloading the page skips it.
7. **Career upgrades count for shared times.** `finishRun` saves and submits best times set with an upgraded car.
8. **Shared ghosts lose their colour.** 745 sends `getStyle()` (`rgb(...)`); `submitGhost` accepts only hex, so it falls back to `#9fe3ff`.
9. **Enter on the title always starts today's stage** (1487), even with another button focused.
10. **Arrow keys cannot move settings sliders**: `input.js` calls `preventDefault` on them for range inputs.
11. **Esc on the welcome card** closes it without saving `sideways.welcomed`, so it returns next visit until a run is started.

### Duplication

- Page list in three places: `PAGES` 1513, `MENU_LAYERS` 1573, literal in `hidePages` 3091. `podium` is only in `MENU_LAYERS`, so `data-ui` reads `menu` on the podium.
- `TYPE_BASE` in main 1211 and career.js. Points table in career.js `POINTS` and main 2984.
- `fmt` (main) and `fmtTime` (menus). `esc` in both. Best-time reads in `loadBest`, `bestFor`, `renderEvent`, `renderChamp`, `localBests`.
- Headlight values 140/35 at 235 and 409. Wet-gravel formulas in `loadStage` and `updateSky`.
- Titles: `stageLabel` 847 and `stageTitle` 3182. Random-seed ranges in `start`, `genSeed`, `mpPick`.
- Camera and line-assist actions are repeated in the key, touch and pad handlers.

### Structural

- **Evaluation order matters.** The boot `loadStage` at 2504 runs before `flyover`, `ach`, `esc`, `preview` and `peek` are initialised. Touching any of them from the boot path throws a TDZ error.
- `finishRun` mixes saving, unlocks, leaderboard, career, multiplayer, achievements and DOM. A new mode means editing it, `btn-next`, `stageLabel`, `stageTitle` and `kindOfCode`.
- Stage identity is the seed number range alone. New types need a free range and changes in themes.js, `TYPE_BASE` (both), `GEN`, `MP_STAGES`, `EVENT_TYPES` and career types.
- `SECTORS = 5` is also hard-coded in the HTML, in `[1,2,3,4]` at 277, and in saved splits.
- `#hud-count` is shared by countdown, fly-over and "waiting for players", each toggling classes by hand.
- `btn-next` and `btn-retry` are reused by championship, career and multiplayer through label and `hidden` changes.
- Building a stage blocks the main thread. The loading bar is decorative.
- Up to three WebGL contexts can exist: game, garage, podium.
- `retroSet` (32) runs between import statements. Imports are hoisted, so the visual order is misleading.
- Dead or unused: `run.state 'ready'`, `.hud-tl .brand` (always hidden), voice mode (no UI option).

### Checklist: adding a page

1. Add the `.overlay.page` markup with a `[data-back]` button.
2. Add its id to `PAGES`, `MENU_LAYERS` and `hidePages`.
3. Add the title button and check the `.picks` / `.menu-row` rules in the default, 700 px and 500 px-high tiers.
4. Write `renderX()` and call it after `openPage()`.

### Checklist: adding a source file

1. Add it to `SHELL` in `sw.js` and bump `VERSION`.
2. Rebuild `dist/sideways.html` with `sh tools/make-single.sh`.
3. Keep the exact `<link href="css/style.css">` and `<script src="src/main.js">` strings in `index.html`; the build tools replace them literally.

The service worker serves the cached copy first, so returning players see a new deploy one load late.

# Sideways: modes, online, voice, PWA, tests, tooling

All paths are under the repo root. The modules are mostly pure logic. Nearly all wiring is in `src/main.js` (3409 lines), so "where triggered" usually means there. Written from a full static read; nothing was run.

## 0. Shared concepts

### Run state (`run` in main.js)
- States: `idle`, `countdown`, `ready`, `running`, `finished`, `dnf`, `free` (practice). Tests also set `racing` and `bot`.
- Constants: `SECTORS = 5`, `PENALTY = 5` s per respawn, countdown `run.cd = 3.8`.

Flow:

| Step | Function | What it does |
|---|---|---|
| 1 | `pickThenStart(kind, seed)` | Opens the garage |
| 2 | `launchStage(p)` | Shows the loading screen and waits two animation frames |
| 3 | `start()` | Calls `loadStage()`, or `restartRun()` if it's the same stage |
| 4 | `updateRun()` | Runs the countdown and the clock |
| 5 | `passCheckpoint()` | Records a split. The fifth calls `finishRun()` |

`finishRun()` is the hub. In order, it handles:
1. saving the best and ghost
2. `stats.finish`
3. unlocks
4. leaderboard and ghost upload
5. career
6. multiplayer
7. medal
8. achievements

### Stage seeds

| Seed | Kind |
|---|---|
| 100000–999999 | `random` gravel |
| 1e6–2e6 | `champ` |
| 3e6–4e6 | `endurance` |
| 4.0e6 tarmac, 4.3e6 night, 4.6e6 river, 4.9e6 street, 5.2e6 country, 5.5e6 cliff (300k each) | `random`; type from `specialOf(seed)` |
| 7e6 + (FNV hash % 1e6) | `random`, editor stage held in the `CUSTOM_STAGES` map |
| YYYYMMDD, from `LAUNCH = 20260901` | `daily` |
| 900031, 900122, 900228, 900016, 900151 | `classic` |

`kindOfCode(n)` maps a number to its kind. Classics are checked first.

### localStorage keys
- **Progress:** `sideways.career`, `.best.<seed>`, `.ghost.<seed>`, `.ghosts` (LRU index), `.stats`, `.ach`, `.nick`, `.seen` (unlock badges), `.welcomed`
- **Setup:** `.garage`, `.gen`, `.editor`, `.keys`, `.feel`, `.retro`, `.assist`
- **Options:** `.quality`, `.autoq`, `.codriver`, `.ghostOn`, `.map`, `.drone`, `.steer`, `.bigtouch`, `.fps`, `.preview`, `.muted`, `.volume`, `.musicvol`, `.music`

## 1. Career (`src/career.js`; UI in main.js ~2963–3080)

### Structure
- A season is 4 rallies of 3 stages, against 7 rivals (8 drivers in all).
- `TIERS` sets rival pace: Rookie 61, Pro 68, Legend 75 km/h.
- `seasonPlan(season)` is deterministic: `mulberry32(season*7477+12345)`.
- `RALLY_TYPES` cycles every 3 seasons:
  1. gravel, tarmac, gravel, night
  2. country, river, cliff, street
  3. night, street, country, cliff
- Names are drawn without repeats from 12 `RALLY_NAMES`. Three seeds per rally come from `TYPE_BASE` as `[base, span]`.

### Rivals

| id | Name | Car | skill | spread | risk |
|---|---|---|---|---|---|
| lind | K. Lindqvist | quadra | 1.06 | .018 | .04 |
| moreau | J. Moreau | vector | 1.04 | .022 | .06 |
| aalto | M. Aalto | stiletto | 1.02 | .03 | .10 |
| castel | R. Castellan | brute | 1.00 | .035 | .14 |
| okafor | T. Okafor | raider | .98 | .025 | .06 |
| brandt | S. Brandt | quadra | .96 | .03 | .08 |
| vance | E. Vance | pocket | .93 | .04 | .10 |

### Rival times: `rivalTime(rival, tier, {seed, dist, fords})`
- Base time is `dist / (pace/3.6 * stageK)`, then `/ skill * (1 + g*spread)`, where g is roughly normal in −3..3.
- With probability `risk`, add 6–22 s for a mistake.
- `stageK(seed, fords)` is theme × weather × 0.97 if there are fords:
  - Theme: forest 1, desert 1, alpine .97, autumn .95, snow .9, tarmac 1.1, nightwood .93, street 1.04, country .98, cliff 1.02
  - Weather: rain .93, snowfall .95, night .94, fog .95, dusk .99
- Times are fixed per stage, rival and tier. Rivals are numbers only; nothing drives on the road.

### Scoring: `recordStage(career, st, time)`
- Adds `restarts * RESTART_PENALTY` (10 s each), then ranks the stage and the running rally total with `classify()`.
- A stage win pays 100 credits (`STAGE_WIN_BONUS`).
- After the third stage:
  - `POINTS`: 25, 18, 15, 12, 10, 8, 6, 4
  - `RALLY_CREDITS`: 1000, 750, 600, 480, 380, 300, 220, 150
- Returns `{t, stagePos, rallyPos, rallyGap, rallyDone, award, seasonDone}`.
- `standings()` breaks a tie in the player's favour.

### Season end: `finishSeason()`
- First place promotes one tier (Legend is the cap) and adds a title.
- Season number, car, titles, credits and upgrades carry over. Points and results reset.

### Upgrades: `UPGRADES`, `buyUpgrade()`, `upgradedSpec()`

| Upgrade | Effect per level | Cost (L1/L2/L3) |
|---|---|---|
| engine | torque +4% | 450 / 900 / 1500 |
| tyres | muF and muR +2.5% | 400 / 800 / 1350 |
| suspension | offroad +0.08, steerSpeed +3% | 350 / 700 / 1200 |
| gearbox | finalDrive +2.5% | 300 / 650 / 1100 |

Upgrades belong to the team, not a car. `restartRun()` applies them only when `inCareerStage()` is true.

### Persistence
- `newCareer()` shape: `{v:1, season, tier, rally, stage, points, rallyTimes, rallyStages, restarts, results, car, credits, up}`. Later additions: `lastRally`, `showLast`, `titles`.
- `loadCareer()` checks only `v === 1`, an integer season and rally 0–4.
- `saveCareer()` runs on stage start, restart, finish, purchase and next season.

### Main.js flow
- `renderCareer` → `startCareerStage` → `careerFinish` → `showCareerFin` → `careerNext` → `showPodium`.
- The garage opens only for stage 1 of a rally. The first finish counts, and Retry is hidden.
- `#career-reset` needs two taps within 4 s, because `confirm()` is blocked inside claude.ai.

## 2. Podium and service park
- `src/podium.js`, class `Podium(canvas)`: `_init`, `show(cars)`, `start`, `stop`.
- It has its own WebGLRenderer, created on first use. The scene has 3 numbered steps (2nd, 1st, 3rd from left), spotlights, 420 instanced confetti pieces and a swaying camera aimed below the cars so the card doesn't cover them.
- `showPodium()` passes the top three, plays a fanfare and shows CHAMPION! or "Nth OVERALL". If you finish below 3rd, your row is added to the list.
- The next season is saved only when `#podium-go` is pressed. Reloading earlier just replays the finale.
- The service park has no 3D scene. It is the `#career-shop` list on the career page, open at any point between stages.

## 3. Driving school (`src/school.js`)
Class `DrivingSchool(els, keyName)`: `start`, `stop`, `note`, `render`, `update(dt, car, inp)`. `update` returns `'step'`, `'done'` or null. It runs on the practice loop, started through the `schoolNext` flag.

| # | Lesson | Passes when |
|---|---|---|
| 1 | Accelerate | reaches 50 km/h |
| 2 | Brake | brake > 0.5 used, then below 15 km/h |
| 3 | Weave | steer > 0.5 both ways, 2.5 s total, speed > 4 m/s |
| 4 | Handbrake turn | handbrake on and drift > 20° |
| 5 | Brake flick | no handbrake, drift > 17° within 1.2 s of braking |
| 6 | Hold a drift | 1 s above 14° with throttle > 0.3; resets below 7° |
| 7 | Jump | airTime > 0.35 s |
| 8 | Change camera | `note('camera')` |
| 9 | Reset car | `note('reset')` |

- There is a 1.1 s pause between steps, and the panel hides 6 s after the last.
- Progress isn't saved, and changing car restarts at step 1.
- Lessons 8 and 9 hard-code "C" and "T", so rebound keys and touch players see the wrong hint.

## 4. Ghosts, leaderboards, medals, event, stats

### Ghosts (`src/ghost.js`)
- `GhostRecorder.record(t, car)` samples at 20 Hz: `[t, x, y, z, yaw, pitch, roll]`.
- `encode`/`decode` store fixed-point, delta-coded integers with `SCALE [100,20,20,20,1000,1000,1000]`.
- `saveGhost`/`loadGhost` keep the 40 most recently saved stages (`MAX_GHOSTS`).
- `packGhost` halves the rate to 10 Hz for sharing. `unpackGhost` validates other people's data: at most 200,000 numbers, each |v| < 1e7, more than 10 samples.
- `samplePose` interpolates, and jumps across gaps over 0.5 s (respawns).
- In main.js, `refreshGhost()` prefers a chosen `rival`. Your own ghost must match the saved best within 0.05 s. There is no ghost in multiplayer.
- `ghostToLift()` converts heights to lift above today's ground. `ghostGap()` gives the live gap.

### Leaderboard (`src/leaderboard.js`)
- Works only where `window.claude.use('db')` and `use('user')` exist. Elsewhere it stays off, and only local bests exist.
- Documents:
  - `scores/<uid>` = `{nick, best: {"s<seed>": {t, car, at}}}`
  - `scores/<uid>/ghosts/s<seed>` = `{car, color, t, d}`
- `init()` watches up to 1000 player documents live. Times must be 5–3600 s.
- Methods: `top(seed, n)`, `rank`, `submit`, `submitGhost`, `fetchGhost`, `setNick`.
- `setNick` also uploads every saved local best. Without a nickname nothing is posted.
- Writes are queued one at a time. Codes `invalid_argument` or `not_granted` set `denied` (view-only) for the rest of the session.
- UI: `renderBoard()` shows the top 5 with **Race** buttons, which call `raceGhostOf()`.

### Medals (`src/menus.js`)
- `medalTimes(c, d)`: gold 78, silver 66, bronze 54 km/h, multiplied by `k`.
- The five `CLASSICS` have fixed `d` and `k`. Other stages use `stageMedal()`: real length and `stageK`.
- With no personal best, sector splits compare to gold pace.
- Only Classic medals count towards unlocks (`unlockState`, `LOCKS`, `SPECIAL_PAINTS`).

### Weekly event and championship
- `eventInfo(date)` in main.js picks the type from `EVENT_TYPES[weekNo % 6]` (street, cliff, country, tarmac, night, river).
- The seed is `TYPE_BASE + (weekNo*2654435761 >>> 0) % 300000`. Weeks start on Monday, local time.
- `renderEvent()` shows the top 20.
- The separate weekly **championship** (`weekInfo`, `champHTML`) is 5 stages scored on the total of your bests, with night, rain or fog weeks three weeks in four.

### Stats (`src/stats.js`)
- Fields: runs, finishes, dist, drift, air, crashes, bests, days, cars (metres per car).
- `drive()` runs every physics step and saves every 5 s of driving.

## 5. Achievements (`src/achievements.js`, 28 total)
API: `earn(id)`, `finishedType(type)`, `check(ctx)`, `list(ctx)`. State is `{got: {id: date}, types: []}`.

**Counted** (checked in `checkAch()` at finish, at page load and when the page opens):

| id | Goal |
|---|---|
| first_finish, finish_25, finish_100 | 1 / 25 / 100 finishes |
| days_7 | 7 different daily stages |
| bests_10 | 10 personal bests |
| dist_100 | 100 km driven |
| drift_10 | 10 km drifted |
| air_60 | 60 s in the air |
| crash_50 | 50 crashes |
| gold_1, brute, gold_5 | 1 / 3 / 5 Classic golds |
| world_tour | all 6 special stage types |

**Moments:**

| id | Trigger |
|---|---|
| clean | finish with no respawns |
| gold_any | gold on a non-Classic |
| street, cliff, country | finish that type (not editor stages) |
| endurance, builder, event | finish that kind of stage |
| designer | finish with the custom livery |
| big_air | airTime > 1.5 s while running (landing code) |
| rally_win | `careerFinish()` |
| champion, legend | `showPodium()` |
| mp_race | finish while `mpActive()` |
| mp_win | `mpShowFin()` |

Finish-based moments are skipped in practice.

## 6. Multiplayer (`src/multiplayer.js`; flow in main.js ~2722–2962)

### Model
There is no event stream. Each player publishes one small **presence** object, and the host's also carries `setup` and `race`.

| Field | Meaning |
|---|---|
| nick, car, color | identity |
| st | lobby, loading, ready, racing, done, dnf |
| rid | race id |
| p | `[x, y, z, yaw, pitch, roll]` |
| a | distance along the road |
| fin | finish time |
| host | true for the host |
| setup | `{type, seed, kind, collisions, code?}` |
| race | `{id, seed, kind, collisions, go, code?}` |
| lb | lobby code |

- `readPlayer()` and `readRace()` validate everything received.
- Codes: `newCode()` makes 6 characters without lookalikes. `cleanCode()` lowercases and allows up to 12. Joining needs at least 4.

### Net vs DirectNet (same interface)

| | `Net` | `DirectNet` |
|---|---|---|
| Transport | claude.ai `use('room')`, 12 s timeout | PeerJS 1.5.4, loaded from jsDelivr on demand |
| Topology | everyone in one page room, filtered by `lb` | star, through the host |
| Lobby address | presence tag | host peer id `sideways-rally-<code>` |
| Messages | presence patches | joiner→host `{t:'p', presence}`; host→all `{t:'all', all}` |
| Open-lobby list | yes (`#mp-open`) | no, a code is needed |
| Host leaves | lowest peer id takes over (`hostPeer`) | lobby ends with `host_left` |

`mpConnect()` tries `Net` first and swaps `net` to `DirectNet` at most once. The interface is `available`, `join`, `set`, `leave`, `inLobby`, `me`, `others`, `hostPeer`, `peers`, `room`, `code`, `onChange`, `onStatus`.

### Race flow
1. `mpCreate()` or `mpJoin(code)`.
2. The host edits with `mpSetSetup()`, then `mpStartRace()` publishes `race` with `go:false`.
3. Each page's `net.onChange` sees the new race id and calls `mpEnter()`. That registers an editor stage if there is a code, picks a grid slot from sorted peer ids and loads the stage.
4. `mpOnGrid()` places cars two abreast, rows 7 m apart, and sends `ready`. The countdown waits on `mp.hold`.
5. The host sends `go:true` when everyone in the race is ready, or after 15 s.
6. `mpFrame()` sends position about every 66 ms and updates the P1/P2 readout every 250 ms.
7. `mpStandings()` orders finishers by time, then runners by distance, then DNFs. `mpShowFin()` shows results, and `mpToLobby()` returns.

Restarts are blocked. T (checkpoint respawn) still works.

### Other cars and collisions
- `RemoteCars.update/render` draws each car 120 ms in the past, between received positions, with a name tag.
- Collisions default to **on**. `hitCars()` treats each car as two circles (radius 0.95 m, ±1.1 m) and moves only your own car; the other page does the same for its own.

### Error codes (`MP_ERRORS`)
`not_permitted`, `not_granted`, `revoked`, `limit_reached` (code already hosted), `not_found` (no such lobby, 10 s dial timeout), `host_left`, `upstream_error` (service or library unreachable), `invalid_argument`.

### What the tests mock
- **claude.ai rooms:** a fake `window.claude.use('room')` over `BroadcastChannel`. Named rooms deliberately throw.
- **PeerJS:** a fake `window.Peer` over `BroadcastChannel`, so the real library, its broker and NAT traversal are never tested.
- Both use two pages in one browser. Three or more players, host departure, `limit_reached` and the 15 s forced start are untested.
- Real two-person play is unconfirmed.

## 7. Pace notes and co-driver voice

### Notes: `buildPaceNotes(road, {start, finish})` in `src/pacenotes.js`
- Curvature is measured over a window of 5 samples each side. A corner starts at radius < 160 m, continues to 200 m and must be longer than 12 m.
- Grades by minimum radius: hairpin <18, 1 <28, 2 <42, 3 <60, 4 <85, 5 <115, 6 <160.
- Modifiers: `long` (>70 m, not hairpins), `tightens`, `opens`, `don't cut` (every hairpin).
- Other notes: jump, crest, tunnel, ford, finish (point-to-point stages only).
- `callDistance(gap)`: under 22 m "into"; 22–40 m nothing; then 50, 80, 100, 150, 200, 250, 300.
- Each note has `kind, dir, grade, mods, at, end, apex, text, say, dist, linked`.

### Display
- `CoDriver`: `load`, `seek`, `update(along, speed)`. It calls 70–230 m ahead (`speed*3+40`) and groups up to three "into" notes.
- `src/paceicons.js`: `notesHTML(list)` builds tiles. `arrowSVG(dir, grade)` bends the arrow by severity (25° for 6, up to 180° for a hairpin). `ICONS` covers jump, crest, ford, tunnel, finish. `severity()` colours tiles calm, warn or danger.

### Voice (`src/voice.js`, `CoDriverVoice`)
- `loadClips('voice/')` reads `voice/manifest.json` (`{phrases: {phrase: file}}`) and decodes every clip.
- `speak(text)` splits on commas. If **every** phrase has a clip, it plays them with 40 ms gaps through `audio.sfxBus`. Otherwise the whole call uses browser speech (en-GB preferred, rate 1.3).
- **It is switched off today.** There is no `voice/` folder, `#opt-codriver` offers only signs and off, and startup restores only `off`.
- To turn it on: make the clips per the SKILL.md, add a "voice" option to `index.html`, and restore a saved `voice` mode in main.js.
- `tools/voice-lines.json` lists 31 phrases with `phrase`, `file` and `speak`.

## 8. Service worker and PWA
- `sw.js` has `VERSION = 'sideways-v7'` and a hand-kept `SHELL` list: every `src/*.js`, CSS, manifest, two icons, Three.js and the fonts CSS.
- **Install:** caches each file separately (one failure doesn't stop the rest), then `skipWaiting`. **Activate:** deletes other caches, then `clients.claim`.
- **Fetch:**
  - `/music/` is cache-first, with byte-range replies from `rangeFrom()`.
  - Everything else is served from cache and refreshed in the background, so an update appears on the **next** launch.
  - Only same-origin, jsDelivr and Google Fonts requests are handled.
- Registration (main.js ~2528) needs a manifest link, top-level window, https or localhost, and no `navigator.webdriver`.
- The manifest is fullscreen, landscape, with 192, 512 and maskable icons. `beforeinstallprompt` drives `#btn-install`.
- The artifact and single-file builds drop the manifest link, so they never register the worker.

## 9. Tests

### Running
```sh
NODE_PATH=$(npm root -g) node tests/run.js
ONLY="part of name" NODE_PATH=$(npm root -g) node tests/run.js
CHROME_PATH=/path/to/chrome node tests/run.js
```
It serves the repo with `python3 -m http.server` on port 8799 and uses software WebGL. The hook is `window.__sideways` (end of main.js). `check(name, fn)` records each result, and the exit code is 1 on any failure. Screenshots go to `tests/out-*.png` (gitignored).

### The 36 checks

| # | Name | Checks |
|---|---|---|
| 1 | boots with no errors and shows the welcome to a new player | no page errors; welcome appears once |
| 2 | every car builds in every style (and as a ghost, and in cockpit) | `buildCarModel` for every skin |
| 3 | every Works style comes with its own paint | first skin has `paint` |
| 4–9 | daily / classic / random / endurance / champ / practice stage builds | road >100 samples and >300 m |
| 10 | no rock, tree or prop reaches into the road (Classics + random) | 13 stages' obstacles clear the road |
| 11 | a stage starts from the menu and the clock runs | menu → garage → countdown → clock |
| 12 | a test driver finishes a Classic stage | bot on 900122 |
| 13 | a test driver finishes a tarmac stage and a river stage | bot on 4000123 and 4600123 |
| 14 | cars finish two Classics within 6% of each other | six cars' summed times |
| 15 | pause menu, copy stage code, paste stage code | clipboard both ways |
| 16 | random stage setup makes the stage you asked for | snow + night + flat |
| 17 | game controller drives and moves through menus | fake gamepad |
| 18 | steering sensitivity, dead zone, rumble and handbrake assist | `FEEL` settings take effect |
| 19 | endurance stages change weather and light along the way | sky plan followed and reset |
| 20 | crowd noise near spectators, echo between canyon walls | audio levels |
| 21 | replay director: speed, slow motion, cameras and a saved clip | half speed, 6 cameras, clip file |
| 22 | new stage types: tarmac, night forest, river crossings | theme, surface, fords and notes |
| 23 | career: a rally through the menus, points, then the season podium | rally, upgrade purchase, podium, promotion, reset |
| 24 | street circuit, countryside and mountain edge: barriers hold, tunnels light up, all drivable | walls, tunnel, bot runs, no ground through the road |
| 25 | weekly event: one special stage a week, the same for everyone | label text only |
| 26 | track editor: build a stage, share its code, drive it | code SW-801-sLrSjlRksHs |
| 27 | co-driver phrases are all in tools/voice-lines.json | phrases from 8 stages |
| 28 | achievements and title-screen settings | 3 earned; count is /28; panel moves back |
| 29 | phone drag steering gives analogue steer | drag value used |
| 30 | Auto graphics steps down when the frame rate is low | relies on slow software rendering |
| 31 | shared ghosts: a best run uploads, and another player's ghost can be raced | mocked db |
| 32 | phone and tablet layouts: nothing important overlaps (emulated devices) | 4 screen sizes |
| 33 | multiplayer: private lobby, grid start, see each other, collisions, results | mocked claude.ai room |
| 34 | multiplayer over direct connections (no claude.ai rooms): lobby, race, results | mocked PeerJS; wrong-code message |
| 35 | offline: installs a service worker, then boots with no connection | every src file is in `sw.js`; offline reload |
| 36 | no errors logged during the run | main page only |

### Balance bot (`tests/bot.js`)
- `window.__bot(carId, kind, seed, {sign, gripK=0.82, maxT=400})` steers at a point ahead and brakes for the slowest corner in range. It lifts for bumps, eases off in slides and steps at 1/30 s.
- Returns `{car, t, off, done, far, finish, vmax, trace}`.
- Tests pass `sign: -1`, which the steering direction needs.
- BACKLOG wants new cars within about 1%, but the test allows 6%.

## 10. Build, publish, Pages
- **Dev:** `python3 -m http.server`. No build step. Three.js 0.160.0 comes through an import map.
- **`tools/make-single.sh [OUT]`:** bundles with esbuild 0.24.0 (via npx), inlines JS and CSS, drops the manifest, and copies `music/` and `voice/` alongside. `dist/` is committed.
- **`tools/make-artifact.py OUT_DIR`:** strips the page wrapper for claude.ai and adds `?v=<hash>` to local imports. Its regex matches only `from './x.js'`, so dynamic imports aren't tagged.
- **`.github/workflows/pages.yml`:** on push to main, master or `claude/bold-mccarthy-lr2iu2`, uploads the whole repo (`path: .`) and deploys. **It runs no tests.**
- The claude.ai artifact copy is stale. It is the only place the shared leaderboard works.

## 11. Fragile or hard to extend

### Likely bugs (found by reading; confirm before fixing)
1. **Shared ghosts lose their paint colour.** `finishRun()` sends `paint.color.getStyle()`, which Three.js returns as `rgb(...)`. `submitGhost()` accepts only `#hex`, so it falls back to `#9fe3ff`. Test 31 passes a hex colour, so it misses this. `'#' + color.getHexString()` would fix it.
2. **Career upgrades leak into shared results.** Career finishes still save the best, upload to the leaderboard and earn medals, using the upgraded car.
3. **The career restart penalty can be dodged.** It applies only if the same stage is still loaded and `running`. A page reload, driving another stage first, or a DNF avoids it.
4. **Remote cars may stutter on DirectNet.** Each host broadcast creates fresh arrays for everyone, and `RemoteCars.update` spots new positions by identity (`rc.last !== pl.pos`). Unchanged positions are stored as new samples. Compare values instead.
5. **The multiplayer start can race.** The host counts only players who have already published the race id, so it can say go before a slow joiner registers. Grid slots are worked out separately on each page and could clash. The 15 s fallback is checked only when presence changes.
6. **A failed DirectNet join leaves `inLobby` true**, because `this.peer` is set before the dial fails. The next join clears it. After `host_left` the player also stays "in" a dead lobby.
7. **Championship medal targets ignore themed weather.** `stageK` uses the seed's own weather, not the night, rain or fog week override.
8. **`mp_win` can come early.** It checks only that nobody is `racing`, so players still loading or ready don't block it.

### Structural limits
- `main.js` holds all UI, state and wiring. `finishRun()` has nine jobs, and mode checks (`inCareerStage`, `mpActive`, `stage.kind`) are scattered.
- **Adding a stage type** touches many places: `themes.js` (`specialOf`, labels), `TYPE_BASE` (copies in both main.js and career.js), `GEN`, `MP_STAGES`, `EVENT_TYPES`, `RALLY_TYPES`, `THEME_K` and the achievements. Changing `EVENT_TYPES` length reshuffles which type each week gets, past weeks included.
- **Adding a `src` file** means updating `SHELL` and `VERSION` in `sw.js`. Test 35 also hard-codes `sideways-v7`.
- **Adding a page** means updating both `MENU_LAYERS` and `hidePages()`.
- **Adding an achievement** breaks the `/28` in test 28.
- **Adding a rival:** the time hash uses only the id's first letter and length, so two ids sharing both get identical random rolls. Points and prizes cover 8 drivers, and "of 8" is hard-coded.
- **Changing stage generation** invalidates saved bests, ghosts, leaderboard times and Classic medal distances. Nothing records a generator version.
- Editor seeds hash into 1e6 values, so two designs can collide. An editor seed also means nothing until its code is registered on that device.
- Daily and weekly dates use local time, so players in different time zones change over at different moments.
- The leaderboard trusts clients (no anti-cheat) and reads at most 1000 players. `submit()` relies on the db merging nested `best` on update.
- DirectNet sends everyone's full state to everyone on every update, so traffic grows quickly with players. It depends on PeerJS's free public broker, and no TURN server is configured in the code.
- `loadCareer()` has no migration. A new field needs a default wherever it is read.
- Tests are slow and state-based. They cover no real GPU, Safari or real network. Some depend on earlier tests' state, so use `ONLY` with care.
- `CHROME` in tests/run.js defaults to a `chromium-1194` path; this container has `/opt/pw-browsers/chromium` (1243), so set `CHROME_PATH` or let Playwright look it up.
- README still describes the lobby header as claude.ai rooms in places.

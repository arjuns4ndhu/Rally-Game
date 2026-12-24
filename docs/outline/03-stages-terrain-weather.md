# Sideways: stage system technical outline

Paths are under `src/`. Written from a full read of stagegen.js, track.js, terrain.js, themes.js, scenery.js, trackside.js, hazards.js, gates.js, street.js, country.js, weather.js, minimap.js, rng.js (plus retro.js, surfaces.js and the parts of main.js, menus.js and career.js that use them). `generateStage` was run in Node on 375 seeds; results marked "measured" come from that. Nothing was run in a browser.

## 1. Seed to stage

### 1.1 Conventions
- Units are metres. The road is sampled about every 2 m (`DS = 2`).
- Heading `h`: forward is `(sin h, cos h)` in (x, z). **Left is `(tz, -tx)`.** Positive lateral and positive curvature both mean left.
- "Along" is horizontal distance from the road's start (`road.cum`).
- `rng.js` holds:
  - `mulberry32(seed)`, returning `rand()` with `.range(lo,hi)`, `.int(lo,hi)`, `.pick(arr)`, `.sign()`
  - `dateSeed(d)` (YYYYMMDD, local time zone) and `seedToDate(seed)`
  - `noise1D(rand,count)`, unused by these files
- Each subsystem derives its own RNG stream from the seed with different constants. Texture speckle, precipitation and fireworks use `Math.random` (cosmetic only).

### 1.2 Pipeline order: `loadStage(kind, seed)` in `main.js` (from about line 213)
1. Remove and `disposeGroup` the old stage.
2. `pickTheme(seed)` gives `{theme, hilliness}`. Practice uses forest and hilliness 1.
3. `pickWeather(seed, theme)`, then overrides in order: championship week theme, endurance `planSky`, debug `__sideways.forceWeather`.
4. `world.applyTheme(weatherTheme(theme, weather))`, then precipitation, headlights, road material and texture.
5. `generateStage(seed)`, `new Road(def.points, {width, closed:false})`, `applyBumps`, `applyFords`, `road.tunnels = def.tunnels`. Practice uses `createTestRoad()` and two fixed bumps.
6. `road.computeRacingLine()`, then `road.surfaces` (grip × theme × weather).
7. `findShortcuts` (not on street, country, cliff or practice).
8. `planHarbour` (street only). It must come before terrain because it carves the ground.
9. `buildScenery`, which calls `buildTerrain`. Returns `{group, terrain, obstacles}`.
10. `road.buildShoulders`, shortcut `Road`s and `buildShortcutMarkers`, `road.buildRibbon`.
11. `planSurfaces`, `buildSurfaces`, `buildFords` (`surfaces.js`).
12. Racing marks, `findSharpCorners`, `buildCornerWarnings`, `buildSign` boards for JUMP/CREST/WATER.
13. Start, finish and checkpoints, then `buildGate` gantries.
14. `buildHazards` (not on practice, classic or street).
15. `buildTrackside` (not practice), then the obstacle grid is rebuilt with the hay bales added.
16. Theme dressing: `buildStreet` + `buildHarbour`, or `buildCountry`, or `buildLedge`. These set `stage.walls` and `stage.wallSide`.
17. `buildTunnels` and TUNNEL signs.
18. `minimap.build`, `buildPaceNotes`, `restartRun`.

### 1.3 `generateStage(seed)` in `stagegen.js`
Returns:
```
{ seed, name, points:[[x,y,z]…], width, runout:70, counts, bumps, fords, tunnels, special, theme:<id>, hilliness }
```
- `width`: 9 street, 6 country, 7.5 everything else (practice loop 8, shortcuts 4.6).
- `bumps`: `{kind:'jump', at, h, up, down}` or `{kind:'crest', at, h, len}`
- `fords`: `{at, len, h (negative), width}`; `tunnels`: `{from, to}`

**Plan view: `tryGenerate(seed, salt)`**, up to 20 salts, then throws.
- Target length 2,000-3,000 m, or 5,000-8,000 m when `isEndurance(seed)`.
- A "turtle" lays 60 m straight, then random segments, then a 70 m run-out.
- `pickType` weights: straight .13, longstraight .08, sweeper .23, corner .22, hairpin .10, chicane .12, esses .12. No back-to-back hairpins, straights or long straights.
- `makeSegment(rand, type, dir)` returns a list of curvatures; `arc(R, angleDeg, dir)` eases in and out.

| Segment | Radius (m) | Angle (deg) / length |
|---|---|---|
| straight / longstraight | – | 30-110 / 110-150 m |
| sweeper | 70-160 | 25-70 |
| corner | 26-48 | 50-105 |
| hairpin | 11-15 | 160-185, with 50-80 m lead-in |
| chicane | 24-38 | 35-55, twice |
| esses | 40-70 | 35-60, three times |

- A wandering goal heading steers it; 68% of turns go toward the goal.
- Clearance: `CLEAR` 34 m between samples more than `NEIGHBOUR` 48 samples (96 m) apart, via a 24 m hash grid.
- 8 attempts per segment, then backtrack one segment. More than 60 failures abandons the salt.

**Elevation**
1. `makeBaseHeight(seed, theme.heightAmp * hilliness)`: value noise at 420 m and 170 m wavelengths.
2. Two smoothing passes of ±12 samples.
3. Grade clamp forward and backward at `theme.maxGrade`.
4. Three smoothing passes of ±5 samples.

**Features, in this order** (one shared RNG, `brand`, so order matters)
- **Jumps:** up to 3 (6 endurance), on straights of at least 95 m, h 1.0-1.45. Not within 120 m of the start, 160 m of the end or 120 m of another bump, nor on descents steeper than 4%.
- **Crests:** up to 3 (6 endurance), mid sweeper/esses, h 1.0-1.6.
- **Filters:** tarmac keeps at most 1 jump. Street and cliff have none, and crests are capped at 0.8. Custom stages use only the player's own.
- **Tunnels:** street one of 180-280 m plus a 50% chance of a 70-110 m one; cliff 60-120 and 50-90 m; tarmac one of 80-150 m. Kept 30 m from gates and bumps and 120 m from each other.
- **Fords (river):** aims for 2-4, on straight, gentle ground. The road is levelled ±18 samples around each.

`stageName(seed)` combines `NAME_A` + `NAME_B` + a theme word.

**Measured, 375 seeds:** no failures. Median 2-7 ms per call, worst 87 ms. Driven length about 2,000-3,070 m (endurance 5,148-7,456 m). One of 40 river stages got fewer than 2 fords. River grade reached 0.243, above its themes' `maxGrade` of 0.12-0.16, because ford levelling runs after the clamp.

### 1.4 `Road` class in `track.js`
`new Road(pts, {width=8, closed=false, spacing=2})` resamples a centripetal Catmull-Rom curve.

| Data | Meaning |
|---|---|
| `n`, `px py pz` | sample count and positions (Float32Array) |
| `tx tz` | horizontal unit tangent |
| `cum`, `length` | horizontal distance |
| `racing` | racing-line lateral offset per sample |
| `bumps fords tunnels surfaces` | attached features |
| `q` | **shared, reused** result of `nearest()`: `{i, along, lateral, y, tx, tz, dist}` |

| Method | Use |
|---|---|
| `nearest(x, z, hint=-1)` | closest point; hint scans ±40 samples, no hint scans everything |
| `indexAt(along)`, `idx(i)` | binary search; clamp or wrap |
| `applyBumps(bumps)`, `applyFords(fords)` | edit `py` in place |
| `findSharpCorners({maxRadius=17, minAngle=1.2})` | `[{entry, apex, exit, dir, radius, angle}]` |
| `computeRacingLine(margin=1.3)`, `racingAt(q)` | 460 relaxation passes + 6 smoothing passes |
| `surfaceAt(lateralAbs)` | gravel to the edge, verge for 1.8 m, then grass |
| `buildRibbon(width, yOffset, material, uvScale)` | road mesh |
| `buildShoulders(heightAt, inner, outer, material)` | strips from road edge to terrain |
| `buildOffsetStrip(offsetAt, width, yOffset, material, uvScale, from, to)` | decals, patches, brake marks |

Other exports: `SURFACES`, `gravelTexture(pal)`, `createTestRoad()`, `distToPolyline(pts, x, z)`, and `findShortcuts(road, {checkpoints, start, finish, max=2})`. A shortcut is 22-90 m across, saves at least 70 m with a gain ratio of 1.8 or more, never skips a checkpoint, and has a grade of 12% or less.

### 1.5 Surfaces (`surfaces.js`)
- Base grip: gravel 1.0, verge 0.92, grass 0.8, multiplied by weather grip; gravel and verge also by theme grip.
- `planSurfaces` adds 0-2 tarmac sections (140-320 m) and 3-8 patches (×1.8 when wet): mud/puddle, ice on snow, sand in desert. Sealed themes get only 6 puddles, and only in rain.
- `patchAt(plan, along, lat)` resolves fords, then tarmac, then patches.

## 2. Themes, stage types and codes

### 2.1 Themes (`THEMES`)

| Theme id | Label | Road grip | heightAmp | maxGrade | Flags | How reached |
|---|---|---|---|---|---|---|
| forest | Forest | 1.00 | 1.0 | .12 | | random, river |
| desert | Canyon | .97 | 1.3 | .12 | `mesas` | random |
| snow | Snow | .86 | 1.1 | .11 | | random |
| alpine | Alpine | 1.00 | 2.4 | .16 | `peaks` | random, river |
| autumn | Autumn | .93 | 1.1 | .12 | | random, river |
| tarmac | Tarmac | 1.12 | 1.3 | .13 | `sealed`, `lines` | special |
| street | Street | 1.12 | 0.9 | .11 | `street`, `sealed`, `lines` | special |
| country | Countryside | 1.06 | 0.8 | .10 | `patchwork`, `lanes`, `sealed` | special |
| cliff | Mountain edge | 1.10 | 1.6 | .12 | `cliff`, `sealed`, `lines` | special |
| nightwood | Night forest | .98 | 1.0 | .12 | tree density 1.9 | special |

`sealed` and `lines` sit in `theme.road`; the other flags are on the theme itself. Each theme also holds `sky`, `light`, `ground`, `road`, `trees` (weighted kinds), `treeDensity`, `rockDensity`, `rockColor`, `hills`, `hillAmp` and `names`.

`pickTheme(seed)` picks one of the five random themes, lets a special override it, and sets hilliness 0.6-1.6. River picks forest, autumn or alpine.

### 2.2 Seed ranges (`specialOf`, `isEndurance`, `kindOfCode`)

| Range | Stage |
|---|---|
| 100,000-999,999 | Random gravel |
| 900031, 900122, 900228, 900016, 900151 | Classics (inside the gravel range) |
| 1,000,000-1,999,999 | Championship: `1e6 + week*50 + k*10 + tweak` |
| 3,000,000-3,999,999 | Endurance |
| 4,000,000-4,299,999 | Tarmac |
| 4,300,000-4,599,999 | Night forest |
| 4,600,000-4,899,999 | River crossings |
| 4,900,000-5,199,999 | Street circuit |
| 5,200,000-5,499,999 | Countryside |
| 5,500,000-5,799,999 | Mountain edge |
| 7,000,000-7,999,999 | Editor stages, only once registered |
| 20260901 to today | Daily (date codes, `LAUNCH` onward) |

Anything else typed into the code box is rejected (below 100,000; 2.0-2.99M; 5.8-6.99M). `generateStage` itself does accept any number.

### 2.3 Editor codes
Format: `SW-<theme digit><weather digit><hills 0-3>-<pieces>`

- Theme digits 0-9: forest, desert, snow, alpine, autumn, tarmac, street, country, cliff, nightwood.
- Weather digits 0-5: clear, overcast, dusk, fog, rain, night.
- Hills 0-3 map to hilliness 0.45, 0.8, 1.15, 1.55.
- Pieces (1-80), lower case left / upper case right where paired: `s` straight 60 m, `S` 130 m, `l/r` sweeper, `L/R` corner, `h/H` hairpin, `c/C` chicane, `e/E` esses, `j` jump, `k` crest.

Flow:
1. `encodeStage(def)` builds the string.
2. `parseStageCode(text)` matches `/^SW-(\d)(\d)([0-3])-([sSlrLRhHcCeEjk]{1,80})$/` and returns null if invalid. It hashes the code (FNV-1a) into `seed = 7e6 + hash % 1e6`.
3. `registerStage(def)` puts it in the in-memory `CUSTOM_STAGES` map and returns the seed.
4. `pickTheme`, `pickWeather`, `specialOf`, `stageName` and `generateStage` all check that map first.
5. `layPieces(pieces)` lays fixed geometry; `selfCrossing(xs, zs)` (22 m) disables the editor's Drive button. Drive also needs at least 3 pieces.

Theme restrictions carry over: custom street, cliff and tarmac stages still get random tunnels. River is not available in the editor. The code box accepts a lower-case `sw-` prefix; the parser itself does not. The example in the `themes.js` comment (`SW-a1b2-scLhj`) is stale and does not parse. Multiplayer sends the `SW-` code with the seed so guests can register it.

## 3. Terrain

### 3.1 `buildTerrain(road, {seed, flat, grassMap, baseAmp, hillAmp, theme, carve})`
Returns `{mesh, heightAt, nearestRoad, seaY, cliffSide(i), cliffSteep(i), bounds, minH, maxH, meanH}`.

- **Grid:** road bounds + 420 m. Cell starts at 8 m and grows by 2 until each axis is at most 260 cells.
- **`nearestRoad(x, z)`** returns `{i, d}` from a 32 m hash, or null when no sample is in range (guaranteed out to 64 m; 128 m on cliffs).
- **Normal height:** road height − 0.6 in a flat corridor (`width/2 + 4`), blending over 40 m into base landform + `makeHillHeight` + retro `lump`.
- **`carve(x, z, h)`** is a hook that lowers the ground. Only the harbour uses it.
- **`heightAt`** interpolates on the mesh's actual triangles, so objects sit on what is drawn.
- **Colour:** vertex colours by height tint, country field patchwork (64 × 48 m), rock on steep slopes, alpine snow caps.

Base amplitude and seed must match `generateStage`, or road and land separate.

**Physics ground** is separate: `groundAt` and `worldGround` in `main.js` use the road height, then blend to `heightAt` over `SHOULDER = 3.6` m.

### 3.2 Mountain edge
- **Tilt:** a seed-derived direction `U` points uphill. `cliffSide(i)` is −1 to 1, positive when ground rises on the left, smoothed ±20 samples.
- **Steepness:** `cliffSteep(i)` is 0 (open bank) to 1 (sheer), from two sine waves along the road.
- **`cliffH(x, z)`:** the uphill rise and downhill drop scale with those values. It blends to a sloping plane between 90 and 125 m from the road. Sea level is the lowest road point − 45 m, and the ground apron becomes the sea.
- **Clamping:** sheer slopes start one grid cell beyond the barrier line. Then every grid point within `width/2 + 1.5 cells` of any road sample is held at or below road height − 0.6, so triangles cannot poke through the tarmac.
- **`buildLedge(road, {side, steep, tunnels})`** in `country.js` returns `{group, barrier, wallSide(i, s)}`:
  - Drop side: stone parapet, red/white rail and posts, 1.0 m past the road edge (`LEDGE`).
  - Both sides count as drop when `|side| < 0.15`.
  - Uphill, a 6.5 m retaining wall only where steepness > 0.5.
  - `wallSide` tells `hitBarriers` which sides are solid.
- **Galleries:** `buildTunnels` receives `openSide(t)`. The drop-side wall is replaced by a parapet, a lintel and pillars every 7 m.
- **Spectators:** `level: true` only allows people where the ground is within 2.5 m of road height.

## 4. Street and countryside

### 4.1 Street (`street.js`)
- **Helpers** (some shared with `country.js`): `merge`, `at(road, along, lat)`, `wallStrip`, `canvasTex`.
- **`buildStreet(road, {seed, tunnels, start, finish, groundY, night, harbour})`** returns `{group, nightMaterials, barrier}`. It builds steel barriers 0.55 m past the edge (`BARRIER_GAP`), a promenade, building blocks with lit windows, palms, lamps, and "SIDEWAYS GRAND PRIX" gantries with bunting.
- **Night glow** is fixed at load: 1 at night, 0.55 at dusk, otherwise 0.
- **`buildTunnels(road, tunnels, {rock, seed, openSide})`** builds the arched tube, walkways, hazard band, portals and lamps. Street tunnels have flats on top; tarmac and cliff have rocks. Inside, `main.js` turns headlights up to at least 110, hides rain and snow, and adds echo.
- **Harbour:** `planHarbour` finds a fairly straight 190 m stretch for a 190 × 80 m basin and **may return null**. `harbourCarve(h)` lowers the ground, `inHarbour(h, x, z, pad)` keeps scenery out, and `buildHarbour(h, {seed})` adds water, quays, jetties and bobbing yachts via `update(t)`.
- **`Fireworks`**: `burst(x, y, z)` and `update(dt, on, at, boom)`, a pool of 900 points, 90 per burst. Runs at dusk and night, with sound delayed by distance.

### 4.2 Barrier collisions
`hitBarriers()` in `main.js` serves street, country and cliff. It limits lateral offset to `stage.walls - 0.95`, reflects inward speed × 1.25, and adds sparks, dents and crashes. The rest of the street and country dressing has no collision.

### 4.3 Countryside (`country.js`)
`buildCountry(road, {seed, start, finish, groundY})` returns `{group, barrier}`:
- Dry-stone walls (55%, 1.25 m) and hedges (45%, 2.1 m) on both sides, 0.5 m past the edge (`LANE_WALL`).
- Telegraph poles, 1-2 villages of up to 14 cottages, at most one church, 18 flocks of sheep.
- `thickWall(...)` is shared with the ledge code. Jumps are still allowed here.

## 5. Hazards, gates, scenery, trackside

### 5.1 Hazards (`hazards.js`)
- `buildHazards(road, {seed, theme, groundY, start, finish, cps, corners})` returns `{group, list, obstacles(), rubbleAt(x,z), reset(), update(dt, along, fx)}`.
- `pickHazards`: fallen tree 20% (never desert); landslide 10%, or 20% on alpine and desert. Half happen mid-stage.
- Dailies 20261012 and 20261013 are forced to have both. `HAZARD_DEBUG.force` is for tests.
- `pickSpot` avoids bumps, sharp corners, checkpoints and other hazards.
- `fallenTree`: triggers 50-80 m ahead, 1.7 s fall. `landslide`: 60-90 m ahead, 2.6 s, 7-10 rocks from the uphill side, plus slow rubble mounds.

### 5.2 Gates and signs (`gates.js`)
- `buildGate(road, along, label, kind)`: start, sector or finish.
- `buildSign(road, along, text, side)`: warning board 70 m before jumps, crests and fords, 60 m before tunnels.
- `buildCornerWarnings(road, corners)`: brake boards at 150/100/50 m, five chevrons, brake marks.
- `buildShortcutMarkers(road, sc)`: sign and reflector stakes.
- Stage layout: start at 24 m, finish 70 m before the end, 5 sectors. Timing itself is in `main.js`.

### 5.3 Scenery (`scenery.js`)
- `setupWorld(scene)` returns the sun, sky dome, `applyTheme(theme)` and `follow(x, y, z)`.
- `buildScenery(road, seed, {flat, theme, hilliness, avoid, detail, carve, keepOut})` builds terrain, apron, trees, rocks, corner fences and 26 horizon hills, mesas or peaks.
- Tree kits: pine, snowpine, broadleaf, oak, birch, cactus, shrub.
- Obstacles are circles: `{x, z, r, src?}` solid, or `{x, z, r, knock:true, item}` for small rocks and cacti. Long boulders become chains of circles. Shrubs have no collision.
- Lower `detail` hides distant trees **but keeps their collisions**, so stages play the same at every quality.

### 5.4 Trackside (`trackside.js`)
- `buildTrackside(road, {seed, corners, start, finish, cps, groundY, detail, level})` returns `{group, obstacles, count, update(dt, carX, carZ, info)}`.
- Crowds behind tape at sharp corners (85%), jumps, start and finish; small groups along the stage; two marshals per checkpoint; photographers; hay bales; a TV helicopter.
- People cheer, step back, duck under a flying car, and run if a moving car gets within 8 m. They have no collision. `update` returns crowd loudness 0-1.

## 6. Weather and time of day (`weather.js`)
There is no clock. Dusk and night are weather types.

| Weather | Grip | Default chance |
|---|---|---|
| clear | 1.00 | 38% |
| overcast | 1.00 | 10% |
| dusk | 1.00 | 14% |
| fog | .97 | 10% |
| rain | .86 | 15% |
| night | 1.00 | 13% |
| snowfall | .93 | replaces rain on snow |

- **Theme rules in `pickWeather`:** desert and cliff turn rain into clear (custom stages: overcast). Nightwood is always night. Street is clear 2/6, night 2/6, dusk 1/6, overcast 1/6. Country is overcast 2/6, others 1/6 each, never night.
- **Championship weeks** rotate none, night, rain, fog.
- **`weatherTheme(theme, w)`** returns a modified clone. **`blendTheme(a, b, t)`** blends the `sky` and `light` parts.
- **Endurance:** `planSky` picks one of 7 three-part stories; `updateSky(along)` blends sky, lamps, grip and wetness. Puddles and mud are planned once, from the opening weather.
- **`Precip`** is CPU-driven and is only used for snow; its rain branch is unused by `main.js`. **`Rain`** is GPU-driven: 3,200 streaks and 260 splashes × detail.
- Headlight intensity: 140 night, 35 dusk or fog.

## 7. Minimap (`minimap.js`)
- `MiniMap`: `build(road, {start, finish, cps, shortcuts, closed, zoom})`, `rebuild()`, `draw(car, along, ghost, dt)`.
- The static road is drawn once to an off-screen canvas. `draw` runs at 30 Hz and adds the driven part, ghost and car arrow.
- Endurance uses `zoom: 900` m and scrolls with the car.
- Only one ghost is drawn; multiplayer rivals are not shown.
- The track editor has its own map in `renderEditor`, rotated 180° from this one.

## 8. Performance and fragile areas

### 8.1 Performance
**Good:** trees and rocks are instanced in 140 m tiles for culling. Street walls and buildings are merged. Quality levels are high 1, medium .7, low .45, lowest .3 detail, and Auto steps down below 40 fps.

**Likely costs (not profiled):**
- Loading is synchronous.
- Terrain can reach about 135,000 triangles, un-indexed in retro mode.
- `road.nearest` without a hint scans every sample, and placement code calls it heavily.
- Many separate meshes: tape posts, tunnel rocks, gantry bunting (18 cones each with its own material), and roughly 34 yachts of about 5 meshes.
- `pose()` updates every spectator every frame, however far away, with culling off.
- `detail` affects trees, small fan groups, rain and snow, but not street, country, tunnel or harbour dressing.
- `disposeGroup` frees `material.map` only, so the street window-glow `emissiveMap` is not freed explicitly.

### 8.2 Probable bugs found by reading (not reproduced in a browser)
1. **Hazards ignore tunnels and fords.** `pickSpot` checks neither, so a tree or landslide can land inside a tarmac or cliff tunnel, or in a ford.
2. **Cliff barrier snap.** `hitBarriers` has no distance limit. A car up on an open bank that moves alongside a walled or tunnel section is pushed straight back to the road edge in one step.
3. **Hill step at the search limit.** Past `nearestRoad`'s range the distance becomes 999, so hills jump from roughly 13-40% to full height. This can make abrupt steps about 64-96 m from the road.
4. **Long custom stages coarsen terrain.** 80 long straights is about 10 km, giving cells over 40 m. That is far wider than the flat corridor, so ground may cover the road. The cliff clamp also searches only ±32 m.
5. **Scenery overlaps.** Trees do not avoid buildings, cottages or churches, and corner fences are added on every theme.
6. **Retro mode changes ground height.** `lump` applies only when retro is on, so off-road physics differ slightly between settings.

### 8.3 Hard to extend
- **Editor themes are full.** The code has one digit for theme and all 10 are used. An 11th needs a new code format that still reads old codes.
- **Changing generation breaks history.** Any added, removed or reordered `rand()` call in `stagegen.js` or `pickTheme`, or a change to theme amplitude or grade, changes existing roads. Best times, ghosts, medal distances and leaderboards are stored by seed. Append new RNG draws at the end or use a new stream.
- **Custom seeds can collide.** There are only 1,000,000 slots. Two codes on one seed share records, and the later one replaces the earlier. Registrations are lost on reload.
- **Duplicated constants.** Start 24, run-out 70 and 5 sectors appear in both `stagegen.js` and `main.js`. `TYPE_BASE` is in both `main.js` and `career.js`, and must agree with `specialOf`.
- **`road.nearest()` reuses its result object.** Copy the values before calling it again.
- **`applyBumps` and `applyFords` change `py` permanently** and must run before terrain is built.
- **`at()` snaps to the nearest 2 m sample**, so walls and props are not interpolated.
- **Theme logic is scattered** across flags (`theme.street`, `lanes`, `cliff`) and id checks.

### 8.4 Checklist for a new stage type
1. `themes.js`: `THEMES` entry, `specialOf` range and list, `SPECIAL_LABEL`, `pickTheme`, `SPECIAL_OF_THEME`, and the editor list (after solving the digit limit).
2. `stagegen.js`: width, bump, tunnel and ford rules.
3. `weather.js`: `pickWeather` rules, for both random and custom paths.
4. `terrain.js` and `scenery.js`: landform, tree kits, horizon.
5. `main.js`: `loadStage` wiring, shortcut and hazard exclusions, `stage.walls`, `TYPE_BASE`, `EVENT_TYPES` (adding an entry changes the weekly rotation), `ED_THEME_LBL`, random-generator options, echo table.
6. `career.js`: `TYPE_BASE`, `TYPE_LABEL`, `RALLY_TYPES`, `THEME_K`. Also `surfaces.js` and achievements.
7. `sw.js`: add any new source file to the `SHELL` list, then rebuild `dist/sideways.html`.

An open rally-raid desert (in the backlog) is the biggest stretch, because terrain, physics, respawn (50 m off-road), minimap and progress all assume one continuous road centreline.

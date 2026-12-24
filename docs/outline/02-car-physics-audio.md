# Car, camera, input, audio and rendering outline

Paths are under `src/`. Three.js 0.160.0 comes from jsDelivr via the import map in `index.html`. Written from a full static read of car.js, carModel.js, loftcar.js, surfaces.js, tyremarks.js, input.js, camera.js, drone.js, audio.js, retro.js, particles.js plus the relevant parts of main.js, career.js, menus.js, voice.js, ghost.js, multiplayer.js, track.js, themes.js, weather.js and tests/.

## 0. Frame and data flow (main.js)
- `STEP = 1/120`. `frame(now)` clamps dt to 0.1 s and runs `input.update(STEP)` -> `stepPhysics(STEP, inp)` in an accumulator loop.
- Then once per frame: `school.update`, `emitDust`, `layMarks`, `marks.flush`, `codriver.update`, `model.update`, `updateGhost`, drone, camera, `dust.update`, flying rocks, rider, trackside, sky, `mpFrame`, `beamDust`, precipitation, `audio.update`, `audio.setEnv`, HUD, minimap, `retro.render`.
- `window.__sideways.auto` can replace input. `stepSim(seconds, inp)` is the headless-style stepper used by `tests/bot.js` and `tests/run.js`.
- Order inside `stepPhysics`:
  1. `road.nearest`
  2. shortcut check
  3. too-far-off-road check -> `resetCar`
  4. pick the surface
  5. hazards
  6. finished/countdown input override
  7. `handbrakeAssist`
  8. `car.step`
  9. `hitBarriers`
  10. `hitCars`
  11. `collide`
  12. `knockRocks`
  13. stuck check
  14. air control or `applyLineAssist`
  15. `updateRun`
  16. ghost recorder and stats
  17. height, slope, jump and landing

## 1. Car physics

### 1.1 Conventions and state (car.js)
- Pure maths, no Three.js. Top-down bicycle model in world space. The car faces local +z, yaw 0 is world +z, **positive yaw and positive steer mean left**, and forward is `(sin yaw, cos yaw)`.
- `CarPhysics(spec)` has `setSpec(spec)` (derives `L = a+b`, `I = mass*a*b*inertia`), `reset(x,z,yaw)` and `step(dt, input, surface)`.
- State: `x z yaw vx vz yawRate steer steerInput gear rpm shiftTimer reverseTimer axSmooth aySmooth velHead velHeadRate drifting`.
- Outputs: `vF vL speed slipF slipR driftAngle rearSlide frontSlide wheelSpin loadF loadR throttle brake shifted`.
- **Vertical state is bolted on by main.js, not the class:** `y vy air airTime squash groundPitch groundRoll spinCatch`. `placeOnRoad(i)` resets all of these except `spinCatch`, which `stepPhysics` sets every step.
- Input shape is `{throttle 0..1, brake 0..1, steer -1..1, handbrake}`. Surface shape is `{name, grip, drag, dust[3], dustK?, splash?}`.

### 1.2 `step()` in order
1. **Reverse:** brake > 0.5, throttle < 0.1 and speed < 1 for 0.35 s gives gear -1. In reverse the pedals swap. Throttle > 0.3 with vF > -0.8 returns to first. Drive cuts below -9 m/s. `REVERSE_RATIO` = 3.2.
2. **Steering:** slews at `steerSpeed` (x1.6 when returning). Lock falls from `maxSteer` to 36% of it at 32 m/s. Auto counter-steer adds `beta * counterSteer`, fading in to 10 m/s. Hard clamp is +/-0.75 rad.
3. **Loads:** static split from a/b plus `m*axSmooth*h/L*TUNE.transfer`. Each axle keeps at least 25% of its static load.
4. **Surface:** `grip = g + (1-g)*offroad`, `drag *= 1-offroad`. On surfaces above grip 1, `offroad` therefore *reduces* the bonus.
5. **Engine:** clutch-slip launch below 8 m/s, wheelspin flare up to redline + 150, rpm smoothing. Torque is a parabola around `peakRpm` with a 0.35 floor, and zero at redline. Drivetrain efficiency is 0.85. The handbrake cuts drive to 25%. Engine braking acts on the rear axle even on the front-drive car, although the comment says "driven wheels".
6. **Auto gearbox:** up at 93% redline with throttle > 0.1. Down below 55% of redline (38% off throttle) if the lower gear stays under 85%. `SHIFT_TIME` is 0.16 s, x0.6 for downshifts.
7. **Longitudinal:** brake 1.05 g split 62/38. Handbrake adds `maxR*0.55`. AWD centre diff passes 60% of the excess force to the other axle. Forces clamp to axle grip.
8. **Lateral:** `tyreCurve(alpha, peak, slide)` is `x(2-x)` up to the peak, then exponential decay to `slide`. Softened friction circle: front loses up to 35%, rear loses `throttleOversteer*useR^2`. **Handbrake scales rear lateral grip by 0.42.**
9. **Drag:** `dragCoef*v^2 + 0.12m + m*surfDrag*(2.5+0.22v)`, half strength sideways. Extra scrub when braking sideways.
10. **Drift boost:** speed > 7, throttle > 0.2, slip 0.1 to 0.85 rad. Sine-shaped push of `driftBoost*m*throttle*grip`, along the nose or velocity according to `boostHeading`.
11. **Yaw damping**, then the **drift controller:** enters at `TUNE.driftEnter` above 6 m/s and leaves below 0.05 rad. Target angle = `driftBase + driftSteer*into + 0.18*lift - 0.3*brake + 0.25*handbrake`, capped at 0.85 (0.7 with `spinCatch`). It tracks `velHeadRate + error*driftGain`. Strength fades near a spin unless `spinCatch` is on.
12. **Integrate**, then a low-speed kinematic blend below 4 m/s and creep damping.
13. **Traction pull:** rotates the velocity toward the nose under power (AWD 1.25, FWD 1.4, RWD 1.0). Speed is kept. Off with the handbrake.

`TUNE` (shared by all cars): yawDamp 0.6, boostHeading 1, transfer 1.6, driftGain 3, driftAssist 4, driftEnter 0.12, tractionPull 0.4, driftBase 0.18, driftSteer 0.5. The debug panel (`?` key) edits `TUNE` and `CARS` live through `SLIDERS`/`buildSliders()`; `resetTuning()` restores them.

### 1.3 Surfaces and grip
| Source | name: grip / drag / dustK |
|---|---|
| track.js `SURFACES` | gravel 1.0/0, verge 0.92/0.04, grass 0.8/0.15 |
| surfaces.js `PATCH` | tarmac 1.14/0/0.15, mud 0.72/0.14/1.4, puddle 0.8/0.22/1.6 (splash), ice 0.55/0/0.3, sand 0.82/0.2/1.8, water 0.74/0.42/2.2 (splash) |
| main.js | `RUBBLE` 0.7/0.35, `SHORTCUT` ("track") 0.82/0.07, `AIR` 0.02/0 |

- Theme `road.grip` runs from 0.86 (snow) to 1.12 (sealed tarmac). Weather grip: fog 0.97, rain 0.86, snowfall 0.93, others 1.
- `road.surfaceAt(|lat|)`: road, then a 1.8 m verge, then grass. It uses `road.surfaces` if set.
- `planSurfaces(road, seed, {start, finish, theme, weather, fords})` is seeded. Sealed themes get only wet puddles. Others get 0 to 2 tarmac sections (140 to 320 m) plus 3 to 8 patches, x1.8 in the wet. Snow gets ice, desert gets sand, the rest mud/puddle.
- `patchAt(plan, along, lat)` priority: ford, tarmac, patch. `patchSurface(pt)` in main.js multiplies in weather grip.
- Meshes: `buildSurfaces` (road-offset strips), `buildFords` (water sheet), `riverLine` (minimap/terrain line).

### 1.4 Jumps and landing (`stepPhysics`)
- The car launches only inside a `road.bumps` zone, above 6 m/s, when `curvature*vF^2 < -1.7 g`. Elsewhere it stays planted.
- Flight over 0.06 s uses `AIR` and allows slight steer yaw. `settleLanding(inp)` keeps 20% of slip (60% when steering hard). `onLanding(impact)` does squash, shake, thud, rumble and dust; above 9 m/s it also costs 12% speed.
- Slope gravity is applied along the true gradient, so sideways cars drift downhill.

### 1.5 Collisions (all in main.js)
- **`collide()`:** three circles (radius `CAR_R` 0.85 at +/-0.3 length and centre) against `obGrid` (10 m cells) plus `hazardObs`. Pushes out, removes 1.15x the inward speed and keeps 80% of velocity (35% if impact > `CRASH_SPEED` 8.5 m/s, which calls `crash()`).
- **`hitBarriers()`:** only when `stage.walls` is set (street, country lanes, cliff). Treats the car as a point at lateral limit `walls - 0.95`. Bounce 1.25, scrub 0.992, yaw x0.85. Crash above about 11 m/s. `stage.wallSide(i, s)` marks open banks.
- **`hitCars()`:** multiplayer with `mp.race.collisions` only, while running. Two circles (R 0.95 at +/-1.1 m) per car against `mp.poses`. Each page moves only its own car. Remote poses are about 120 ms old. There is no mass term.
- **`knockRocks(sim)`:** small rocks fly (`flying[]`, `updateFlyingRocks`) and cost up to 25% speed. Cacti use `toppleCactus`. `resetRocks()` restores them.
- **`crash(impact)`:** stats, random yaw kick, thud, rumble, music duck, shake, dust, "CRASH!", then `ejectRider()`. On the armchair car, losing the passenger sets `run.state = 'dnf'`.
- **Damage is cosmetic only:** `dentAt` -> `model.dent`. `model.repair()` runs on restart.

### 1.6 Respawn
- `resetCar()`: nearest road point in practice, otherwise `respawn()`, which returns to the last checkpoint + 4 m (or the start) with `PENALTY` +5 s. `placeOnRoad(i)` does the teleport.
- Triggers: T key, pad RB, more than 50 m off road (80 m in practice), or stuck for 4 s (over 3 m off the road edge, speed < 1.5, pedal pressed).
- The touch RESET button and R call `restartKey()`, i.e. restart, not respawn.
- Career restarts of a live stage add `RESTART_PENALTY` (10 s) x restart count.

### 1.7 Assists
- `applyLineAssist`: damped sideways spring to `road.racingAt`. Low/Medium/High = 0.5/1/1.8, about 0.25 g on Medium.
- `handbrakeAssist`: 0.3 s pull at sharp corners. **Currently dead, see 8.1.** The same `FEEL.hbAssist` switch also sets `car.spinCatch`, and that half does work.

## 2. Car specs

### 2.1 `CARS` and `CAR_ORDER` (stiletto, pocket, quadra, vector, raider, brute)
Archetypes are **dev notes only, never to be shown to players**. They are a reading of the shape, tags and internal `bodyStyle` ids.

| | stiletto | pocket | quadra | vector | raider | brute |
|---|---|---|---|---|---|---|
| Name | Stiletto V6 | Pocket 1275 | Quadra 5T | Vector WRC | Dune Raider | Brutale S4 |
| Dev archetype | 70s wedge RWD rally coupé | 60s small FWD saloon | 80s Group B AWD coupé | 2000s WRC hatch | Dakar raid SUV (generic) | 80s Group B mid-engine |
| bodyStyle | stratos | mini | quattro | focus | dakar | groupb |
| Drive (frontDrive) | RWD 0 | FWD 1 | AWD .5 | AWD .42 | AWD .45 | AWD .3 |
| mass | 980 | 700 | 1290 | 1230 | 1950 | 1100 |
| a / b | 1.18/1.0 | .82/1.22 | 1.0/1.52 | 1.25/1.37 | 1.4/1.45 | 1.3/1.1 |
| Front weight (derived) | 46% | 60% | 60% | 52% | 51% | 46% |
| h / inertia | .42/.9 | .45/.95 | .52/1.05 | .5/1.0 | .68/1.1 | .42/.86 |
| torque | 189 | 96 | 700 | 368 | 500 | 450 |
| peak/idle/redline | 6000/1000/8000 | 5200/950/7600 | 4800/900/7000 | 4500/900/7500 | 4200/800/6600 | 6200/1000/8200 |
| gears | 3.0 2.1 1.6 1.25 1.0 | 3.3 2.1 1.5 1.2 .98 | 3.0 2.0 1.45 1.15 .92 | 3.1 2.1 1.6 1.28 1.05 | 3.6 2.3 1.6 1.2 .95 | 2.9 2.05 1.55 1.22 .98 |
| finalDrive | 4.6 | 5.2 | 4.6 | 4.4 | 5.7 | 4.7 |
| muF / muR | 1.28/1.18 | 1.43/1.29 | 1.12/1.02 | 1.12/1.08 | 1.19/1.05 | 1.3/1.07 |
| peakF / peakR | .13/.13 | .13/.14 | .14/.15 | .14/.15 | .16/.17 | .13/.13 |
| slideF / slideR | .82/.76 | .82/.72 | .82/.72 | .86/.8 | .84/.72 | .84/.74 |
| maxSteer / steerSpeed | .66/6.2 | .64/5.8 | .6/4.8 | .6/4.8 | .55/3.8 | .66/6.0 |
| counterSteer | .78 | .55 | .5 | .55 | .5 | .6 |
| driftAssist | 1.0 | 1.15 | 1.0 | 1.1 | 1.1 | 1.0 |
| throttleOversteer | .66 | .1 | .55 | .4 | .65 | 1.0 |
| driftBoost / dragCoef | 2.6/.42 | 2.4/.4 | 2.4/.6 | 2.4/.46 | 2.2/.8 | 2.7/.5 |
| track / length / wheelR | 1.48/3.71/.31 | 1.25/3.05/.27 | 1.5/4.4/.33 | 1.58/4.15/.32 | 1.7/4.7/.42 | 1.56/4.0/.33 |
| offroad | 0 | 0 | 0 | 0 | .7 | 0 |
| cyl / turbo | 6/no | 4/no | 5/yes | 4/yes | 8/no | 4/yes |
| Redline in top gear (derived) | ~203 km/h | ~152 | ~206 | ~196 | ~193 | ~221 |

- `track` does not affect handling (single-track model); only dust, splash and tyre marks use it. `length` affects collision circles and headlight position.
- A comment claims all six finish the five Classics within about 1%. Not verified here; the test allows 6%.
- Garage bars (`menus.js carStats`): Power = torque x first gear x finalDrive / mass, Grip = mean mu, Agility = steerSpeed x maxSteer / inertia, Rough road = 1 + 2*offroad.

### 2.2 Upgrades (career.js, career stages only)
`UPGRADES`, three levels each. `upgradedSpec(spec, up)` returns a **new object**; `restartRun()` calls `car.setSpec` with it when `inCareerStage()`.

| Upgrade | Cost | Effect per level |
|---|---|---|
| engine | 450/900/1500 | torque +4% |
| tyres | 400/800/1350 | muF, muR +2.5% |
| suspension | 350/700/1200 | offroad +0.08, steerSpeed +3% |
| gearbox | 300/650/1100 | finalDrive +2.5% |

`buyUpgrade(career, id)` spends credits. Upgrades belong to the team, not to one car. There is no visual or audio change.

### 2.3 Unlocks (menus.js `LOCKS`, `SPECIAL_PAINTS`)
- Brutale: gold on 3 Classics. Gold wheels: gold on 2 Classics.
- Special paints: Gold (1 Classic gold), Neon (3 Classic medals), Midnight (10 finishes), Hot pink (silver or better on all 5 Classics).

## 3. Car bodies

### 3.1 `buildCarModel(spec, {color, wheelStyle, number, ghost, skin})` (carModel.js)
- Tree: `root` (position, yaw, ground pitch/roll) -> `body` (weight-transfer lean, all bodywork, glow, cockpit) and four wheel `pivot` -> `spin` groups.
- **It first builds a full legacy extruded body** from `PROFILES` (`resample`, `roundOff`, `extrudeProfile`), then deletes it, because all six cars set `prof.loft`. The branches for flares, louvres, rack, snorkel, grille, wing types, scoop and roundLights are unreachable with current data.
- `PROFILES` still supplies `width` and the points that seed wheel position and cockpit fallback.
- API: `root body wheels paint roofH seat cockpit rider`, `seatRider() setGlow(level) setCockpit(on) setColor(c) dent(x,y,z,depth) repair() setWheelStyle(style) update(car,dt) dispose()`.

### 3.2 Loft (loftcar.js)
- `LOFTS[id]` holds `[z, value]` curves: `bottom halfWidth belt top cabinWidth cabin(0..1)`, plus `zRange`, `glass {screen, side, rear, pillars}`, `worksPaint`, `accents`, `rearCap`, `livery(part,x,y,z)`.
- `curve(keys)` interpolates linearly. `section(d, z, wells)` returns a fixed-count half ring (`NS` = 8 side rows; `SEG` names the rows) and lifts the floor into wheel wells.
- `buildLoftBody(def, opts)` places rings every 8 cm plus arch and pillar edges, sorts triangles into `paint dark glass a1 a2 a3 trim`, caps both ends, and returns `{bodyMesh, glassMesh, curves, extraMats}`.
- Stripes are per-triangle material choices, so their edges are only as fine as the mesh.

### 3.3 Details and style kits
- Per-car fittings: `stratosDetails miniDetails quattroDetails focusDetails dakarDetails groupbDetails` (lamps, bumpers, wings, mirrors, wipers, exhausts, mud flaps, door numbers).
- `kitTable()` is keyed `loft:skin`. Helpers: `bigWing splitter fitW sideSkirts bullBar lampPod snorkel roofRack bigFlaps jerryCan tube disc`. The parts are cosmetic.

| Car | Styles (free unless noted) |
|---|---|
| stiletto | Works; Safari (`sunset`, 5 finishes); Silhouette (`gold`, 5 km drift) |
| pocket | Rally (default); Armchair (20 crashes, has the ejectable `buildRider`); Chequers (3 dailies) |
| quadra | Works; Arctic (2 Classic medals); Hillclimb (`redline`, 30 s air) |
| vector | Works; Gravel (`lime`, 15 finishes); Tarmac (`heritage`, 5 personal bests) |
| raider | Works; Dune (10 s air); Expedition (50 km) |
| brute | Works; Evo (`rosso`, 4 Classic golds); Safari (`oro`, 20 km drift) |

- All cars also get Plain (no number) and Custom. Custom reads the global `CUSTOM {pattern, c1, c2}` at build time. `PATTERNS`: stripes, wide, side, racing, twotone, roof, hoops, arrows, checks, none.
- `carSkins(spec)` lists a car's styles for the garage.

### 3.4 Wheels, lights, cockpit
- `buildRim(style)`: spoke, dish, mesh, tarmac. "gold" is the spoke rim in gold. `RIM_COLORS` makes the rest silver. The tyre is merged tread, walls and shoulders. Brake discs glow with `brakeHeat`.
- Lamp positions are collected in `heads[]`/`tails[]` as additive halo sprites; `setGlow` controls them. The two real `SpotLight`s live in main.js (night 140, dusk/fog 35, at least 110 in tunnels). Tail lamps brighten when `car.brake > 0.1`.
- Cockpit is derived from the windscreen: dash, pedals, dials (static), 10 shift lights, cage, doors, turning wheel. `setCockpit(true)` hides glass and any `roofBits` above the screen.
- `dent()` pushes vertices within 0.75 m, at most 0.22 m from original, and skips shared geometries.
- Ghosts: opacity 0.38, no shadows, no numbers.
- Other users: `GaragePreview`, podium, ghosts, `RemoteCars`. Remote cars and podium pass only colour and number, so other players see the default style.

## 4. Input (input.js)
- **Keyboard:** W/S/A/D/Space, rebindable (`bindKey`, `resetKeys`, `isDriveKey`, `keyLabel`, `input.capture`); arrows are fixed spares. Saved in `sideways.keys`. Pedals ramp at 14/s (throttle) and 18/s (brake). Binding a used key swaps the two.
- **Hotkeys (main.js):** C camera, G line assist, R restart, T reset, N map, M mute, 1-6 car (practice only), ? debug.
- **Gamepad (`pollPad`, standard mapping, first pad):** left stick steers, RT/LT are analogue pedals, A or X handbrake, Y camera, Start pause, Back restart, RB reset, LB line assist. Stick curve exponent is 1.35. Edges emit `'pad'` events; `padMove(dir)` does spatial menu focus. In replays: A play/pause, LB/RB speed, Y camera, X clip, B exit.
- **Touch:** `bindTouch(root)` wires `data-ctl` (held) and `data-act` (one-shot). `setSteerMode('buttons'|'tilt'|'drag')`: tilt asks iOS permission, full lock at 24 deg / sensitivity; drag uses `bindDrag(el, knob)`. Optional big buttons.
- **`FEEL` (`sideways.feel`):** `sens` 0.5 to 2 (stick, tilt, drag; not keys), `dead` default 0.12 (slider 0 to 35%), `rumble`, `hbAssist`.
- **Merge (`update(dt)`):** pedals take the larger of key and trigger. Steering priority: keys/buttons, stick, then tilt/drag.
- **`rumble(strong, weak, ms)`:** a weaker effect can't interrupt a running one. Android vibrates only at strength >= 0.6 with no pad.

## 5. Cameras

### 5.1 `CameraRig` (camera.js)
- `CAMERA_MODES`: chase, cockpit, bonnet, far, drone. Methods: `cycle() snap(car) update(car, dt, snap)`.
- Injected by main.js: `rig.groundAt`, `rig.drone`, `rig.model`, `rig.roofH`, `rig.shake`.
- Chase: 6.4 m back, 2.3 m up, FOV 62. Far: 11.5 m, 4.4 m, FOV 58. Both widen with speed. View direction blends 45% nose, 55% velocity. They tilt with the slope ahead, rise on descents, stay above ground, and move back for tall cars.
- "Bonnet" actually sits above roof height. Cockpit follows the body matrix with near plane 0.04. Shake applies only to chase and far.

### 5.2 Replay
- `TVCamera.update(car, dt, road, along, groundAt, drone)`: trackside spots 45 to 80 m ahead, cut when the car is 18 m past or over 140 m away. Every fourth shot is the drone for 4.5 s. FOV zooms from 10 to 60.
- main.js: `REPLAY_CAMS` = tv, chase, heli, wheel, bonnet, drone. `REPLAY_SPEEDS` = 0.25 to 2. Auto slow motion (0.35x) on air or big slides. `startReplay stopReplay applyReplayPose updateReplay updateReplayCam`.
- `toggleClip()` records up to 30 s at 30 fps with `MediaRecorder` and `audio.stream()`.
- Source is `GhostRecorder` at 20 Hz: time, position, yaw, ground pitch/roll only.

### 5.3 Drone and fly-over
- `Drone` (drone.js): critically damped spring, 7 m or more back, 6 m to the side, 5.5 m up; swaps side every 8 to 14 s; snaps if over 60 m away. `snap update _target _build`, flags `enabled`, `hidden`. Its on/off setting controls the visible model, not the camera.
- Stage preview: `startPreview updatePreview endPreview`, 6 s along up to half the stage (max 900 m), any input skips. Off in multiplayer, practice and under webdriver.

## 6. Audio (audio.js, `AudioEngine`)
- **Graph:** `engineBus`, `sfxBus`, `musicBus` (chiptune) and `trackBus` -> limiter, all into `master`. `init()` must run from a user gesture. `echoSend` feeds a filtered feedback delay.
- **Engine:** saw (firing frequency = rpm/60 x cyl/2), square an octave down, saw harmonic -> `softClip` -> lowpass opened by load and rpm. `setCar(spec)` picks a tone per `bodyStyle`. Limiter stutter and shift dip included.
- **Turbo:** `boost` spools with load and revs, and whistles. A lift above 0.5 boost plays `flutter()` (quadra, groupb) or `blowOff()`.
- **Pops:** `gearPop()` on hard upshifts, `crackle()` on braking downshifts and lift-offs above 4200 rpm.
- **Tyres:** slide, roll, gravel spray, tarmac squeal, snow/ice crunch, wet hiss, all keyed on `surface.name`. `setStage(themeId, wet)` sets snow and wet.
- **World:** `setEnv({crowd, echo, delay})`, `whistle()`, `splash() thud() beep() fanfare(big)`. Echo comes from `measureEcho()` in main.js, every 0.25 s.
- **Music:** three streamed MP3s in `music/` (about 6 MB), one continuous playlist. `music(on) duck(k, sec) setMusicVolume(v) _track _next _start _level`. `_chiptune()` is the fallback if no file plays. Slider 40% = as mixed, 100% = 2.5x.
- **States:** `suspend()`/`resume()` silence car and effects but leave music. `idle()` is for menus. `setMuted`, `setVolume`. Only master and music have sliders.
- **Co-driver hooks:** `CoDriver` (pacenotes.js) calls back with a note list; main.js shows signs and, in `'voice'` mode, calls `CoDriverVoice.speak(text)` (voice.js). It plays clips from `voice/manifest.json` through `audio.sfxBus`, otherwise speech synthesis.
- **Voice is deliberately disabled:** main.js forces `codriver.mode = 'signs'` at boot and there is no `voice/` folder. `tools/voice-lines.json` lists the phrases. There is no music ducking for speech.

## 7. Retro rendering and particles

### 7.1 retro.js
- `RETRO.on` master switch. `facet(geo, amount, salt)` gives flat per-triangle shades. `pixelTex(tex)` sets blocky sampling.
- `enableWobble(grid)` patches three's `project_vertex` chunk and must run before any compile. `steady(mat)` opts ground materials out through `NO_WOBBLE`.
- `RetroPass`: low-res half-float target, then a full-screen quad with tone mapping, colour space and 4x4 Bayer dither to 24 levels. `setSize`, `render`, `active`.
- Settings (`sideways.retro`): pixels off/light (360 lines)/heavy (240), dither, wobble. Master and wobble need a reload. CSS adds `scanlines`.

### 7.2 Particles and marks
- `Dust`: 900-point ring buffer with a custom fogged shader. `emit setViewport clear update`. It also carries sparks, splashes, landing and crash dust.
- `BeamDust`: 260 additive specks in the headlight cone, night only.
- `TyreMarks`: 12,000-quad ring buffer. `track(w,x,y,z,on,strength) flush cut clear`. `buildRacingMarks(road)` draws the worn racing line.
- Callers in main.js: `emitDust splash layMarks sparks onLanding crash hazardFx`.

## 8. Fragile or hard to extend

### 8.1 Likely bugs (found by reading, confirm before fixing)
1. **`run.state === 'racing'` is never true.** Real states are idle, countdown, running, finished, free, dnf. Affected in main.js: `handbrakeAssist` (~line 471), rough-ground rumble (~2079), sky call-outs (~416). `'racing'` exists only as the multiplayer presence value. `tests/run.js` sets it by hand, so tests pass. `'ready'` is checked but never assigned either.
2. **Repeated pops.** `shifted` persists while `shiftTimer > 0` (0.16 s), so `audio.update` starts roughly 10 overlapping `gearPop`s at 60 fps, and several `crackle`s per braking downshift.
3. **`crash()` erases its own sparks** by calling `dust.clear()` after emitting them.
4. **Replay is mute** for engine and tyres (`active` is false) and `setEnv` is not called. Saved clips are therefore silent too.
5. **Replay state is partial.** No steer, brake, rpm or patch surfaces. `car.brake` is not reset, so tail lamps probably stay lit from the finish-line braking.
6. **Dust size drifts.** `setViewport` uses the FOV at resize time only, while cameras change FOV constantly.

### 8.2 Structure
- main.js is 3,409 lines and owns collisions, height, jumps, respawn, replay and wiring. `CarPhysics` alone is not a full car.
- Adding a car touches many places: `CARS`, `CAR_ORDER`, `PROFILES`, `LOFTS`, a `*Details` function and its dispatch map, optional `EXTRA_SKINS`, `kitTable`, `LOCKS`, `setCar` tone, the `flutters` test, the Digit1-6 hotkeys, and career rivals.
- An unknown `bodyStyle` falls back to the focus profile silently. A `loft` with no details function throws.
- `spec.length` does not scale lofted bodies (quadra: spec 4.40, loft 4.35).
- Detail functions use hard-coded coordinates, so editing a loft curve can leave parts floating.
- Surface names are magic strings in audio. A new surface is silent on spray unless added to the `loose` table (`water` is already missing).
- `PATCH` grips are absolute, so tarmac inside a snow stage is 1.14 before weather.
- Debug sliders edit `CARS` directly and do nothing while an upgraded career copy is in use. The torque slider stops at 500, below the quadra's 700. `resetTuning()` drops upgrades until the next restart.
- `CUSTOM`, `TUNE`, `RETRO`, `FEEL` and `BINDS` are mutable globals. Two different Custom liveries cannot be built without swapping `CUSTOM` between builds.
- `enableWobble` relies on an exact string in three 0.160.0. If that line changes, wobble silently stops. `RetroPass` also bypasses canvas antialiasing.
- `rig.update` throws in drone mode if `rig.drone` is unset, because `RIGS.drone` does not exist.
- Most feel constants inside `step()` are unnamed literals. Changing any one shifts the six-car balance, so rerun `tests/bot.js` comparisons.
- Internal ids such as `stratos`, `quattro` and `focus` are real model names in source. They do not appear in on-screen car names; keep them out of UI text.

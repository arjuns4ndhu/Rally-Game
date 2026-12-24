# Sideways — project handoff

Read this first in a new session, then `CLAUDE.md` (standing rules) and `docs/outline/00-game-overview.md` (the full map of the game, with four deep outlines beside it and screenshots of every screen in `docs/screens/`).

## What it is

"Sideways" is a retro low-poly browser rally game. Three.js 0.160 from a CDN via an import map, plain ES modules, no bundler, no framework. One `index.html`, `css/style.css`, and ~40 modules under `src/` (~13k lines; `src/main.js` is the big one). Made-up car names only, no real brands or logos.

- **Live:** https://arjuns4ndhu.github.io/Rally-Game/ (GitHub Pages, redeployed by `.github/workflows/pages.yml` on every push to `claude/bold-mccarthy-lr2iu2`, which is the default branch).
- **Single-file build:** `sh tools/make-single.sh` → `dist/sideways.html` (+ `music/`). Committed.
- **claude.ai artifact copy:** https://claude.ai/artifact/R1RJpq5eLcvSQXxdpamWPi — stale (version 82, no direct-connection multiplayer). It is the only place the shared leaderboard works (claude.ai `db`). Republishing needs `mcp__claude-artifacts__get_artifact` then `publish_files` with all `src/*.js`, `css/style.css`, `index.html`, `sw.js`, `manifest.webmanifest`, `icons/`, `music/`.

## Repo map

| Area | Files |
|---|---|
| Entry, menus, HUD, all wiring | `index.html`, `src/main.js`, `src/menus.js`, `css/style.css` |
| Car physics / models | `src/car.js` (specs), `src/carModel.js`, `src/loftcar.js` (loft bodies), `src/tyremarks.js`, `src/surfaces.js` |
| Stage generation | `src/stagegen.js`, `src/track.js`, `src/terrain.js`, `src/themes.js`, `src/scenery.js`, `src/trackside.js`, `src/hazards.js`, `src/gates.js` |
| Stage types | `src/street.js` (street circuit, tunnels, harbour, fireworks), `src/country.js` (English countryside), cliff/mountain in `terrain.js`+`street.js` galleries |
| Weather / time | `src/weather.js` |
| Pace notes, co-driver | `src/pacenotes.js`, `src/paceicons.js`, `src/voice.js` (UI option removed until ElevenLabs exists) |
| Modes | `src/career.js` (seasons, rivals, credits, upgrades), `src/podium.js`, `src/school.js` (driving school), `src/ghost.js`, `src/leaderboard.js`, `src/stats.js`, `src/achievements.js` |
| Multiplayer | `src/multiplayer.js` — `Net` (claude.ai `room`) and `DirectNet` (PeerJS 1.5.4 fallback, host id `sideways-rally-<code>`) |
| Replay / camera | `src/camera.js`, `src/drone.js` |
| Audio | `src/audio.js` (synth engine, surfaces, turbo flutter, pops), `music/` |
| Retro look / FX | `src/retro.js`, `src/particles.js`, `src/minimap.js` |
| PWA | `sw.js` (VERSION `sideways-v7`, SHELL list must include every src file), `manifest.webmanifest`, `icons/` |
| Tests | `tests/run.js` (Playwright, 36 tests), `tests/bot.js` (car balance bot) |
| Tools | `tools/make-single.sh`, `tools/make-artifact.py`, `tools/voice-lines.json` (31 co-driver phrases) |
| Skills | `.claude/skills/codriver-voice` (how to generate voice clips), plus threejs-* helper skills |

## Stage codes

- Typed codes accepted: 100000–999999 (random gravel), 1e6–2e6 (championship), 3e6–4e6 (endurance), the special ranges below, 7e6+ (registered editor stages) and dates YYYYMMDD from 20260901.
- Specials: tarmac 4000000+, night forest 4300000+, river 4600000+, street 4900000+, countryside 5200000+, mountain edge (cliff) 5500000+.
- Editor codes `SW-<theme><weather><hills>-<pieces>` → seed 7e6+hash via `parseStageCode`/`registerStage` in `themes.js`; pieces laid by `layPieces` in `stagegen.js`.

## Features that exist

Daily / classic / random / endurance (with weather and time changes) / practice / driving school; career seasons (4 rallies × 3 stages, 7 rivals, podium, service-park upgrades); leaderboards + ghosts per stage code (shared only on claude.ai); medal targets everywhere; weekly event; track editor with shareable codes; livery editor; replay director with clips; achievements (28); settings page (steering sensitivity, dead zone, rumble, handbrake assist, retro options, key rebinding); gamepad + touch controls; PWA offline; loading tips + fly-over; multiplayer lobbies with optional collisions (direct PeerJS connections on the Pages build).

## How to run and test

```
# dev server (any static server with no caching), from repo root
python3 -m http.server 8766
# tests (Chromium at /opt/pw-browsers/chromium, software GL ~2 fps)
CHROME_PATH=/opt/pw-browsers/chromium NODE_PATH=$(npm root -g) node tests/run.js
ONLY="part of test name" CHROME_PATH=/opt/pw-browsers/chromium NODE_PATH=$(npm root -g) node tests/run.js
```

Commit on `claude/bold-mccarthy-lr2iu2`, push with `git push -q origin claude/bold-mccarthy-lr2iu2`. Pages redeploys in ~1 min. Rebuild `dist/sideways.html` with `sh tools/make-single.sh` when src changes.

## Known rough edges

- Multiplayer 1v1 over PeerJS passes the mocked test but has not been confirmed by two real people on the Pages link.
- Cliff stages: terrain near the road was clamped and retaining walls limited to steep stretches; still the least polished stage type.
- Title screen and pause menu grew tall; a UI/UX pass was planned (see the claude-council brief in session history: compact title, tabbed pause menu, locked/new signals in the garage, phone HUD crowding, loading feedback, crash messages too fleeting).
- Software-GL test runs are slow; tests are coarse (smoke + state checks).
- Old branch `claude/playwright-mcp-add-mvmgm0` can be deleted on GitHub.

## Backlog (see BACKLOG.md for detail)

1. New cars: Manx-style buggy, Baja pickup, 90s rally saloon, 964-style safari coupé, 288 GTO-style Group B supercar. Keep times within ~1% via `tests/bot.js`.
2. Rally-raid desert stage type (open sand, gates, dunes).
3. ElevenLabs co-driver voice (API key via environment secret, never in chat), then re-enable spoken calls. Follow `.claude/skills/codriver-voice`.
4. "Crash-out" co-driver pack: clean + explicit versions, explicit off by default.
5. UI/UX overhaul (above).
6. Republish the claude.ai artifact so it matches the repo.
7. App-store readiness: content is fine; needs icons/screenshots, privacy text, and a wrapper (Capacitor or similar) if going native.

## Rules carried over

- No real brand names or logos on cars.
- Never paste API keys in chat; use environment secrets.
- The owner's email is private.
- Don't open PRs unless asked; push straight to the branch.

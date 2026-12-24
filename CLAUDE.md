# Sideways — instructions for Claude

Read `docs/outline/00-game-overview.md` before any non-trivial change. It maps the whole game; the four files after it go deep on each area. Screenshots of every screen are in `docs/screens/`.

## What this is
A retro low-poly browser rally game. Three.js 0.160 from a CDN via an import map, plain ES modules, no bundler, no framework, no build step for development. Live at https://arjuns4ndhu.github.io/Rally-Game/ (GitHub Pages, deployed on every push to `claude/bold-mccarthy-lr2iu2`, the default branch).

## Hard rules
- No real car brand names, model names or logos anywhere a player can see. Cars have made-up names (Stiletto V6, Pocket 1275, Quadra 5T, Vector WRC, Dune Raider, Brutale S4). Internal ids like `stratos`/`quattro`/`focus` stay internal.
- Never ask for or paste API keys in chat. Use environment secrets (`request_credential`) for ElevenLabs or anything else.
- The owner's email is private. Never send it anywhere.
- Don't open pull requests unless asked. Commit on the branch and push with `git push -q origin claude/bold-mccarthy-lr2iu2`.
- Don't change stage generation RNG order, theme `heightAmp`/`maxGrade`, or `pickTheme` casually: it silently changes every existing stage, and saved bests, ghosts, medals and leaderboards are keyed by seed. Append new `rand()` draws at the end, or use a new RNG stream.
- Keep `window.__sideways` (end of `src/main.js`) working: the tests drive the game through it.

## Workflow for every change
1. Run the relevant test(s) before and after: `CHROME_PATH=/opt/pw-browsers/chromium NODE_PATH=$(npm root -g) node tests/run.js` (full suite, ~15–25 min on software GL) or `ONLY="part of test name" …` for one. The suite serves the repo itself on port 8799.
2. For anything visual, look at it: start `python3 -m http.server 8766` from the repo root and screenshot with Playwright (`/opt/pw-browsers/chromium`, args `--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`). Check 1280×720 and a phone landscape viewport (844×390, `isMobile`, `hasTouch`). Rendering is ~2 fps here, so wait a few seconds after loading before screenshots.
3. New `src/*.js` file → add it to `SHELL` in `sw.js` and bump `VERSION` (tests check the name). New page overlay → add to `PAGES`, `MENU_LAYERS` and `hidePages()` in `main.js`. New achievement → update the `/28` in the achievements test. New stage type → follow the checklist in `docs/outline/03-stages-terrain-weather.md` §8.4. New car → checklist in `docs/outline/02-car-physics-audio.md` §8.2 and keep stage times within ~1% using `tests/bot.js`.
4. After `src/` or `css/` changes, rebuild the single-file build: `sh tools/make-single.sh` (commits `dist/sideways.html`).
5. Commit in small, named steps. Push when a step is tested.

## Conventions
- Plain ES2020+, no TypeScript, no bundler. Two-space indent, single quotes, semicolons, `const` by default.
- All DOM lookups live in `src/main.js` via `$()`; other modules receive elements or return HTML strings. Keep it that way.
- Physics is a pure top-down bicycle model in `src/car.js`; vertical motion, collisions, respawn and jumps are in `main.js` `stepPhysics`. Fixed step 1/120 s.
- Coordinates: forward is `(sin yaw, cos yaw)` in (x, z); positive yaw/steer/curvature mean left.
- UI text: short, arcade tone, no emoji in buttons (iPhone rendering).
- Fonts Bungee (display) and Chakra Petch (UI); amber `#ffb000` accent on near-black; CSS tokens in `:root` of `css/style.css`.

## Known debt to be aware of
`docs/outline/00-game-overview.md` §6 lists ~30 bugs found by reading the code, not yet reproduced. Confirm each in the browser before fixing. The two biggest: `run.state === 'racing'` is never true (three features silently dead), and `main.js` is 3,400 lines holding all wiring.

## Working style
Before you start, say in a sentence or two what you plan to do. Give a short update when you start a major new part, change plan, or launch something slow. Treat warnings in these docs and in code comments as things to check, not rules; finish what was asked and report minor side effects instead of stopping. Ask first only if a step could cause real harm the user doesn't know about.

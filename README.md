# Neon Ridge Kart

[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) [![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/mike-shuyang-2026/neon-ridge-kart/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600) [![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/mike-shuyang-2026/neon-ridge-kart/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

Entry for the make.fun bounty [Neon Ridge Kart](https://make.fun/bounty/best-kart-racer-game-20261222-1600).


An original, complete kart racer that plays offline in a desktop browser from
static files. Built for the make.fun bounty "Make the best kart racer game"
(free entry, $100 prize pool shared by 50 places, ends Wed Dec 23, 2026
16:00 UTC / 2026-12-24 00:00 CST).

## Play

Open `game/index.html` in Chrome or any current desktop browser. No network,
no build step, no dependencies.

- W / ↑ accelerate, S / ↓ brake & reverse
- A D / ← → steer, Shift drift
- Space use item, R restart

## What's in the race

- Closed spline circuit with red/white kerbs, center dashes and a checkered
  start/finish line
- 8 karts on a two-wide starting grid, 3-2-1 countdown, 3 laps
- 7 AI rivals with individual skill, rubber-banding and item use
- 28 item boxes: boost ⚡, shield ◉, star ★ (boost + shield)
- Off-road slowdown, soft walls, drift steering, particles, screen shake
- HUD: lap counter, live position, race timer, speedometer, item slot,
  live standings and a track minimap
- Finish screen with final position, your time and full standings

All art is drawn in code on a canvas; names, track and karts are original.

## Layout

- `game/index.html` — the whole game (HTML/CSS/JS, zero dependencies)
- `main.ts` — Node 22+ bundle checker (`node main.ts`)
- `screenshots/` — 3 renders of the game scene/HUD
- `LICENSE` — MIT


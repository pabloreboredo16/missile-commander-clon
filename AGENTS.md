# AGENTS.md

## Project
Single-file HTML game (Missile Commander). No build system, no dependencies, no tests.

## How to run
Open `index.html` in a browser. No server needed.

## Key facts
- All code in one file: `index.html` (HTML + CSS + JS inline)
- Game constants at top of script section: `GROUND_Y`, `MAX_AMMO_PER_BATTERY`, `EXPLOSION_MAX_RADIUS`
- Enemy speed formula: `rng(0.5 + wave * 0.06, 0.8 + wave * 0.08)` in `launchEnemy()`
- Player missile `arcHeight: 0` means straight-line trajectory
- Game state machine: `menu → playing → gameover`
- UI updates via `updateUI()` (score, wave, battery ammo)
- No resize handling that re-initializes the game — `resize()` calls `initGame()`
- No external resources, works offline

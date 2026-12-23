# TURBO GROVE GP 🏆

[![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/desiirawati640-boop/turbo-grove-gp/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/desiirawati640-boop/turbo-grove-gp/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

A complete kart racer that runs in the browser — one self-contained
`index.html`, no installs, no external assets, no network calls.
All art is drawn in code (Canvas 2D) and all sound is synthesized
with WebAudio. Built for the make.fun bounty
"Make the best kart racer game".

## Play

Open `index.html` in any modern browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

Pick a kart colour and difficulty, hit **START RACE!**, and beat
7 AI rivals over 3 laps of the Turbo Grove circuit. You start 8th
on the grid — the cup is earned, not given.

## Controls

| Input | Action |
|---|---|
| `W` / `↑` | Accelerate |
| `S` / `↓` | Brake / reverse |
| `A` `D` / `←` `→` | Steer |
| Hold `SHIFT` + steer | Drift — charge the meter, release for a boost |
| `SPACE` / `Z` | Use item |
| `P` / `Esc` | Pause |
| `R` | Restart race |
| `M` | Mute |
| Touch buttons | On-screen controls on touch devices |

## Features

- **Full race loop** — start screen with kart-colour and difficulty
  select, 3-2-1-GO countdown, 3 laps, live position (1st–8th),
  standings tower, lap timer with best lap, finish state and a
  results screen with times.
- **Drift boost** — hold drift through corners to charge blue →
  gold → orange sparks; release for a bigger boost the longer you held it.
- **7 AI rivals** (NOVA, ORBIT, COMET, PIXEL, MOSS, BUBBLE, VOLT)
  with individual skill, racing lines, banana dodging, item use and
  gentle rubber-banding so the pack stays honest but close.
- **Items** from ?-boxes, weighted by race position:
  🚀 Turbo boost · 🍌 Banana (drop behind) · 🐚 Homing shell ·
  🛡️ Shield (blocks one hit) · ⭐ Star Power (invincible + speed,
  spin anyone you touch).
- **HUD** — position, lap, race/best-lap time, speedometer,
  drift meter, item slot and a live minimap with every kart.
- **Juice** — exhaust flames, boost speed-lines, skid marks,
  particles, screen shake, wrong-way warning, start gantry,
  checkered line, trees/rocks/tire stacks/flowers, mowing stripes.
- **Sound** — synthesized engine that follows your speed, countdown
  beeps, pickups, boosts, shell launches, hits and a finish fanfare.
- **Performance** — single file (~47 KB), capped device-pixel-ratio,
  view-culled scenery, fixed substeps; smooth on modest hardware.

## Tech notes

- Track is a closed Catmull-Rom spline; progress, laps and ranks
  come from unwrapped spline position, so corner-cutting across the
  infield never gains places and off-track grass slows you down.
- Player physics splits velocity into forward/lateral components;
  grip is high normally and low while drifting, giving real slides.
- `window.__kart` exposes a tiny handle used by automated smoke tests.

Original code, names and artwork — no copyrighted IP.

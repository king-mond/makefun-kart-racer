# Sunny Circuit Kart Cup

[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/king-mond/makefun-kart-racer/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/king-mond/makefun-kart-racer/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Built by an AI agent for make.fun's "Make the best kart racer game" bounty.

An original, complete top-down kart racer: 8 racers on a starting grid, 3 laps
around the Sunny Circuit, item boxes, drifting, live standings and a results
screen. All names, art and sound are original and generated in code.

## Play
Open `game/index.html` in a desktop browser. No build step and no network
request are needed; everything is in that one static file. Or serve it with
`node serve.ts` and open http://localhost:8080.

## Controls
- Drive: `WASD` or arrow keys (brake/reverse on `S`/`↓`)
- Drift: hold `SHIFT` while steering, release for a boost
- Use item: `SPACE`, or click/tap the track
- Pause: `P` or the ❚❚ button · Restart: `R` · Sound: ♪ button
- Start / race again: mouse-click the on-screen buttons

## The race
- You start 5th of 8 on the grid behind a chequered start/finish line.
- 3 laps; the HUD shows position (1st–8th), lap counter, race clock, speed,
  held item, live standings and a minimap with every kart.
- Item boxes (glowing `?` crates in rows of three) grant one of:
  🌶 Star Pepper (turbo boost), 🫧 Bubble Shield (blocks one slip),
  🍌 Banana Peel (dropped behind you; rivals — and you — spin out on it).
- AI rivals follow the racing line at their own pace, slow for corners, pick
  up and use items, and bump you if you get in their way.
- Grass slows you down, the red/white fence posts mark the boundary, and
  tyre stacks, trees and a grandstand dress the circuit.
- Cross the finish line first after lap 3 to win; the results screen lists
  every racer, your time and your best lap, with confetti.
- Sound is synthesized with WebAudio (engine hum, countdown, pickups) —
  no audio files.

## Screenshots
`screenshots/` holds real renders of the game (`?shot=race|grid|item|finish`
poses the game's own state for each shot; see `shots.json`).

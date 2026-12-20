# Harbor Post — Island Mail Flight

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/bluesgarmin-commits/harbor-post-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/bluesgarmin-commits/harbor-post-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

A complete, original flight game in one self-contained `game/index.html`
(no library, no build step, no network request; a desktop browser loads it
offline, keyboard + mouse).

You fly a small mail plane in chase view over a coastal archipelago —
islands, lighthouses, sea and sky — with lit instruments: altitude in m,
speed in km/h, heading in degrees, throttle, fuel and hull in %.

- 🎯 Fly through target rings to deliver mail: +100 points through the
  centre, +30 points for a near miss.
- ⛈️ Storm clouds damage the hull (−20%); floating fuel cans refill
  +25% fuel. Throttle discipline matters: burn fuel fast or stall below
  90 km/h while climbing.
- 🌬️ Wind pushes the plane sideways (shown in km/h); 3 routes with
  6 / 8 / 10 rings and rising wind.
- 🛬 Finish with a graded runway landing (S / A / B / C by centreline
  offset and altitude), stars and total score; crash or run dry and the
  sortie ends.

Four languages — English / 日本語 / 한국어 / 繁體中文 — default English,
with a hand-holding tutorial on the first run. Every number carries its
unit. Pause with `P`, mute with `M`, steer with arrows / WASD or mouse
drag, throttle with Shift / Ctrl.

## Play locally

Open `game/index.html` in a desktop browser, or serve the folder:

    python3 -m http.server 8000
    # then open http://localhost:8000/game/

Screenshot states: `?shot=title|flight|ring|land` (deterministic seed 7,
frozen frame, HUD lit — the four renders in `screenshots/`).

## Entry layout (make.fun best-flight-game)

- `game/index.html` — the whole game.
- `screenshots/` — 4 real renders (flight / title / ring / landing).
- `main.ts` + `vendor/makefun-game.ts` — hand-in program from the kit
  (copies `game/` + `screenshots/` to `/output`, writes `dossier.json`).
- `LICENSE` — MIT.

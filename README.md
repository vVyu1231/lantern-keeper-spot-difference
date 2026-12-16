# The Lantern Keeper — Spot the Difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/vVyu1231/lantern-keeper-spot-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/vVyu1231/lantern-keeper-spot-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

A cozy, fully offline spot-the-difference game built for the
[make.fun](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
"Make the best spot the difference game" bounty.

Three hand-drawn SVG scenes — **Lantern Cottage**, **Harbor at Dusk**, and
**Autumn Market** — each with **ten differences** hiding between the original
and altered pictures. Everything is generated in code: no image assets, no
fonts, no network requests.

## Play

Open `game/index.html` in a desktop browser. That's it — it runs from static
files, offline.

- **Mouse:** click a difference in either picture.
- **Keyboard:** Tab to a picture, move the ring with the arrow keys
  (Shift for bigger steps), press Enter to guess. `H` for a hint, `R` to restart.
- Numbered markers appear on **both** pictures for every difference found,
  with a "still hidden" counter, progress dots, timer, score, mistake
  tracking, three hints per scene, sound effects, and a star-rated win screen.

## Screenshots

![Lantern Cottage, mid-game](screenshots/01-lantern-cottage.jpg)
![Harbor at Dusk, mid-game](screenshots/02-harbor-at-dusk.jpg)
![Autumn Market, mid-game](screenshots/03-autumn-market.jpg)
![Win screen](screenshots/04-win-screen.jpg)

## Repository layout

- `game/index.html` — the whole game (HTML/CSS/JS, scenes drawn as SVG)
- `main.ts` — entrypoint the grader runs; copies `game/` and `screenshots/`
  to the output directory and writes `dossier.json` (through
  `vendor/makefun-game.ts` when the kit library is present)
- `screenshots/` — real renders of the game mid-play
- `LICENSE` — MIT

## Run the entrypoint

```sh
node main.ts            # writes ./output (or $MAKEFUN_OUTPUT_DIR)
```

Node 22+ (uses only the standard library).

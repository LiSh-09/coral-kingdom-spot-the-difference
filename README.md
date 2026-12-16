# Reef Riddle — Spot the Difference

A hand-drawn undersea spot-the-difference game. Two near-identical pictures
sit side by side; click every difference you can find in either picture.

## The five scenes

1. **Shallow Coral Reef** — 5 differences among the coral, a turtle in a hat,
   and a school of fish in the sunbeams.
2. **Shipwreck Bay** — 6 differences on and around a tilted wreck: its flag,
   anchor, portholes, barrels and spilled treasure.
3. **Jellyfish Drift** — 7 differences under a full moon, among drifting
   jellyfish and a ring of bubbles.
4. **The Glowing Deep** — 8 differences in the dark: an anglerfish's lure,
   glowing mushrooms, crystals and clusters of living light.
5. **Whale Fall & Vents** — 10 differences around a whale skeleton, tube
   worms, a crab, and a black-smoker vent.

## How to play

- Click a difference in **either** picture. Found differences get a red ring
  and a check mark on both pictures at once, and the remaining counter and
  progress dots update immediately.
- Correct find: **+100**. Wrong click: **−25** and the picture shakes.
- **Hint** button (or the `H` key): −30, a pulsing yellow ring shows one
  remaining difference for a few seconds.
- **Restart** button (or `R`) restarts the scene; keys `1`–`5` jump between
  levels. Finishing a scene awards a time bonus and unlocks the next one.
- Gentle WebAudio chimes confirm finds, mistakes and victories. No audio
  files, no images, no fonts, no network: every scene is original SVG drawn
  by the code in the single file `game/index.html`.

## Running it

Open `game/index.html` in any desktop browser, or serve the folder:

```sh
python3 -m http.server --directory game 8080
# then open http://localhost:8080
```

Useful URL parameters (used for the screenshots): `?level=1..5`,
`?found=N` pre-marks the first N differences, `?t=SECONDS` and `?score=N`
preset the HUD, `?shot=1` freezes the ambient animation.

## Handing in

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with
`buildDossier` from `vendor/makefun-game.ts`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`. `vendor/makefun-game.ts` is the official make.fun
library, copied unmodified from the competition kit.

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/LiSh-09/coral-kingdom-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/LiSh-09/coral-kingdom-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

# HAMMER TIME — Championship Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/qinfenmiao/hammer-time-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/qinfenmiao/hammer-time-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Entry for the make.fun bounty **Make the best curling game**:
https://make.fun/c/best-curling-game-20261228-2125

A complete curling game in one static page: 4 ends (or a quick 2), 8 stones
per team per end, alternating throws, hammer to the team that did not score,
hog-line and free-guard-zone rules, drag-to-aim with a predicted curling line
and a weight meter (LIGHT / GUARD / DRAW / FIRM / HIT), hold-to-sweep brush
trails, and an AI skip that guards, draws around guards, and takes out.

Play it: `node serve.ts`, then open http://localhost:8080 — no build step,
no network requests, everything under `game/`.

Hand-in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` copies `game/`
and `screenshots/` to `out/` and writes `out/dossier.json`.

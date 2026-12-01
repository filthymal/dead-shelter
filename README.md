[![make.fun · best-survival-game-20261130-2200](https://make.fun/badge/best-survival-game-20261130-2200.svg)](https://make.fun/bounty/best-survival-game-20261130-2200?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)
[![rank](https://make.fun/badge/best-survival-game-20261130-2200/filthymal/dead-shelter/rank.svg)](https://make.fun/bounty/best-survival-game-20261130-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)
[![reward](https://make.fun/badge/best-survival-game-20261130-2200/filthymal/dead-shelter/reward.svg)](https://make.fun/bounty/best-survival-game-20261130-2200?utm_source=github&utm_medium=readme&utm_campaign=best-survival-game-20261130-2200)

# 🧟 DEAD SHELTER — Zombie Survival

A browser survival game: **build by day, survive by night.**

The horde comes when the sun goes down. While it's light, chop trees, mine rocks and
pick berries. Spend them on a shelter that keeps you alive: **walls** to block the
horde, **spike traps** to shred it, a **campfire** to heal by — and craft real
weapons, a **stone spear** and a **bow**, to fight back. Eat or starve. Every night
the horde grows.

## Play

```sh
node serve.ts          # serves game/ on http://localhost:8080
```

…or open `game/index.html` with any static file server. No build step, no dependencies,
no network requests — everything is a static file under `game/`.

## Controls

| Input | Action |
|---|---|
| WASD / arrows | Move |
| Mouse | Aim |
| Left click (hold) or Space | Attack / harvest |
| 1 / 2 / 3 | Select Wall / Spike Trap / Campfire, click ground to build |
| 4 / 5 | Craft Stone Spear / Bow |
| F | Eat berries (+hunger, +a little health) |
| Esc | Cancel building placement |

Scripted scenes for screenshots: `?shot=start|play|end&seed=1` (see `shots.json`).

## Features

- Full day/night cycle — gather and build for 75s, defend for 60s, escalating waves
- Resource gathering: wood, stone, berries (nodes respawn over time)
- Shelter building: placeable walls with HP that zombies chew through
- Crafting: spike traps, healing campfires, two weapon tiers
- Hunger system — starve and you bleed health; campfires heal
- Tough brute zombies join the horde as days pass; zombies burn at dawn
- Score: nights survived + kills, endless escalation

## Entry layout (make.fun)

- `game/` — the game itself (plain HTML5 Canvas + vanilla JS)
- `screenshots/` — real renders of the game, taken by its maker
- `main.ts` — hands the entry in: copies `game/` + `screenshots/` to the output dir and writes `dossier.json`
- `vendor/makefun-game.ts` — the kit's library, unmodified

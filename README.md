[![make.fun](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![make.fun rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/Rebirth-10086/roguelike-deckbuilder-makefun/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![make.fun reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/Rebirth-10086/roguelike-deckbuilder-makefun/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)

# 🔥 EMBERFALL — Ashes of the Last Deck

**Every card you play burns to ash. Fill the Ash Meter and it DETONATES.**

A complete roguelike deckbuilder in a single static HTML file — no build step, no network, no assets.
Climb 8 floors of the Ashen Ascent, build your deck after every battle, and kill VORATH, the Furnace Tyrant.

## The one rule

Played cards don't go to your discard pile — they **burn**, filling the Ash Meter (8 pips).
The moment it fills, the ash **detonates**: heavy damage and Burn to every enemy,
and your burned cards reform in your discard pile. Cheap 0-cost cards, Stoke/Fan effects and
Ash-scaling cards (Ashen Edge, Ash Veil, Final Spark) all revolve around timing the blast.

## What's inside

- **Branching node map** — battles, elites, rest fires (heal or reforge/upgrade a card), a shop, gamble-events, and a boss
- **Turn-based card combat** — Energy, hand, draw/discard/ash piles, Block, enemy intent telegraphs
- **Statuses** — Burn (damage over time), Weak, Vulnerable, Strength, Dexterity
- **26 cards** across common/uncommon/rare, each with an upgraded `+` form; pick 1 of 3 after every fight
- **8 relics** from elites and events that bend the ash economy
- **Seeded runs** — same seed, same climb; retry or roll a new one from the end screen
- **Keyboard + mouse** — click cards/enemies, or 1–9 select, ←/→ target, Enter play, Space end turn
- Synthesized sound effects (WebAudio), animated damage numbers, detonation flash, rising embers

## Play

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
npx serve game   # or any static server
```

Optional: `?seed=424242` for a specific run.

## Hand-in

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` to `/output`
(or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via the vendored `vendor/makefun-game.ts`.

## License

MIT — see `LICENSE`.

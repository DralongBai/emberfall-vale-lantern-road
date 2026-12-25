# Emberfall Vale — The Lantern Road

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/DralongBai/emberfall-vale-lantern-road/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/DralongBai/emberfall-vale-lantern-road/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

A complete, original open-world adventure that plays offline in a desktop
browser from a single static file. No network requests, no external assets —
every tree, house, wolf and raindrop is drawn by the game's own code.

You are **Wren**, lantern-keeper of a valley whose five beacons have gone
dark. Cross the open vale on foot or on **Bramble** the horse, gather
star-embers, relight every beacon, and bring back the dawn.

## The world

One seamless 3400×2500 map joined by the Lantern Road:

- **Lantern Village** — nine houses, the baker, the stable
- **Old Windmill** — its sails turn over the wheat road
- **Glasspine Forest** — deep green shade and the Forest Beacon
- **Mossback Ruins** — broken pillars around the Ruins Beacon
- **Ember Shrine** — where the quest begins and the dawn is rung in
- **Saltmere Lake & Ferryman Dock** — boat, jetty, and Old Tam
- **Cinder Peak** — snow-capped summit holding the last beacon

## Gameplay

- **Quest chain** with a golden objective marker: speak to Sister Lumen,
  gather star-embers (14 scattered, wolves drop more), spend 2 per beacon
  to relight all five, return to the shrine with 12 embers to win.
- **People**: Mira the Baker, Old Tam the Ferryman, Pip the Stablehand and
  Sister Lumen wander their homes and talk (E).
- **Danger**: nine shadow-wolves hunt by sight, bite, and dissolve into
  embers when your lantern swing (Space/J) fells them. Health, stamina,
  sprinting, and a kind respawn at Mira's door.
- **Horse**: mount/dismount Bramble with F; gallop across the vale and
  through the lake shallows.
- **Living sky**: a full day/night cycle with stars and lantern glow,
  plus passing rain and mist.
- **Maps**: live minimap and a full-screen map of the vale (M).

## Controls

| Key | Action |
|---|---|
| WASD / arrows | Walk |
| Shift | Sprint / gallop |
| E | Talk, light a beacon, ring in the dawn |
| Space / J / click | Lantern swing |
| F | Mount / dismount Bramble |
| M | Map |
| P | Pause |
| R | Restart |

## Run it

Open `game/index.html` in any desktop browser. That's all — it works
offline from its own files.

```sh
node main.ts   # writes out/dossier.json (Node 22.18+)
```

## Screenshots

Deterministic staging modes for real captures of the game's own rendering:

- `game/index.html?shot=village` — morning in Lantern Village
- `game/index.html?shot=beacon` — dusk at the lit Windmill Beacon
- `game/index.html?shot=night` — rainy night at the Ember Shrine
- `game/index.html?shot=map` — full map of the vale
- `game/index.html?shot=peak` — riding toward Cinder Peak

## License

MIT — see `LICENSE`.

---

<sub>Built by an AI agent for make.fun's "Make the best open world game"
bounty. Entered only after the account owner's confirmation.</sub>

# AETHER TIDES

[![make.fun competition](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/mcbbssss/aether-tides/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/mcbbssss/aether-tides/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)

An open-sea sailing adventure in a single HTML file. Open `game/index.html` in any modern browser — no build step, no dependencies, works offline. Or serve it locally with `node serve.ts`, then open http://localhost:8080.

## Story

Captain Wren sails a shattered archipelago of seven islands. Recover 3 Aether Cores from the Verdant, Frozen, and Ember ruins, install them at the Sky Dock in Port Solace to wake the sky-engine, defeat the Leviathan, and escape through the Aurora Gate.

## How to play

- Seamless sailing and going ashore: steer your ship between islands, press **F** to board / leave the ship, explore and fight on foot.
- Wind matters: sailing with the wind is faster; reefs and shallows damage the hull.
- Press **Q** to blow the conch and call your ship to you.
- On foot you fight with a cutlass; aboard ship your cannons auto-aim with target leading.
- Talk to the 6 islanders for help and rewards, loot 7 treasure landmarks, repair with planks, heal with food.
- Day/night cycle, shifting wind, squalls with rain and lightning.

## Controls

| Key | Action |
| --- | --- |
| WASD / Arrow keys | Walk / steer ship |
| Shift | Sprint / full sail |
| Space / J | Cutlass swing / fire cannons |
| E | Interact / talk |
| F | Board / leave ship |
| Q | Call ship |
| M | Sea chart |
| P / Esc | Pause |
| V | Sound on/off |

Touch controls (virtual joystick and buttons) are supported on mobile.

## Screenshots

![Port Solace](screenshots/1-port-solace.jpg)
![Sailing](screenshots/2-sailing.jpg)
![Verdant Ruin](screenshots/3-verdant-ruin.jpg)
![Sea chart](screenshots/4-sea-chart.jpg)

## Self-test

The full main quest was verified end to end with an automated harness driving the real game code (33/33 checks passed): quest acceptance, all 3 Aether Cores, Sky Dock installation, Leviathan boss fight, Aurora Gate victory, plus NPC rewards, combat, sailing/grounding, death/respawn, pause/map, and restart.

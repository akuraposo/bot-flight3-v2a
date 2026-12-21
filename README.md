# PATCHWORK SKY: Swap-or-Sink Run

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/akuraposo/bot-flight3-v2a/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/akuraposo/bot-flight3-v2a/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

Her wing is a quilt. Her propeller came off a ship. Her tail is a kite.
You are flying Patchwork — a plane stitched together from spare parts —
over patchwork fields, a river, villages and a windmill ridge.

Thread three glowing sky-rings. Twice, mid-flight, a part lets go: the
left wing tears off, then the propeller snaps. Each time a decision card
offers two improbable spares and **you press 1 or 2 to swap parts in
mid-air** — a balloon wing that floats but drags, a sail wing that is
fast but sinky, a huge ship propeller that wobbles, a gentle desk-fan
prop that sips fuel. Every swap genuinely rewrites the flight physics:
lift, thrust, agility, drag and gravity all change, and the kite tail
drifts while the ship prop shakes her nose. Then bring the quilt home
slow onto Runway 27 before the fuel or the airframe gives up.

One self-contained `game/index.html`: canvas-drawn scenery, plane, HUD
and sound (WebAudio oscillators). No assets, no network, no build step.

## How to play

| Input | Action |
|---|---|
| `Enter` | Start the run |
| `WASD` / arrow keys | Steer Patchwork |
| `Shift` | Boost |
| `Space` | Brake (needed for a slow touchdown) |
| `1` / `2` | Swap in the spare part on the decision card |
| Mouse drag | Steer toward the pointer |
| `P` | Pause |
| `R` | Restart |

Clean rings and quick swaps build your streak and score multiplier.
Watch the HUD: mission goals, sector chart, tower radio, airframe
damage diagram, fitted-parts list, altitude / speed / heading / wind,
and eight gauges (fuel, hull, lift, thrust, agility, drag, speed,
altitude) that move when your parts change.

## Screenshots

![Cover — propeller snapped, balloon wing holding her up, decision card open](screenshots/1-cover.jpg)
![Title](screenshots/2-title.jpg)
![Final approach to Runway 27](screenshots/3-runway.jpg)
![Patchwork down safe](screenshots/4-win.jpg)

Deterministic renders: `game/index.html?shot=cover|title|runway|win&seed=7`.
Self-test (autopilot must win, idle pilot must lose): `game/index.html?test=1`.

## Build

```sh
node main.ts   # stages game/ + screenshots/ + dossier.json into $MAKEFUN_OUTPUT_DIR or /output
```

MIT licensed — see [LICENSE](LICENSE).

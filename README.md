# TIDEBACK — Village on a Turtle

[![Competition](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/c/best-open-world-game-20261224-0000)
[![Rank](https://make.fun/badge/best-open-world-game-20261224-0000/mojizaizai/tideback/rank.svg)](https://make.fun/c/best-open-world-game-20261224-0000)
[![Reward](https://make.fun/badge/best-open-world-game-20261224-0000/mojizaizai/tideback/reward.svg)](https://make.fun/c/best-open-world-game-20261224-0000)

Your village rides the shell of a colossal sea turtle — five lamplit houses,
a red-striped lighthouse with a turning beam, pine trees, string lights, and
one very patient old girl underneath it all. Tonight the sea is wide open:
five regions from the Lantern Shallows to the Dawn Gate, castaways waving
from dark islands, moon-pearls glowing in the deep, jellyfish bells, a
drowned city, and a storm reach where kraken arms rise out of the rain.

Rescue **6 castaways**, gather **10 moon-pearls**, and sail through the
**Dawn Gate** before the seven-minute night runs out and the sky turns.

## The open sea

- **Lantern Shallows** — learn her pace among fireflies and shore lanterns
- **Kelp Forest** — green towers, god rays, drifting jelly bells that sting
- **The Sunken City** — arches and lit windows of a drowned capital, pearls in the ruins
- **Storm Reach** — rain, lightning, gusts, and kraken arms you must time or dive under
- **Dawn Gate Approach** — rune pillars and a ring of light that opens when the village is whole

Dive and the village breathes inside an air dome on her shell; rescued
villagers ride up top and wave. A minimap strip tracks pearls, castaways,
the gate and the turtle across all 16,800 metres of sea.

## Sailing

- `←` `→` / `A` `D` swim, `↑` `↓` / `W` `S` surface and dive (she is buoyant — hold to stay down)
- `Shift` sprint on the wind bar, `E` bring a castaway aboard, `Space` lantern pulse scatters jellyfish
- `P` pause, `M` mute; touch drag steers, double-tap pulses
- Mind the shell bar: jelly stings and kraken slams hurt; the dawn timer never stops

## Run it

Play locally with `node serve.ts`, then open http://localhost:8080.
The game is one static file under `game/` — no build step, no libraries, no network.

Hand it in with:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

# Rail Sentinel

![Rail Sentinel Simulator](docs/simulator.jpg)

A railway track safety project: detect when track is being dismantled in sequence, predict where the next cut will be, alert the stations and stop approaching trains. The hardware idea uses NodeMCU ESP8266 boards with 433 MHz radio and a sensor node on each track segment. This repository holds three interactive web tools that explain and test the design.

**Live app:** https://fahim6285.github.io/rail-sentinel/

| Tool | What it does |
|---|---|
| [Simulator](https://fahim6285.github.io/rail-sentinel/simulator/) | Scenarios (normal run, natural crack, sequential dismantling, noisy radio, train too close, driver-only), radio frames sent and lost, response times, component lab, firmware and viva notes. |
| [Rail Guard](https://fahim6285.github.io/rail-sentinel/guard/) | Tap a rail piece to cut it. Up to three tracks, radio quality settings, station notices, train braking and derailment risk. |
| [Circuit Studio](https://fahim6285.github.io/rail-sentinel/circuit-studio/) | Choose break sensor, RF link, antenna, relay logic and tracks, wire the pins, then see how the train behaves. |

![Rail Guard](docs/guard.jpg)
![Circuit Studio](docs/circuit-studio.jpg)

## Run it yourself

Open any `index.html` in a browser, or serve the folder with a static server. The pages load their fonts from Google Fonts and fall back to system fonts offline.

## Important

This is an educational prototype, not a certified railway safety system. See [DISCLAIMER.md](DISCLAIMER.md).

## Licence

MIT, see [LICENSE](LICENSE). Fonts (Barlow Condensed, IBM Plex Sans and Mono) are under the SIL Open Font Licence.

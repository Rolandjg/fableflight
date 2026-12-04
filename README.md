<div align="center">

# FableFlight

**An open world flight simulator built in pure Rust.**

Real world weather. Live air traffic. The entire planet to explore.

<br>

[![Download](https://img.shields.io/badge/Download-Latest_Release-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Rolandjg/fableflight/releases/latest)
[![Discord](https://img.shields.io/badge/Discord-Join_Us-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/9akYzMRBc6)
[![Rust](https://img.shields.io/badge/Rust-1.85+-CE422B?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

<br>

https://github.com/user-attachments/assets/4f8833da-13c0-4d20-a50b-c0acf2d88df1

**[Features](#features)** &nbsp;|&nbsp; **[Download](#download)** &nbsp;|&nbsp; **[Controls](#controls)** &nbsp;|&nbsp; **[Building](#building)** &nbsp;|&nbsp; **[Multiplayer](#multiplayer)** &nbsp;|&nbsp; **[Help](#troubleshooting)**

</div>

## Features

* **Fly anywhere.** Every airport on Earth, with real navaids and radio frequencies.
* **A living sky.** Live weather and real air traffic around you.
* **A detailed world.** Power lines, wind turbines, chimneys and ships placed from OpenStreetMap.
* **Hands on cockpits.** Click, hold or scroll any switch, lever or knob.
* **Real systems.** Engine start, flaps, gear, reversers, afterburners and a full autopilot.
* **More aircraft.** Download extra planes from FGAddon in the hangar.
* **Multiplayer.** On by default, with relays you can host yourself.
* **AI copilot.** Connect an AI assistant through the optional `fableflight-mcp` bridge.
* **Runs anywhere.** Presets down to Very Low, with FSR upscaling for laptops.

## Download

> **[Get the latest release](https://github.com/Rolandjg/fableflight/releases/latest)**, unpack it, and run **`fableflight-launcher`**.

On Windows, the setup installer needs no admin rights and adds a Start menu entry and an uninstaller.

## Controls

Every binding can be changed in **Settings > Controls**. Gamepads are supported.

<details open>
<summary><b>Flight</b></summary>
<br>

| Action | Key |
| :-- | :-- |
| Pitch | `W` `S` |
| Roll | `A` `D` |
| Rudder | `Q` `E` |
| Throttle | `Left Shift` `Left Ctrl` |
| Boost or afterburner | `Space` |
| Pitch trim | `Numpad 7` `Numpad 1` |
| Mouse yoke | `\` |

</details>

<details>
<summary><b>Aircraft and engine</b></summary>
<br>

| Action | Key |
| :-- | :-- |
| Flaps | `F` `V` |
| Landing gear | `L` |
| Brakes / Parking brake | `B` / `.` |
| Speedbrake or chute | `/` |
| Thrust reversers (hold) | `Z` |
| Canopy | `6` |
| Auto start engine | `F4` |
| Battery / Magnetos / Starter | `Insert` / `I` / `O` |
| Mixture | `Page Up` `Page Down` |
| Carb heat / Pitot heat / Anti ice | `F7` / `F8` / `Home` |

</details>

<details>
<summary><b>Autopilot</b></summary>
<br>

| Action | Key |
| :-- | :-- |
| Autopilot on or off | `F5` |
| HDG / NAV / APR / ALT | `7` / `8` / `9` / `0` |
| Heading bug | `-` `=` |
| Altitude select | `;` `'` |

</details>

<details>
<summary><b>Camera and interface</b></summary>
<br>

| Action | Key |
| :-- | :-- |
| Chase or cockpit view | `C` |
| HUD / Minimap / Full map | `H` / `` ` `` / `J` |
| Flight panel / Pause menu | `Tab` / `Esc` |
| Go to place / Respawn / Pause | `G` / `R` / `P` |
| Sound / Screenshot | `U` / `F12` |
| Full screen | `F11` or `Alt+Enter` |

</details>

## Building

Requires **Rust 1.85** or newer.

| Platform | Prerequisites |
| :-- | :-- |
| **Debian, Ubuntu** | `sudo apt-get install libasound2-dev libudev-dev pkg-config` |
| **Fedora** | `sudo dnf install alsa-lib-devel systemd-devel pkgconf-pkg-config` |
| **macOS** | `xcode-select --install` |
| **Windows** | MSVC C++ Build Tools with **C++ ATL for x64/x86** |

```sh
cargo run --release
```

> [!NOTE]
> The crate is named `fablegame`. Official downloads use `cargo build --profile dist`, which builds slower and runs slightly faster.

## Configuration

<details>
<summary><b>Launch options</b></summary>
<br>

| Option | Effect |
| :-- | :-- |
| `--windowed` | Start in a window |
| `--graphics very-low` | Lowest graphics preset |
| `--offline` | Fly with cached data only |
| `--mute` | Start with sound off |
| `FABLE_GOOGLE_KEY` | Enable Google 3D Tiles |
| `FABLE_GPU_TIMES=1` | Log GPU time per render stage |

Run `fablegame --help` for everything else.

</details>

<details>
<summary><b>File locations</b></summary>
<br>

| Platform | Settings | Cache and logs |
| :-- | :-- | :-- |
| Linux | `~/.config/fablegame/` | `~/.cache/fablegame/` |
| macOS | `~/Library/Application Support/fablegame/` | `~/Library/Caches/fablegame/` |
| Windows | `%APPDATA%\fablegame\` | `%LOCALAPPDATA%\fablegame\` |

</details>

## Multiplayer

You fly online by default under a random pilot name. Change it, pick a server, or go offline in **Settings > Multiplayer**.

To host your own relay, open UDP port **7480** and run:

```sh
cd relay && docker compose up -d
```

See [docs/relay.md](docs/relay.md) for details.

## Troubleshooting

| Problem | Fix |
| :-- | :-- |
| **Will not start** | Check `last-run.log` in the cache folder and update your GPU drivers. |
| **Low frame rate** | Choose the Very Low preset, turn off clouds, and lower render resolution. |
| **No sound** | Press `U` to unmute. Audio reconnects on its own. |
| **Gamepad missing on Linux** | Add your user to the `input` group and install `libudev`. |
| **No internet** | Launch with `--offline`. |

## Contributing

Contributions are welcome. Read [AGENTS.md](AGENTS.md) first, and join the [Discord](https://discord.gg/9akYzMRBc6) to share ideas.

## License

FableFlight is released under the [MIT License](LICENSE).

<details>
<summary><b>Data and asset credits</b></summary>
<br>

| Data | Source | License |
| :-- | :-- | :-- |
| Airports, navaids, frequencies | [OurAirports](https://ourairports.com/data/) | Public Domain |
| Night lights | NASA Black Marble 2016 | Public Domain |
| Power lines, turbines, chimneys, ferries | [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors | [ODbL](https://opendatacommons.org/licenses/odbl/) |
| Map tiles | [OpenFreeMap](https://openfreemap.org) | [ODbL](https://opendatacommons.org/licenses/odbl/) |
| Balloon passengers | [MakeHuman](http://www.makehumancommunity.org) | CC0 |
| Fonts | Barlow, IBM Plex Mono | SIL OFL 1.1 |
| Upscaling shaders | AMD FidelityFX ([notice](docs/upscaling.md)) | MIT |
| Downloadable aircraft | [FGAddon](https://wiki.flightgear.org/FGAddon) | Per aircraft `source.json` |

</details>

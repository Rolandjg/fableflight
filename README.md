<div align="center">

# Fable Flight

### An Open-World Flight Simulator Built in Pure Rust

Explore the skies with real-world weather, live air traffic, and an immersive open-world flying experience.

*Created with Claude Fable 5.2, Opus 5.5 and other AI's*

<br>

[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/9akYzMRBc6)
[![Rust](https://img.shields.io/badge/Rust-CE422B?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![YouTube](https://img.shields.io/badge/Youtube-FF0033?style=for-the-badge&logo=Youtube&logoColor=white)](https://www.youtube.com/@FableFlightTeam)
<br>
</div>
<div align="center">
  <video
    src="https://github.com/user-attachments/assets/4f8833da-13c0-4d20-a50b-c0acf2d88df1"
    width="800"
    controls>
  </video>
</div>

## Download
Download the [latest release](https://github.com/Rolandjg/fableflight/releases/latest), unpack it, and run **`fableflight-launcher`** (`fableflight-launcher.exe` on Windows). On Windows, the `-setup.exe` installs it for your user (no admin rights) with a Start menu entry and an uninstaller.

## Compiling

Requires **Rust 1.85+** (edition 2024). Note that the Cargo crate and main simulator binary are named `fablegame` (the optional AI copilot bridge binary is `fableflight-mcp`, and the launcher is `fableflight-launcher`), while the application is Fable Flight.

### Platform prerequisites

- **Linux (Debian / Ubuntu):**
  ```sh
  sudo apt-get update && sudo apt-get install -y libasound2-dev libudev-dev pkg-config
  ```
- **Linux (Fedora):**
  ```sh
  sudo dnf install alsa-lib-devel systemd-devel pkgconf-pkg-config
  ```
- **macOS:** Xcode Command Line Tools (`xcode-select --install`).
- **Windows:** [Rust](https://www.rust-lang.org/tools/install) with the MSVC C++ Build Tools. On Windows x64, use **Visual Studio Installer** to modify your Build Tools installation and add **C++ ATL for x64/x86** under **Individual components**. ATL provides `atls.lib`, which the bundled DirectX shader compiler needs at link time.

### Build and run

```sh
cargo run --release
```

Or build the release binaries (`target/release/fablegame`, `target/release/fableflight-mcp` and `target/release/fableflight-launcher`) with:

```sh
cargo build --release --locked
```

The release profile uses thin LTO and incremental builds so a change rebuilds quickly. The published downloads are built with `cargo build --profile dist` (full LTO, one codegen unit, into `target/dist`), which takes much longer and runs a few percent faster.

## Default Controls

All bindings can be customized in **Settings → Controls**. In cockpit view, hover over switches, levers, and knobs to click, hold, or scroll them directly with the mouse (or the gamepad's aim dot).

| Action | Default Key |
| --- | --- |
| Pitch down / up | `W` / `S` |
| Roll left / right | `A` / `D` |
| Rudder left / right | `Q` / `E` |
| Throttle up / down | `Left Shift` / `Left Ctrl` |
| Pitch trim down / up | `Numpad 7` / `Numpad 1` |
| Wheel brakes / Parking brake | `B` / `.` |
| Flaps down / up a notch | `F` / `V` |
| Landing gear | `L` |
| Speedbrake / Braking chute | `/` |
| Thrust reversers (hold) | `Z` |
| Canopy open / close | `6` |
| Boost / Afterburner (or hold throttle up past full power) | `Space` |
| Auto-start / stop engine | `F4` |
| Battery master / Magnetos / Starter | `Insert` / `I` / `O` |
| Mixture richer / leaner | `Page Up` / `Page Down` |
| Autopilot toggle / HDG / NAV / APR / ALT | `F5` / `7` / `8` / `9` / `0` |
| Heading bug / Altitude preselect | `-` `=` / `;` `'` |
| Camera (chase / cockpit) | `C` |
| HUD / Minimap toggle | `H` / `` ` `` |
| Go to place / Respawn / Pause | `G` / `R` / `P` |
| Flight panel / Pause menu | `Tab` / `Esc` |
| Sound toggle / Screenshot | `U` / `F12` |
| Full screen / window | `F11` or `Alt+Enter` |
| Mouse yoke | `\` |
| Full-size map | `J` |
| Carburettor heat / Pitot heat / Anti ice | `F7` / `F8` / `Home` |

The game starts in borderless full screen. Turn this off in **Settings → General**, or pass `--windowed` (or `--width`/`--height`) for a single run.

## Configuration & Data Paths

| Platform | Config (settings, bindings, logbook, Google key, MCP token) | Cache (tiles, downloaded hangar cache) |
| --- | --- | --- |
| **Linux** | `~/.config/fablegame/` | `~/.cache/fablegame/` |
| **macOS** | `~/Library/Application Support/fablegame/` | `~/Library/Caches/fablegame/` |
| **Windows** | `%APPDATA%\fablegame\` | `%LOCALAPPDATA%\fablegame\` |

When using optional Google Maps imagery/3D tiles, prefer setting the `FABLE_GOOGLE_KEY` environment variable (or entering the key in **Settings → Map**) rather than passing `--google-key` on the command line.

## Troubleshooting

- **GPU startup or driver issues:** Run from a terminal to see GPU error output. Make sure Vulkan (Linux/Windows), DX12 (Windows), or Metal (macOS) drivers are up to date. On integrated GPUs, try `--graphics very-low` or set `FABLE_MSAA=1`.
- **Low frame rate / laptops without a dedicated GPU:** In **Settings → Graphics**, pick the **Very Low** preset (the first start on integrated graphics picks Very Low on Intel, Low elsewhere). For more speed, set **Clouds** to Off and lower **Render resolution** (down to 35%). A 30 fps **Frame limit** keeps the laptop cooler and saves battery. To see where the GPU time goes, run with `FABLE_GPU_TIMES=1`: it logs the time spent in each render stage.
- **No sound or switched headphones:** Audio automatically attempts to reopen the default output device every few seconds after a stream error. Use `U` to toggle mute or `--mute` to launch silently.
- **Offline / slow network:** Launch with `--offline` to fly using only cached tiles and built-in data.
- **Linux gamepads not detected:** Ensure your user has read access to `/dev/input/event*` (usually the `input` group) and `libudev` is installed.
- **Invalid command-line flags:** Run `fablegame --help` to see all supported options.
- **The game stops while starting from the launcher:** the launcher shows the game's last log lines, and the full log of the last run is in the cache folder as `last-run.log` (Home → Open the last game log).

## Multiplayer

Multiplayer is on by default, under a random pilot name (such as `SwiftKestrel27`). Change the name, pick a server, or turn multiplayer off in the **Multiplayer** settings. Offline and scripted runs (`--offline`, `--shot`, `--record`, `--bench`, `--headless`) stay off the network unless `--mp` is given. To host a relay:

```sh
cd relay
docker compose up -d
```
Allow UDP port `7480` through your firewall.

Read [docs/relay.md](docs/relay.md) for more info.

## Assets & Attributions

The source code is licensed under the MIT License (see [LICENSE](LICENSE)). Bundled data and media assets include:

- **Airports, navigation aids & radio frequencies (`assets/airports.tsv.gz`, `assets/navaids.tsv.gz`, `assets/frequencies.tsv.gz`):** Derived from [OurAirports](https://ourairports.com/data/) (Public Domain); `assets/mkfreq.py` rebuilds the frequencies.
- **Night lights (`assets/night_lights.bin`):** Block-wise zlib-compressed global radiance tiles packed from NASA Earth Observatory's Black Marble 2016 dataset (Public Domain).
- **Fonts (`assets/fonts/`):** Barlow and IBM Plex Mono, licensed under the SIL Open Font License 1.1 (see `assets/fonts/OFL-Barlow.txt` and `assets/fonts/OFL-IBMPlexMono.txt`).
- **AMD FidelityFX Super Resolution:** `src/shaders/fsr3.wgsl` and the FSR 1/RCAS functions in `src/shaders/post.wgsl` are ported from AMD's FSR SDK v2.4.0 (MIT; notice in [docs/upscaling.md](docs/upscaling.md)). AMD's FSR 4 runtime is not bundled: it is downloaded from AMD at the player's request, under AMD's licence.
- **Google Maps badge (`assets/google_maps_logo.png`):** Displayed when optional Google Maps Platform imagery or Photorealistic 3D Tiles are enabled, per Google Maps attribution requirements.
- **Power lines (downloaded, not bundled):** Every transmission and distribution line in [OpenStreetMap](https://www.openstreetmap.org/copyright), © OpenStreetMap contributors, available under the [Open Database License](https://opendatacommons.org/licenses/odbl/); cut into regional bundles by `assets/mkpower.py` and published as release assets (see [docs/power-lines.md](docs/power-lines.md)). The pylons are procedural (`assets/blender/pylons.py`).
- **Wind turbines (`assets/wind_turbines.bin.gz`):** Positions and, where tagged, hub heights and rotor diameters of every wind turbine in [OpenStreetMap](https://www.openstreetmap.org/copyright), © OpenStreetMap contributors, available under the [Open Database License](https://opendatacommons.org/licenses/odbl/); packed by `assets/mkturbines.py` (sizes it lacks are estimated). The turbine model is procedural (`assets/blender/wind_turbine.py`).
- **Chimney stacks and cooling towers (`assets/stacks.bin.gz`):** Positions, heights, outlines and materials of every chimney and cooling tower in [OpenStreetMap](https://www.openstreetmap.org/copyright), © OpenStreetMap contributors, available under the [Open Database License](https://opendatacommons.org/licenses/odbl/); packed by `assets/mkstacks.py` (sizes it lacks are estimated). Which ones are working, and the houses' fires and the bonfires, are made up (`src/smoke.rs`); the stack and tower models are procedural.
- **Boats and ships (downloaded with the map, not bundled):** Ferry routes (`route=ferry`), water, harbours and piers from the [OpenFreeMap](https://openfreemap.org) vector tiles of [OpenStreetMap](https://www.openstreetmap.org/copyright) data, © OpenStreetMap contributors, [Open Database License](https://opendatacommons.org/licenses/odbl/). Shipping lanes and anchorages are made up (`src/boats/region.rs`); the boat models are procedural (`src/boats/models.rs`), their liveries generic and fictional.
- **Balloon passengers (`assets/balloon_people.bin.gz`):** Built by `assets/blender/people.py` with [MPFB](https://static.makehumancommunity.org/mpfb.html) from the MakeHuman system assets (bodies, skins, clothes, hair, eyes), released as CC0 by the [MakeHuman](http://www.makehumancommunity.org) project (Data Collection AB, Joel Palmius, Jonas Hauquier).
- **Aircraft models, textures, and audio (`assets/*.bin.gz`, `assets/*_paint.jpg`, `assets/audio/`, `assets/ui/`):** Project-authored or procedural assets bundled with Fable Flight. Optional downloadable aircraft from [FGAddon](https://wiki.flightgear.org/FGAddon) carry their own per-aircraft licenses recorded in each installed aircraft's `source.json`.

## Contributing

Contributions are welcome, see [AGENTS.md](AGENTS.md) for guidance on coding agent standards.

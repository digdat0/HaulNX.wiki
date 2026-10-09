**Systems:** about 30 out of the box, through RetroArch cores (NES through PlayStation/PSP, arcade, handhelds, ZX Spectrum) · **Runs as:** homebrew NRO (a frontend) · **Get it:** [github.com/jiraiya78/NXStation](https://github.com/jiraiya78/NXStation/releases)

> **Best effort:** this guide is community-maintained and may lag behind new releases. The project itself (linked above) is the authoritative source — if anything here doesn't match what you see, trust their instructions.

NXStation is a native Switch game-library frontend: it scans your SD card, shows each system and its games with box art, metadata, video previews and manuals, and launches the game in RetroArch. Think of it as a nicer front door to RetroArch rather than an emulator of its own. It's new (v1.0 landed in September 2026) and actively updated.

## Install

HaulNX can install and update it for you: **Emulators** tab on the Switch or in the desktop app → NXStation → Install. It goes to `sd:/switch/NXStation/NXStation.nro`, the folder the project expects.

To install by hand, download **`NXStation.nro`** from the [releases page](https://github.com/jiraiya78/NXStation/releases) and copy it to **`sd:/switch/NXStation/`**.

It needs:

- **[RetroArch](Emulator-RetroArch)** at `sd:/switch/retroarch_switch.nro`, with the cores you want in `sd:/retroarch/cores/`.
- For GameCube, Wii and 3DS, the standalone emulators it hands off to (set their paths in its **Settings › Core Paths**).
- A free **screenscraper.fr** account for box art and metadata (entered in its Settings).

## Point it at your HaulNX library

NXStation reads `sd:/roms/<system>/` — the same top-level folder HaulNX downloads into, so most systems show up with no setup. Its folder names follow the ES-DE layout (`nes`, `snes`, `n64`, `gba`, `psx` …); where one differs from HaulNX's folder name, add or rename that system in `sd:/switch/NXStation/settings/roms_config.json`.

PlayStation 2 isn't supported — use [NetherSX2](Emulator-NetherSX2).

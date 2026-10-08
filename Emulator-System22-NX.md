**Systems:** Namco System 22 arcade (`system22`) · **Runs as:** homebrew NRO + its own folder · **Get it:** [r4dius/system22-nx](https://github.com/r4dius/system22-nx/releases) — `system22-nx-<version>.zip`

> **Best effort:** this guide is community-maintained and may lag behind new releases. The project itself (linked above) is the authoritative source — if anything here doesn't match what you see, trust their instructions.

System22-NX is a Switch-optimised port of MAME's Namco System 22 driver — Ridge Racer, Rave Racer, Time Crisis, Alpine Racer and friends. It aims for 60 FPS **without** an overclock where possible, and adds optional enhancements: higher rendering resolutions (up to 720p handheld and 1080p docked), FXAA, texture filtering, widescreen and better LOD. It's a beta (v0.1, October 2026); its author describes it as almost entirely AI-written, and source code hasn't been published yet.

## Install

1. Download the zip from the [releases page](https://github.com/r4dius/system22-nx/releases) and extract the **`system22-nx` folder** into `sd:/switch/`. HaulNX's Emulators tab can install and update it for you.
2. Put the game zips in its **`roms`** subfolder, **including `namcoc71.zip` and `namcoc74.zip`** (the shared System 22 support sets). HaulNX downloads System 22 sets to `sd:/roms/system22/`; copy or move them across.

## Controls

- **X** opens per-game options.
- Racing games: **A** accelerates, **B** brakes, **X** changes the view.
- Gun games: aim with either stick (whichever moved last) plus motion; click that stick to recentre; **ZR** fires.
- **Minus** / **Plus** insert coins. On a single Joy-Con, hold **Plus** (or **Minus**) for 2 seconds for the menu.

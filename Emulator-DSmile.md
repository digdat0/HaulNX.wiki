**Systems:** VTech V.Smile (`v-smile`) · **Runs as:** homebrew NRO · **Get it:** [1timewire1/D.Smile_nx](https://github.com/1timewire1/D.Smile_nx/releases) — `dsmile_switch.nro` · **Firmware:** BIOS optional

> **Best effort:** this guide is community-maintained and may lag behind new releases. The project itself (linked above) is the authoritative source — if anything here doesn't match what you see, trust their instructions.

D.Smile NX is a native Switch port of **D.Smile**, a VTech V.Smile emulator originally made for Android. The Switch build shares the original's emulation core, with its own controller- and TV-friendly menus.

## Install

Download `dsmile_switch.nro` from the [releases page](https://github.com/1timewire1/D.Smile_nx/releases) (v1.1.0 as of October 2026) and copy it to `sd:/switch/`. HaulNX's Emulators tab can install and update it for you.

## Point it at your HaulNX library

V.Smile cartridges are `.bin` dumps — HaulNX puts them in `sd:/roms/v-smile/`. Browse to that folder from D.Smile's game list. The V.Smile BIOS is optional.

## Features

- Save states (3 slots per game) and rewind, plus cartridge NVRAM saves for the games that use them.
- PAL or NTSC video, and booting the BIOS on its own.
- Pixel, sharp and CRT display modes (curvature, scanlines, glow and more).
- A real power-off: quitting turns the console off the way its OFF button does, so the next launch resumes where the game left off.

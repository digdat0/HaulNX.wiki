**Systems:** Nintendo Game & Watch (`game-and-watch`) · **Runs as:** homebrew NRO · **Get it:** [1timewire1/Yokoi_Game_-_Watch_emulator_switch](https://github.com/1timewire1/Yokoi_Game_-_Watch_emulator_switch/releases) — `yokoi_switch.nro`

> **Best effort:** this guide is community-maintained and may lag behind new releases. The project itself (linked above) is the authoritative source — if anything here doesn't match what you see, trust their instructions.

Yokoi emulates Nintendo's Game & Watch handhelds built on Sharp SM5A, SM510 and SM511/SM512 processors — the models released from 1980 to 1991 — plus some Tronica games. It doesn't support the modern Game & Watch Mini. It started on 3DS and Android; this is its Switch build.

## Install

Download `yokoi_switch.nro` from the [releases page](https://github.com/1timewire1/Yokoi_Game_-_Watch_emulator_switch/releases) (v1.0.4 as of September 2026) and copy it to `sd:/switch/`. HaulNX's Emulators tab can install and update it for you.

## Games: build a rompack

Yokoi doesn't load ROM files directly. It plays a **rompack** that you generate from MAME Game & Watch ROMs and artwork, using the converter in the project's [`CONVERT_ROM`](https://github.com/1timewire1/Yokoi_Game_-_Watch_emulator_switch/tree/main/CONVERT_ROM) folder. The rompack isn't provided. Which games you get depends on the ROMs and artwork you feed the converter.

## Features

Save states and time synchronisation. Dual-screen Game & Watch titles are shown together on one screen.

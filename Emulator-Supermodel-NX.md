**Systems:** Sega Model 3 arcade (`model3`) · **Runs as:** homebrew NRO · **Get it:** [toniisound/supermodel-nx](https://github.com/toniisound/supermodel-nx/releases) — `supermodel.nro`

> **Best effort:** this guide is community-maintained and may lag behind new releases. The project itself (linked above) is the authoritative source — if anything here doesn't match what you see, trust their instructions.

SuperModel NX is a Switch fork of **Supermodel**, the Sega Model 3 arcade emulator (Daytona USA 2, Scud Race, Virtua Fighter 3 and others), by ToniiSound with improvements from Thorhax. It uses a PowerPC-to-ARM64 recompiler and has its own game list with cover art.

## Install

Download `supermodel.nro` from the [releases page](https://github.com/toniisound/supermodel-nx/releases) and lay it out like this. HaulNX's Emulators tab can install and update the `.nro` for you.

```
sdmc:/switch/supermodel/
├── supermodel.nro
├── ROMs/     ← MAME-style ROM zips: scud.zip, vf3.zip, daytona2.zip…
├── Covers/   ← optional cover images
└── NVRAM/    ← optional NVRAM files
```

On first launch it creates its `Config/`, `Saves/`, `Log/` and other folders, and copies in `Supermodel.ini`. Your edits to that file are never overwritten.

## Your games

Model 3 sets are **MAME-style zips**, and the emulator reads them from its own `ROMs/` folder. HaulNX downloads them to `sd:/roms/model3/`; copy or move them into `sd:/switch/supermodel/ROMs/`.

## Controls

- **Plus** opens settings, including a resolution selector (1280×720, 960×540, 854×480) and an FPS counter.
- **Minus + Plus** together returns from a game to the game list.
- Change controls in `Config/Supermodel.ini` or from the settings menu.

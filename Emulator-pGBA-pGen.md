**Systems:** Game Boy Advance (`gba`) / Sega Genesis–Mega Drive (`genesis`) · **Runs as:** homebrew NROs · **Get it:** [Cpasjuste/pemu](https://github.com/Cpasjuste/pemu/releases) — `pgba.nro`, `pgen.nro`

> **Best effort:** this guide is community-maintained and may lag behind new releases. The project itself (linked above) is the authoritative source — if anything here doesn't match what you see, trust their instructions.

pGBA and pGen are part of Cpasjuste's **pEMU** family, alongside [pSNES / pNES](Emulator-pSNES-pNES) and [pFBN](Emulator-pFBN). They share the same menu, skins and config format, so if you've set up one, you've set up all of them.

## Install

Download `pgba.nro` and/or `pgen.nro` from the latest [pEMU release](https://github.com/Cpasjuste/pemu/releases) (v7.2 as of August 2026) and copy them to `sd:/switch/`. The release also lists Linux, Windows and PS5 builds — ignore those. HaulNX's Emulators tab can install and update them for you.

## Point it at your HaulNX library

Each emulator reads its ROM folders from its `config.cfg`. You can add as many paths as you like, so point them at `sd:/roms/gba` and `sd:/roms/genesis`. Since v7.0 they also read a `gamelist.xml` in each ROM folder (EmulationStation format, e.g. made with Skraper) for box art and videos.

## Notes

- **pGBA** is the newest member of the family (added in v7.0). For the most accurate GBA emulation, [mGBA](Emulator-mGBA) is still the reference.
- **pGen** covers Genesis / Mega Drive; for Sega CD and 32X, use RetroArch's Genesis Plus GX / PicoDrive cores.

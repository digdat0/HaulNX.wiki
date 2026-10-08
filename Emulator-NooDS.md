**Systems:** Nintendo DS (`nds`), Game Boy Advance (`gba`) · **Runs as:** homebrew NRO · **Get it:** [Hydr8gon/NooDS](https://github.com/Hydr8gon/NooDS/releases) — `noods-switch.zip` · **Firmware:** optional (needed only for the DS system menu)

> **Best effort:** this guide is community-maintained and may lag behind new releases. The project itself (linked above) is the authoritative source — if anything here doesn't match what you see, trust their instructions.

NooDS is a fast, portable DS and GBA emulator by Hydr8gon, with accurate software rendering, upscaling and multi-core support. It's actively maintained, and the Switch build is produced automatically with every release.

## Install

Download `noods-switch.zip` from the [releases page](https://github.com/Hydr8gon/NooDS/releases) — the release also carries builds for other platforms; you want the **switch** one. Extract the `.nro` into `sd:/switch/`. HaulNX's Emulators tab can install and update it for you.

## Point it at your HaulNX library

Open DS games from `sd:/roms/nds/` and GBA games from `sd:/roms/gba/`.

## BIOS and firmware

Most games run with no setup. To boot the DS system menu, NooDS needs DS BIOS and firmware files dumped from an **original** DS (DSi and 3DS dumps don't contain the boot code). A GBA BIOS is optional. Set the file paths in NooDS's settings; see [BIOS Files](Reference-BIOS-Files).

## Tips

- Save types are detected automatically. If a game won't save, override the save type from NooDS's file menu.
- For DS, also compare [melonDS](Emulator-melonDS) and [DraStic](Emulator-DraStic) — which is fastest varies by game.

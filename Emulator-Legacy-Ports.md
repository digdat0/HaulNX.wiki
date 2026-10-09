**Topic:** early Switch homebrew ports (2018–2023) that HaulNX still recognises · **Status:** unmaintained — use the recommended alternative for each

These ports came out in the Switch homebrew scene's first few years. They still run, but none of them is maintained, and every system they cover now has a better option. HaulNX lists them so an existing install shows up correctly, and so you know what to switch to.

## GameLad

Game Boy emulator by darkxex (v1.0, 2021) — [darkxex/GameLad-for-Nintendo-Switch](https://github.com/darkxex/GameLad-for-Nintendo-Switch/releases), `GameLad.nro`. It reads ROMs from a **`gbroms`** folder at the root of the SD card; **L3 + R3** exits and saves SRAM. It runs Tetris and some other games with minor issues. **Use instead:** [mGBA](Emulator-mGBA) or RetroArch's Gambatte / SameBoy cores.

## khedgb

Game Boy / Game Boy Color emulator ported by jakibaki (2018) — [jakibaki/khedgb](https://github.com/jakibaki/khedgb). It has no GitHub releases and was never feature-complete. **Use instead:** [mGBA](Emulator-mGBA) or RetroArch's Gambatte core.

## vba-next-switch

VBA-Next (VBA-M) port by RSDuck (v0.7, 2018) — [RSDuck/vba-next-switch](https://github.com/RSDuck/vba-next-switch/releases). Its own author asks people to stop using it and switch to mGBA. **Use instead:** [mGBA](Emulator-mGBA).

## DeSmuME-NX

DeSmuME DS emulator port (v0.0.3 pre-release, 2018) — [Laproxi/DeSmuME-NX](https://github.com/Laproxi/DeSmuME-NX/releases), `DeSmuME-NX.nro`. It's fully interpreted, so most games are slow. ROMs go in `sdmc:/switch/desmume/roms/`. **Use instead:** [melonDS](Emulator-melonDS), [DraStic](Emulator-DraStic) or [NooDS](Emulator-NooDS).

## LaiNES

Cycle-accurate NES emulator in about 1,000 lines of C++, ported by Kevoot (v1.4, 2018) — [Kevoot/LaiNESwitch](https://github.com/Kevoot/LaiNESwitch/releases), a `.7z`. Put `LaiNes.nro` in `sd:/switch/LaiNes/`. Mapper support is limited. **Use instead:** RetroArch's Mesen / FCEUmm cores or [pNES](Emulator-pSNES-pNES).

## NoiES

A "noice" NES emulator by Hydr8gon, the NooDS author (v1.2, 2019) — [Hydr8gon/NoiES](https://github.com/Hydr8gon/NoiES/releases), `noies-v1.2-switch.zip`. A learning project, not updated since 2020. **Use instead:** RetroArch's Mesen / FCEUmm cores or [pNES](Emulator-pSNES-pNES).

## Neopop-SDL

Neo Geo Pocket / Neo Geo Pocket Color emulator ported by nop90 (v0.2, 2018) — [Nop90-Switch/neopop-SDL](https://github.com/Nop90-Switch/neopop-SDL/releases), `neopop-SDL_v0.2.zip`. HaulNX installs the release as packed: `sd:/switch/neopop-SDL/neopop-SDL.nro` (the launcher, with a ROM picker) plus the emulator itself at `sd:/switch/neopop-SDL/neopop/neopop.nro`, which you can run directly if the launcher fails. ROMs go in `sd:/roms/neogeopocket/`. **Use instead:** RetroArch's Beetle NeoPop core, which reads `sd:/roms` directly.

## UniPCemu

IBM PC emulator by superfury (2023 build) covering 8086/XT up to Pentium II-class machines, with graphics up to ET4000 SVGA and sound up to Sound Blaster 2.0 — for DOS games. Its source and builds live on [Bitbucket](https://bitbucket.org/superfury/unipcemu/), not GitHub, so HaulNX only links to it. Copy the `.nro` to `sd:/switch/`, then follow its manual; AT-class and newer machines need BIOS ROMs you supply yourself. **Use instead:** RetroArch's DOSBox Pure core for most DOS games.

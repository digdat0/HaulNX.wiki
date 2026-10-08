**Systems:** Nintendo GameCube (`gc`), Wii (`wii`) · **Runs as:** homebrew NRO (full-memory mode only) · **Get it:** [github.com/NaGaa95/dolphin-nx](https://github.com/NaGaa95/dolphin-nx) (releases) · **Firmware:** none for GameCube; Wii uses an emulated NAND

> **Best effort:** this guide is community-maintained and may lag behind new releases. The project itself (linked above) is the authoritative source — if anything here doesn't match what you see, trust their instructions.

dolphin-nx is an unofficial Switch port of **Dolphin**, the GameCube and Wii emulator, from the same author as [Cemu-nx](Emulator-Cemu). It's what turns `sd:/roms/gc` and `sd:/roms/wii` into real folders rather than shelf space — and it carries the same caveat Cemu does: it's brand new, at version 1.0.0 as of July 2026, and among the least proven things on this wiki. It supersedes the old **DolphiiN** builds the [Experimental](Emulator-Experimental) page used to point at — those had no stable home; this is a proper release you can actually download.

Set expectations. Dolphin on a PC is mature and plays most of the GameCube and Wii libraries well; that maturity does **not** transfer to a Switch running the same emulator on far less headroom. GameCube is demanding and Wii is harder still — plus Wii's motion and pointer controls don't map cleanly to a Switch. The realistic target is lighter GameCube titles, docked and overclocked; treat everything above that as a bonus, not a promise.

## Install

1. Download the latest `dolphin.nro` from the [releases page](https://github.com/NaGaa95/dolphin-nx/releases) and copy it to **`sd:/switch/dolphin/`** — its own subfolder, not loose in `sd:/switch/`.
2. Launch it in full application / title-override mode: **hold R while opening an installed game** from the Switch home menu, so hbmenu takes over the full memory allocation. Starting it in album mode will fail — that's the launch mode, not a bad download.

No keys or BIOS are needed for GameCube. Wii channels and Virtual Console titles (`.wad`) install into an **emulated NAND** that the app manages for you; there's nothing to supply from your own console.

## Point it at your HaulNX library

1. Download GameCube and Wii titles with HaulNX — they land in `sd:/roms/gc/` and `sd:/roms/wii/`.
2. In dolphin-nx, add `/roms/gc` and `/roms/wii` as game-library folders. SD, USB mass storage, and SMB shares are all supported, so a network share can sit alongside your SD library.
3. Cover art, region badges, and the grid library populate automatically.

Keep the titles in `sd:/roms` rather than moving them under `sd:/switch/dolphin/` — one shared library, same as every other emulator here.

## Format notes

dolphin-nx reads **GCM, TGC, BIN, ISO, CISO, GCZ, WBFS, WIA, RVZ, and NFS** disc images, plus **WAD, DOL, and ELF**. In practice:

- **`.rvz` is the format to prefer.** It's the modern, losslessly-compressed disc format — much smaller than a raw `.iso` with no quality cost. `.iso` works fine too; `.gcz` is the older compressed format and `.rvz` supersedes it.
- **GameCube** as `.iso`/`.rvz`/`.gcm`; **Wii** as `.wbfs`/`.iso`/`.rvz`.
- **`.wad`** is a Wii channel / Virtual Console title — it gets installed into the emulated NAND rather than launched straight from the ROM folder.
- Wii disc images are **large** (a full Wii game is ~4.7 GB uncompressed); `.rvz` is worth it here.

## Tips

- **L + R + Plus** opens the in-game quick menu — pause, save states, disc ejection (for multi-disc games), cheat toggles, and an FPS display.
- **RetroAchievements** is supported if you log in.
- **Per-game settings** sit alongside the global defaults, so you can tune a troublesome title without touching everything else.
- **LSFG-VK 2× frame generation** is an optional Vulkan feature, **off by default**. It needs a user-supplied `Lossless.dll` placed at `sdmc:/switch/dolphin/lsfg/Lossless.dll` — HaulNX doesn't ship it. Native 50/60 FPS games are detected and skip frame-gen automatically, so full-rate titles aren't dragged to 30.
- An [overclock](Reference-Overclocking) matters as much here as anywhere — docked, and expect heat.
- **Wii controls:** games built around the Wii Remote's pointer or motion feel compromised on a Switch regardless of how fast they run.

## The realistic alternative

GameCube and Wii games run properly under Dolphin on a PC, where the project has two decades of optimization behind it. If you own a game and want to finish it, that's still the answer. dolphin-nx is worth trying for the lighter GameCube titles and for the novelty — just don't rebuild your library around it yet.

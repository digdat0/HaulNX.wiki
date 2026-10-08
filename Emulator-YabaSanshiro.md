**Systems:** Sega Saturn (`saturn`) · **Runs as:** homebrew NRO · **Get it:** [Thorhax/yabasanshiro-nx](https://github.com/Thorhax/yabasanshiro-nx/releases) — `yabasanshiro.nro` · also available as a RetroArch core (see below)

> **Best effort:** this guide is community-maintained and may lag behind new releases. The emulator's own project (linked above) is the authoritative source — if anything here doesn't match what you see, trust their instructions.
>
> **Reality check:** Saturn is one of the hardest systems to emulate, and the Switch is near the edge of what it can do. Expect this to be the fussiest emulator on the wiki — some games run well, others are slow or glitchy regardless of settings. Confirm the current Switch build status before you invest time; standalone Saturn builds come and go.

Yaba Sanshiro (a maintained fork of Yabause) is the standalone route for Sega Saturn on Switch. The same emulator is also available inside [RetroArch](Emulator-RetroArch) as the **YabaSanshiro** core, alongside **Beetle Saturn** — if the standalone build is unavailable or unstable, the RetroArch cores are the fallback and are often easier to keep current.

## Install

**YabaSanshiro NX** (Thorhax) is the current Switch build: devMiyax's YabaSanshiro with its ARM64 dynarec and OpenGL renderer, plus a launcher adapted from the [Dolphin](Emulator-Dolphin) NX frontend (cover art, favourites, per-game settings, USB and SMB shares).

1. Download `yabasanshiro.nro` from the [releases page](https://github.com/Thorhax/yabasanshiro-nx/releases) and copy it to **`sd:/switch/yabasanshiro/`**. HaulNX's Emulators tab can install and update it for you, and puts it in that folder.
2. **Overclock the CPU to 1785 MHz** (sys-clk or similar) — at stock clocks many games won't hold full speed.
3. Everything the app keeps — `games/`, `bios/`, `states/`, `cheats/`, `covers/`, settings and logs — lives in `sd:/switch/yabasanshiro/`.

## BIOS files

Many Saturn games run on the emulator's built-in HLE BIOS, but a real BIOS improves compatibility and is needed for some titles and for the CD player:

| File | Notes |
|---|---|
| `saturn_bios.bin` (a.k.a. `sega_101.bin` / `mpr-17933.bin`) | Region-appropriate Saturn BIOS |

Place it in `sd:/switch/yabasanshiro/bios/` (standalone — it picks a Japanese or US/European BIOS by the disc's region) or `sd:/retroarch/cores/system/` (RetroArch). See [BIOS Files](Reference-BIOS-Files).

## Point it at your HaulNX library

1. Download Saturn games with HaulNX — they land in `sd:/roms/saturn/`.
2. In the launcher, add `/roms/saturn` as a game folder (its default is `sd:/switch/yabasanshiro/games/`).

## File formats

- Saturn games are disc images: `.cue`+`.bin`, `.chd`, `.iso`, `.ccd`/`.img`, or `.mds`/`.mdf`. **`.chd` is recommended** for size and for keeping multi-track discs tidy.
- **Multi-disc games** use an `.m3u` playlist — see [Disc Images & Multi-Disc Games](Reference-Disc-Images).
- Extract any `.zip` wrapper HaulNX left around a disc image before loading.

## Tips

- **Overclock helps a lot here** — Saturn is CPU-bound and benefits from the maximum stable [overclock](Reference-Overclocking), docked for the extra thermal headroom.
- If a game is unplayably slow on the standalone build, try the **Beetle Saturn** core in RetroArch (more accurate, sometimes slower) or **YabaSanshiro** core (faster, less accurate) before giving up on the title.
- Keep expectations tied to the individual game, not the system — Saturn compatibility on Switch is uneven by design.

Welcome to the **HaulNX** wiki.

HaulNX is a homebrew ROM downloader for the Nintendo Switch: it pulls collections from archive.org repos you configure and organizes everything under **`sd:/roms/<console>/`** (for example `sd:/roms/snes/`, `sd:/roms/gba/`). HaulNX is only the downloader — it doesn't play anything; this wiki covers pointing each popular emulator at that library so your downloads Just Work.

## Quick links

- [Latest release](https://github.com/digdat0/HaulNX/releases/latest) — grab `HaulNX.nro` and the App Utility.
- [Report an issue](https://github.com/digdat0/HaulNX/issues)
- Installing and updating HaulNX itself is covered in the [README](https://github.com/digdat0/HaulNX#readme).

> **Best effort:** these guides are community-maintained and may lag behind emulator updates. Each emulator's own website is the authoritative source for setup — consult it if anything here doesn't match what you see.

> **One library:** `sd:/roms` is the central ROM library, and every guide here configures the emulator to read from it. Keep it that way — point each emulator at `sd:/roms` rather than moving HaulNX's downloads to suit one emulator, and your whole collection stays shared between all of them.

## Emulators

Each emulator gets its own page with install steps, where it expects ROMs, and how to line that up with HaulNX's folders.

| Emulator | Systems | Runs as | ROM path notes |
|---|---|---|---|
| [RetroArch](Emulator-RetroArch) | Nearly everything (cores) | Homebrew NRO | Scans any folder — point playlists at `sd:/roms` |
| [TICO](Emulator-TICO) | Multi-system frontend | Homebrew NRO | Set its ROM path to `sd:/roms` in TICO's settings |
| [SCCM-Retro](Emulator-SCCM-Retro) | Multi-system (Linux build) | Linux partition | ROMs live on the Linux partition — copy or sync from `sd:/roms` |
| [Lakka](Emulator-Lakka) | Nearly everything (RetroArch/Linux) | Linux partition | Same partition caveat as SCCM-Retro |
| [NXStation](Emulator-NXStation) | Multi-system frontend (RetroArch) | Homebrew NRO | Reads `sd:/roms/<system>` directly; box art via ScreenScraper |
| [ScummVM](Emulator-ScummVM) | Point-and-click adventure games | Homebrew NRO | Game folders under `sd:/switch/scummvm/`; builds from scummvm.org |
| [PPSSPP](Emulator-PPSSPP) | Sony PSP | Homebrew NRO | Built-in file browser — just navigate to `sd:/roms/psp` |
| [mGBA](Emulator-mGBA) | GBA, GB, GBC | Homebrew NRO | File browser — `sd:/roms/gba`, `sd:/roms/gb`, `sd:/roms/gbc` |
| [melonDS](Emulator-melonDS) | Nintendo DS | Homebrew NRO | File browser — `sd:/roms/nds`; needs BIOS/firmware files |
| [DraStic](Emulator-DraStic) | Nintendo DS | Homebrew NRO | `sd:/roms/nds`; needs BIOS; reads zips; won't run in applet mode |
| [Raikopon](Emulator-Raikopon) | Nintendo 3DS | Homebrew NRO | Set the ROM folder to `sd:/roms/3ds`; most active 3DS option |
| [Dekopon](Emulator-Dekopon) | Nintendo 3DS | Homebrew NRO | Paths › **Rom folder** → `sd:/roms/3ds` |
| [pFBN (Final Burn Neo)](Emulator-pFBN) | Arcade, Neo Geo, CPS | Homebrew NRO | Wants unmodified romset zips — `sd:/roms/fbneo`, `sd:/roms/neo-geo` |
| [pSNES / pNES](Emulator-pSNES-pNES) | SNES / NES standalones | Homebrew NRO | File browser — `sd:/roms/snes`, `sd:/roms/nes` |
| [MAME (MAME-NX)](Emulator-MAME) | Arcade | Homebrew NRO | Romset version must match the MAME build — `sd:/roms/arcade` |
| [Flycast](Emulator-Flycast) | Dreamcast, NAOMI, Atomiswave | Homebrew NRO | Disc images in `sd:/roms/dc`; NAOMI/Atomiswave need BIOS |
| [DuckStation](Emulator-DuckStation) | Sony PlayStation | Homebrew NRO | `sd:/roms/psx`; needs BIOS — or use RetroArch's PCSX core |
| [Yaba Sanshiro](Emulator-YabaSanshiro) | Sega Saturn | Homebrew NRO | `sd:/roms/saturn`; heavy — expect misses on Switch |
| [NetherSX2](Emulator-NetherSX2) | Sony PlayStation 2 | Homebrew NRO | `sd:/roms/ps2`; needs BIOS; won't run in applet mode |
| [Dolphin](Emulator-Dolphin) | Nintendo GameCube, Wii | Homebrew NRO | `sd:/roms/gc`, `sd:/roms/wii`; brand new, lighter GC titles only |
| [Nezumiiruka](Emulator-Nezumiiruka) | Nintendo GameCube, Wii | Homebrew NRO | Dolphin port with a Deko3D renderer; set game folders to `sd:/roms/gc`, `sd:/roms/wii`; pre-release |
| [Cemu](Emulator-Cemu) | Nintendo Wii U | Homebrew NRO | `sd:/roms/wiiu`; needs keys; brand new, expect rough edges |
| [ARMSX2-NX](Emulator-ARMSX2-NX) | Sony PlayStation 2 | Homebrew NRO | `sd:/roms/ps2`; needs BIOS; proof of concept — use NetherSX2 to actually play |
| [Vita3K](Emulator-Vita3K) | Sony PS Vita | Homebrew NRO | experimental; needs Vita firmware; games install into the emulator |
| [PPSSPP-NX](Emulator-PPSSPP#ppsspp-nx) | Sony PSP | Homebrew NRO | `sd:/roms/psp`; newer NaGaa95 port, set up like PPSSPP |
| [NooDS](Emulator-NooDS) | Nintendo DS, GBA | Homebrew NRO | `sd:/roms/nds`, `sd:/roms/gba`; firmware only for the DS menu |
| [pGBA / pGen](Emulator-pGBA-pGen) | GBA / Genesis | Homebrew NROs | pEMU family; ROM paths in `config.cfg` |
| [Supermodel-NX](Emulator-Supermodel-NX) | Sega Model 3 | Homebrew NRO | MAME-style zips in `sd:/switch/supermodel/ROMs` |
| [System22-NX](Emulator-System22-NX) | Namco System 22 | Homebrew NRO | zips incl. `namcoc71`/`namcoc74` in its `roms` folder; beta |
| [D.Smile NX](Emulator-DSmile) | VTech V.Smile | Homebrew NRO | `sd:/roms/v-smile`; BIOS optional |
| [FreeJ2ME](Emulator-FreeJ2ME) | J2ME mobile games | Homebrew NRO | `.jar` files in its game folder; prototype |
| [Yokoi](Emulator-Yokoi) | Game & Watch | Homebrew NRO | needs a rompack you build from MAME ROMs |
| [UAE4ALL2](Emulator-UAE4ALL2) | Commodore Amiga | Homebrew NRO | `sd:/roms/amiga`; needs a Kickstart ROM; unofficial, hidden by default |
| [UAE4ALL2-HD](Emulator-UAE4ALL2-HD) | Commodore Amiga | Homebrew NRO | `sd:/roms/amiga`; needs a Kickstart ROM; WHDLoad/HDF/CD32 support |
| [Vapor Spec](Emulator-VaporSpec) | Vapor Spec virtual console | Homebrew NRO | its own platform, not a ZX Spectrum emulator; hidden by default |
| [CHIP-8](Emulator-CHIP-8) | CHIP-8 | RetroArch core / NRO | `sd:/roms/chip8`; also AXChip8 and CHIP8-NX; hidden by default |
| [PICO-8](Emulator-PICO-8) | PICO-8 | Switch export / NRO | `sd:/roms/pico8`; also FAKE-08 and ps4-p8; hidden by default |
| [Tamagotchi](Emulator-Tamagotchi) | Tamagotchi | Homebrew NRO | Tamatool-NX; needs `rom.bin`; hidden by default |
| [Flash (Ruffle)](Emulator-Flash) | Adobe Flash Games | Homebrew NRO | FlashNX; `.swf` files; hidden by default |
| [Libretro cores](Emulator-Libretro-Cores) | NES, Master System, SNES | RetroArch cores | FCEUmm, SMS Plus GX, snes9x2010 — install from RetroArch |
| [Legacy ports](Emulator-Legacy-Ports) | GB, GBA, DS, NES, Neo Geo Pocket, PC/DOS | Homebrew NROs | GameLad, khedgb, vba-next, DeSmuME-NX, LaiNES, NoiES, Neopop-SDL, UniPCemu — unmaintained |
| [Experimental / ceiling](Emulator-Experimental) | Where the hardware runs out | — | Honest expectations for GC/Wii and PS2 alternatives |

**Not sure which to pick?** Start with **RetroArch** — one install covers almost every console HaulNX can download for, and its playlist scanner understands the `sd:/roms/<console>` layout with zero per-file work.

## Reference guides

Cross-cutting guides the emulator pages link to — worth reading once if you're setting up CD-based systems or the demanding ones:

- **[BIOS Files](Reference-BIOS-Files)** — which systems need console firmware, the exact filenames, and where each emulator expects them.
- **[Overclocking](Reference-Overclocking)** — safely raising the Switch's clocks for N64, Dreamcast, Saturn, PSP, DS, 3DS, and PS2.
- **[Disc Images & Multi-Disc Games](Reference-Disc-Images)** — `.cue`/`.bin`/`.chd`/`.gdi` explained, and how to handle multi-disc games with `.m3u` playlists.
- **[Troubleshooting](Reference-Troubleshooting)** — "I downloaded a game but the emulator doesn't see it," black screens, slow games, missing saves.

## HaulNX itself

- **[App Utility](Reference-App-Utility)** — building collections on a PC, sending them to the console over Wi-Fi, and updating the app.
- **[Configuration](Reference-Configuration)** — `dl_sources.json`, credentials, and every file HaulNX keeps on the card.
- **[Custom Folders](Reference-Custom-Folders)** — move the whole library off `sd:/roms`, or send individual consoles to folders of your choosing.
- **[Building from Source](Building-from-Source)** — the devkitPro toolchain, the build, and a map of the source tree.
- **[Contributing](Contributing)** — translations and code.

## HaulNX folder names

These are the folder names HaulNX creates under the ROM root. Emulator pages refer to them by slug.

| Slug | System | | Slug | System |
|---|---|---|---|---|
| `nes` / `fds` | NES / Famicom Disk System | | `psx` / `ps2` / `psp` | PlayStation / PS2 / PSP |
| `snes` | Super Nintendo | | `pc-engine` / `pc-engine-cd` / `supergrafx` / `pc-fx` | NEC systems |
| `n64` | Nintendo 64 | | `neo-geo` / `neo-geo-cd` | Neo Geo AES/MVS / CD |
| `gb` / `gbc` / `gba` | Game Boy line | | `neo-geo-pocket` / `neo-geo-pocket-color` | Neo Geo Pocket |
| `nds` / `3ds` | DS / 3DS | | `atari-2600` / `atari-5200` / `atari-7800` | Atari consoles |
| `gc` / `wii` / `wiiu` | GameCube / Wii / Wii U | | `atari-lynx` / `atari-jaguar` | Atari handheld / Jaguar |
| `virtual-boy` / `pokemon-mini` / `game-and-watch` | Nintendo oddballs | | `wonderswan` / `wonderswan-color` | Bandai WonderSwan |
| `sg-1000` / `master-system` / `game-gear` | Sega 8-bit | | `colecovision` / `intellivision` / `odyssey2` | Early consoles |
| `genesis` / `sega-cd` / `sega-32x` | Sega 16-bit | | `vectrex` / `channel-f` / `supervision` | Early consoles |
| `saturn` / `dc` | Saturn / Dreamcast | | `3do` / `cd-i` | CD-era oddballs |
| `atomiswave` / `naomi` | Sega arcade | | `arcade` / `fbneo` | Arcade romsets |
| `vita` | PlayStation Vita | | `amiga` / `zx-spectrum` | Commodore Amiga / ZX Spectrum |
| `chip8` / `pico8` | Fantasy/hobbyist systems | | `tamagotchi` / `flash` | Tamagotchi / Adobe Flash Games |

A note on expectations: the Switch (especially unclocked) comfortably emulates up through the 16/32-bit generations, PS1 ([DuckStation](Emulator-DuckStation)), and most handhelds. N64, Dreamcast ([Flycast](Emulator-Flycast)), Saturn ([Yaba Sanshiro](Emulator-YabaSanshiro)), PSP, and DS range from "great" to "depends on the game" — an [overclock](Reference-Overclocking) matters for these. 3DS is newly playable via [Raikopon](Emulator-Raikopon) or [Dekopon](Emulator-Dekopon), game-dependent. PS2 has become genuinely possible for lighter titles via [NetherSX2](Emulator-NetherSX2), with a hard ceiling above them, and Wii U has a brand-new and unproven option in [Cemu](Emulator-Cemu). GameCube and Wii now have a real release-based port too — [Dolphin](Emulator-Dolphin) — though the Switch's hardware keeps that to lighter GameCube titles, with Wii rougher still; the [Experimental](Emulator-Experimental) page sets honest expectations for the ceiling.

## Legal note

HaulNX ships with no collections and no games. These pages assume you're using your own legally obtained backups.

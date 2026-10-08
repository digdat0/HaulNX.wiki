**Systems:** Nintendo GameCube (`gc`), Wii (`wii`) · **Runs as:** homebrew NRO · **Get it:** [github.com/PalindromicBreadLoaf/nezumiiruka](https://github.com/PalindromicBreadLoaf/nezumiiruka) (releases) · **Firmware:** none for GameCube; Wii uses an emulated NAND

> **Best effort:** this guide is community-maintained and may lag behind new releases. The project itself (linked above) is the authoritative source — if anything here doesn't match what you see, trust their instructions.

Nezumiiruka is an unofficial Switch port of **Dolphin**, the GameCube and Wii emulator, by the author of ARMSX2-NX. Its headline is a hand-written **Deko3D** renderer (the Switch's native graphics API) aimed at getting GameCube to mostly full speed at stock handheld clocks. It's brand new — the first release, v1.0.0-rc1, landed in October 2026 as a pre-release — so treat it as a promising alternative to [Dolphin](Emulator-Dolphin), not a proven one.

## Install

HaulNX can install and update it for you: **Emulators** tab on the Switch or in the desktop app → Nezumiiruka → Install. It goes to `sd:/switch/nezumiiruka/nezumiiruka.nro`, the folder the project expects.

To install by hand:

1. Download **`nezumiiruka.nro`** from the [releases page](https://github.com/PalindromicBreadLoaf/nezumiiruka/releases). There is also a `nezumiiruka-vulkan.nro`; the plain one is the Deko3D build, which is faster and the only one with frame generation. HaulNX's updater picks the Deko3D build too.
2. Copy it to **`sd:/switch/nezumiiruka/nezumiiruka.nro`** — its own subfolder, not loose in `sd:/switch/`.

## Point it at your HaulNX library

By default it looks for games in `sd:/switch/nezumiiruka/roms/`. Change that in its settings to your HaulNX folders instead:

1. Download GameCube and Wii titles with HaulNX — they land in `sd:/roms/gc/` and `sd:/roms/wii/`.
2. In Nezumiiruka's settings, set the game folders to `/roms/gc` and `/roms/wii`.

Keep one shared library in `sd:/roms` rather than copying games under the emulator's own folder.

## Format notes

It reads **ISO, GCM, RVZ, WBFS, CISO, GCZ, WAD, DOL and ELF**. **`.rvz` is recommended** — losslessly compressed and much smaller than `.iso`, which matters for Wii games (~4.7 GB each uncompressed).

## Performance

- **GameCube:** many 2D and some 3D games run at full speed at stock clocks; many 3D titles sit around 80% and are CPU-bound.
- **Wii:** needs an [overclock](Reference-Overclocking) — the higher the better.

## Tips

- **`+` and `−`** open the in-game menu; **L3 + R3** toggles the statistics overlay.
- **Wii:** L3 recentres the pointer, R3 is the HOME button.
- **Frame generation** (Deko3D build only) uses Lossless Scaling's `Lossless.dll`, which you supply yourself: copy it to `sd:/switch/nezumiiruka/FrameGeneration/Lossless.dll`, then Settings → Frame generation → Prepare shaders. It's heavy and wants an overclock.
- Shader caches and save states are **not** compatible with PC Dolphin, and save states may break between releases — rely on in-game saves.
- Bug reports go to the project's [issues page](https://github.com/PalindromicBreadLoaf/nezumiiruka/issues); its logs are in `sd:/switch/nezumiiruka/`.

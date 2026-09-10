**Systems:** Commodore Amiga (`amiga`) · **Runs as:** homebrew NRO · **Get it:** [theheroGAC/UAE4ALL2-HD-SWITCH](https://github.com/theheroGAC/UAE4ALL2-HD-SWITCH) releases · **Keys:** Kickstart ROM required

> **Best effort:** this page is a starting point, not a verified walkthrough — the `amiga` folder ships hidden in HaulNX (Settings > Manage consoles) because Amiga emulation on Switch is still small-team homebrew rather than a mature emulator. If any of this is out of date or wrong, treat the emulator's own release page as the authority and let us know.

**UAE4ALL2-HD** is a from-scratch Nintendo Switch build of UAE4ALL2, distinct from the older [UAE4ALL2](Emulator-UAE4ALL2) port already covered on this wiki. It adds a high-definition, tab-based GUI, a dedicated WHDLoad library/launcher (with automatic AGA hardware presets and up to 4,096 games), HDF hard-disk and CD32 support, save states, an on-device FTP server, and touchscreen mouse gestures on top of the same OCS/ECS/AGA chipset emulation. If you just want the simplest Amiga setup, either build works — this one trades a larger install for a lot more built-in tooling.

## Install

1. Grab the latest release from the [Releases page](https://github.com/theheroGAC/UAE4ALL2-HD-SWITCH/releases) — either `uae4all2hd.nro` on its own, or `uae4all2hd_switch.zip` (the full package, pre-laid-out under `sd:/switch/uae4all2/`).
2. If you took the plain NRO, put it in its own folder, e.g. `sd:/switch/uae4all2hd/`.
3. You'll need an Amiga **Kickstart ROM** (the Amiga's equivalent of a BIOS) — this is copyrighted firmware from a real Amiga or a legally purchased source (e.g. Cloanto's Amiga Forever), not something HaulNX or the emulator distributes. Drop it in the app's `kickstarts/` folder. See the general principle on the [BIOS Files](Reference-BIOS-Files) page.
4. Launch **UAE4All2 HD** from the Nintendo Switch Homebrew Menu.

## Point it at your HaulNX library

1. Download Amiga disk images/collections with HaulNX — they land in `sd:/roms/amiga/`.
2. This build defaults to its own `roms/` folder next to the NRO; point it at `sd:/roms/amiga` instead (or copy/symlink your collection there) so this stays part of the one shared library, same as the original UAE4ALL2.

## Format notes

Amiga software is typically distributed as `.adf` (floppy disk images, often multiple per game), `.ipf`/`.dms`/`.fdi` variants, `.hdf` hard-disk images, or WHDLoad packs. This build reads all of those directly — including CAPS/IPF copy-protected dumps and `.chd`-compressed CD32 images — and has its own WHDLoad launcher for one-click installs. A multi-disk `.adf` set still needs every disk present with matching names so the emulator can prompt for swaps, or use its built-in `.m3u` playlist support instead.

## The realistic alternative

Amiga emulation is mature and excellent on PC (WinUAE, FS-UAE) and even on Android. The Switch port exists mainly for the novelty of having it in your pocket alongside everything else — expect to fall back to a PC for anything demanding.

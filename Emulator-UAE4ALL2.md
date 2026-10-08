**Systems:** Commodore Amiga (`amiga`) · **Runs as:** homebrew NRO · **Get it:** search the Homebrew App Store or GBAtemp for the current Switch UAE4ALL2/UAE4ARM build · **Keys:** Kickstart ROM required

> **Best effort:** this page is a starting point, not a verified walkthrough — the `amiga` folder ships hidden in HaulNX (Settings > Manage consoles) because this is an unofficial, small-team homebrew port rather than a mature emulator. If any of this is out of date or wrong, treat the emulator's own release page as the authority and let us know.

**UAE4ALL2** (a Switch build of the UAE — "Unix Amiga Emulator" — family, sometimes also seen as UAE4ARM) is the usual answer for Amiga emulation on homebrew handhelds. Compatibility and speed vary a lot by title and by which Amiga chipset the game expects (OCS/ECS vs AGA).

## Install

1. Find the current Switch build — search the Homebrew App Store or the GBAtemp homebrew forums, since there's no single long-lived release page for this category of port.
2. Copy the NRO to its own folder under `sd:/switch/`.
3. You'll need an Amiga **Kickstart ROM** (the Amiga's equivalent of a BIOS) — this is copyrighted firmware from a real Amiga or a legally purchased source (e.g. Cloanto's Amiga Forever), not something HaulNX or the emulator distributes. See the general principle on the [BIOS Files](Reference-BIOS-Files) page.
4. Launch from the Homebrew Menu.

## Point it at your HaulNX library

1. Download Amiga disk images/collections with HaulNX — they land in `sd:/roms/amiga/`.
2. Point the emulator's ROM/disk path at `sd:/roms/amiga` rather than copying files elsewhere, so this stays part of the one shared library.

## Format notes

Amiga software is typically distributed as `.adf` (floppy disk images, often multiple per game) or `.lha`/`.zip` archives of same. Multi-disk games need all their `.adf` files present together with matching names so the emulator can prompt for disk swaps.

## The realistic alternative

Amiga emulation is mature and excellent on PC (WinUAE, FS-UAE) and even on Android. The Switch port exists mainly for the novelty of having it in your pocket alongside everything else — expect to fall back to a PC for anything demanding.

## Where to get it

HaulNX's update check follows **[rsn8887/uae4all2](https://github.com/rsn8887/uae4all2/releases)** — the Switch build is the `uae4all2_<version>_switch.zip` asset (v2.12, March 2024). Start it in **application mode** (hold R while opening a game from the HOME menu), not applet mode, or saving configs and exporting save states won't work. For the HD-GUI fork, see [UAE4ALL2-HD](Emulator-UAE4ALL2-HD).

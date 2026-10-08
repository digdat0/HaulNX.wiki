**Systems:** CHIP-8 (`chip8`) · **Runs as:** RetroArch core (or a standalone homebrew player) · **Get it:** [RetroArch](Emulator-RetroArch) core downloader, or search the Homebrew App Store for a standalone CHIP-8 player · **Keys:** none

> **Best effort:** this page is a starting point, not a verified walkthrough — the `chip8` folder ships hidden in HaulNX (Settings > Manage consoles) since this is a niche, hobbyist system. If any of this is out of date or wrong, let us know.

CHIP-8 isn't a real console — it's a simple, decades-old interpreted virtual machine that a lot of small hobbyist "games" (really more like programs) were written for. It's tiny and trivial to emulate, which is why it shows up as a RetroArch core rather than needing a dedicated app.

## Install

The easiest path is a core inside [RetroArch](Emulator-RetroArch), which HaulNX already has a full setup guide for:

1. In RetroArch, open **Online Updater > Core Downloader** and install a CHIP-8 core (often listed under an "Emux" or similar bundle of small system cores).
2. Point RetroArch's playlist scan at `sd:/roms` as usual — see the [RetroArch guide](Emulator-RetroArch).

If you'd rather use a dedicated standalone player, search the Homebrew App Store for one; several small CHIP-8-only NROs have circulated in the homebrew community over the years.

## Point it at your HaulNX library

Download CHIP-8 programs with HaulNX — they land in `sd:/roms/chip8/`. Point RetroArch (or your standalone player) at that folder.

## Format notes

CHIP-8 programs are commonly distributed as `.ch8` files, tiny binary files (often just a few kilobytes).

## Standalone CHIP-8 apps

HaulNX also recognises two standalone Switch players. Both are small, old and unmaintained; the RetroArch core above is the better-supported route.

## AXChip8

A simple CHIP-8 emulator by darkxex. **Get it:** [darkxex/AXChip8](https://github.com/darkxex/AXChip8/releases) — `AXChip8.nro` (v1.0, 2020). HaulNX can install and update it from the Emulators tab.

## CHIP8-NX

A CHIP-8 emulator by Marice, ported from an SDL2 CHIP-8 emulator. **Get it:** [Marice/CHIP8-NX](https://github.com/Marice/CHIP8-NX/releases) — a zip (v0.3 pre-release, 2018). The Switch's buttons are mapped to the CHIP-8 keys 1–15; **Plus** exits to the homebrew menu.

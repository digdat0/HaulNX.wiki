**Systems:** Sinclair ZX Spectrum (`zx-spectrum`) · **Runs as:** homebrew NRO · **Get it:** search the Homebrew App Store or GBAtemp for the current Switch build · **Keys:** none needed

> **Best effort:** this page is a starting point, not a verified walkthrough — the `zx-spectrum` folder ships hidden in HaulNX (Settings > Manage consoles) because this is a small, unofficial homebrew port. If any of this is out of date or wrong, treat the emulator's own release page as the authority and let us know.

**Vapor Spec** is a Switch port covering ZX Spectrum emulation. The Spectrum library is mostly small, fast-loading 8-bit games, so this is one of the lighter systems on this wiki — the folder is hidden by default simply because it's a niche, unofficial port, not because it's demanding on the hardware.

## Install

1. Find the current Switch build — search the Homebrew App Store or the GBAtemp homebrew forums.
2. Copy the NRO to its own folder under `sd:/switch/`.
3. Launch from the Homebrew Menu.

## Point it at your HaulNX library

1. Download ZX Spectrum games with HaulNX — they land in `sd:/roms/zx-spectrum/`.
2. Point the emulator's file browser at `sd:/roms/zx-spectrum`.

## Format notes

ZX Spectrum software commonly ships as `.tap`, `.tzx` (tape images), `.z80`, or `.sna` (snapshot/save-state formats). Most Spectrum emulators handle all of these; tape formats simulate the original loading process and may take a few seconds to "load" a game, same as the real hardware.

## Tips

- On-screen/virtual keyboard mapping matters more here than on most systems, since Spectrum games were built around a full keyboard rather than a joystick — check the emulator's control remapping before giving up on a game that seems unresponsive.

## Heads up: what Vapor Spec actually is

The Switch build HaulNX recognises, **[minkcv/vm-switch](https://github.com/minkcv/vm-switch/releases)** (`VaporSpecSwitch.zip`, v1.3), is **Vapor Spec** — its own virtual game platform with games written for it, not a Sinclair ZX Spectrum emulator. To install it, put `vm-switch.nro` and its `vaporspec` folder in `sd:/switch/VaporSpecSwitch/`. For real ZX Spectrum games, use a RetroArch Spectrum core (Fuse).

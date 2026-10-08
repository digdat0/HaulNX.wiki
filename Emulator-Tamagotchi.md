**Systems:** Tamagotchi (`tamagotchi`) · **Runs as:** homebrew NRO (TamaLIB-based) · **Get it:** search the Homebrew App Store or GBAtemp for a current TamaLIB-based Switch build · **Keys:** none

> **Best effort:** this page is a starting point, not a verified walkthrough — the `tamagotchi` folder ships hidden in HaulNX (Settings > Manage consoles) since this is a very niche, small-team homebrew port. If any of this is out of date or wrong, treat the emulator project's own page as the authority and let us know.

**TamaLIB** is an open-source, hardware-accurate emulation core for the original Tamagotchi's E0C6S46 chip, and it's been the basis for ports to a number of small platforms. A Switch build based on it is the usual way to run Tamagotchi ROM dumps on-device.

## Install

1. Find the current Switch build — search the Homebrew App Store or the GBAtemp homebrew forums, since this is a small hobbyist project without a single long-lived release page.
2. Copy the NRO to its own folder under `sd:/switch/`.
3. Launch from the Homebrew Menu.

## Point it at your HaulNX library

1. Download Tamagotchi ROM dumps with HaulNX — they land in `sd:/roms/tamagotchi/`.
2. Point the emulator's file browser at `sd:/roms/tamagotchi`.

## Notes

Tamagotchi emulation is a real-time pet simulation, not a game with a start/end — the internal clock keeps running, and some builds tie it to the system clock the same way the original toy tied it to a battery. Don't expect save states to behave like a normal emulator's.

## Tamatool-NX

The TamaLIB-based build HaulNX recognises is **Tamatool-NX**, a Switch port of TamaTool. **Get it:** [Avellea/tamatool-nx](https://github.com/Avellea/tamatool-nx/releases) — `tamatool-nx.zip` (v1.0.0, 2024). It needs a Tamagotchi P1 ROM named **`rom.bin`** in its folder, which isn't included — supply your own.

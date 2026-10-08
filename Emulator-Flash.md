**Systems:** Adobe Flash Games (`flash`) · **Runs as:** homebrew NRO (Ruffle-based) · **Get it:** search the Homebrew App Store or GBAtemp for a current Ruffle-based Switch build · **Keys:** none

> **Best effort:** this page is a starting point, not a verified walkthrough — the `flash` folder ships hidden in HaulNX (Settings > Manage consoles) because Flash support on Switch is experimental and not a mature, widely-used port. If any of this is out of date or wrong, treat the emulator project's own page as the authority and let us know.

**Ruffle** is an open-source Flash Player emulator (written in Rust, which is what makes ports to unusual platforms feasible). A Switch build based on it is the general approach for playing Flash games on-device, now that Adobe Flash Player itself is discontinued everywhere.

## Install

1. Find the current Switch build — search the Homebrew App Store or the GBAtemp homebrew forums, since this is an experimental port without a single long-lived release page.
2. Copy the NRO to its own folder under `sd:/switch/`.
3. Launch from the Homebrew Menu.

## Point it at your HaulNX library

1. Download `.swf` files with HaulNX — they land in `sd:/roms/flash/`.
2. Point the emulator's file browser at `sd:/roms/flash`.

## Compatibility notes

Ruffle deliberately supports a large **subset** of Flash — it doesn't implement the full ActionScript/AVM feature set, so some older Flash games work perfectly while others (especially ones leaning on AVM2/ActionScript 3, or on Flash APIs like sockets/camera/mic) may not run at all. This is true of Ruffle everywhere, not specific to the Switch port. If a game doesn't work, checking Ruffle's own compatibility notes for that title is more useful than assuming the Switch build is broken.

## FlashNX

The Ruffle-based player HaulNX recognises is **FlashNX**. **Get it:** [Jonathan8520/FlashNX](https://github.com/Jonathan8520/FlashNX/releases) — `FlashNX.nro`, or search the Homebrew App Store for FlashNX. Install it as **`sd:/switch/FlashNX/FlashNX.nro`** (HaulNX's Install button puts it there). It plays `.swf` games from the SD card — AS1/AS2 and part of AS3 — and can also download games from Flashpoint.

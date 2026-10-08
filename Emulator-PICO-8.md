**Systems:** PICO-8 (`pico8`) · **Runs as:** self-contained homebrew NRO per cart (via PICO-8's own Switch export) · **Get it:** [lexaloffle.com/pico-8.php](https://www.lexaloffle.com/pico-8.php) · **Keys:** a paid PICO-8 license

> **Best effort:** this page is a starting point, not a verified walkthrough — the `pico8` folder ships hidden in HaulNX (Settings > Manage consoles) since this system works differently from everything else here. If any of this is out of date, PICO-8's own documentation is the authority.

**PICO-8** is a "fantasy console" — a small game engine/authoring tool from Lexaloffle, not a real historical machine. Unlike every other system on this wiki, there generally isn't a separate third-party "emulator" you install once and point at a ROM folder: PICO-8 itself (the paid desktop app) can **export a cart directly as a Nintendo Switch homebrew binary**, so each game is typically its own standalone NRO rather than a ROM file read by a shared player.

## What this means for your library

- `sd:/roms/pico8/` is still a normal HaulNX-managed folder for PICO-8 **cart** files (usually `.p8` or `.p8.png` — the "cartridge" format, where `.p8.png` carts famously embed the game's own code inside a label image).
- To actually *play* a cart on-device, you generally need it exported to a Switch NRO — either by the cart's original author (if they've shipped one), or by running it through your own licensed copy of PICO-8's export tooling.
- If a community-built standalone PICO-8 **player/runtime** NRO exists at the time you're reading this, it would let you load `.p8`/`.p8.png` carts directly without a per-cart export — check the Homebrew App Store for one, since this space moves quickly.

## Format notes

- `.p8` — plain text source cart.
- `.p8.png` — the same cart data steganographically embedded in a PNG "cartridge label" image; this is the shareable format you'll most often find in the wild.

## Legal note

PICO-8 is commercial software. HaulNX does not include it, generate license keys, or crack it — you need your own paid license from Lexaloffle to author/export carts. This page only covers organizing cart files you already have the rights to.

## Standalone PICO-8 players

Two unofficial players run ordinary PICO-8 carts on the Switch without exporting each one. Neither is made or supported by Lexaloffle, and compatibility is incomplete.

## FAKE-08

**Get it:** [jtothebell/fake-08](https://github.com/jtothebell/fake-08/releases) — `FAKE-08.nro` (latest v0.0.2.20, a 2023 pre-release). Put carts (`.p8` text or `.p8.png` image carts) in a **`p8carts/`** folder at the root of the SD card, cycle through them with left/right and start one with **A**.

## ps4-p8

Also called switch-p8. **Get it:** [voliva/ps4-p8](https://github.com/voliva/ps4-p8/releases) — `switch-p8.nro` (v0.5.0, October 2025). It plays built `.p8.png` carts and ships with a few bundled ones; add more in **`sd:/switch/switch-p8/cartridges`**. Around 90 of PICO-8's 105 built-in functions are implemented, so some carts won't run.

**Systems:** Java ME / J2ME mobile games (`j2me`) · **Runs as:** homebrew NRO + its own folder · **Get it:** [MiaouMeowMiaou/j2me-for-switch](https://github.com/MiaouMeowMiaou/j2me-for-switch/releases) — `Switch_J2ME.zip`

> **Best effort:** this guide is community-maintained and may lag behind new releases. The project itself (linked above) is the authoritative source — if anything here doesn't match what you see, trust their instructions.

A J2ME (Java ME) player for the Switch, for the `.jar` mobile games of the pre-smartphone era. It's an early prototype — the only release so far is a September 2026 pre-release called "Proto" — so expect crashes and per-game fiddling.

## Install

1. Download `Switch_J2ME.zip` from the [releases page](https://github.com/MiaouMeowMiaou/j2me-for-switch/releases).
2. Extract it and copy **the whole folder** into `sd:/switch/` — the author notes the game won't boot otherwise. HaulNX's Emulators tab can install it for you.

## Your games

Put `.jar` files in the app's **game** folder. HaulNX downloads J2ME games to `sd:/roms/j2me/`; copy or move the ones you want to play into the app's game folder.

## Tips

- **Screen size:** each game can have a `<game_name>.cfg` beside it — for example `width=240`, `height=320`, `scale=0`, `rotate=0`, `fps=35`. You can also cycle aspect ratios in-game with **L3**, **R3** and **Minus**.
- **If a game misbehaves:** press **Plus**, then send the generated `java_out.log`, `java_err.log` and `runner.log` to the author.

By default every download lands in one central library at **`sd:/roms/<console>/`**,
and that's the setup most people want — one folder, shared by every emulator. But
you can override where downloads go, either **globally** (move the whole library
off `sd:/roms`) or **per console** (send one system's games to a folder of your
choosing while the rest stay put). This page covers both.

> **Why bother?** Common reasons: a specific emulator insists on its own ROM
> directory and won't read `sd:/roms`; you keep one system on a different card or
> partition; or you want a system's files kept apart from the shared library.
> If none of that applies to you, leave everything on the default and skip this
> page.

## Where the settings live

All of this is under **Settings → Storage** (switch to the Settings tab with
**L/R**). The relevant rows:

| Row | What it does |
|-----|--------------|
| **ROM Download Folder** | The global library location. Default is `sd:/roms`. Change it to move *everything* somewhere else. |
| **Install folders** | A toggle: **Default (single ROM folder)** or **Custom per console**. This is the master switch for per-console overrides. |
| **Per-console folders** | Opens the per-console list. **Locked** until *Install folders* is set to *Custom per console*. |

## The folder picker

Every folder choice uses the same on-screen SD-card browser. Its controls are
shown in the subtitle:

- **A** — open the highlighted folder (go deeper)
- **B** — go up one level (never above the SD root)
- **X** — **use the folder you're currently in**
- **Y** — reset this to the default

You can't pick the SD-card root itself — choose a real subfolder. The app creates
the folder if it doesn't exist yet.

## Move the whole library (global override)

1. **Settings → Storage → ROM Download Folder**.
2. Browse to the folder you want and press **X** to use it. Confirm the prompt.
3. Everything — all consoles — now downloads into `‹your folder›/<console>/`, and
   the Installed tab reads from there too.

To undo it, open the same row and press **Y** (or pick the default again): the
library returns to `sd:/roms`.

## Per-console folders

Use this when you want *one or a few* consoles somewhere other than the shared
library, leaving the rest on the default.

1. **Settings → Storage → Install folders** — press **A** to switch it to
   **Custom per console**. This unlocks the row below.
2. **Settings → Storage → Per-console folders** — press **A** (it now reads
   *Open*). You get the full console list, each row showing its icon, full name,
   short name, and its current folder (**Default (ROM folder)** until you change
   it).
3. Highlight a console and press **A**. The SD browser opens (starting at that
   console's current folder if it has one). Navigate to the target folder and
   press **X** to use it, then confirm.
4. That console now installs into the folder you picked. Repeat for any others;
   every console you don't touch stays on the default.

To clear one console back to the default, open its picker and press **Y**.

### Turning per-console mode off

Flipping **Install folders** back to **Default (single ROM folder)** makes every
console use the ROM Download Folder again. Your per-console choices are **kept, not
erased** — turn the toggle back on and they're all still there, so you can switch
the whole scheme on and off without re-entering paths.

## Point your emulators at what you chose

The one thing to remember: an emulator reads from wherever *it's* configured to
look, so if you move a console's files, update that emulator to match.

- **Global override** — point emulators at your new library root instead of
  `sd:/roms` (see the [emulator guides](Home#emulators); substitute your path for
  `sd:/roms`).
- **Per-console override** — point just that system's emulator at the specific
  folder you chose for it. The others are unaffected.

If a game downloaded fine but the emulator "doesn't see it," a mismatch here is
the usual cause — see [Troubleshooting](Reference-Troubleshooting).

## How it's stored

You never have to edit these by hand, but for reference:

- The master toggle is `"customFolders"` in
  `sdmc:/switch/HaulNX/config/prefs.json`.
- Each per-console path is a `"folder"` value on that console's entry in
  `sdmc:/switch/HaulNX/config/dl_sources.json` (only written when you set one).
- The global ROM Download Folder lives in `prefs.json` too.

See [Configuration](Reference-Configuration) for the full file layout.

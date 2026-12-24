# PC Save Trio Format & Mod Safety Reference

## Checkpoint File Trio (`.sav` / `.meta` / `.png`)

On PC, each playable checkpoint inside `SaveGames` consists of three matching files sharing the same base name:

1. **`.sav`** — Binary game-state payload.
2. **`.meta`** — Human-readable JSON metadata storing raw `Day`, `SaveVersion` (`134`, `136`, or `142`), player coordinates, and `CanBeBaseForNewGamePlus`.
3. **`.png`** — Thumbnail preview rendered in the in-game Load menu.

Settings files such as `RebelSettings.sav` stand alone and are not broken checkpoints. Always copy all three files together when backing up Master Save #2 outside Greifberg Castle or before testing mods. To verify local `.meta` metadata without uploading files, open [this browser-based checker](https://dawnwalker.org/tools/save-inspector) or check exact folder paths in the [save file location guide](https://dawnwalker.org/guides/save-file-location).

## Separating Mod Loaders Safely

Community mods for *The Blood of Dawnwalker* fall into three distinct loader layers:

- **`.pak` archives** — Loaded from the game's `~mods` folder; easiest to remove cleanly before major patches.
- **UE4SS Lua scripts** — Depend on the UE4SS runtime hook and should be updated or disabled after engine updates.
- **Standalone ASI plugins** — Placed inside the `Win64` binary directory with their own separate uninstall steps.

Never mix incompatible time-multiplier mods during the Things Will Be Different Now epilogue if you intend to flag a clean save for Patch 1.2 New Game+. See full loader instructions at https://dawnwalker.org/guides/mods and [Dawnwalker Wiki](https://dawnwalker.org/).

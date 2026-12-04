# ReZERO-TPT-late-game-save

A save file for **Re:ZERO -Starting Life in Another World- The Prophecy of the Throne** (PC).
It contains **no game files**. You need your own copy of the game.

## What the save is

| | |
|---|---|
| Position | Start of the last battle, chapter 4-5-09 (`rez_4_5_09_m`, flow `4050916`) |
| Missions | 8 of 8 battle missions recorded |
| Album | All characters, poses and memories unlocked |
| Items | All items marked as owned |
| Profiles | All character profile pages revealed (global event flag 0 set) |

**It is not a completed-story save.** The chapter after the last battle (4-5-10, flows
`4051001`-`4051007`) crashes this build when loaded directly, probably because the
English text for it is missing. The album also tops out at 97% for the same reason
(three special entries tied to that part of the story).

The save's date and playtime are reset to neutral values, and it contains no
personal data (no names, accounts or paths).

## Install

1. Close the game.
2. Back up your existing saves (copy `Documents\My Games\ReZERO-TPT\Saves`).
3. Copy `Saves\01.dat` from this repository into
   `Documents\My Games\ReZERO-TPT\Saves\`.
4. Start the game, open **Load Game**, and pick the entry titled
   `FINAL BATTLE (Ch. 4-5-09)`.

Save slot files are named by slot index: `00.dat` is slot 1, `01.dat` is slot 2, and so on.
If slot 2 already has a save you want to keep, rename this file to an unused number
(`02.dat`, `03.dat`, ...) before copying it in.

## Save file format (notes)

- Header: 224 bytes. A CRC32 of the whole file (computed with the first 4 bytes zeroed) is
  stored in bytes 0-3, and the total file size in bytes 4-7.
- At offset 224: a 4-byte uncompressed size, followed by a zlib stream (`78 9C`).
- The inflated body is a typed stream: `GlobalState` with the current script, flow id,
  album bit arrays and item map.
- Profile page text is gated by `GlobalState.GetGlobalEvFlag(0)` (`globalEvValues[0]`); this save has it set to 1.
- If you edit a save, recompute the CRC32 and the size field, or the game ignores it.

## Disclaimer

Unofficial fan-made file. Not affiliated with or endorsed by the game's publisher or rights
holders. Use at your own risk, and keep a backup of your own saves.

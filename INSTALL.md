# Installing the Forest of Beginnings English translation (v1.0)

The download contains only the changes to the game, not the game. You need your own ROM of
Famicom Bunko - Hajimari no Mori (Japan) (NP) for the Super Famicom.

## What you need

- The ROM **Famicom Bunko - Hajimari no Mori (Japan) (NP)**, the version in [No-Intro](https://datomatic.no-intro.org/).
  It must match the No-Intro entry exactly:

  | Size | CRC32 | SHA-1 |
  |---|---|---|
  | 4,194,304 bytes | `11DD3DA9` | `3727710f65048757a56098f4c97ccd62ee0f6a2f` |

  With any other file the patch refuses to apply. If your file is 512 bytes larger
  (4,194,816 bytes), it has a copier header: remove it first, for example with the
  "remove header" option of your patcher.
- A BPS patcher: Floating IPS (Flips), or Rom Patcher JS, which runs in a web browser.
- A Super Famicom emulator. Tested in Mesen 2.1.1.

## What is in the zip

| File | What it is |
|---|---|
| `HajimariNoMori-EN-v1.0.bps` | The patch |
| `README.txt` | What the patch is, how to install it, and what was tested |

## How to apply

### With Floating IPS

1. Start Flips and choose Apply Patch.
2. Select `HajimariNoMori-EN-v1.0.bps`.
3. Select your ROM.
4. Choose a name for the new file, for example `Forest of Beginnings (English).sfc`.

Your original ROM is not changed.

### With Rom Patcher JS

1. Open Rom Patcher JS in a web browser.
2. ROM file = your ROM. Patch file = `HajimariNoMori-EN-v1.0.bps`.
3. Apply patch, and save the file it offers.

### With the command line

```
flips --apply HajimariNoMori-EN-v1.0.bps "Famicom Bunko - Hajimari no Mori (Japan) (NP).sfc" "Forest of Beginnings (English).sfc"
```

### Check the result

The patched ROM is:

| Size | CRC32 | SHA-1 |
|---|---|---|
| 4,194,304 bytes | `E942AFE5` | `9a292dfdcb55ac706a33e3eb071dbcde8df6040b` |

It is the same size as the original.

## After patching

Start a new game. A diary saved with the Japanese game keeps its names in Japanese letters.

Controls: the A Button chooses and moves the text on, and the +Control Pad moves the
cursor in menus. On the name-entry screen, choose Last Name or First Name on the left,
type with the A Button, and choose Done when you are finished.

## Tested on

Mesen 2.1.1. Not tested in other emulators or on real hardware.

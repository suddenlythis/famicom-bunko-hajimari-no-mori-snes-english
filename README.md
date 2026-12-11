# Forest of Beginnings (Super Famicom) English translation v1.0

An unofficial fan translation patch for **Famicom Bunko: Hajimari no Mori**
(ファミコン文庫 はじまりの森), "the Forest of Beginnings". It contains only the changes to
the game, not the game: you need your own ROM of
**Famicom Bunko - Hajimari no Mori (Japan) (NP)**.

Hajimari no Mori is a storybook adventure, planned as the first volume of a "Famicom
paperback library". One summer in the 1970s a boy from the city travels alone to his
grandfather's village in the mountains. He is staying for only six days, but a lot can
happen in six days.

**[Download the patch (v1.0)](https://github.com/suddenlythis/famicom-bunko-hajimari-no-mori-snes-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01-title.png" width="640" alt="Title screen with the English logo 'Forest of Beginnings', the badge 'Famicom Bunko', a red train at a country station among green hills, 'Push any key~' and '©1999 NINTENDO'.">
</p>

## Progress

Version 1.0: the whole game is in English.

| Area | Status | Details |
|---|---|---|
| English text system | Done | The game drew every character in a 12-pixel grid. The patch gives each letter its own width and breaks lines between words |
| Dialogue and narration | Done | All of it, from the train ride to the staff roll: about 4,500 messages, with every character in their own voice |
| Picture diary | Done | The boy's end-of-day diary pages and their dates |
| Menus, commands and choices | Done | About 720 labels: commands, places, people, talk topics and answers |
| Mini-games | Done | Fishing, menko battles and the rest, with their instructions and messages |
| Pictures with text | Done | Title logo, file select, diary chapter list, name entry, intro narration, station and shop signs, the "Summer Diary" label, menko player names and start icon, staff roll |
| Name entry | Done | English letters and digits, names of up to 5 letters |
| Tested on | Mesen 2.1.1 | Not tested in other emulators or on real hardware |

## About the game

| | |
|---|---|
| Released | July 1999, Japan only, through the Nintendo Power rewritable-cartridge service. Later on the Wii and Wii U Virtual Console in Japan |
| Publisher | Nintendo |
| Developer | Pax Softnica, with Nintendo R&D1 |
| Platform | Super Famicom |
| Staff, as the credits name them | Script: Taisuke Araki. Music: Kenji Yamamoto, Kozue Ishikawa |

**The story.** It is the summer vacation, some time in the 1970s. The boy, whom you name,
rides the train for four hours to stay with his grandfather in the village of Kuzunoki.
Grandpa isn't at the station to meet him, there are fireflies on the far side of the
tracks, and the stationmaster has told him not to cross them. The grown-ups of the
village have their old stories, and the village kids would rather beat him at menko.

**How it plays.** You choose commands (Walk, Look, Talk, Items...) from a menu, and the
story moves on through the day. A narrator reads the story to you like a book, talks to
you directly, and does not hesitate to tell you off. Each day ends with a page of the boy's
picture diary. Along the way there are mini-games: fishing, menko card battles, timed
scenes and more.

## Screenshots

<table>
  <tr>
    <td><img src="screenshots/02-name-entry.png" width="384" alt="The name-entry screen: English letters A-Z, a-z and symbols, with the side buttons Back, Last Name, First Name and Done."></td>
    <td><img src="screenshots/03-intro.png" width="384" alt="The opening: the boy on the train. &#x27;This summer vacation, I got to go visit my grandpa&#x27;s house in the countryside all by myself!&#x27;"></td>
  </tr>
  <tr>
    <td><img src="screenshots/04-station-menu.png" width="384" alt="At the station: the command menu Walk, Look, Items."></td>
    <td><img src="screenshots/05-look-menu.png" width="384" alt="The Look menu at the station: Around, Ticket gate."></td>
  </tr>
  <tr>
    <td><img src="screenshots/06-station.png" width="384" alt="The station platform at dusk: &#x27;A small country station.&#x27;"></td>
    <td><img src="screenshots/07-fireflies.png" width="384" alt="A girl in a purple yukata among fireflies: &#x27;Oh... Look at all those fireflies...&#x27;"></td>
  </tr>
  <tr>
    <td><img src="screenshots/08-did-i-scare-you.png" width="384" alt="The boy meets the girl in the tall grass: &#x27;Oh... Did I scare... ...you?&#x27;"></td>
    <td><img src="screenshots/09-glaring.png" width="384" alt="Close-up of the girl, frowning: &#x27;The girl is glaring at Kenta without a word... It seems he gave her quite a fright...&#x27;"></td>
  </tr>
  <tr>
    <td><img src="screenshots/10-grandpa-sunset.png" width="384" alt="Grandpa rides up on his scooter at sunset: &#x27;Oh, Kenta! So there you are. I&#x27;ve been looking all over for you.&#x27;"></td>
    <td><img src="screenshots/11-washtub.png" width="384" alt="A boy at a well beside a big washtub: &#x27;A rather large washtub. Inside are eels and... river fish... Those must be the ayu.&#x27;"></td>
  </tr>
  <tr>
    <td><img src="screenshots/12-menko-battle.png" width="384" alt="A menko battle in the schoolyard: the village kids watch while the boy plays, with the number bar at the bottom starting from a GO arrow."></td>
    <td><img src="screenshots/13-grandpa.png" width="384" alt="The boy and his grandfather at the house: &#x27;Huh? Th-that is NOT true! I&#x27;m the same as always. Exactly the same!&#x27;"></td>
  </tr>
  <tr>
    <td><img src="screenshots/14-diary-picture.png" width="384" alt="The diary&#x27;s picture page, labelled &#x27;SUMMER DIARY&#x27;: a crayon drawing of the boy and the girl among the trees."></td>
    <td></td>
  </tr>
</table>

## Installing

The ROM must match the [No-Intro](https://datomatic.no-intro.org/) entry **Famicom Bunko - Hajimari no Mori (Japan) (NP)**, with no
copier header:

| | |
|---|---|
| Size | 4,194,304 bytes |
| CRC32 | `11DD3DA9` |
| SHA-1 | `3727710f65048757a56098f4c97ccd62ee0f6a2f` |

Short version: apply `HajimariNoMori-EN-v1.0.bps` to that ROM with Floating IPS, or with
Rom Patcher JS in a web browser, and play the file it writes. The patcher refuses any other
ROM.

The full steps are in [INSTALL.md](INSTALL.md).

Start a new game after patching. A diary saved with the Japanese game keeps its names in
Japanese letters.

## About this translation

**The title.** The game has no official English title. "Forest of Beginnings" is the
plain meaning of はじまりの森. "Famicom Bunko" (Famicom paperback library) stays on the
logo's badge, as in the original.

**Tone.** Hajimari no Mori reads like a children's book, warm and a little old-fashioned.
The translation tries to keep that: simple words, short sentences, and no modern slang.

**Voices.** Every character keeps a voice of their own. The boy talks like an excitable
city kid, with CAPITALS when he gets worked up. The village kids talk in country slang,
the grown-ups each have their own manner, and the narrator teases the player.

**Names.** Japanese names are kept, given name first. Words from Japanese folklore keep
their Japanese form, and the story explains them as it goes. Japanese honorifics are not
used; the wording carries the politeness instead.

**The staff roll** keeps the original's playful job titles ("Electronic Calculation",
"Helping Hands", "With Thanks!").

## What was changed in the game

Nothing about the story, the rules or the content was changed.

Text
- Letters have their own widths (the game drew every character 12 pixels wide), and lines
  break between words.
- Menus: the game lays out 3 or 4 choices side by side in narrow columns. When the English
  labels of a menu do not fit, that menu uses the game's own two-column layout instead.
  Menus that fit look exactly as in the original.
- The teasing nicknames the village kids make out of the boy's name are rebuilt in English.

Interface
- The name-entry screen has English letters, digits and a few symbols. Names can be up to
  5 letters long.

Technical
- The English text is compressed (common letter pairs share one byte) so that it fits in
  the space of the Japanese text. The ROM keeps its size.

## Not translated

- The kanji page of the name-entry screen, which the game unlocks only when you type a
  certain word in hiragana, cannot be reached with the English letters.

## Known issues and limits

- Not tested on real hardware or in other emulators.

If you find a problem, please open an issue and say where in the game it happened. A
screenshot helps a lot.

## Technical

- The patch is a BPS file made against the No-Intro ROM. It checks the ROM before and after
  patching and refuses a ROM that is not the one above.
- The patched ROM is 4,194,304 bytes, CRC32 `E942AFE5`, SHA-1
  `9a292dfdcb55ac706a33e3eb071dbcde8df6040b`. Its internal checksum is valid. It uses the
  same save memory as the original.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-11 | First release. Full script, menus, picture diary, mini-games, pictures with text, English word wrap |

---

This is an unofficial, non-commercial fan work. Hajimari no Mori and everything in it belong
to their owners. The patch contains no game data that can be used without an original ROM.

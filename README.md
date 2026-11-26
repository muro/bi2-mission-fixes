# Battle Isle 2 mission fixes

This package fixes campaign animations, reinforcements, and English and German mission and unit texts.

[Download the latest package (ZIP)](https://github.com/muro/bi2-mission-fixes/archive/refs/heads/main.zip) — always reflects the latest commits on `main`.

## KAIMAWA animation

The original ASCR062 animation was too large to fit in the game's available RAM, so the window closed instead of displaying it. The two `ANI` files install a smaller animation that keeps the character aligned with the camera movement. They also remove a cursor-sound cue that restarted the typing sound after the text had finished appearing.

![KAIMAWA ASCR062 animation frame](https://raw.githubusercontent.com/muro/bi2-mission-fixes/main/ascr062.png)

## ULUARGE reinforcements

The original mission contains a bug where Titan-Net reinforcements are announced, but they never arrive. `MIS/MISS021.DAT` keeps the warning on turn 10 and adds the bridge and reinforcements at the start of turn 11. Existing roads and paths are preserved. The lake tile on the right is loaded at mission start, kept hidden, and placed with the turn-11 changes.

![KAIMAWA ASCR062 animation frame](https://raw.githubusercontent.com/muro/bi2-mission-fixes/main/uluarge_announce.png)


## English mission and unit text fixes

The `ENG` directory contains these corrections:

- AMPORGE (`MISS000`, report 024): match German report 024 ("We know the way to your home, Walter Haris").
- JOGRWAI (`MISS001`, report 018): remove RANGER from the required kills. Capturing Pank and destroying the enemy DEMON units can satisfy the mission without destroying all RANGERs.
- GEGIDOS (`MISS002`, report 019): identify the centre of Skom as the headquarters of Titan-Net's 32nd Army and the units expected in the depots as armored trains.
- WABODAE (`MISS003`, report 031): correct "Bay of Maxis" to "Bay of Meltix".
- GEHAUWA (`MISS005`, report 039): correct the sender from "Intelligence Section, Hallwa:" to "Defence Council, Hallwa:".
- OLARIBU (`MISS007`): correct facility 21 in `MISS007.TXT` from `ROCKETLAUNCHER-W.` to `STING FACTORY` (the factory builds STING rocket tanks).
- FITORGE (`MISS008`, report 052 and `MISS008.TXT`): add Titan-Net’s HQ as the third capture objective, correct “will bombardment” to “will bombard”, and update facility 22 in `MISS008.TXT` from `TITAN-NET'S NORTHERN HQ` to `NE TITAN-NET HQ`.
- WABIKDO (`MISS011`): translate the mission description (`5 ARMIES MEET IN BATTLE.`), mission title (`THE KAI PENINSULA`), and facility names 2–25 in `MISS011.TXT`, removing the 10 unused trailing entries from mission 12. Report 071 places the naval base “in the north-west of your sector of operations”.
- GEEUSAT (`MISS012`): restore the English mission title and place names that were shipped in `MISS011.TXT`. Report 095 says “We are now preparing to attack Titan-Net's headquarters directly”, following the German version.
- GEDEROM (`MISS016`): correct facility 26 in `MISS016.TXT` from `HALMAX SHIPYARDS` to `HALMAX WORKS` (the facility is a ground vehicle factory).
- Chapter and story texts (`ATXT201`, `ATXT202`, `ATXT207`, `ATXT236`, `ATXT240`, `ATXT254`, `ATXT255`): align Chapter IV (`"The Betrayal collapses"`) and Chapter V (`infiltrated by the enemy`) with the German text, translate the untranslated German texts in `ATXT207` (`CHAPTER I. / "The Flight of the Hawk"`), `ATXT236` (`civilised core planet of the Trantal system`), and `ATXT254` (preview screen), use `Chairman` and `Val had made his decision` in `ATXT240`, and include `the unity of the Drullian people` in `ATXT255`.
- BUGGY unit card (`ATXT221`): change `The RANGER, with its ground-to-ground missiles...` to `The BUGGY, with its ground-to-ground missiles...`.

## German mission and unit text fixes

The `GER` directory contains these corrections for the German language overlay:

- BUGGY unit card (`GER/ATXT000.LIB`, report 221): change `Der RANGER hat die Möglichkeit, mit seinen Boden-Boden Raketen...` to `Der BUGGY hat die Möglichkeit, mit seinen Boden-Boden Raketen...`.
- Unused stub entries (`GER/ATXT000.LIB`, reports 023 and 047): replace the stray header-only `#0000:0000{^FON1^COL0}` records with standard dummy placeholders matching `ENG/ATXT000.LIB`.
- YETUDWA (`GER/MISS035.TXT`, entry 26): fill the empty entry `#0026` with `VERSTECK`, matching entry `#0019` and English `HIDING-PLACE`.

The ASCR053 sound correction in `ANI/ASCR000.LIB` is shared by both languages.

## Installation

1. [Download and unpack the latest ZIP](https://github.com/muro/bi2-mission-fixes/archive/refs/heads/main.zip).
2. Close Battle Isle 2.
3. Find the installed game's `ISLE2` directory — it contains `BATTLE2.EXE`.
4. Back up `ISLE2/ANI/ASCR000.LIB`, `ISLE2/ANI/ABCK000.LIB`, `ISLE2/MIS/MISS021.DAT`, `ISLE2/ENG/` and `ISLE2/GER/` (if using the German version).
5. Copy the unpacked `ANI`, `MIS`, `ENG` (and `GER` if using the German version) directories into `ISLE2`, merging the directories and replacing those files.

To install only one fix, copy only its files. Do not copy them to `SCENERY`: that folder has its own campaign and files with the same names. The patches belong in the installed game directory, not the CD image.

**Start ULUARGE again after installing its fix.** Existing saves contain their own scheduled-event queue and terrain indices; replacing the mission file does not update them.

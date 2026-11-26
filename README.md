# Battle Isle 2 mission fixes

This package fixes campaign animations, reinforcements, and English and German mission and unit texts.

[Download the latest package (ZIP)](https://github.com/muro/bi2-mission-fixes/archive/refs/heads/main.zip)

## Installation

1. [Download and unpack the latest ZIP](https://github.com/muro/bi2-mission-fixes/archive/refs/heads/main.zip).
2. Close Battle Isle 2.
3. Find the installed game's `ISLE2` directory — it contains `BATTLE2.EXE`.
4. Back up `ISLE2/ANI/ASCR000.LIB`, `ISLE2/ANI/ABCK000.LIB`, `ISLE2/MIS/MISS021.DAT`, `ISLE2/ENG/` and `ISLE2/GER/` (if using the German version).
5. Copy the unpacked `ANI`, `MIS`, `ENG` (and `GER` if using the German version) directories into `ISLE2`, merging the directories and replacing those files.

To install only one fix, copy only its files. Do not copy them to `SCENERY`: that folder has its own campaign and files with the same names. The patches belong in the installed game directory, not the CD image.

**Start ULUARGE again after installing its fix.** Existing saves contain their own scheduled-event queue and terrain indices; replacing the mission file does not update them.

## KAIMAWA animation

The original ASCR062 animation was too large to fit in the game's available RAM, so the window closed instead of displaying it. The two `ANI` files install a smaller animation that keeps the character aligned with the camera movement. They also remove a cursor-sound cue that restarted the typing sound after the text had finished appearing.

![KAIMAWA ASCR062 animation frame](https://raw.githubusercontent.com/muro/bi2-mission-fixes/main/ascr062.png)

## ULUARGE reinforcements

The original mission contains a bug where Titan-Net reinforcements are announced, but they never arrive. `MIS/MISS021.DAT` keeps the warning on turn 10 and adds the bridge and reinforcements at the start of turn 11. A lake on the right also appears.

![ULUARGE announcement frame](https://raw.githubusercontent.com/muro/bi2-mission-fixes/main/uluarge_announce.png)

## English text fixes

`ENG/` fixes mission names, briefings, story text, and the BUGGY unit card:

- **WABIKDO (`MISS011`) and GEEUSAT (`MISS012`):** restore GEEUSAT's English title and place names (shipped in `MISS011.TXT`), and add WABIKDO's English title (`THE KAI PENINSULA`), summary, and facility names.
- **Facility names:** `STING FACTORY` in OLARIBU (`MISS007`), `NE TITAN-NET HQ` in FITORGE (`MISS008`), and `HALMAX WORKS` in GEDEROM (`MISS016`).
- **Mission briefings (`ATXT000.LIB`):** fix missing or wrong objectives and details in AMPORGE (`024`), JOGRWAI (`018`, remove RANGER from required kills), GEGIDOS (`019`, armored trains and Titan-Net's 32nd Army), WABODAE (`031`, Bay of Meltix), GEHAUWA (`039`), FITORGE (`052`, add Titan-Net's HQ objective and fix grammar), WABIKDO (`071`, north-west naval base), and GEEUSAT (`095`, direct attack on HQ).
- **Story, intro, and unit text (`ATXT000.LIB`):** translate leftover German text (`207`, `236`, `254`), align story wording with the German original (`201`, `202`, `240`, `255`), and change `RANGER` to `BUGGY` in the BUGGY unit card (`221`).

## German text fixes

`GER/` contains three fixes for the German version:

- **BUGGY unit card (`ATXT221`):** change `Der RANGER` to `Der BUGGY`.
- **Unused entries (`ATXT023`, `ATXT047`):** replace stray header-only records with standard placeholders.
- **YETUDWA (`MISS035.TXT`):** fill empty entry `#0026` with `VERSTECK`.

The FITORGE typing-sound fix (`ASCR053` in `ANI/ASCR000.LIB`) applies to both languages.

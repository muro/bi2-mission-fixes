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

## Faster General MIDI startup

Starting Battle Isle 2 with the `GM` parameter plays `INI-GM.XMI` (a short setup file with no notes) and then waits 1,000 timer ticks (about 14 seconds) on `INIT GENERAL MIDI...`, even though the setup finishes in under 10 milliseconds.

The patch in `patches/` edits 2 bytes in GOG `ISLE2/BATTLE2.EXE` (SHA-256 `b0b981e6a5f03541f5c74a01903d64204a7f53b62dd89e6b6edc84b6e5a0d66d`, with the antipiracy fix) or GOG `SCENERY/BATTLE2.EXE` (SHA-256 `534215cfaaf13f93e8cedc043be6dd94d1b3de95634e85b616f8de5f06733027`) so it waits 10 ticks (about 0.14 seconds) instead. General MIDI pitch-bend setup still runs as normal. The `patches/` folder is excluded from the main ZIP so you can keep extracting that ZIP straight into `ISLE2`.

Back up your `BATTLE2.EXE` first, then apply the patch with one of these options:

1. **Browser patcher:** open [the browser patcher](https://aidistillery.dev/bi2/patch/) (or download `patches/fast_gm_init.html` and open it locally), drop either `ISLE2/BATTLE2.EXE` or `SCENERY/BATTLE2.EXE` onto the page, and save the patched file.
2. **BPS patch:** download [`patches/fast_gm_init.bps`](https://raw.githubusercontent.com/muro/bi2-mission-fixes/main/patches/fast_gm_init.bps) (for `ISLE2`) or [`patches/fast_gm_init_scenery.bps`](https://raw.githubusercontent.com/muro/bi2-mission-fixes/main/patches/fast_gm_init_scenery.bps) (for `SCENERY`) and apply it with [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), Flips (Windows/Linux), or MultiPatch (macOS).
3. **Manual hex edit:**
   - **GOG `ISLE2/BATTLE2.EXE`:** check that bytes `0x7A18F..0x7A19A` are `59 59 B8 E8 03 50 9A 34 00 98 05 59`, and change `E8 03` at `0x7A192` to `0A 00`.
   - **GOG `SCENERY/BATTLE2.EXE`:** check that bytes `0x89DA4..0x89DAF` are `59 59 B8 E8 03 50 9A 34 00 40 06 59`, and change `E8 03` at `0x89DA7` to `0A 00`.

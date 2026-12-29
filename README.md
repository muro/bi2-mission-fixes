# Battle Isle 2 mission fixes

This package fixes campaign animations, reinforcements, and English and German mission and unit texts. It also adds one new transmission to WABODAE.

[Download the latest package (ZIP)](https://github.com/muro/bi2-mission-fixes/archive/refs/heads/main.zip)

## Installation

1. [Download and unpack the latest ZIP](https://github.com/muro/bi2-mission-fixes/archive/refs/heads/main.zip).
2. Close Battle Isle 2.
3. Find the installed game's `ISLE2` directory — it contains `BATTLE2.EXE`.
4. Back up `ISLE2/ANI/ASCR000.LIB`, `ISLE2/ANI/ABCK000.LIB`, `ISLE2/MIS/MISS003.DAT`, `ISLE2/MIS/MISS021.DAT`, `ISLE2/ENG/` and `ISLE2/GER/` (if using the German version).
5. Copy the unpacked `ANI`, `MIS`, `ENG` (and `GER` if using the German version) directories into `ISLE2`, merging the directories and replacing those files.

To install only one fix, copy only its files. Do not copy them to `SCENERY`: that folder has its own campaign and files with the same names. The patches belong in the installed game directory, not the CD image.

**Restart WABODAE or ULUARGE after installing its patch.** Existing saves keep their own scheduled events and terrain.

## WABODAE transmission

At the start of turn 17, Kel Gon Garin tells the Drullian leader that his own troops will drive out Titan-Net. This new dialogue explains a change already in the original mission. It leaves unit orders, alliances and combat timing unchanged.

The report uses Kel's original portrait and has English and German text. Install `MIS/MISS003.DAT` together with the updated `ANI/ASCR000.LIB` and your language's `ATXT000.LIB`. Keep both `ANI` files together for the KAIMAWA animation. To keep the original WABODAE dialogue while using the other fixes, leave out `MIS/MISS003.DAT`.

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

## Executable patches (`BATTLE2.EXE`)

Two binary fixes are available in `patches/` (excluded from the main ZIP so you can keep extracting that ZIP straight into `ISLE2`):

- **Faster General MIDI startup (`ISLE2` and `SCENERY`):** starting Battle Isle 2 with `GM` plays `INI-GM.XMI` and then waits 1,000 timer ticks (about 14 seconds) on `INIT GENERAL MIDI...`. This 2-byte edit changes the wait to 10 ticks (about 0.14 seconds) while keeping pitch-bend setup intact.
- **3D fight shooting sounds (`ISLE2` only):** fixes three bugs in 3D battle audio: the `UNIT000.DAT +0x55` check collapsing `(1 << slot)` to bit 0, the defender reading the attacker's slot instead of its own, and attacks at distance 2 or greater overwriting the weapon's sound family with the artillery row. This 46-byte edit keeps 3D animations and indirect-fire return-fire rules unchanged.

Back up your `BATTLE2.EXE` first, then apply either or both fixes with one of these options:

1. **Browser patcher:** open [the browser patcher](https://aidistillery.dev/bi2/patch/) (or download `patches/battle2_patcher.html` and open it locally), pick the fixes you want, drop GOG `ISLE2/BATTLE2.EXE` or GOG `SCENERY/BATTLE2.EXE` onto the page, and save the patched file. It also accepts an executable that already has one of the fixes applied.
2. **BPS patches (for stock GOG executables):** apply with [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), Flips (Windows/Linux), or MultiPatch (macOS):
   - [`patches/bi2_all_fixes.bps`](https://raw.githubusercontent.com/muro/bi2-mission-fixes/main/patches/bi2_all_fixes.bps): both fixes for GOG `ISLE2/BATTLE2.EXE`
   - [`patches/fast_gm_init.bps`](https://raw.githubusercontent.com/muro/bi2-mission-fixes/main/patches/fast_gm_init.bps): faster General MIDI startup for GOG `ISLE2/BATTLE2.EXE`
   - [`patches/fight_shoot_sounds.bps`](https://raw.githubusercontent.com/muro/bi2-mission-fixes/main/patches/fight_shoot_sounds.bps): 3D fight shooting sounds for GOG `ISLE2/BATTLE2.EXE`
   - [`patches/fast_gm_init_scenery.bps`](https://raw.githubusercontent.com/muro/bi2-mission-fixes/main/patches/fast_gm_init_scenery.bps): faster General MIDI startup for GOG `SCENERY/BATTLE2.EXE`
3. **Manual hex edits:**
   - **Faster General MIDI startup (GOG `ISLE2/BATTLE2.EXE`):** check bytes `0x7A18F..0x7A19A` are `59 59 B8 E8 03 50 9A 34 00 98 05 59`, and change `E8 03` at `0x7A192` to `0A 00`.
   - **Faster General MIDI startup (GOG `SCENERY/BATTLE2.EXE`):** check bytes `0x89DA4..0x89DAF` are `59 59 B8 E8 03 50 9A 34 00 40 06 59`, and change `E8 03` at `0x89DA7` to `0A 00`.
   - **3D fight shooting sounds (GOG `ISLE2/BATTLE2.EXE`):**
     - `0x6C75D` (11 bytes): `0B C0 74 05 B8 01 00 EB 02 33 C0` -> `EB 09 04 20 08 14 1C 18 10 04 08`
     - `0x6C7A7` (8 bytes): `26 8B 54 0E B1 02 D3 E2` -> `26 8B 74 10 E8 62 00 90`
     - `0x6C802` (27 bytes): `8E C0 26 C4 1E D2 02 26 8A 4F 14 B8 01 00 D3 E0 0B C0 74 05 B8 01 00 EB 02 33 C0` -> `C4 5E 0E 26 8A 4F 09 B8 01 00 D3 E0 EB 0D 33 D2 83 FE 08 77 05 2E 8A 94 7F 2A C3`

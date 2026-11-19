Mosaik is a gaming system on microSD for the **TrimUI Smart Pro** and **Brick Pro**. It runs from the card and leaves the console's internal storage alone. [Italiano](Italiano)

[Website](https://www.mosaikcfw.org) · [Download](https://github.com/diapolon/mosaik_cfw/releases) · [Source code](https://github.com/diapolon/mosaik_cfw) · [Report a bug](https://github.com/diapolon/mosaik_cfw/issues/new/choose) · [Support Mosaik](https://www.paypal.me/diapolonRS)

Mosaik is free and will stay free. If you enjoy it, you can help its development with a [PayPal donation](https://www.paypal.me/diapolonRS); on the console, the **Support Mosaik** button at the top of the settings (press **Y**) shows a QR code to open the same page from your phone.

## Console status

| Console | Status |
|---|---|
| TrimUI Smart Pro | Tested |
| TrimUI Brick Pro | Tested |
| R36S | Coming: a first version is being prepared, not ready to install yet |

## Emulators

Every emulator is a package you install from the [Store](Store) (from version 0.9.20). Most are libretro cores, loaded by Mosaik's own frontend; Deadcast, Flycast, PPSSPP and Mupen64Plus are separate programs.

| Emulator | Version | Systems | Folder | ROMs |
|---|---|---|---|---|
| FinalBurn Neo | v1.0.0.03, commit [d15071a](https://github.com/libretro/FBNeo/tree/d15071abf14191eebb4a5d7c7147398edcf237c8) | Arcade: Neo Geo, CPS1, CPS2 and many others | `Arcade/Roms/FBNEO` | Current FBNeo set |
| MAME 2003-Plus | Based on MAME 0.78, commit [d41198a](https://github.com/libretro/mame2003-plus-libretro/tree/d41198a39d3325cbab613a21e8226f6c94b90059) | Arcade | `Arcade/Roms/MAME2003P` | 0.78-plus set |
| MAME 2010 | Based on MAME 0.139, commit [dff8aad](https://github.com/libretro/mame2010-libretro/tree/dff8aadd1c3f38215af3955746d6e19abe0ddcea) | Arcade, for the games the other two don't run | `Arcade/Roms/MAME2010` | 0.139 set |
| FCEUmm | commit [e0f3086](https://github.com/libretro/libretro-fceumm/tree/e0f3086a8104f8fbbe49a2615b10401504a9533f) | NES, Famicom | `Arcade/Roms/NES` | No-Intro or GoodTools, zipped or not |
| Snes9x | commit [fae2fea](https://github.com/libretro/snes9x/tree/fae2fea08f74180759ef540ee94259213f503480) | Super Nintendo | `Arcade/Roms/SNES` | No-Intro or GoodTools, zipped or not |
| Genesis Plus GX | commit [b9c2316](https://github.com/libretro/Genesis-Plus-GX/tree/b9c2316441978d4015ba30e9a95d9b0e6f8ee981) | Mega Drive, Genesis, Master System, Game Gear, SG-1000 (from 0.9.56) | `Arcade/Roms/MD`, `Arcade/Roms/SMS`, `Arcade/Roms/GG`, `Arcade/Roms/SG1000` | No-Intro or GoodTools, zipped or not |
| Beetle PCE Fast | commit [2de1ce1](https://github.com/libretro/beetle-pce-fast-libretro/tree/2de1ce1c3f237b161c126c54ba407990bb86d1e9) | PC Engine, TurboGrafx-16 (HuCard) | `Arcade/Roms/PCE` | No-Intro or GoodTools, zipped or not |
| Gambatte | commit [77f2567](https://github.com/libretro/gambatte-libretro/tree/77f2567d718b8973d02caa2daa8dce4953faf811) | Game Boy, Game Boy Color | `Arcade/Roms/GB`, `Arcade/Roms/GBC` | No-Intro or GoodTools, zipped or not |
| mGBA | commit [7a12d6d](https://github.com/libretro/mgba/tree/7a12d6d4b9acb14c0ae62c9166b6a2f3d08007f6) | Game Boy Advance | `Arcade/Roms/GBA` | No-Intro or GoodTools, zipped or not |
| Beetle NeoPop | commit [a50d5ac](https://github.com/libretro/beetle-ngp-libretro/tree/a50d5ac288a81f2104ddf43195a4efdd15c72227) | Neo Geo Pocket, Neo Geo Pocket Color | `Arcade/Roms/NGP` | No-Intro or GoodTools, zipped or not |
| PCSX ReARMed | commit [7b0e8f8](https://github.com/libretro/pcsx_rearmed/tree/7b0e8f8fadfbce3d170d195b9d9eecaabfa08c8e) | PlayStation | `Arcade/Roms/PS` | `.chd` (recommended), `.cue` with `.bin`, `.pbp`; `.m3u` for several discs |
| [Deadcast](https://github.com/tyrannotorus/emulator-dreamcast-deadcast) | 1.2.5, based on Flycast | Dreamcast, Brick Pro only | `Arcade/Roms/DC` | `.chd` (recommended), `.gdi`, `.cdi`; `.m3u` for several discs |
| [Flycast](https://github.com/flyinghead/flycast) | experimental, from 0.9.67 | Dreamcast on the Smart Pro | `Arcade/Roms/DC` | `.chd` (recommended), `.gdi`, `.cdi`, `.cue`; `.m3u` for several discs |
| ScummVM | 2026.4.0 | Point-and-click adventures (Computers in the Store from 0.9.37) | `Arcade/Roms/SCUMMVM`, one folder per game | The game's original files |
| Stella 2014, ProSystem, Gearcoleco, FreeIntv, Handy, Beetle WonderSwan, PokeMini, Beetle VB | from 0.9.34 | Atari 2600, Atari 7800, ColecoVision, Intellivision, Lynx, WonderSwan (Color), Pokémon mini, Virtual Boy | `Arcade/Roms/A2600`, `A7800`, `COLECO`, `INTV`, `LYNX`, `WS`, `WSC`, `POKEMINI`, `VB` | See the [Store](Store) for the BIOS files |
| PPSSPP | 1.20.4 | PlayStation Portable | `Arcade/Roms/PSP` | `.iso`, `.cso`, `.chd`, `.pbp` |
| Fuse, blueMSX, VICE (experimental) | from 0.9.46 | ZX Spectrum, MSX, Commodore 64 (Computers in the Store) | `Arcade/Roms/ZX`, `MSX`, `C64` | `.tzx`, `.tap`, `.z80`; `.rom`, `.dsk`, `.cas`; `.d64`, `.t64`, `.prg`, `.crt` (zipped or not). MSX BIOS in `Bios/bluemsx` |
| DOSBox Pure, PUAE (experimental) | from 0.9.47 | DOS, Amiga (Computers in the Store) | `Arcade/Roms/DOS`, `Arcade/Roms/AMIGA` | DOS: a `.zip` per game; Amiga: `.adf`, `.hdf`, `.lha`, `.m3u`. Amiga Kickstart in `Bios` |
| Mupen64Plus | 2.6.0 | Nintendo 64 | `Arcade/Roms/N64` | `.z64`, `.n64`, `.v64` |
| Linux games | - | Native 64-bit ARM games | `Arcade/Linux` | See [Linux games](Linux-games) |

BIOS files go in `Arcade/Bios`, for example `neogeo.zip` for Neo Geo games. The GBA works without a BIOS; `gba_bios.bin` is used if present. **ROMs and BIOS files are not included.**

The stock TrimUI emulators and RetroArch are not included.

## Guides

- [Installation](Installation): Write the image to the microSD and boot for the first time.
- [Store](Store): Install, update, archive and delete the emulators, apps, Linux games, themes, bezels and filters.
- [Themes](Themes): Make your own theme, load it, share it in the Store.
- [Loading games](Loading-games): Where to put ROMs, BIOS files, images and music, for arcade and consoles.
- [Controls](Controls): Buttons in the launcher, in games and in menus.
- [Playing](Playing): The game page and the in-game menu: saves, performance profile, aspect ratio, filters, bezels, controls.
- [Settings](Settings): What each option does, category by category.
- [Wi-Fi and updates](Wi-Fi-and-updates): Connect the console, transfer files, back up and restore, update the system.
- [Bluetooth headphones](Bluetooth): Pair headphones and speakers, sound and volume.
- [Linux games and apps](Linux-games): Add native games and apps with launch.sh.
- [Troubleshooting](Troubleshooting): Black screen, games that won't start, slowdowns.

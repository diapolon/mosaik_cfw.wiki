Mosaik is a gaming system on microSD for the **TrimUI Smart Pro** and **Brick Pro**. It runs from the card and leaves the console's internal storage alone. [Italiano](Italiano)

[Download](https://github.com/diapolon/mosaik_cfw/releases) · [Source code](https://github.com/diapolon/mosaik_cfw) · [Report a bug](https://github.com/diapolon/mosaik_cfw/issues/new/choose)

## Console status

| Console | Status |
|---|---|
| TrimUI Smart Pro | Tested |
| TrimUI Brick Pro | Not tested |

## Emulators

| Emulator | Version | Systems | Folder | ROM set |
|---|---|---|---|---|
| FinalBurn Neo (libretro core) | v1.0.0.03, commit [d15071a](https://github.com/libretro/FBNeo/tree/d15071abf14191eebb4a5d7c7147398edcf237c8) | Arcade: Neo Geo, CPS1, CPS2 and many others | `Arcade/Roms/FBNEO` | Current FBNeo set |
| MAME 2003-Plus (libretro core) | Based on MAME 0.78, commit [d41198a](https://github.com/libretro/mame2003-plus-libretro/tree/d41198a39d3325cbab613a21e8226f6c94b90059) | Arcade | `Arcade/Roms/MAME2003P` | 0.78-plus set |
| Linux games | - | Native 64-bit ARM games | `Arcade/Linux` | See [Linux games](Linux-games) |

BIOS files go in `Arcade/Bios`, for example `neogeo.zip` for Neo Geo games. **ROMs and BIOS files are not included.**

The stock TrimUI emulators and RetroArch are not included: Mosaik has its own frontend that loads the libretro cores directly.

## Guides

- [Installation](Installation): Write the image to the microSD and boot for the first time.
- [Loading games](Loading-games): Where to put ROMs, BIOS files, images and music.
- [Controls](Controls): Buttons in the launcher, in games and in menus.
- [Settings](Settings): What each option does, category by category.
- [Wi-Fi and updates](Wi-Fi-and-updates): Connect the console and update the system.
- [Linux games](Linux-games): Add native games with launch.sh and game.json.
- [Troubleshooting](Troubleshooting): Black screen, games that won't start, slowdowns.

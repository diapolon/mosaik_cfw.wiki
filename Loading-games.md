With the console off, connect the microSD to your computer. Everything is in the `Arcade` folder of the `MOSAIK` drive (`ARCADE` on cards installed before 0.9.6).

> **ROMs and BIOS files are not included.** Only use copies of games you have the right to use.

You can also copy files without taking the card out: see [Transferring files over Wi-Fi](Wi-Fi-and-updates#transferring-files-over-wi-fi).

## The folders

| Folder | What goes in it |
|---|---|
| `Roms/FBNEO` | ROMs for FinalBurn Neo, subfolders allowed (`neogeo/`, `cps2/`…) |
| `Roms/MAME2003P` | ROMs for MAME 2003-Plus |
| `Roms/MAME2010` | ROMs for MAME 2010, with `neogeo.zip` in the same folder for Neo Geo games |
| `Roms/NES`, `Roms/SNES`, `Roms/MD` | NES, Super Nintendo and Mega Drive games |
| `Roms/SMS`, `Roms/GG`, `Roms/PCE` | Master System, Game Gear and PC Engine (HuCard) games |
| `Roms/SG1000` | SG-1000 and SC-3000 games (`.sg`, `.sc`), from 0.9.56 with Genesis Plus GX |
| `Roms/GB`, `Roms/GBC`, `Roms/GBA`, `Roms/NGP` | Game Boy, Game Boy Color, Game Boy Advance and Neo Geo Pocket games |
| `Roms/PS` | PlayStation games |
| `Roms/DC` | Dreamcast games |
| `Bios` | `neogeo.zip` and other BIOS files (`gba_bios.bin` for the GBA is optional; `dc/dc_boot.bin` for the Dreamcast) |
| `Linux` | [Linux games](Linux-games), one per folder |
| `Apps` | [Apps](Linux-games#apps): programs that aren't games, one per folder |
| `Media` | Game images |
| `Music` | Music for the Music player app (MP3, OGG, FLAC, WAV); `Music/Menu` is the menu's background music |
| `Video` | Videos for the Video app (MP4, MKV, WebM, AVI, MOV), from 0.9.62 |
| `Saves` | Saves, one folder per console (`Saves/gb`, `Saves/snes`…) |

Each game folder works once its emulator is installed from the [Store](Store); the console creates the folder if it is missing.

The `Arcade` folder is the same on both models: ROMs and saves can move from one card to the other.

## Which ROM version

**Arcade:** each emulator needs its own set. Keep ROMs zipped as `.zip` and don't rename the files.

| Emulator | ROM set |
|---|---|
| FinalBurn Neo | Current FBNeo set |
| MAME 2003-Plus | 0.78-plus set |
| MAME 2010 | 0.139 set |

**Consoles:** No-Intro or GoodTools dumps, as plain files (`.nes`, `.sfc`, `.md`, `.sms`, `.gg`, `.pce`, `.gb`, `.gbc`, `.gba`, `.ngp`, `.ngc`…) or zipped, one game per zip: if a zip holds several ROMs only the first one starts, and the image download skips its game data so it never gets another game's. GoodTools tags like `[!]` are hidden from the title.

**PlayStation:** discs as `.chd` (recommended: one file per disc, smaller), `.cue` with its `.bin` files, or `.pbp`. For a game on several discs, write a `.m3u` file in the same folder with the name of each disc on its own line: only the `.m3u` shows in the list, and **Disc** in the game menu changes disc. A PlayStation BIOS (`scph5501.bin`, `scph1001.bin`…) in `Bios` is optional: without it the emulator uses its own, which runs most games. Games get a DualShock, so the ones that use the analog sticks can read them.

**Dreamcast:** discs as `.chd` (recommended), `.gdi` with its track files, `.cdi`, or a `.m3u` for several discs; the BIOS `dc_boot.bin` goes in `Bios/dc`. On the Brick Pro the Dreamcast runs with Deadcast, which has its own menu: open it with **Menu** and always quit the game from there, so the memory-card saves are written. Settings, memory cards and save states are in `Saves/dc`. A short press of power sleeps, holding it powers off. On the Smart Pro, from 0.9.67, the Store offers Flycast (experimental) instead: same games and `Roms/DC` folder, also `.cue`; BIOS in `Bios/dc` or `Bios` (without `dc_boot.bin` it uses its own); **Menu** opens Flycast's menu, quit from there; its settings and memory cards are in `Saves/dc/flycast`.

## Battery saves

Console games that save on the cartridge (Zelda, Pokémon, Phantasy Star…) keep their save in `Saves/<console>/` (for example `Saves/gb`, `Saves/md`) as a `.srm` file, written every 10 seconds when it changes and whenever you leave the game, sleep or power off; Neo Geo Pocket games too. The clock of Pokémon Gold, Silver and Crystal goes in a `.rtc` file next to it. Two games with the same name for the same console (in different subfolders, or one zipped next to the other) have separate saves: in the list the second one shows as `name [subfolder]` or `name [zip]`. **Reset game** deletes them only together with the save states, after asking.

## Checking your ROMs

Game won't start? **Settings → ROMs and images → Verify ROMs** checks that every arcade zip contains the right files for its emulator. **Quick** checks the list of files in each zip; **Full** also reads all the data and finds damaged files, for console games too: a damaged game shows **Damaged** with the file to copy again. The game's details page (**X**) then shows the result, including any missing BIOS.

## Covers and information

From 0.9.48 this needs the **Download images** app from the Store (Store → Apps): until it is installed, the console says so.

With Wi-Fi connected, **Settings → ROMs and images → Download images** fetches the pictures and information of your games:

- **Arcade:** screenshots, titles, marquees, genre and game history from ArcadeDB and the libretro thumbnails.
- **Consoles:** the game is recognised from the ROM itself, even if the file name is different: title, year, publisher, genre and number of players from the libretro database, plus box, screenshot and title screen from the libretro thumbnails. The box is used as the cover; to see the screenshot instead, turn off **Settings → Appearance → Box art as cover**.

From 0.9.38 you choose which emulators: the window lists them with their number of games, tick the ones you want and press **Download** (the console remembers the choice). On the **Platforms** page, **X** downloads the images of that emulator only. With thousands of ROMs this saves a lot of time. A stopped download picks up where it was: images already on the card and those already marked as not found are skipped.

You can also copy images from your computer: `Media/snap/`, `Media/title/`, `Media/marquee/` or `Media/box/`, as PNG, named after the ROM (`romname.png`).

If you delete games, **Clean up images** removes the images no longer needed.

## Finding and sorting games

![The library filters window](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/filters.png)

- In the library, **Select** opens search, genre, collection and sorting.
- The first item of every game list is **Random game** (from 0.9.64): **A** picks one of the games shown.
- **Y** adds a game to your favorites.
- On the game's details page, **X** opens collections and genre change.
- From 0.9.55 there are also four collections that fill themselves, next to yours: **To finish** (games with an autosave played in the last 30 days), **Quick sessions** (usually under 10 minutes a session), **Two players** (from the data of Download images) and **Never played**. They appear only when they have games.
- **Settings → Games → Game genres** renames or merges genres.
- **Duplicate games** decides what to show when an arcade game is in both FinalBurn Neo and MAME.
- **Platforms** (the first button on the home screen) shows each emulator as an illustration: A opens its library.

With the console off, connect the microSD to your computer. Everything is in the `Arcade` folder of the `MOSAIK` drive (`ARCADE` on cards installed before 0.9.6).

> **ROMs and BIOS files are not included.** Only use copies of games you have the right to use.

## The folders

| Folder | What goes in it |
|---|---|
| `Roms/FBNEO` | ROMs for FinalBurn Neo, subfolders allowed (`neogeo/`, `cps2/`…) |
| `Roms/MAME2003P` | ROMs for MAME 2003-Plus |
| `Roms/NES`, `Roms/SNES`, `Roms/MD` | NES, Super Nintendo and Mega Drive games ¹ |
| `Roms/GB`, `Roms/GBC`, `Roms/GBA` | Game Boy, Game Boy Color and Game Boy Advance games ¹ |
| `Bios` | `neogeo.zip` and other BIOS files |
| `Linux` | [Linux games](Linux-games), one per folder |
| `Media` | Game images |
| `Music` | Background music (MP3, OGG, FLAC, WAV) |
| `Saves` | Saves, one folder per emulator |

¹ Console games are in the Development channel for now and come to everyone with the next version. Their folders are created at the first start after the update.

The `Arcade` folder is the same on both models: ROMs and saves can move from one card to the other.

## Which ROM version

**Arcade:** each emulator needs its own set. Keep ROMs zipped as `.zip` and don't rename the files.

| Emulator | ROM set |
|---|---|
| FinalBurn Neo | Current FBNeo set |
| MAME 2003-Plus | 0.78-plus set |

**Consoles:** No-Intro or GoodTools dumps, as plain files (`.nes`, `.sfc`, `.md`, `.gb`, `.gbc`, `.gba`…) or zipped, one game per zip. GoodTools tags like `[!]` are hidden from the title.

## Battery saves

Console games that save on the cartridge (Zelda, Pokémon, Phantasy Star…) keep their save in `Saves/<emulator>/` as a `.srm` file, written when it changes and whenever you leave the game, sleep or power off. The clock of Pokémon Gold, Silver and Crystal goes in a `.rtc` file next to it. **Reset game** deletes them only together with the save states, after asking.

## Checking your ROMs

Game won't start? **Settings → Tools → Verify ROMs** checks that every arcade zip contains the right files for its emulator. The game's details page (**X**) then shows the result, including any missing BIOS.

## Covers and information

With Wi-Fi connected, **Settings → Tools → Download images** fetches screenshots, titles, marquees, genre and game history from ArcadeDB and the libretro thumbnails. Console games get their pictures from the libretro thumbnails of their console.

You can also copy images from your computer: `Media/snap/`, `Media/title/` or `Media/marquee/`, as PNG, named after the ROM (`romname.png`).

If you delete games, **Clean up images** removes the images no longer needed.

## Finding and sorting games

![The library filters window](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/filters.png)

- In the library, **Select** opens search, genre, collection and sorting.
- **Y** adds a game to your favorites.
- On the game's details page, **X** opens collections and genre change.
- **Settings → Games → Game genres** renames or merges genres.
- **Duplicate games** decides what to show when an arcade game is in both FinalBurn Neo and MAME.
- **Platforms** (the first button on the home screen) shows each emulator as an illustration: A opens its library.

With the console off, connect the microSD to your computer. Everything is in the `Arcade` folder of the `MOSAIK` drive (`ARCADE` on cards installed before 0.9.6).

> **ROMs and BIOS files are not included.** Only use copies of games you have the right to use.

## The folders

| Folder | What goes in it |
|---|---|
| `Roms/FBNEO` | ROMs for FinalBurn Neo, subfolders allowed (`neogeo/`, `cps2/`…) |
| `Roms/MAME2003P` | ROMs for MAME 2003-Plus |
| `Bios` | `neogeo.zip` and other BIOS files |
| `Linux` | [Linux games](Linux-games), one per folder |
| `Media` | Game images |
| `Music` | Background music (MP3, OGG, FLAC, WAV) |
| `Saves` | Saves |

The `Arcade` folder is the same on both models: ROMs and saves can move from one card to the other.

## Which ROM version

Each emulator needs its own set. Keep ROMs zipped as `.zip` and don't rename the files.

| Emulator | ROM set |
|---|---|
| FinalBurn Neo | Current FBNeo set |
| MAME 2003-Plus | 0.78-plus set |

## Checking your ROMs

Game won't start? **Settings → Games and images → Verify ROMs** checks that every zip contains the right files for its emulator. The game's details page (**X**) then shows the result, including any missing BIOS.

## Covers and information

With Wi-Fi connected, **Settings → Games and images → Download images** fetches screenshots, titles, marquees, genre and game history from ArcadeDB and the libretro thumbnails.

You can also copy images from your computer: `Media/snap/`, `Media/title/` or `Media/marquee/`, as PNG, named after the ROM (`romname.png`).

If you delete games, **Clean up images** removes the images no longer needed.

## Finding and sorting games

![The library filters window](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/filters.png)

- In the library, **Select** opens search, genre, collection and sorting.
- **Y** adds a game to your favorites.
- On the game's details page, **X** opens collections and genre change.
- **Settings → Games → Game genres** renames or merges genres.
- **Duplicate games** decides what to show when a game is in both FinalBurn Neo and MAME.

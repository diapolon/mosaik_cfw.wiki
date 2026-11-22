From version 0.9.20 the emulators are not part of the system: you install only the ones you use, from the **Store**. The system stays small, and each emulator is updated on its own.

## Opening the Store

- On the home screen, choose the **Store** button (the bag). Up to 0.9.48 it was also in **Settings → Card and data**.
- On a new card, with no emulators yet, the console offers to open it after you connect the Wi-Fi.

The Store opens on its folders: first the emulators (**Arcade**, **Consoles**, **Computers**), then **Linux games**, **Apps**, and the additions to the system (**Themes**, **Bezels**, **Filters**); this order is from 0.9.67. **Computers** is there from 0.9.37 (before, ScummVM is under Consoles), **Bezels** from 0.9.37, **Filters** from 0.9.51. The **Linux games** folder has its first games from 0.9.58: see [Linux games](Linux-games#from-the-store). Consoles and computers are sorted by maker and then by year (from the catalogue of 0.9.58). A folder marked *Soon* has no packages yet: they will arrive with the next updates (the **Files** app is there from 0.9.40; more apps are being tested on the Development channel). An arrow with a number on a folder tells how many of its packages have an update.

![The Store folders](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/store-folders.png)

Inside a folder every emulator has the picture of its console:

| Looks like | Means |
|---|---|
| In colour | Installed and up to date |
| In colour, with a blue **arrow** | A newer version is available |
| In grey | Not installed |
| In grey, with a grey **box** | Archived: the emulator is gone, its games and saves are still on the card |
| Orange **flask** | Experimental: not tried on the consoles yet |
| Red **exclamation mark** | It needs a newer system |

Up to 0.9.66 the same states were written as labels (**Update**, **Archived**, **Experimental**).

![Consoles in the Store: installed in colour, the others in grey](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/store.png)

From 0.9.45 the Store is the same on the Stable and Development system channels, and new packages arrive without a system update. A package with the orange flask (the **Experimental** label up to 0.9.66) installs, but has not been tried on the consoles yet (today most emulators; tested on the consoles: FinalBurn Neo, MAME 2003-Plus, Snes9x, Genesis Plus GX, Mupen64Plus and, on the Brick Pro, Deadcast); its page says so above the Install button. A package without the flask has been tried on the consoles where the Store shows it (up to 0.9.76 its page also said **Tested on** with the model). A package that needs a newer system answers **Update the system first**. A package that works only on one model is not shown on the other at all (from 0.9.67): today Deadcast, the Dreamcast emulator, appears only on the Brick Pro, and Flycast only on the Smart Pro.

## Installing, updating, deleting

Press **A** on an emulator for its page (a full page from 0.9.67): the consoles it plays, version, installed version, download size and space on the card, state and the models it was tried on. Some packages, like the themes, have pictures: **L/R** show them.

![A package page in the Store](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/store-page.png)

The buttons depend on its state:

- **Install** / **Update**: downloads the package and installs it. Press **B** to stop a download.
- **Delete** (from 0.9.68): you choose what to remove, with how much space each takes: the **Emulator**, **Saves and data** (saves, save states and the settings of single games) and **ROMs and images**. At first only the emulator is ticked. Without the emulator but with games or saves left, the package is **archived**: **Download again** brings it back with everything as before. BIOS files are never deleted.
- Up to 0.9.67 there are two buttons: **Archive** (only the emulator) and **Delete** (the emulator with games, saves and images).

Whatever you choose, **Delete** then asks for a last confirmation: hold **A** on Delete for 3 seconds (up to 0.9.67 the console first shows what is removed and what is kept, and only Delete asks to hold A). Deleted games and saves can't be recovered: [make a backup](Wi-Fi-and-updates#backup-and-restore) first if in doubt.

## Apps and themes

From 0.9.40 the Apps folder has **Files**: it browses the card on the console and copies, moves, renames and deletes files and folders, creates folders and extracts `.zip` files (**A** opens, **X** marks several items, **Y** opens the actions, **B** goes back). It writes only in `Roms`, `Bios`, `Saves`, `Media`, `Music`, `Video`, `Linux`, `Apps`, `Bezels` and `Themes`. After installing it, open it from the **Apps** button on the home screen.

From 0.9.48 the Apps folder also has **Download images**: it is the program behind **Settings → ROMs and images → Download images** and **X** on a platform, now in the Store so it can be improved without a new system. Install it once after updating to 0.9.48; it does not appear among the Apps on the home screen, the console starts it by itself.

From 0.9.53 the Apps folder also has **SD card space** (Experimental): it shows how much of the card Mosaik uses and expands it to the whole card when needed. See [Troubleshooting](Troubleshooting#only-about-2-gb-of-space-on-a-big-card).

From 0.9.57 the Apps folder also has **Diagnostics** (Experimental): one page with the state of the console (system, card, battery, processor and memory, Wi-Fi, controllers). **A** tests the Wi-Fi speed, **X** saves a report in `Arcade/Logs/diagnostica-<date>.txt` with the last lines of the logs, to attach to a bug report: network names, IP and MAC addresses are removed. Apps go to sleep and power off by themselves when left idle, like the menu (from 0.9.57, with the apps updated).

From 0.9.67 the Apps folder also has **Download files** (Experimental): it downloads files from web addresses that you write in `Apps/urlget/links.txt`, one per line (copy the file with **Transfer files**, by Wi-Fi). An address can be a file, or an archive.org item: then the app lists its files, you choose them (also by type) and where they go, a `Roms` folder or `Bios`. Only HTTPS addresses, and every file is checked against its size and fingerprint before it takes its name. The app has no addresses of its own: only download what you have the right to have.

From 0.9.62 the Apps folder also has **Video** (Experimental): it plays MP4, MKV, WebM, AVI and MOV files from the `Video` folder (copy them with **Transfer files**, by Wi-Fi), and resumes each video where you left it. **A** pauses, **Left/Right** skip 10 seconds, **B** goes back to the list. From 1.7 **L/R** go to the previous and next video (resuming where you left it) and **L2/R2** skip one minute; before, L/R skipped one minute. From 1.7 Video and from 1.12 the Music player have a button guide (**Select** on the Apps screen, with system 0.9.109 or newer). 720p plays smoothly; 1080p works in H.264.

Each app and Linux game says which Mosaik version it needs: if yours is older, the Store shows **Update the system first**, and the app tells you so if you start it anyway. **SD card space** works on every version.

Apps and themes are packages like the emulators, with two differences: they have no games or saves, so **Delete** has nothing to choose and asks a single confirmation. A theme's picture is drawn in the colours of its variants; once installed you choose it in **Settings → Appearance → Theme**. If you delete the theme you are using, the console goes back to Tessera. Apps and themes show an update only when their version number changes.

![Themes in the Store](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/store-themes.png)

You can also make your own theme: see [Themes](Themes).

## Bezels

The **Bezels** folder (from 0.9.37) has sets of frames drawn around the game: **Handhelds**, **Television** and **Arcade**. Like themes, they are removed with a single confirmation and update only when their version changes. Once installed, turn them on in **Settings → Games → Game bezels**, or for one game from the in-game menu. They only add files named `_mosaik` in `Arcade/Bezels/<console>`, so your own bezels stay as they are and win over the Store ones: see [Playing](Playing#bezels).

The **Filters** folder (from 0.9.51) has the **Shaders** package: **Sharp pixels**, **Curved CRT** and **CRT with glow**, the filters that use the console's graphics chip. The system keeps Sharp, Smooth, Scanlines, LCD grid and CRT. On a card updated from an earlier version the shaders are already there, and the Store shows the package to update. Removing the package while one of its filters is in use sets the filter back to Sharp.

![The Bezels folder](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/store-bezels.png)

On a system older than 0.9.37 the sets appear among the consoles and are not used in games: update the system first.

## The emulators

| Folder | Emulator | Consoles |
|---|---|---|
| Arcade | FinalBurn Neo | Neo Geo, CPS1, CPS2 and many others |
| Arcade | MAME 2003-Plus | Arcade (0.78-plus set) |
| Arcade | MAME 2010 | Arcade (0.139 set), for the games the other two don't run; heavier |
| Consoles | FCEUmm | NES |
| Consoles | Snes9x | Super Nintendo |
| Consoles | Genesis Plus GX | Mega Drive, Master System, Game Gear |
| Consoles | Beetle PCE Fast | PC Engine |
| Consoles | Gambatte | Game Boy, Game Boy Color |
| Consoles | mGBA | Game Boy Advance |
| Consoles | Beetle NeoPop | Neo Geo Pocket |
| Consoles | PCSX ReARMed | PlayStation |
| Consoles | Deadcast | Dreamcast, Brick Pro only (on the Smart Pro the screen stays black; from 0.9.67 the Store does not show it there) |
| Consoles | Flycast | Dreamcast on the Smart Pro, **experimental**, needs system 0.9.67: same games, BIOS and `Roms/DC` folder as Deadcast; **Menu** opens Flycast's own menu, quit the game from there; holding Menu opens Mosaik's menu with the **Controls** page. Its settings and memory cards are in `Saves/dc/flycast` |
| Consoles | Genesis Plus GX | also Sega CD / Mega-CD (BIOS `bios_CD_U.bin`, `bios_CD_E.bin` or `bios_CD_J.bin`) |
| Consoles | Beetle PCE Fast | also PC Engine CD (BIOS `syscard3.pce`) |
| Consoles | Stella 2014 | Atari 2600 |
| Consoles | ProSystem | Atari 7800 |
| Consoles | Gearcoleco | ColecoVision (BIOS `colecovision.rom`) |
| Consoles | FreeIntv | Intellivision (BIOS `exec.bin` and `grom.bin`) |
| Consoles | Handy | Atari Lynx (BIOS `lynxboot.img`) |
| Consoles | Beetle WonderSwan | WonderSwan, WonderSwan Color |
| Consoles | PokeMini | Pokémon mini |
| Consoles | Beetle VB | Virtual Boy |
| Consoles | PPSSPP | PlayStation Portable (from 0.9.37) |
| Consoles | Mupen64Plus | Nintendo 64 (from 0.9.44), tested on the Smart Pro and the Brick Pro, no longer experimental from 0.9.75. `.z64`, `.n64`, `.v64` in `Roms/N64`; hold Menu for Mosaik's menu with save and load state (system 0.9.75) and the **Controls** page (0.9.76), and exit from there so the saves are written. See [Controls](Controls#in-nintendo-64-games) |
| Computers | ScummVM | Point-and-click adventures: each game in its own folder in `Roms/SCUMMVM` |
| Computers | Fuse | ZX Spectrum, **experimental**: `.tzx`, `.tap`, `.z80`, `.sna` and more in `Roms/ZX`; Select opens the emulator's own keyboard |
| Computers | blueMSX | MSX and MSX2, **experimental**: cartridges (`.rom`, `.mx1`, `.mx2`) in `Roms/MSX`, with the free C-BIOS included. For disks and tapes you need the original BIOS: from the next system update, copy your blueMSX `Machines` and `Databases` folders to `Bios/bluemsx` |
| Computers | VICE | Commodore 64, **experimental**: `.d64`, `.t64`, `.tap`, `.prg`, `.crt` in `Roms/C64`; Select opens the emulator's own keyboard |
| Computers | DOSBox Pure | DOS, **experimental**, needs system 0.9.47: games in `Roms/DOS`, best as a `.zip` of the game folder. Select opens its on-screen keyboard and menu, R2 is Esc |
| Computers | PUAE | Amiga, **experimental**: `.adf`, `.hdf`, `.lha`, `.ipf`, `.m3u` in `Roms/AMIGA`, Kickstart files in `Bios` (e.g. `kick34005.A500`). Without a Kickstart the screen stays grey; Menu → Game options can switch to the free AROS Kickstart. Select opens its keyboard, the sticks move the mouse |

Where to put the games of each one: [Loading games](Loading-games).

## Without Wi-Fi

Every emulator is also a file in the [latest release](https://github.com/diapolon/mosaik_cfw/releases/latest): `store-<emulator>-<version>.zip` (for example `store-snes9x-….zip`). Copy the ones you want to the main folder of the card, or to `Arcade`, together with `store.json` and `store.sig` from the same release: they prove the packages are genuine (a console that has already opened the Store with Wi-Fi doesn't need them). At the next start the console offers to install each one, once per file; a package it can't verify is refused with *Package not verified*.

## Safety

The list of emulators is signed with the same key as system updates, and every package is checked against its fingerprint before anything is written. Files are written next to the old ones and replace them only when all of them have arrived, and the old ones are kept until the end: if the power goes off halfway, the console puts the previous version back at the next start. An emulator that doesn't load on the console is not installed: the previous version stays, with a message.

## Updating from an older version

Cards updated from 0.9.19 or earlier keep all their emulators. The Store shows them with **Update**: updating them is optional, and brings each one to the version of the Store.

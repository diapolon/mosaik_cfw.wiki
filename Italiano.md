Mosaik è un sistema di gioco su microSD per **TrimUI Smart Pro** e **Brick Pro**. Parte dalla scheda e non tocca la memoria interna della console. [English](Home)

[Sito](https://www.mosaikcfw.org/it/) · [Scarica](https://github.com/diapolon/mosaik_cfw/releases) · [Codice sorgente](https://github.com/diapolon/mosaik_cfw) · [Segnala un problema](https://github.com/diapolon/mosaik_cfw/issues/new/choose) · [Sostieni Mosaik](https://www.paypal.me/diapolonRS)

Mosaik è gratis e resterà gratis. Se ti piace, puoi aiutarne lo sviluppo con una [donazione PayPal](https://www.paypal.me/diapolonRS); sulla console, il pulsante **Sostieni Mosaik** in alto nelle impostazioni (tasto **Y**) mostra un codice QR per aprire la stessa pagina dal telefono.

## Stato delle console

| Console | Stato |
|---|---|
| TrimUI Smart Pro | Provata |
| TrimUI Brick Pro | Provata |
| R36S | In arrivo: una prima versione è in preparazione, non si può ancora installare |

## Emulatori

Ogni emulatore è un pacchetto da installare dallo [Store](Lo-Store) (dalla versione 0.9.20). Quasi tutti sono core libretro, caricati dal programma di Mosaik; Deadcast, Flycast, PPSSPP e Mupen64Plus sono programmi a sé.

| Emulatore | Versione | Sistemi | Cartella | ROM |
|---|---|---|---|---|
| FinalBurn Neo | v1.0.0.03, commit [d15071a](https://github.com/libretro/FBNeo/tree/d15071abf14191eebb4a5d7c7147398edcf237c8) | Arcade: Neo Geo, CPS1, CPS2 e molti altri | `Arcade/Roms/FBNEO` | Raccolta FBNeo attuale |
| MAME 2003-Plus | Basato su MAME 0.78, commit [d41198a](https://github.com/libretro/mame2003-plus-libretro/tree/d41198a39d3325cbab613a21e8226f6c94b90059) | Arcade | `Arcade/Roms/MAME2003P` | Raccolta 0.78-plus |
| MAME 2010 | Basato su MAME 0.139, commit [dff8aad](https://github.com/libretro/mame2010-libretro/tree/dff8aadd1c3f38215af3955746d6e19abe0ddcea) | Arcade, per i giochi che gli altri due non fanno partire | `Arcade/Roms/MAME2010` | Raccolta 0.139 |
| FCEUmm | commit [e0f3086](https://github.com/libretro/libretro-fceumm/tree/e0f3086a8104f8fbbe49a2615b10401504a9533f) | NES, Famicom | `Arcade/Roms/NES` | No-Intro o GoodTools, zippate o no |
| Snes9x | commit [fae2fea](https://github.com/libretro/snes9x/tree/fae2fea08f74180759ef540ee94259213f503480) | Super Nintendo | `Arcade/Roms/SNES` | No-Intro o GoodTools, zippate o no |
| Genesis Plus GX | commit [b9c2316](https://github.com/libretro/Genesis-Plus-GX/tree/b9c2316441978d4015ba30e9a95d9b0e6f8ee981) | Mega Drive, Genesis, Master System, Game Gear, SG-1000 (dalla 0.9.56) | `Arcade/Roms/MD`, `Arcade/Roms/SMS`, `Arcade/Roms/GG`, `Arcade/Roms/SG1000` | No-Intro o GoodTools, zippate o no |
| Beetle PCE Fast | commit [2de1ce1](https://github.com/libretro/beetle-pce-fast-libretro/tree/2de1ce1c3f237b161c126c54ba407990bb86d1e9) | PC Engine, TurboGrafx-16 (HuCard) | `Arcade/Roms/PCE` | No-Intro o GoodTools, zippate o no |
| Gambatte | commit [77f2567](https://github.com/libretro/gambatte-libretro/tree/77f2567d718b8973d02caa2daa8dce4953faf811) | Game Boy, Game Boy Color | `Arcade/Roms/GB`, `Arcade/Roms/GBC` | No-Intro o GoodTools, zippate o no |
| mGBA | commit [7a12d6d](https://github.com/libretro/mgba/tree/7a12d6d4b9acb14c0ae62c9166b6a2f3d08007f6) | Game Boy Advance | `Arcade/Roms/GBA` | No-Intro o GoodTools, zippate o no |
| Beetle NeoPop | commit [a50d5ac](https://github.com/libretro/beetle-ngp-libretro/tree/a50d5ac288a81f2104ddf43195a4efdd15c72227) | Neo Geo Pocket, Neo Geo Pocket Color | `Arcade/Roms/NGP` | No-Intro o GoodTools, zippate o no |
| PCSX ReARMed | commit [7b0e8f8](https://github.com/libretro/pcsx_rearmed/tree/7b0e8f8fadfbce3d170d195b9d9eecaabfa08c8e) | PlayStation | `Arcade/Roms/PS` | `.chd` (consigliato), `.cue` con i `.bin`, `.pbp`; `.m3u` per più dischi |
| [Deadcast](https://github.com/tyrannotorus/emulator-dreamcast-deadcast) | 1.2.5, basato su Flycast | Dreamcast, solo Brick Pro | `Arcade/Roms/DC` | `.chd` (consigliato), `.gdi`, `.cdi`; `.m3u` per più dischi |
| [Flycast](https://github.com/flyinghead/flycast) | sperimentale, dalla 0.9.67 | Dreamcast sulla Smart Pro | `Arcade/Roms/DC` | `.chd` (consigliato), `.gdi`, `.cdi`, `.cue`; `.m3u` per più dischi |
| ScummVM | 2026.4.0 | Avventure punta e clicca (Computer nello Store dalla 0.9.37) | `Arcade/Roms/SCUMMVM`, una cartella per gioco | I file originali del gioco |
| Stella 2014, ProSystem, Gearcoleco, FreeIntv, Handy, Beetle WonderSwan, PokeMini, Beetle VB | dalla 0.9.34 | Atari 2600, Atari 7800, ColecoVision, Intellivision, Lynx, WonderSwan (Color), Pokémon mini, Virtual Boy | `Arcade/Roms/A2600`, `A7800`, `COLECO`, `INTV`, `LYNX`, `WS`, `WSC`, `POKEMINI`, `VB` | I BIOS sono nello [Store](Lo-Store) |
| PPSSPP | 1.20.4 | PlayStation Portable | `Arcade/Roms/PSP` | `.iso`, `.cso`, `.chd`, `.pbp` |
| Fuse, blueMSX, VICE (sperimentali) | dalla 0.9.46 | ZX Spectrum, MSX, Commodore 64 (Computer nello Store) | `Arcade/Roms/ZX`, `MSX`, `C64` | `.tzx`, `.tap`, `.z80`; `.rom`, `.dsk`, `.cas`; `.d64`, `.t64`, `.prg`, `.crt` (zippati o no). BIOS MSX in `Bios/bluemsx` |
| DOSBox Pure, PUAE (sperimentali) | dalla 0.9.47 | DOS, Amiga (Computer nello Store) | `Arcade/Roms/DOS`, `Arcade/Roms/AMIGA` | DOS: uno `.zip` per gioco; Amiga: `.adf`, `.hdf`, `.lha`, `.m3u`. Kickstart dell'Amiga in `Bios` |
| Mupen64Plus | 2.6.0 | Nintendo 64 | `Arcade/Roms/N64` | `.z64`, `.n64`, `.v64` |
| Giochi Linux | - | Giochi nativi per ARM a 64 bit | `Arcade/Linux` | Vedi [Giochi Linux](Giochi-Linux) |

I BIOS vanno in `Arcade/Bios`, per esempio `neogeo.zip` per i giochi Neo Geo. Il GBA funziona senza BIOS; se c'è `gba_bios.bin`, si usa. **ROM e BIOS non sono inclusi.**

Gli emulatori originali TrimUI e RetroArch non sono inclusi.

## Guide

- [Installazione](Installazione): Scrivere l'immagine sulla microSD e fare la prima accensione.
- [Lo Store](Lo-Store): Installare, aggiornare, archiviare ed eliminare gli emulatori, le app, i giochi Linux, i temi, le cornici e i filtri.
- [Temi](Temi): Creare un tema, caricarlo, condividerlo nello Store.
- [Caricare i giochi](Caricare-i-giochi): Dove mettere ROM, BIOS, immagini e musica, per arcade e console.
- [Comandi](Comandi): I tasti nel launcher, nei giochi e nei menu.
- [Giocare](Giocare): La scheda del gioco e il menu di gioco: salvataggi, profilo prestazioni, proporzioni, filtri, cornici, comandi.
- [Impostazioni](Impostazioni): Cosa fa ogni voce, categoria per categoria.
- [Wi-Fi e aggiornamenti](Wi-Fi-e-aggiornamenti): Collegare la console, trasferire file, fare backup e ripristino, aggiornare il sistema.
- [Cuffie Bluetooth](Cuffie-Bluetooth): Abbinare cuffie e casse, suono e volume.
- [Giochi Linux e app](Giochi-Linux): Aggiungere giochi nativi e app con launch.sh.
- [Problemi frequenti](Problemi-frequenti): Schermo nero, giochi che non partono, rallentamenti.

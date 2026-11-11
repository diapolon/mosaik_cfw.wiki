Mosaik è un sistema di gioco su microSD per **TrimUI Smart Pro** e **Brick Pro**. Parte dalla scheda e non tocca la memoria interna della console. [English](Home)

[Scarica](https://github.com/diapolon/mosaik_cfw/releases) · [Codice sorgente](https://github.com/diapolon/mosaik_cfw) · [Segnala un problema](https://github.com/diapolon/mosaik_cfw/issues/new/choose)

## Stato delle console

| Console | Stato |
|---|---|
| TrimUI Smart Pro | Provata |
| TrimUI Brick Pro | Provata |

## Emulatori

Sono tutti core libretro, caricati dal programma di Mosaik.

| Emulatore | Versione | Sistemi | Cartella | ROM |
|---|---|---|---|---|
| FinalBurn Neo | v1.0.0.03, commit [d15071a](https://github.com/libretro/FBNeo/tree/d15071abf14191eebb4a5d7c7147398edcf237c8) | Arcade: Neo Geo, CPS1, CPS2 e molti altri | `Arcade/Roms/FBNEO` | Raccolta FBNeo attuale |
| MAME 2003-Plus | Basato su MAME 0.78, commit [d41198a](https://github.com/libretro/mame2003-plus-libretro/tree/d41198a39d3325cbab613a21e8226f6c94b90059) | Arcade | `Arcade/Roms/MAME2003P` | Raccolta 0.78-plus |
| FCEUmm | commit [e0f3086](https://github.com/libretro/libretro-fceumm/tree/e0f3086a8104f8fbbe49a2615b10401504a9533f) | NES, Famicom | `Arcade/Roms/NES` | No-Intro o GoodTools, zippate o no |
| Snes9x | commit [fae2fea](https://github.com/libretro/snes9x/tree/fae2fea08f74180759ef540ee94259213f503480) | Super Nintendo | `Arcade/Roms/SNES` | No-Intro o GoodTools, zippate o no |
| Genesis Plus GX | commit [b9c2316](https://github.com/libretro/Genesis-Plus-GX/tree/b9c2316441978d4015ba30e9a95d9b0e6f8ee981) | Mega Drive, Genesis, Master System, Game Gear | `Arcade/Roms/MD`, `Arcade/Roms/SMS`, `Arcade/Roms/GG` | No-Intro o GoodTools, zippate o no |
| Beetle PCE Fast | commit [2de1ce1](https://github.com/libretro/beetle-pce-fast-libretro/tree/2de1ce1c3f237b161c126c54ba407990bb86d1e9) | PC Engine, TurboGrafx-16 (HuCard) | `Arcade/Roms/PCE` | No-Intro o GoodTools, zippate o no |
| Gambatte | commit [77f2567](https://github.com/libretro/gambatte-libretro/tree/77f2567d718b8973d02caa2daa8dce4953faf811) | Game Boy, Game Boy Color | `Arcade/Roms/GB`, `Arcade/Roms/GBC` | No-Intro o GoodTools, zippate o no |
| mGBA | commit [7a12d6d](https://github.com/libretro/mgba/tree/7a12d6d4b9acb14c0ae62c9166b6a2f3d08007f6) | Game Boy Advance | `Arcade/Roms/GBA` | No-Intro o GoodTools, zippate o no |
| Beetle NeoPop | commit [a50d5ac](https://github.com/libretro/beetle-ngp-libretro/tree/a50d5ac288a81f2104ddf43195a4efdd15c72227) | Neo Geo Pocket, Neo Geo Pocket Color | `Arcade/Roms/NGP` | No-Intro o GoodTools, zippate o no |
| PCSX ReARMed | commit [7b0e8f8](https://github.com/libretro/pcsx_rearmed/tree/7b0e8f8fadfbce3d170d195b9d9eecaabfa08c8e) | PlayStation | `Arcade/Roms/PS` | `.chd` (consigliato), `.cue` con i `.bin`, `.pbp`; `.m3u` per più dischi |
| Giochi Linux | - | Giochi nativi per ARM a 64 bit | `Arcade/Linux` | Vedi [Giochi Linux](Giochi-Linux) |

I BIOS vanno in `Arcade/Bios`, per esempio `neogeo.zip` per i giochi Neo Geo. Il GBA funziona senza BIOS; se c'è `gba_bios.bin`, si usa. **ROM e BIOS non sono inclusi.**

Nella schermata Piattaforme le console previste più avanti compaiono in grigio, con «In arrivo»: il Dreamcast.

Gli emulatori originali TrimUI e RetroArch non sono inclusi.

## Guide

- [Installazione](Installazione): Scrivere l'immagine sulla microSD e fare la prima accensione.
- [Caricare i giochi](Caricare-i-giochi): Dove mettere ROM, BIOS, immagini e musica, per arcade e console.
- [Comandi](Comandi): I tasti nel launcher, nei giochi e nei menu.
- [Impostazioni](Impostazioni): Cosa fa ogni voce, categoria per categoria.
- [Wi-Fi e aggiornamenti](Wi-Fi-e-aggiornamenti): Collegare la console, trasferire file e aggiornare il sistema.
- [Giochi Linux](Giochi-Linux): Aggiungere giochi nativi con launch.sh e game.json.
- [Problemi frequenti](Problemi-frequenti): Schermo nero, giochi che non partono, rallentamenti.

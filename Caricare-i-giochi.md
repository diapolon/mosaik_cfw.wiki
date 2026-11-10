Con la console spenta, collega la microSD al computer. Tutto si trova nella cartella `Arcade` dell'unità `MOSAIK` (`ARCADE` sulle schede installate prima della 0.9.6).

> **ROM e BIOS non sono inclusi.** Usa solo copie di giochi di cui hai diritto.

## Le cartelle

| Cartella | Cosa contiene |
|---|---|
| `Roms/FBNEO` | ROM per FinalBurn Neo, anche in sottocartelle (`neogeo/`, `cps2/`…) |
| `Roms/MAME2003P` | ROM per MAME 2003-Plus |
| `Roms/NES`, `Roms/SNES`, `Roms/MD` | Giochi NES, Super Nintendo e Mega Drive ¹ |
| `Roms/GB`, `Roms/GBC`, `Roms/GBA` | Giochi Game Boy, Game Boy Color e Game Boy Advance ¹ |
| `Bios` | `neogeo.zip` e gli altri BIOS |
| `Linux` | [Giochi Linux](Giochi-Linux), uno per cartella |
| `Media` | Immagini dei giochi |
| `Music` | Musica di sottofondo (MP3, OGG, FLAC, WAV) |
| `Saves` | Salvataggi, una cartella per emulatore |

¹ I giochi per console per ora sono nel canale Sviluppo e arrivano a tutti con la prossima versione. Le loro cartelle si creano al primo avvio dopo l'aggiornamento.

La cartella `Arcade` è uguale per i due modelli: ROM e salvataggi si possono spostare da una scheda all'altra.

## Quale versione delle ROM

**Arcade:** ogni emulatore vuole la sua raccolta, e le ROM vanno tenute compresse in `.zip`, senza cambiare il nome del file.

| Emulatore | Raccolta di ROM |
|---|---|
| FinalBurn Neo | Raccolta FBNeo attuale |
| MAME 2003-Plus | Raccolta 0.78-plus |

**Console:** copie No-Intro o GoodTools, come file semplici (`.nes`, `.sfc`, `.md`, `.gb`, `.gbc`, `.gba`…) o zippate, un gioco per zip. Le note GoodTools come `[!]` non compaiono nel titolo.

## Salvataggi a batteria

I giochi per console che salvano sulla cartuccia (Zelda, Pokémon, Phantasy Star…) tengono il salvataggio in `Saves/<emulatore>/`, in un file `.srm` scritto quando cambia e ogni volta che esci dal gioco, sospendi o spegni. L'orologio di Pokémon Oro, Argento e Cristallo va in un file `.rtc` accanto. **Reimposta il gioco** li cancella solo insieme agli stati salvati, dopo averlo chiesto.

## Controllare le ROM

Un gioco non parte? In **Impostazioni → Strumenti → Verifica ROM** la console controlla che ogni zip arcade contenga i file giusti per il suo emulatore. La scheda del gioco (tasto **X**) mostra poi il risultato, compreso un eventuale BIOS mancante.

## Copertine e informazioni

Con il Wi-Fi collegato, **Impostazioni → Strumenti → Scarica immagini** prende schermate, titoli, marquee, genere e storia dei giochi da ArcadeDB e dalle miniature libretro. I giochi per console prendono le immagini dalle miniature libretro della loro console.

Puoi anche copiare le immagini dal computer: `Media/snap/`, `Media/title/` o `Media/marquee/`, in PNG, con lo stesso nome della ROM (`nomerom.png`).

Se cancelli dei giochi, **Pulisci immagini** elimina le immagini che non servono più.

## Trovare e ordinare i giochi

![La finestra dei filtri della libreria](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/filters.png)

- In libreria, **Select** apre ricerca, genere, collezione e ordinamento.
- **Y** aggiunge un gioco ai preferiti.
- Nella scheda del gioco, **X** apre le collezioni e il cambio di genere.
- **Impostazioni → Giochi → Generi dei giochi** rinomina o accorpa i generi.
- **Giochi doppi** decide cosa mostrare se un gioco arcade è sia in FinalBurn Neo sia in MAME.
- **Piattaforme** (il primo pulsante della schermata iniziale) mostra ogni emulatore con un disegno: A apre la sua libreria.

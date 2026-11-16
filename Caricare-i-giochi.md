Con la console spenta, collega la microSD al computer. Tutto si trova nella cartella `Arcade` dell'unità `MOSAIK` (`ARCADE` sulle schede installate prima della 0.9.6).

> **ROM e BIOS non sono inclusi.** Usa solo copie di giochi di cui hai diritto.

Puoi copiare i file anche senza togliere la scheda: vedi [Trasferire file via Wi-Fi](Wi-Fi-e-aggiornamenti#trasferire-file-via-wi-fi).

## Le cartelle

| Cartella | Cosa contiene |
|---|---|
| `Roms/FBNEO` | ROM per FinalBurn Neo, anche in sottocartelle (`neogeo/`, `cps2/`…) |
| `Roms/MAME2003P` | ROM per MAME 2003-Plus |
| `Roms/MAME2010` | ROM per MAME 2010, con `neogeo.zip` nella stessa cartella per i giochi Neo Geo |
| `Roms/NES`, `Roms/SNES`, `Roms/MD` | Giochi NES, Super Nintendo e Mega Drive |
| `Roms/SMS`, `Roms/GG`, `Roms/PCE` | Giochi Master System, Game Gear e PC Engine (HuCard) |
| `Roms/SG1000` | Giochi SG-1000 e SC-3000 (`.sg`, `.sc`), dalla 0.9.56 con Genesis Plus GX |
| `Roms/GB`, `Roms/GBC`, `Roms/GBA`, `Roms/NGP` | Giochi Game Boy, Game Boy Color, Game Boy Advance e Neo Geo Pocket |
| `Roms/PS` | Giochi PlayStation |
| `Roms/DC` | Giochi Dreamcast |
| `Bios` | `neogeo.zip` e gli altri BIOS (`gba_bios.bin` per il GBA è facoltativo; `dc/dc_boot.bin` per il Dreamcast) |
| `Linux` | [Giochi Linux](Giochi-Linux), uno per cartella |
| `Apps` | [App](Giochi-Linux#app): programmi che non sono giochi, uno per cartella |
| `Media` | Immagini dei giochi |
| `Music` | Musica per l'app Lettore musicale (MP3, OGG, FLAC, WAV); `Music/Menu` è la musica di sottofondo del menu |
| `Video` | Video per l'app Video (MP4, MKV, WebM, AVI, MOV), dalla 0.9.62 |
| `Saves` | Salvataggi, una cartella per console (`Saves/gb`, `Saves/snes`…) |

Ogni cartella dei giochi funziona quando il suo emulatore è installato dallo [Store](Lo-Store); se la cartella manca la crea la console.

La cartella `Arcade` è uguale per i due modelli: ROM e salvataggi si possono spostare da una scheda all'altra.

## Quale versione delle ROM

**Arcade:** ogni emulatore vuole la sua raccolta, e le ROM vanno tenute compresse in `.zip`, senza cambiare il nome del file.

| Emulatore | Raccolta di ROM |
|---|---|
| FinalBurn Neo | Raccolta FBNeo attuale |
| MAME 2003-Plus | Raccolta 0.78-plus |
| MAME 2010 | Raccolta 0.139 |

**Console:** copie No-Intro o GoodTools, come file semplici (`.nes`, `.sfc`, `.md`, `.sms`, `.gg`, `.pce`, `.gb`, `.gbc`, `.gba`, `.ngp`, `.ngc`…) o zippate, un gioco per zip: se uno zip contiene più ROM parte solo la prima, e lo scaricamento delle immagini non ne cerca i dati per non attribuirgli quelli di un altro gioco. Le note GoodTools come `[!]` non compaiono nel titolo.

**PlayStation:** dischi in `.chd` (consigliato: un file per disco, più piccolo), `.cue` con i suoi `.bin`, oppure `.pbp`. Per un gioco su più dischi, scrivi nella stessa cartella un file `.m3u` con il nome di ogni disco su una riga: in elenco compare solo il `.m3u`, e **Disco** nel menu di gioco cambia disco. Un BIOS PlayStation (`scph5501.bin`, `scph1001.bin`…) in `Bios` è facoltativo: senza, l'emulatore usa il suo, che fa partire la maggior parte dei giochi. I giochi ricevono un DualShock, così quelli che usano le levette analogiche le leggono.

**Dreamcast:** dischi in `.chd` (consigliato), `.gdi` con i file delle tracce, `.cdi`, oppure un `.m3u` per più dischi; il BIOS `dc_boot.bin` va in `Bios/dc`. Sulla Brick Pro il Dreamcast gira con Deadcast, che ha un menu suo: si apre con **Menu**, ed è da lì che si esce sempre dal gioco, così i salvataggi della memory card vengono scritti. Impostazioni, memory card e stati salvati stanno in `Saves/dc`. Una pressione breve dell'accensione sospende, tenerlo premuto spegne. Sulla Smart Pro, dalla 0.9.67, lo Store propone invece Flycast (sperimentale): stessi giochi e cartella `Roms/DC`, anche `.cue`; BIOS in `Bios/dc` o `Bios` (senza `dc_boot.bin` usa il suo); **Menu** apre il menu di Flycast, da cui si esce; impostazioni e memory card in `Saves/dc/flycast`.

## Salvataggi a batteria

I giochi per console che salvano sulla cartuccia (Zelda, Pokémon, Phantasy Star…) tengono il salvataggio in `Saves/<console>/` (per esempio `Saves/gb`, `Saves/md`), in un file `.srm` scritto ogni 10 secondi quando cambia e ogni volta che esci dal gioco, sospendi o spegni; anche i giochi Neo Geo Pocket. L'orologio di Pokémon Oro, Argento e Cristallo va in un file `.rtc` accanto. Due giochi con lo stesso nome per la stessa console (in sottocartelle diverse, o uno zippato accanto all'altro) hanno salvataggi separati: in elenco il secondo si vede come `nome [sottocartella]` o `nome [zip]`. **Reimposta il gioco** li cancella solo insieme agli stati salvati, dopo averlo chiesto.

## Controllare le ROM

Un gioco non parte? In **Impostazioni → ROM e immagini → Verifica ROM** la console controlla che ogni zip arcade contenga i file giusti per il suo emulatore. **Rapida** controlla l'elenco dei file di ogni zip; **Completa** legge anche tutti i dati e trova i file rovinati, anche per i giochi delle console: un gioco rovinato mostra **Rovinata** con il file da copiare di nuovo. La scheda del gioco (tasto **X**) mostra poi il risultato, compreso un eventuale BIOS mancante.

## Copertine e informazioni

Dalla 0.9.48 serve l'app **Scarica immagini** dello Store (Store → App): finché non è installata, la console lo dice.

Con il Wi-Fi collegato, **Impostazioni → ROM e immagini → Scarica immagini** prende immagini e informazioni dei tuoi giochi:

- **Arcade:** schermate, titoli, marquee, genere e storia dei giochi da ArcadeDB e dalle miniature libretro.
- **Console:** il gioco si riconosce dalla ROM stessa, anche se il file ha un altro nome: titolo, anno, editore, genere e numero di giocatori dal database libretro, più scatola, schermata e titolo dalle miniature libretro. La scatola fa da copertina; per vedere la schermata, spegni **Impostazioni → Aspetto → Scatola come copertina**.

Dalla 0.9.38 scegli tu gli emulatori: la finestra li elenca con il numero dei loro giochi, spunta quelli che vuoi e premi **Scarica** (la console ricorda la scelta). Nella pagina **Piattaforme**, **X** scarica le immagini solo di quell'emulatore. Con migliaia di ROM si risparmia molto tempo. Uno scaricamento interrotto riprende da dove era: le immagini già sulla scheda e quelle già segnate come non trovate si saltano.

Puoi anche copiare le immagini dal computer: `Media/snap/`, `Media/title/`, `Media/marquee/` o `Media/box/`, in PNG, con lo stesso nome della ROM (`nomerom.png`).

Se cancelli dei giochi, **Pulisci immagini** elimina le immagini che non servono più.

## Trovare e ordinare i giochi

![La finestra dei filtri della libreria](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/filters.png)

- In libreria, **Select** apre ricerca, genere, collezione e ordinamento.
- La prima voce di ogni lista di giochi è **Gioco a caso** (dalla 0.9.64): **A** sceglie uno dei giochi mostrati.
- **Y** aggiunge un gioco ai preferiti.
- Nella scheda del gioco, **X** apre le collezioni e il cambio di genere.
- Dalla 0.9.55 ci sono anche quattro collezioni che si riempiono da sole, accanto alle tue: **Da finire** (giochi con un salvataggio automatico giocati negli ultimi 30 giorni), **Partite brevi** (di solito meno di 10 minuti a partita), **Due giocatori** (dai dati di Scarica immagini) e **Mai giocati**. Compaiono solo se hanno qualche gioco.
- **Impostazioni → Giochi → Generi dei giochi** rinomina o accorpa i generi.
- **Giochi doppi** decide cosa mostrare se un gioco arcade è sia in FinalBurn Neo sia in MAME.
- **Piattaforme** (il primo pulsante della schermata iniziale) mostra ogni emulatore con un disegno: A apre la sua libreria.

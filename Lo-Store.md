Dalla versione 0.9.20 gli emulatori non fanno parte del sistema: installi solo quelli che usi, dallo **Store**. Il sistema resta piccolo e ogni emulatore si aggiorna per conto suo.

## Aprire lo Store

- Nella home scegli il pulsante **Store** (la borsa). Fino alla 0.9.48 c'era anche in **Impostazioni → Scheda e dati**.
- Su una scheda nuova, ancora senza emulatori, la console propone di aprirlo dopo che hai collegato il Wi-Fi.

Lo Store si apre sulle sue cartelle: prima gli emulatori (**Arcade**, **Console**, **Computer**), poi **Giochi Linux**, **App** e le aggiunte al sistema (**Temi**, **Cornici**, **Filtri**); quest'ordine è dalla 0.9.67. **Computer** c'è dalla 0.9.37 (prima ScummVM sta in Console), **Cornici** dalla 0.9.37, **Filtri** dalla 0.9.51. La cartella **Giochi Linux** ha i primi giochi dalla 0.9.58: vedi [Giochi Linux](Giochi-Linux#dallo-store). Console e computer sono in ordine di marca e poi di anno (dal catalogo della 0.9.58). Una cartella segnata *Presto* non ha ancora pacchetti: arriveranno con i prossimi aggiornamenti (dalla 0.9.40 c'è l'app **Esplora file**; altre app sono in prova sul canale Sviluppo). Una freccia con un numero su una cartella dice quanti dei suoi pacchetti hanno un aggiornamento.

![Le cartelle dello Store](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/store-folders.png)

Dentro una cartella ogni emulatore ha l'immagine della sua console:

| Aspetto | Significa |
|---|---|
| A colori | Installato e aggiornato |
| A colori, con la **freccia** azzurra | C'è una versione più nuova |
| In grigio | Non installato |
| In grigio, con la **scatola** grigia | Archiviato: l'emulatore non c'è più, i suoi giochi e salvataggi sono ancora sulla scheda |
| **Beuta** arancione | Sperimentale: non ancora provato sulle console |
| **Punto esclamativo** rosso | Serve un sistema più nuovo |

Fino alla 0.9.66 gli stessi stati erano scritti come etichette (**Aggiornamento**, **Archiviato**, **Sperimentale**).

![Le console nello Store: installate a colori, le altre in grigio](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/store.png)

Dalla 0.9.45 lo Store è lo stesso sui canali Stabile e Sviluppo del sistema, e i pacchetti nuovi arrivano senza aggiornare il sistema. Un pacchetto con la beuta arancione (l'etichetta **Sperimentale** fino alla 0.9.66) si installa, ma non è ancora provato sulle console (oggi quasi tutti; provati sulle console: FinalBurn Neo, MAME 2003-Plus, Snes9x, Genesis Plus GX, Mupen64Plus e, sulla Brick Pro, Deadcast); la sua scheda lo dice sopra il pulsante Installa. Un pacchetto senza la beuta è provato sulle console dove lo Store lo mostra (fino alla 0.9.76 la sua scheda diceva anche **Provato su** con il modello). Un pacchetto che chiede un sistema più nuovo risponde **Aggiorna prima il sistema**. Un pacchetto che funziona solo su un modello non compare proprio sull'altro (dalla 0.9.67): oggi Deadcast, l'emulatore del Dreamcast, si vede solo sulla Brick Pro, e Flycast solo sulla Smart Pro.

## Installare, aggiornare, eliminare

Premi **A** su un emulatore per la sua pagina (a schermo intero dalla 0.9.67): le console che fa giocare, versione, versione installata, misura da scaricare e spazio sulla scheda, stato e modelli su cui è provato. Alcuni pacchetti, come i temi, hanno delle immagini: **L/R** le mostrano.

![La pagina di un pacchetto nello Store](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/store-page.png)

I pulsanti dipendono dallo stato:

- **Installa** / **Aggiorna**: scarica il pacchetto e lo installa. **B** ferma lo scaricamento.
- **Elimina** (dalla 0.9.68): scegli cosa togliere, con lo spazio che occupa ogni cosa: l'**Emulatore**, **Salvataggi e dati** (salvataggi, stati salvati e impostazioni dei singoli giochi) e **ROM e immagini**. All'inizio è spuntato solo l'emulatore. Senza l'emulatore ma con giochi o salvataggi rimasti il pacchetto è **archiviato**: **Scarica di nuovo** lo riporta con tutto com'era. I BIOS non vengono mai cancellati.
- Fino alla 0.9.67 i pulsanti sono due: **Archivia** (solo l'emulatore) ed **Elimina** (l'emulatore con giochi, salvataggi e immagini).

Qualunque cosa scegli, **Elimina** chiede poi un'ultima conferma: tieni premuto **A** su Elimina per 3 secondi (fino alla 0.9.67 la console mostra prima cosa si toglie e cosa resta, e solo Elimina chiede di tenere premuto A). Giochi e salvataggi eliminati non si possono recuperare: nel dubbio [fai prima un backup](Wi-Fi-e-aggiornamenti#backup-e-ripristino).

## App e temi

Dalla 0.9.40 la cartella App ha **Esplora file**: sfoglia la scheda sulla console e copia, sposta, rinomina ed elimina file e cartelle, crea cartelle ed estrae i file `.zip` (**A** apre, **X** segna più elementi, **Y** apre le azioni, **B** torna indietro). Scrive solo in `Roms`, `Bios`, `Saves`, `Media`, `Music`, `Video`, `Linux`, `Apps`, `Bezels` e `Themes`. Dopo averla installata si apre dal pulsante **App** della schermata iniziale.

Dalla 0.9.48 la cartella App ha anche **Scarica immagini**: è il programma dietro **Impostazioni → ROM e immagini → Scarica immagini** e la **X** su una piattaforma, ora nello Store per poterlo migliorare senza un sistema nuovo. Si installa una volta dopo l'aggiornamento alla 0.9.48; non compare fra le App della schermata principale, lo avvia la console da sola.

Dalla 0.9.53 la cartella App ha anche **Spazio della SD** (Sperimentale): mostra quanto della scheda usa Mosaik e la allarga a tutta la scheda quando serve. Vedi [Problemi frequenti](Problemi-frequenti#solo-2-gb-di-spazio-su-una-scheda-grande).

Dalla 0.9.57 la cartella App ha anche **Diagnostica** (Sperimentale): una pagina con lo stato della console (sistema, scheda, batteria, processore e memoria, Wi-Fi, controller). **A** prova la velocità del Wi-Fi, **X** salva un rapporto in `Arcade/Logs/diagnostica-<data>.txt` con le ultime righe dei log, da allegare a una segnalazione: i nomi delle reti e gli indirizzi IP e MAC sono tolti. Le app si sospendono e si spengono da sole se lasciate ferme, come il menu (dalla 0.9.57, con le app aggiornate).

Dalla 0.9.67 la cartella App ha anche **Scarica file** (Sperimentale): scarica file dagli indirizzi web che scrivi in `Apps/urlget/links.txt`, uno per riga (copia il file con **Trasferisci file**, via Wi-Fi). Un indirizzo può essere un file, oppure un item di archive.org: allora l'app ne elenca i file, li scegli (anche per tipo) e scegli dove vanno, una cartella di `Roms` o `Bios`. Solo indirizzi HTTPS, e ogni file è controllato con la sua misura e la sua impronta prima di prendere il suo nome. L'app non ha indirizzi suoi: scarica solo ciò che hai il diritto di avere.

Dalla 0.9.62 la cartella App ha anche **Video** (Sperimentale): riproduce i file MP4, MKV, WebM, AVI e MOV della cartella `Video` (copiali con **Trasferisci file**, via Wi-Fi) e riprende ogni video da dove l'avevi lasciato. **A** mette in pausa, **Sinistra/Destra** saltano di 10 secondi, **B** torna all'elenco. Dalla 1.7 **L/R** passano al video prima e dopo (che riprende dal punto ricordato) e **L2/R2** saltano di un minuto; prima L/R saltavano di un minuto. Dalla 1.7 il Video e dalla 1.12 il Lettore musicale hanno la guida dei tasti (**Select** nella schermata App, con il sistema 0.9.109 o più nuovo). Il 720p va fluido; il 1080p funziona in H.264.

Ogni app e gioco Linux dice di quale versione di Mosaik ha bisogno: se la tua è più vecchia lo Store mostra **Aggiorna prima il sistema**, e l'app lo dice se la avvii lo stesso. **Spazio della SD** funziona su ogni versione.

App e temi sono pacchetti come gli emulatori, con due differenze: non hanno giochi né salvataggi, quindi **Elimina** non ha niente da scegliere e chiede una sola conferma. L'immagine di un tema è disegnata nei colori delle sue varianti; una volta installato lo scegli in **Impostazioni → Aspetto → Tema**. Se elimini il tema che stai usando, la console torna a Tessera. App e temi propongono l'aggiornamento solo quando cambia il loro numero di versione.

![I temi nello Store](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/store-themes.png)

Puoi anche creare un tema tuo: vedi [Temi](Temi).

## Cornici

La cartella **Cornici** (dalla 0.9.37) ha serie di cornici disegnate intorno al gioco: **Portatili**, **Televisore** e **Sala giochi**. Come i temi si tolgono con una sola conferma e si aggiornano solo quando cambia la loro versione. Una volta installate, accendile in **Impostazioni → Giochi → Cornici dei giochi**, o per un solo gioco dal menu di gioco. Aggiungono solo file che si chiamano `_mosaik` in `Arcade/Bezels/<console>`, quindi le tue cornici restano come sono e vengono prima di quelle dello Store: vedi [Giocare](Giocare#cornici).

La cartella **Filtri** (dalla 0.9.51) ha il pacchetto **Shader**: **Pixel nitidi**, **CRT curvo** e **CRT con bagliore**, i filtri che usano la grafica della console. Nel sistema restano Nitido, Morbido, Scanline, Griglia LCD e CRT. Su una scheda aggiornata da una versione precedente gli shader ci sono già, e lo Store mostra il pacchetto da aggiornare. Togliendo il pacchetto mentre si usa uno dei suoi filtri, il filtro torna Nitido.

![La cartella Cornici](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/store-bezels.png)

Con un sistema più vecchio della 0.9.37 le serie compaiono tra le console e nei giochi non si usano: aggiorna prima il sistema.

## Gli emulatori

| Cartella | Emulatore | Console |
|---|---|---|
| Arcade | FinalBurn Neo | Neo Geo, CPS1, CPS2 e molti altri |
| Arcade | MAME 2003-Plus | Arcade (raccolta 0.78-plus) |
| Arcade | MAME 2010 | Arcade (raccolta 0.139), per i giochi che gli altri due non fanno partire; più pesante |
| Console | FCEUmm | NES |
| Console | Snes9x | Super Nintendo |
| Console | Genesis Plus GX | Mega Drive, Master System, Game Gear |
| Console | Beetle PCE Fast | PC Engine |
| Console | Gambatte | Game Boy, Game Boy Color |
| Console | mGBA | Game Boy Advance |
| Console | Beetle NeoPop | Neo Geo Pocket |
| Console | PCSX ReARMed | PlayStation |
| Console | Deadcast | Dreamcast, solo Brick Pro (sulla Smart Pro lo schermo resta nero; dalla 0.9.67 lo Store lì non lo mostra) |
| Console | Flycast | Dreamcast sulla Smart Pro, **sperimentale**, richiede il sistema 0.9.67: stessi giochi, BIOS e cartella `Roms/DC` di Deadcast; **Menu** apre il menu di Flycast, da cui si esce dal gioco; tenendo premuto Menu si apre il menu di Mosaik con la pagina **Comandi**. Impostazioni e memory card stanno in `Saves/dc/flycast` |
| Console | Genesis Plus GX | anche Sega CD / Mega-CD (BIOS `bios_CD_U.bin`, `bios_CD_E.bin` o `bios_CD_J.bin`) |
| Console | Beetle PCE Fast | anche PC Engine CD (BIOS `syscard3.pce`) |
| Console | Stella 2014 | Atari 2600 |
| Console | ProSystem | Atari 7800 |
| Console | Gearcoleco | ColecoVision (BIOS `colecovision.rom`) |
| Console | FreeIntv | Intellivision (BIOS `exec.bin` e `grom.bin`) |
| Console | Handy | Atari Lynx (BIOS `lynxboot.img`) |
| Console | Beetle WonderSwan | WonderSwan, WonderSwan Color |
| Console | PokeMini | Pokémon mini |
| Console | Beetle VB | Virtual Boy |
| Console | PPSSPP | PlayStation Portable (dalla 0.9.37) |
| Console | Mupen64Plus | Nintendo 64 (dalla 0.9.44), provato su Smart Pro e Brick Pro, non più sperimentale dalla 0.9.75. `.z64`, `.n64`, `.v64` in `Roms/N64`; tieni premuto Menu per il menu di Mosaik con salva e carica stato (sistema 0.9.75) e la pagina **Comandi** (0.9.76), ed esci da lì, così i salvataggi vengono scritti. Vedi [Comandi](Comandi#nei-giochi-nintendo-64) |
| Computer | ScummVM | Avventure punta e clicca: ogni gioco nella sua cartella in `Roms/SCUMMVM` |
| Computer | Fuse | ZX Spectrum, **sperimentale**: `.tzx`, `.tap`, `.z80`, `.sna` e altri in `Roms/ZX`; Select apre la tastiera dell'emulatore |
| Computer | blueMSX | MSX e MSX2, **sperimentale**: cartucce (`.rom`, `.mx1`, `.mx2`) in `Roms/MSX`, con C-BIOS, libero, già incluso. Per dischi e cassette servono i BIOS originali: dal prossimo aggiornamento del sistema, copia le cartelle `Machines` e `Databases` di blueMSX in `Bios/bluemsx` |
| Computer | VICE | Commodore 64, **sperimentale**: `.d64`, `.t64`, `.tap`, `.prg`, `.crt` in `Roms/C64`; Select apre la tastiera dell'emulatore |
| Computer | DOSBox Pure | DOS, **sperimentale**, richiede il sistema 0.9.47: giochi in `Roms/DOS`, meglio come `.zip` della cartella del gioco. Select apre la sua tastiera a schermo e il suo menu, R2 è Esc |
| Computer | PUAE | Amiga, **sperimentale**: `.adf`, `.hdf`, `.lha`, `.ipf`, `.m3u` in `Roms/AMIGA`, Kickstart in `Bios` (per esempio `kick34005.A500`). Senza Kickstart lo schermo resta grigio; da Menu → Opzioni del gioco si può scegliere AROS, il Kickstart libero. Select apre la sua tastiera, le levette muovono il mouse |

Dove mettere i giochi di ciascuno: [Caricare i giochi](Caricare-i-giochi).

## Senza Wi-Fi

Ogni emulatore è anche un file nell'[ultima versione](https://github.com/diapolon/mosaik_cfw/releases/latest): `store-<emulatore>-<versione>.zip` (per esempio `store-snes9x-….zip`). Copia quelli che vuoi nella cartella principale della scheda, oppure in `Arcade`, insieme a `store.json` e `store.sig` della stessa release: dimostrano che i pacchetti sono originali (a una console che ha già aperto lo Store col Wi-Fi non servono). Al prossimo avvio la console propone di installarli, una volta per ogni file; un pacchetto che non può verificare viene rifiutato con *Pacchetto non verificato*.

## Sicurezza

L'elenco degli emulatori è firmato con la stessa chiave degli aggiornamenti del sistema, e ogni pacchetto è controllato con la sua impronta prima di scrivere qualcosa. I file si scrivono accanto ai vecchi e li sostituiscono solo quando sono arrivati tutti, e i vecchi restano fino alla fine: se la corrente manca a metà, al riavvio la console rimette la versione di prima. Un emulatore che sulla console non si carica non viene installato: resta la versione di prima, con un messaggio.

## Aggiornando da una versione precedente

Le schede aggiornate dalla 0.9.19 o prima tengono tutti i loro emulatori. Lo Store li mostra con **Aggiornamento**: aggiornarli è facoltativo, e porta ciascuno alla versione dello Store.

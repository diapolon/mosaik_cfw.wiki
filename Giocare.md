Come gestire un gioco dalla sua scheda e dal menu che si apre mentre giochi: salvataggi, prestazioni, proporzioni, filtri, cornici, comandi.

## La scheda del gioco

Dalla 0.9.64 la prima voce di ogni lista di giochi è **Gioco a caso** (un dado): **A** sceglie uno dei giochi mostrati e ne apre la scheda.

Nella libreria premi **X** su un gioco per aprirne la scheda: immagine, piattaforma, tempo di gioco e ultima partita. Da qui **A** avvia il gioco, **Y** lo aggiunge ai preferiti o lo toglie, **X** apre le opzioni del gioco.

![Scheda del gioco](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/game-page.png)

### Opzioni del gioco

![Opzioni del gioco](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/game-options.png)

| Voce | Cosa fa |
|---|---|
| Collezioni | Una casella per ogni collezione: A aggiunge o toglie il gioco. Il numero dice quanti giochi contiene. |
| Nuova collezione… | Crea una collezione e ci mette il gioco. Rinomini o elimini le collezioni in **Impostazioni → Giochi → Collezioni**. |
| Nascondi questo gioco | Lo toglie dagli elenchi, per esempio un BIOS o un doppione. Lo ritrovi in **Select → Collezione → Nascosti**, dove la stessa voce diventa **Mostra di nuovo questo gioco**. |
| Genere | Cambia il genere di questo solo gioco, o ne crea uno nuovo. Per rinominare o unire i generi: **Impostazioni → Giochi → Generi dei giochi**. |
| Diagnosi del gioco | Controlla che emulatore, file del gioco e BIOS ci siano e corrispondano, e dice cosa copiare e dove. |
| Reimposta il gioco | Cancella impostazioni, opzioni (DIP switch) e record di questo gioco. Una seconda domanda chiede se cancellare anche gli stati e i salvataggi a batteria. La ROM resta sempre. |
| Avvia all'accensione | Dalla 0.9.64: il gioco parte da solo all'accensione, da capo (prima viene un'eventuale partita da riprendere); uscendo si torna al menu. Un gioco solo; si toglie qui o in **Impostazioni → Giochi → Avvio diretto**. |

## Il menu di gioco

Durante un gioco arcade o di una console premi **Menu**. Il gioco va in pausa; **B** ci torna. Quello che cambi qui vale **solo per questo gioco**, o per tutti i giochi della console con **Cambia per**; i valori generali sono in [Impostazioni](Impostazioni) (sezione Giochi).

![Menu di gioco](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/ingame-menu.png)

| Voce | Cosa fa |
|---|---|
| Riprendi | Torna al gioco |
| Cambia gioco | Le ultime partite in fila, con l'immagine del punto in cui le hai lasciate (dalla 0.9.52): ne scegli una e il gioco in corso va nel salvataggio automatico, l'altro riparte dal suo. I giochi senza salvataggio automatico, i giochi Linux, Dreamcast, N64 e PSP partono da capo. Anche con **Select** nella schermata principale |
| Salva stato / Carica stato | Salva o carica lo slot in uso (lo slot 1, se non ne hai scelto un altro in Salvataggi) |
| Salvataggi | La pagina con tutti gli slot, più sotto |
| Disco | Cambia disco nei giochi su più dischi (caricati con un file `.m3u`) |
| Cambia per | Dalla 0.9.62: **Questo gioco** o **Tutti i giochi <console>**. Le righe qui sotto (e Regolazioni del filtro, Opzioni del gioco, Comandi) cambiano allora solo questo gioco, oppure tutti i giochi della console che non hanno una scelta propria. Accanto a un valore, *gioco* o *console* dice da dove viene; senza scritta viene dalle Impostazioni. Torna su **Questo gioco** ogni volta che apri un gioco |
| Proporzioni | **Originale** tiene le proporzioni del gioco; **Pixel interi** dà a ogni pixel la stessa misura, per l'immagine più nitida, con bordi neri; **Schermo intero** allarga il gioco a tutto lo schermo |
| Filtro video | Nitido, Morbido, Scanline, Griglia LCD, CRT; con il pacchetto Shader dello Store (Store → Filtri) anche Pixel nitidi, CRT curvo, CRT con bagliore |
| Cornice | Un'immagine intorno al gioco, più sotto |
| Rotazione schermo | Normale, oppure 90° a sinistra o a destra per giocare i giochi arcade verticali con la console girata (TATE) |
| Profilo prestazioni | Quanto va veloce il processore, più sotto |
| Regolazioni del filtro | Le parti regolabili di un filtro shader (per esempio la curvatura del CRT curvo): sinistra/destra cambiano il valore, A torna al predefinito. In grigio se il filtro non ne ha |
| Opzioni del gioco | Le opzioni dell'emulatore per questo gioco. Nei giochi arcade anche i DIP switch (difficoltà, vite, lingua) e il menu di servizio. Alcune valgono dopo **Ricomincia** |
| Comandi | Quale tasto della console usa ogni comando del gioco |
| Scorciatoie | L'elenco delle combinazioni con Menu |
| Come gli altri giochi / Come le Impostazioni | Con **Cambia per: Questo gioco** toglie le scelte di questo gioco, che torna a seguire la console; con **Tutti i giochi <console>** toglie le scelte della console, i cui giochi tornano alle Impostazioni (le scelte dei singoli giochi restano). Rotazione, salvataggi e stati restano |
| Ricomincia | Fa ripartire il gioco dall'inizio; quello che non hai salvato si perde |
| Esci al menu | Torna alla libreria |

Dalla 0.9.63 formato, filtro, cornice e processore per tutti i giochi di una console si scelgono anche senza avviarne uno: in **Piattaforme**, premi **Y** (**Opzioni**) sulla console. Sono le stesse scelte di **Cambia per: Tutti i giochi <console>**; comandi e opzioni del gioco restano nel menu del gioco.

![Altre voci](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/ingame-settings.png)

## Salvataggi

Ci sono due tipi di salvataggio, indipendenti fra loro.

**Salvataggi a batteria.** I giochi che salvano da soli (Zelda, Pokémon, giochi di ruolo) scrivono la loro memoria come sulla cartuccia vera. Mosaik la tiene in `Arcade/Saves/<console>/<gioco>.srm`, più `.rtc` per l'orologio della cartuccia (Pokémon Oro, Argento, Cristallo). Si scrive appena cambia e ogni volta che esci, anche con la batteria scarica. Non devi fare niente: salva nel gioco come al solito.

**Stati salvati.** Una fotografia di tutto il gioco in quell'istante, che funziona in qualsiasi gioco. Apri **Menu → Salvataggi**:

![Salvataggi](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/ingame-saves.png)

- **Slot 1, 2, 3**: i tuoi. Scegline uno con la croce, **X** salva, **A** carica. Ogni slot mostra un'immagine e quando è stato salvato; lo slot *In uso* è quello di Salva stato, Carica stato e delle scorciatoie.
- **Automatico**: lo scrive la console quando si spegne o va in sospensione durante un gioco e, se **Impostazioni → Giochi → Salva uscendo dal gioco** è acceso, quando esci al menu. La schermata iniziale propone allora **Riprendi**, e con **Riprendi l'ultimo gioco all'accensione** la console riparte proprio da lì.
- **Copia precedente**: il salvataggio automatico prima dell'ultimo. Se l'ultimo è capitato in un brutto momento, torna a questo.
- Quando carichi uno slot, la partita in corso finisce prima nel salvataggio automatico: niente si perde per sbaglio.

Gli stati sono in `Arcade/Saves/<console>/` accanto ai salvataggi a batteria (`<gioco>.state`, `.2.state`, `.3.state`, `.auto.state`), con un'anteprima `.png`. Dopo un aggiornamento dell'emulatore dallo Store uno stato potrebbe non caricarsi: nei giochi lunghi salva anche dentro il gioco. **Impostazioni → Scheda e dati → Trasferisci file** fa il backup di tutta la cartella `Saves` in un colpo (vedi [Wi-Fi e aggiornamenti](Wi-Fi-e-aggiornamenti#trasferire-file-via-wi-fi)).

## Profilo prestazioni (CPU)

| Profilo | Quando usarlo |
|---|---|
| Automatico | Usa il profilo generale delle Impostazioni, o quello che alcuni giochi pesanti hanno di loro (lo dice un breve messaggio all'avvio) |
| Minimo, Risparmio | Batteria più lunga per i giochi leggeri (NES, Game Boy, arcade più vecchi) |
| Bilanciato | La via di mezzo |
| Prestazioni | Giochi pesanti: CPS3, PlayStation, Dreamcast, PSP. Consuma di più e scalda di più |

Se un gioco rallenta o l'audio gracchia, prova **Prestazioni**. Sulla Brick Pro l'interruttore **FN** forza Prestazioni finché è acceso, qualunque sia il profilo.

## Cornici

Una cornice è un'immagine intorno al gioco, nelle parti vuote ai lati dello schermo. Si accende per tutti i giochi in **Impostazioni → Giochi → Cornici dei giochi**, per una console (**Y** in **Piattaforme**), o per un solo gioco dal menu.

Dalla 0.9.37 lo [Store](Lo-Store) ha una cartella **Cornici** con delle serie pronte, disegnate per Mosaik su entrambi gli schermi: **Portatili** (il gioco dentro una portatile, per Game Boy, GBA, Game Gear, Neo Geo Pocket, Lynx, WonderSwan, Pokémon mini), **Televisore** (un televisore di una volta per le console da casa) e **Sala giochi** (i fianchi di un cabinato, anche per i giochi verticali). Installale, poi accendi le cornici.

![Le serie di cornici](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/bezels.png)

Puoi usare anche immagini tue. Mosaik cerca una PNG in quest'ordine:

1. `Arcade/Bezels/<emulatore>/<gioco>.png`, per esempio `Arcade/Bezels/fbneo/sf2.png`;
2. `Arcade/Bezels/<gioco>.png`;
3. `Arcade/Bezels/<console>/_default.png` (dalla 0.9.37), la cornice di tutti i giochi di quella console, per esempio `Arcade/Bezels/snes/_default.png`;
4. `Arcade/Bezels/<console>/_mosaik.png`, quella installata dallo Store;
5. `Arcade/Bezels/_default.png` per i giochi orizzontali, `_default_vertical.png` per quelli verticali.

`<gioco>` è il nome della ROM senza estensione; `<console>` è il nome della cartella usata in `Saves` (`gb`, `snes`, `md`, `fbneo`…). Le tue immagini vengono sempre prima di quelle dello Store, e lo Store non le sovrascrive mai. La PNG deve avere la misura dello schermo (1280×720 sulla Smart Pro, 1024×768 sulla Brick Pro) con una finestra trasparente dove va il gioco: Mosaik la trova da solo. Dalla 0.9.37 un nome che finisce con `-1024x768`, per esempio `_default-1024x768.png`, vale solo su quello schermo: così una scheda può avere una cornice per ogni modello. Per posizionarla con precisione aggiungi un `.json` con lo stesso nome che contiene `{"viewport": [x, y, larghezza, altezza]}`. Le cornici si copiano con la scheda nel computer o via Wi-Fi con **Trasferisci file** (la cartella `Bezels` è scrivibile).

## Comandi

![Comandi](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/ingame-controls.png)

A sinistra il tasto della console, dopo il punto cosa fa nel gioco; **sinistra/destra** cambiano il tasto. La modifica vale solo per questo gioco, o per tutta la console con **Cambia per**; l'ultima voce rimette i comandi predefiniti.

## Scorciatoie

![Scorciatoie](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/ingame-shortcuts.png)

Tieni premuto **Menu** e premi: **R** salva, **L** carica (lo slot in uso), **R2** avanti veloce, **X** foto dello schermo (in `Arcade/Screenshots`), **su/giù** volume, **sinistra/destra** luminosità. Sulla Brick Pro salvano e caricano anche le due barre sotto lo schermo, e **HOME**, **F1**, **F2** si impostano in **Impostazioni → Comandi**.

## Dove stanno i file di un gioco

| File | Contenuto |
|---|---|
| `Saves/<console>/<gioco>.srm`, `.rtc` | Salvataggio a batteria e orologio della cartuccia |
| `Saves/<console>/<gioco>.state`, `.2.state`, `.3.state`, `.auto.state` | Stati salvati, con un'anteprima `.png` |
| `Saves/<console>/<gioco>.cfg` | Proporzioni, filtro, cornice, rotazione, profilo e comandi di questo gioco |
| `Saves/<console>/<gioco>.opt` | Opzioni del gioco e DIP switch |
| `System/console/<console>.cfg`, `.opt` | Le scelte fatte con **Cambia per: Tutti i giochi <console>** (dalla 0.9.62) |

Cancellando il `.cfg` il gioco torna alle impostazioni della console e poi a quelle generali. Un gioco tiene solo quello che hai cambiato per lui (dalla 0.9.62; i file di prima si sistemano la prima volta). **Reimposta il gioco** nella scheda fa lo stesso senza computer.

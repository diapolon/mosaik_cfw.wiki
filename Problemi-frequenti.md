## La console non si accende con la scheda

Controlla di aver scritto l'immagine del tuo modello: `smartpro` o `brickpro` nel nome del file. Con quella sbagliata la console non parte, ma non si rovina nulla: scrivi l'immagine giusta. Senza la scheda parte il sistema originale, come sempre.

## Schermo nero o rosso all'avvio

1. Tieni premuto il tasto di accensione per 10-20 secondi.
2. Togli la scheda e guarda la cartella `Arcade/Logs`: se l'avvio si è fermato per un errore, trovi `passi.txt` e un file `dmesg` con cosa è successo.
3. Se la scheda è danneggiata, riscrivi l'immagine. Prima copia sul computer i tuoi salvataggi.

## Una console non ha giochi, o manca l'emulatore

Dalla 0.9.20 gli emulatori si installano dallo [Store](Lo-Store). Una scheda nuova non ne ha: apri lo Store dalla schermata iniziale. Un emulatore archiviato torna con **Scarica di nuovo**, insieme ai suoi giochi e salvataggi.

## Un gioco non parte

- Te lo dice la console: quando un gioco non parte, la **Diagnosi del gioco** spiega cosa manca e dove copiarlo. Puoi aprirla anche dalla scheda del gioco: premi X e scegli **Diagnosi del gioco**.
- Esegui **Verifica ROM** e apri la scheda del gioco: indica cosa manca, compreso un BIOS.
- I giochi Neo Geo hanno bisogno di `neogeo.zip` in `Arcade/Bios`.
- Giochi per console: controlla che il file sia nella cartella giusta (`Roms/SNES` per il Super Nintendo, `Roms/GBA` per il GBA…) e, se è zippato, che lo zip contenga un solo gioco.

## Un gioco è lento o l'audio gracchia

- Prova il profilo **Prestazioni** in Impostazioni → Giochi.
- Alcuni arcade 3D sono troppo pesanti per queste console o non sono supportati dagli emulatori inclusi.
- Prova la stessa ROM arcade con l'altro emulatore, se c'è in entrambi.

## Brick Pro: si blocca e si riavvia mentre parte il Wi-Fi

Pochi secondi dopo l'accensione del Wi-Fi una Brick Pro poteva bloccarsi e riavviarsi da sola. La causa è nel firmware TrimUI ([dettagli](https://github.com/diapolon/mosaik_cfw/issues/1)). **Risolto nella 0.9.17:** mentre il Wi-Fi parte i tasti si fermano un momento, poi tutto funziona come sempre. Dalla 0.9.20 un avviso in alto, **Wi-Fi in avvio: tasti in pausa**, mostra la pausa, e i tasti tornano appena finisce la prima ricerca delle reti (provato con 500 accensioni del Wi-Fi, nessun blocco). Con le versioni precedenti, aggiorna alla 0.9.17; fino ad allora, spegnere il Wi-Fi in **Impostazioni → Sistema** evita il blocco.

## Schermo nero dopo Riavvia o Spegni in carica

Col caricatore collegato, dopo un riavvio o uno spegnimento la console poteva restare con lo schermo nero: il tasto di accensione non faceva nulla, serviva volume giù + accensione e poi accensione ([dettagli](https://github.com/diapolon/mosaik_cfw/issues/2)). **Risolto nella 0.9.17:** col caricatore collegato la console si spegne davvero e si riaccende normalmente con il tasto; **Riavvia** diventa uno spegnimento, con un messaggio. Con le versioni precedenti stacca il caricatore prima di riavviare o spegnere.

## Solo 2 GB di spazio su una scheda grande

Al primo avvio Mosaik allarga la sua partizione a tutta la scheda. Se la scheda mostra ancora solo 2 GB circa, installa **Spazio della SD** da **Store → App** (dalla 0.9.53, funziona su ogni versione con lo Store) e aprila da **App**: mostra quanto sono grandi la scheda e la partizione, la allarga con **A** (poi spegni e riaccendi; i file restano) o dice perché non si può. Usa la versione **1.3** o più nuova dell'app: sistema anche le schede con la tabella delle partizioni che arriva già in fondo alla scheda mentre la partizione è rimasta piccola (prima rispondeva che non c'era niente da fare). Le schede scritte dalla 0.9.53 scrivono il motivo anche in `Arcade/Logs/sdgrow.txt`; dalla 0.9.59 il primo avvio controlla tabella e file system prima di scrivere.

## Il computer chiede di formattare la scheda

Rispondi di no. La scheda contiene partizioni di avvio che il computer non sa leggere: è normale. Quella con i tuoi file si chiama `MOSAIK` (`ARCADE` sulle schede installate prima della 0.9.6).

## File `FSCK0000.000` o `FSCK0000.REC` sulla scheda

- **File o cartelle `FSCK0000.000` dentro le tue cartelle:** macOS a volte dà lo stesso nome corto (8.3) a due file della stessa cartella, e dopo uno spegnimento forzato il controllo della scheda ne rinominava uno. Dalla 0.9.16 la console trova e corregge questi nomi all'avvio. Se ne trovi ancora, copia di nuovo dal computer il gioco o i file interessati.
- **File `FSCK0000.REC` nella cartella principale della scheda:** pezzi di dati recuperati dal controllo della scheda dopo uno spegnimento forzato, che non fanno parte di nessun gioco. Puoi cancellarli. Dalla 0.9.54 il menu avvisa quando ce ne sono di nuovi, con **Cancella** o **Tieni**; con **Esplora file** 1.9 li vedi anche sulla console in **Scheda SD**, in cima alla cartella Arcade.

## File rovinati o errori strani dopo la copia

Schede e lettori economici possono rovinare i file senza dare errori. Prova un altro lettore e, se il problema resta, un'altra microSD.

## mosaik.local non si apre

Il nome funziona solo mentre **Trasferisci file** è aperto sulla console. Scrivilo con `http://` (`http://mosaik.local`) e usa un computer sulla stessa rete Wi-Fi. Alcuni telefoni Android non conoscono i nomi `.local`: inquadra il codice QR o usa l'indirizzo con i numeri che compare nella finestra.

## Le copertine non si scaricano

Controlla che il Wi-Fi sia collegato e che data e ora siano giuste. Alcuni giochi poco noti possono non avere immagini. I giochi per console si riconoscono dalla ROM stessa: hack, traduzioni e ROM modificate spesso non sono nel database.

## Dreamcast: salvataggi persi o il gioco non si chiude

Esci sempre da un gioco Dreamcast dal menu dell'emulatore (**Menu**, poi esci): Deadcast sulla Brick Pro, Flycast sulla Smart Pro. Solo così i salvataggi della memory card vengono scritti. Con Deadcast il menu di gioco di Mosaik non c'è; con Flycast si apre tenendo premuto Menu, ma esci comunque dal menu di Flycast. Tenendo premuto l'accensione la console si spegne.

## Suono dal lato sbagliato

Corretto nella 0.9.66. **Impostazioni → Schermo e suono → Prova dei canali** fa un suono a sinistra, poi a destra, con il lato acceso: se il suono arriva dall'altro lato, diccelo.

## Menu fermo su caricamento, o musica che si ferma

La musica del menu suona solo da `Music/Menu` ed è spenta di partenza (dalla 0.9.61). Dalla 0.9.67, se si blocca il launcher riparte subito e scrive `Arcade/Logs/musica-blocco.txt`. Se la scheda non risponde dopo la sospensione, la console mostra la finestra per riavviare (dalla 0.9.63).

## Serve più dettaglio

Il registro è spento di base. Accendilo in **Impostazioni → Aggiornamenti → Registro diagnostico**, riavvia la console, riproduci il problema e guarda i file in `Arcade/Logs`.

## Ho tolto la scheda a console accesa

Dalla 0.9.114 il sistema gira in memoria, quindi non si rompe niente: una finestra dice **Scheda tolta** e conta fino allo spegnimento o alla sospensione (**Impostazioni → Sistema → Scheda tolta**), con **Sospendi ora** e **Spegni ora**. I LED lampeggiano rossi. Finché la scheda è fuori non si scrive niente.

- **Rimetti la stessa scheda**: la console la controlla e riprende da dove eri. Un gioco va in pausa e riprende; un gioco su disco (PlayStation, Sega CD, PC Engine CD) si salva e si riapre dallo stesso punto; un gioco Linux o un'app si chiude e torni al menu.
- **Una scheda infilata a metà** conta come ancora fuori: spingila bene e il conto alla rovescia si ferma.
- **Una scheda diversa** fa riavviare la console, senza scriverci niente.
- **Non togliere la scheda mentre la console è in sospensione**: una scheda cambiata sul computer e rimessa prima del risveglio potrebbe non essere notata. Spegni prima la console, oppure usa **Trasferisci file**.

Com'è andata è scritto in `Arcade/Logs/scheda-tolta.txt`.

## La console non si accende con la scheda

Controlla di aver scritto l'immagine del tuo modello: `smartpro` o `brickpro` nel nome del file. Con quella sbagliata la console non parte, ma non si rovina nulla: scrivi l'immagine giusta. Senza la scheda parte il sistema originale, come sempre.

## Schermo nero o rosso all'avvio

1. Tieni premuto il tasto di accensione per 10-20 secondi.
2. Togli la scheda e guarda la cartella `Arcade/Logs`: se l'avvio si è fermato per un errore, trovi `passi.txt` e un file `dmesg` con cosa è successo.
3. Se la scheda è danneggiata, riscrivi l'immagine. Prima copia sul computer i tuoi salvataggi.

## Un gioco non parte

- Dalla 0.9.7 te lo dice la console: quando un gioco non parte, la **Diagnosi del gioco** spiega cosa manca e dove copiarlo. Puoi aprirla anche dalla scheda del gioco: premi X e scegli **Diagnosi del gioco**.
- Esegui **Verifica ROM** e apri la scheda del gioco: indica cosa manca, compreso un BIOS.
- I giochi Neo Geo hanno bisogno di `neogeo.zip` in `Arcade/Bios`.

## Un gioco è lento o l'audio gracchia

- Prova il profilo **Prestazioni** in Impostazioni → Giochi.
- Alcuni arcade 3D sono troppo pesanti per queste console o non sono supportati dagli emulatori inclusi.
- Prova la stessa ROM con l'altro emulatore, se c'è in entrambi.

## Il computer chiede di formattare la scheda

Rispondi di no. La scheda contiene partizioni di avvio che il computer non sa leggere: è normale. Quella con i tuoi file si chiama `MOSAIK` (`ARCADE` sulle schede installate prima della 0.9.6).

## File rovinati o errori strani dopo la copia

Schede e lettori economici possono rovinare i file senza dare errori. Prova un altro lettore e, se il problema resta, un'altra microSD.

## Le copertine non si scaricano

Controlla che il Wi-Fi sia collegato e che data e ora siano giuste. Alcuni giochi poco noti possono non avere immagini.

## Serve più dettaglio

Il registro è spento di base. Accendilo in **Impostazioni → Aggiornamenti e sistema → Registro diagnostico**, riavvia la console, riproduci il problema e guarda i file in `Arcade/Logs`.

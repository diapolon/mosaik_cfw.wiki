## Collegare il Wi-Fi

1. Apri **Impostazioni → Sistema → Wi-Fi**. Sinistra e destra accendono e spengono il Wi-Fi.
2. Premi **A** per vedere le reti e scegli la tua.
3. Scrivi la password con la tastiera a schermo: **X** passa tra maiuscole, minuscole e simboli.

Le reti restano memorizzate. Con il Wi-Fi collegato l'ora si regola da sola. Dopo l'accensione la console si collega in circa 15 secondi: fino ad allora l'icona del Wi-Fi pulsa.

## Trasferire file via Wi-Fi

> Per ora nel canale **Sviluppo** (Impostazioni → Aggiornamenti → Canale aggiornamenti).

Puoi copiare file sulla scheda e dalla scheda senza toglierla dalla console.

![La finestra Trasferisci file sulla console](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/transfer.png)

1. Collega la console al Wi-Fi e apri **Impostazioni → Strumenti → Trasferisci file**. La finestra mostra un codice QR, un indirizzo e un PIN.
2. **Dal telefono:** inquadra il codice QR con la fotocamera. La pagina si apre e sei già dentro.
3. **Dal computer** collegato alla stessa rete Wi-Fi: apri **http://mosaik.local** nel browser (scrivi anche `http://`) e scrivi il PIN. Se `mosaik.local` non si apre, usa l'indirizzo con i numeri che compare sotto. Con **Ricorda questo browser** le volte dopo il PIN non serve.

![La pagina del trasferimento nel browser](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/transfer-page.png)

Dalla pagina puoi:
- **caricare** ROM, BIOS, immagini, musica e giochi Linux, file singoli o cartelle intere, anche trascinandoli sulla pagina (le cartelle solo dal computer);
- **scaricare** qualsiasi file, o una cartella intera come zip, per esempio tutti i salvataggi o i registri;
- **creare cartelle, rinominare ed eliminare**.

Si scrive solo in `Roms`, `Bios`, `Saves`, `Media`, `Music`, `Linux` e `Bezels`. Il resto del sistema si può solo scaricare, e le password del Wi-Fi non si vedono mai. Un file compare sulla scheda solo quando è arrivato completo: se la corrente va via durante un caricamento, il file a metà si toglie alla successiva apertura della finestra. Chiudendo la finestra, i giochi e le immagini nuovi compaiono subito nella libreria.

Il trasferimento resta acceso solo finché la finestra è aperta, e il PIN cambia ogni volta. **Dimentica i browser**, nella finestra, cancella tutti i browser ricordati.

## Aggiornare il sistema

1. Collega la console al Wi-Fi.
2. Apri **Impostazioni → Aggiornamenti → Aggiorna sistema**.
3. Scegli **Scarica**. Quando il download è stato controllato, scegli **Installa**. Alla fine la console si riavvia.

**Batteria:** si scarica con qualsiasi carica, ma sotto il 30% l'aggiornamento si installa solo col caricatore collegato, perché un calo di corrente mentre si sostituiscono i file è il momento a rischio.

**Caricatore:** col caricatore collegato, alla fine la console si spegne invece di riavviarsi: riaccendila con il tasto di accensione.

**Riscrivere la scheda:** alcune novità, nella parte della scheda da cui la console si avvia, non possono arrivare via Wi-Fi. Quando ne vale la pena, la finestra dell'aggiornamento lo dice e le note della versione spiegano di cosa si tratta: [come riscrivere la scheda senza perdere niente](Installazione#riscrivere-la-scheda-senza-perdere-niente).

> ROM, salvataggi e impostazioni non vengono toccati. Ogni aggiornamento è firmato e controllato prima di essere installato. I file sostituiti restano finché il sistema nuovo non arriva al menu: se la corrente salta durante l'installazione, o il sistema nuovo non parte per tre volte, la console torna alla versione precedente con tutti i suoi file. Non copre ogni guasto: nel caso peggiore, riscrivi l'immagine sulla scheda.

## Canale degli aggiornamenti

In **Impostazioni → Aggiornamenti → Canale aggiornamenti** puoi scegliere tra **Stabile** e **Sviluppo** (dalla versione 0.9.4). Sviluppo riceve le versioni di prova, che possono avere problemi. Tornando a Stabile si resta così fino alla prossima versione stabile.

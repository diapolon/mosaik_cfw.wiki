Dalla 0.9.88 Mosaik collega **cuffie e casse Bluetooth**, sulla Smart Pro e sulla Brick Pro. Si possono abbinare anche i controller, ma nessuno ne ha ancora provato uno: sono segnati come sperimentali.

## Abbinare cuffie o una cassa

1. Apri **Impostazioni → Sistema → Bluetooth** e accendilo (di partenza è spento). In alto, accanto al Wi-Fi, compare il simbolo del Bluetooth, che pulsa mentre si accende.
2. Apri **Dispositivi Bluetooth**. In alto ci sono i dispositivi già abbinati.
3. Metti le cuffie in **modalità abbinamento** (di solito la luce lampeggia) e premi **Y**: la ricerca dura 30 secondi e i dispositivi compaiono mentre va avanti.
4. Scegli le tue cuffie e premi **A**: la console le abbina e le collega. I dispositivi collegati sono in giallo, gli altri in grigio.

**A** collega o scollega un dispositivo abbinato, **X** lo dimentica (andrà abbinato di nuovo). Nel pannello rapido (**Menu**) la casella **Bluetooth** lo accende e lo spegne e mostra il dispositivo collegato.

Gli abbinamenti restano sulla scheda (anche aggiornando il sistema) e la console usa sempre lo stesso indirizzo Bluetooth, anche con una scheda nuova: le ultime cuffie si ricollegano da sole all'accensione (circa 20 secondi dopo) e dopo la sospensione, se sono accese.

## Suono e volume

Con cuffie o cassa collegate **tutto il suono va a loro**: menu, musica del menu e giochi. Quando le spegni o le scolleghi, il suono torna da solo all'altoparlante.

Le cuffie hanno **il loro volume**, ricordato: i tasti del volume, il pannello rapido e il menu del gioco cambiano il volume dell'uscita in uso, indicata dall'icona accanto a **Volume** (altoparlante, cuffie o cassa Bluetooth).

## Da sapere

- L'audio Bluetooth arriva con **150-250 ms di ritardo**: nei giochi veloci si può notare.
- Giochi Linux, emulatori a parte (Nintendo 64, Dreamcast, PSP), **Lettore musicale** e **Video** passano alle cuffie solo quando si riaprono.
- Wi-Fi e Bluetooth usano lo stesso chip: con la musica nelle cuffie, gli scaricamenti via Wi-Fi possono essere più lenti.
- Il Bluetooth consuma un po' di batteria: spegnilo quando non ti serve.
- Se qualcosa non va, `Arcade/Logs/bluetooth.log` sulla scheda dice cosa è successo.

## Sicurezza

La console usa il kernel Linux del firmware TrimUI (4.9.191), che ha ancora i difetti Bluetooth scoperti nel 2020 («BleedingTooth»). Mosaik non può cambiare quel kernel: è del firmware. Con il Bluetooth acceso, qualcuno vicino con gli strumenti giusti potrebbe almeno far cadere la console (si blocca o si riavvia). Su queste console nessuno ha mostrato di più, ma non si può escludere.

Cosa fa Mosaik:

- Il Bluetooth è **spento** finché non lo accendi.
- Dalla 0.9.99, **senza dispositivi abbinati** la console non accetta nessuna connessione Bluetooth in arrivo: l'abbinamento parte sempre dalla console. Con cuffie abbinate le accetta di nuovo, perché molte cuffie si ricollegano da sole quando le accendi.

Cosa puoi fare tu: **spegni il Bluetooth quando non ti serve**, soprattutto nei posti affollati, e dimentica i dispositivi che non usi più (**X** in Dispositivi Bluetooth).

## Sempre

| Tasto | Cosa fa |
|---|---|
| Accensione, breve | Dalla 0.9.70 una finestra con **Annulla**, **Sospendi**, **Riavvia** e **Spegni**, da ogni parte: nel menu, nei giochi (Riavvia e Spegni salvano prima la partita), nei giochi Linux e nelle app; Sospendi è già scelto, e premendo di nuovo il tasto si sospende. Deadcast e PPSSPP sospendono ancora subito. Fino alla 0.9.69 chiede solo se sospendere. Un'altra pressione risveglia la console e il gioco riprende da dove era. |
| Accensione, tenuto | Dopo un paio di secondi chiede se spegnere o riavviare. Durante un gioco salva la partita e spegne. |
| Volume + / − | Regolano il volume, con una barra a schermo anche in gioco. |

## Nel launcher

| Tasto | Cosa fa |
|---|---|
| A | Apre, conferma, avvia il gioco |
| B | Indietro |
| X | Scheda del gioco |
| Y | Aggiunge o toglie dai preferiti |
| Start | Impostazioni |
| Select | Filtri e ordinamento (in Giochi); **Cambia gioco** nella schermata principale (dalla 0.9.52); la guida dell'emulatore in Piattaforme (dalla 0.9.105) |
| Menu | Pannello rapido (dalla 0.9.56): batteria, temperatura, tempo di gioco, Wi-Fi, altoparlante, LED, musica, cattura, sospendi, riavvia, spegni, luminosità e volume |
| L / R | Cambiano scheda in Giochi |

Il primo pulsante della schermata iniziale apre **Piattaforme**: un disegno per ogni emulatore, più Linux, preferiti e collezioni. A apre i giochi, B da Giochi torna a Piattaforme, X scarica le immagini di quell'emulatore (dalla 0.9.38), **Y** apre le **Opzioni** della console: proporzioni, filtro, cornice e processore per tutti i suoi giochi (dalla 0.9.63). La prima voce di ogni lista di giochi è **Gioco a caso** (dalla 0.9.64). Gli emulatori arrivano dallo [Store](Lo-Store): il suo pulsante è anche nella schermata iniziale.

### Guida degli emulatori

Dalla 0.9.105, in Piattaforme **Select** apre la guida dell'emulatore scelto: il disegno della tua console (Smart Pro o Brick Pro) con cosa fa ogni tasto in quei giochi, e accanto la cartella dove vanno i giochi e i BIOS che servono. Al primo gioco di un emulatore con un menu suo (PSP, Nintendo 64, Dreamcast) la guida compare da sola, una volta. C'è anche nella scheda di ogni emulatore dello Store, prima di installarlo, e dalla 0.9.109 nelle app che ne portano una (**Select** nella schermata App): arriva con le prossime versioni di Lettore musicale e Video.

![La guida di FinalBurn Neo](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/guide.png)

## Nei giochi arcade e per console

Premi **Menu** per aprire il menu del gioco: riprendi, cambia gioco, salva e carica stato, cambia per (questo gioco o tutta la console), proporzioni, filtro video, cornice, rotazione dello schermo, profilo CPU, opzioni del gioco, comandi, ricomincia, esci. Per uscire dal gioco scegli **Esci al menu**.

### Tasti rapidi (tieni premuto Menu)

| Combinazione | Cosa fa |
|---|---|
| Menu + R | Salva stato |
| Menu + L | Carica stato |
| Menu + R2 | Avanti veloce |
| Menu + X | Screenshot |
| Menu + Su / Giù | Volume |
| Menu + Sinistra / Destra | Luminosità |

Dalla voce **Comandi** del menu puoi scegliere quale tasto della console usa ogni comando del gioco, per questo gioco, per tutta la console o per tutti i giochi (**Cambia per**). Ogni voce del menu è spiegata in [Giocare](Giocare).

## Nei giochi Dreamcast

Sulla Brick Pro il Dreamcast gira con Deadcast: **Menu** apre il menu di Deadcast, con stati salvati, opzioni e uscita; lì il menu di gioco di Mosaik non c'è, e una pressione breve dell'accensione sospende subito. Sulla Smart Pro gira con Flycast (sperimentale, dalla 0.9.67): **Menu** o **Select** aprono il menu di Flycast, e **tenendo premuto Menu** si apre il menu di Mosaik, con la pagina **Comandi** (dalla 0.9.76). Esci sempre dal gioco dal menu dell'emulatore, così i salvataggi della memory card vengono scritti. Dalla 0.9.76 A, B, X e Y sono i tasti con quelle lettere sulla TrimUI (aggiorna **Dreamcast** nello Store); i comandi già cambiati a mano restano.

## Nei giochi Nintendo 64

Tieni premuto **Menu** per 1 secondo: sopra al gioco fermo compare il menu di Mosaik con riprendi, **Salva stato** e **Carica stato** (dalla 0.9.75, uno slot, in `Saves/n64/state`), **Comandi** (dalla 0.9.76), volume, luminosità ed esci. Esci sempre dal gioco con **Esci al menu**, così i salvataggi della cartuccia vengono scritti.

La pagina **Comandi** mostra quale tasto della TrimUI fa ogni tasto del Nintendo 64:

<img src="https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/ingame-n64-controls.png" width="480" alt="Pagina Comandi del Nintendo 64">

| Nintendo 64 | TrimUI |
|---|---|
| A, B | A, B |
| Z | L2 o R2 |
| L, R | L1, R1 |
| Start | Start |
| Levetta | Levetta sinistra |
| Croce | Croce |
| Tasti C | Levetta destra; anche Y (C sinistra) e X (C su) |

Fino alla 0.9.75 i tasti andavano per posizione (la A del N64 era la B della TrimUI): aggiorna **Nintendo 64** nello Store. I comandi sono in `Saves/n64/mupen64plus/mupen64plus.cfg`, che puoi cambiare con **Esplora file** o **Trasferisci file**; quelli cambiati a mano l'aggiornamento li lascia. Per provare la grafica Glide64mk2, più pesante, scrivi `glide64mk2` in `Saves/n64/video.txt`.

## Levette analogiche

Le levette di ogni giocatore arrivano agli emulatori; i giochi PlayStation ricevono un DualShock. In un gioco che legge le levette la sinistra non fa più da croce; negli altri (arcade, NES, Mega Drive…) sì.

## Nei giochi Linux

Tieni premuto **Menu** per 1 secondo: compare un menu sopra al gioco fermo con riprendi, volume, luminosità ed esci. **B** o **Menu** riprendono il gioco.

## Tasti in più della Brick Pro

| Tasto | Cosa fa |
|---|---|
| HOME (laterale) | Torna al launcher |
| Le due barrette sotto lo schermo | Salvano e caricano la partita |
| Interruttore FN | Attiva le prestazioni massime |

Puoi scegliere cosa fanno HOME, F1 e F2 durante i giochi arcade e per console in **Impostazioni → Comandi**.

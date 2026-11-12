Dalla versione 0.9.20 gli emulatori non fanno parte del sistema: installi solo quelli che usi, dallo **Store**. Il sistema resta piccolo e ogni emulatore si aggiorna per conto suo.

## Aprire lo Store

- Nella home scegli il pulsante **Store** (la borsa), oppure apri **Impostazioni → Scheda e dati → Store**.
- Su una scheda nuova, ancora senza emulatori, la console propone di aprirlo dopo che hai collegato il Wi-Fi.

Lo Store si apre su cinque cartelle: **Arcade**, **Console**, **App**, **Temi** e **Giochi Linux**. Una cartella segnata *Presto* non ha ancora pacchetti: arriveranno con i prossimi aggiornamenti (le prime app sono in prova sul canale Sviluppo). Un numero su una cartella dice quanti dei suoi pacchetti hanno un aggiornamento.

Dentro una cartella ogni emulatore ha l'immagine della sua console:

| Aspetto | Significa |
|---|---|
| A colori | Installato e aggiornato |
| A colori, con **Aggiornamento** | C'è una versione più nuova |
| In grigio | Non installato |
| In grigio, con **Archiviato** | Archiviato: l'emulatore non c'è più, i suoi giochi e salvataggi sono ancora sulla scheda |

## Installare, aggiornare, archiviare, eliminare

Premi **A** su un emulatore per i dettagli: le console che fa giocare, versione, misura da scaricare e spazio sulla scheda. I pulsanti dipendono dallo stato:

- **Installa** / **Aggiorna**: scarica il pacchetto e lo installa. **B** ferma lo scaricamento.
- **Archivia**: toglie solo l'emulatore. Giochi, salvataggi e immagini restano, come archiviare un gioco sulla Switch: **Scarica di nuovo** lo riporta con tutto com'era.
- **Elimina**: toglie l'emulatore **e** i giochi, i salvataggi e le immagini delle sue console. I BIOS non vengono mai cancellati.

Prima di archiviare o eliminare, la console mostra cosa si toglie e cosa resta, con il numero dei giochi e la loro misura, i salvataggi e le immagini. **Elimina** chiede poi un'ultima conferma: tieni premuto **A** su Elimina per 3 secondi. Giochi e salvataggi eliminati non si possono recuperare: nel dubbio [fai prima un backup](Wi-Fi-e-aggiornamenti#backup-e-ripristino).

## App e temi

App e temi sono pacchetti come gli emulatori, con due differenze: non hanno giochi né salvataggi, quindi non c'è **Archivia**, ed **Elimina** chiede una sola conferma. L'immagine di un tema è disegnata nei colori delle sue varianti; una volta installato lo scegli in **Impostazioni → Aspetto → Tema**. Se elimini il tema che stai usando, la console torna a Tessera.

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
| Console | Deadcast | Dreamcast (provato sulla Brick Pro) |

Dove mettere i giochi di ciascuno: [Caricare i giochi](Caricare-i-giochi).

## Senza Wi-Fi

Ogni emulatore è anche un file nell'[ultima versione](https://github.com/diapolon/mosaik_cfw/releases/latest): `store-<emulatore>-<versione>.zip` (per esempio `store-snes9x-….zip`). Copia quelli che vuoi nella cartella principale della scheda, oppure in `Arcade`, insieme a `store.json` e `store.sig` della stessa release: dimostrano che i pacchetti sono originali (a una console che ha già aperto lo Store col Wi-Fi non servono). Al prossimo avvio la console propone di installarli, una volta per ogni file; un pacchetto che non può verificare viene rifiutato con *Pacchetto non verificato*.

## Sicurezza

L'elenco degli emulatori è firmato con la stessa chiave degli aggiornamenti del sistema, e ogni pacchetto è controllato con la sua impronta prima di scrivere qualcosa. I file si scrivono accanto ai vecchi e li sostituiscono solo quando sono arrivati tutti, e i vecchi restano fino alla fine: se la corrente manca a metà, al riavvio la console rimette la versione di prima. Un emulatore che sulla console non si carica non viene installato: resta la versione di prima, con un messaggio.

## Aggiornando da una versione precedente

Le schede aggiornate dalla 0.9.19 o prima tengono tutti i loro emulatori. Lo Store li mostra con **Aggiornamento**: aggiornarli è facoltativo, e porta ciascuno alla versione dello Store.

Mosaik vive tutto sulla microSD. La memoria interna della console non viene toccata: togliendo la scheda riparte il sistema originale.

## 1. Scrivi l'immagine

1. Apri l'[ultima versione](https://github.com/diapolon/mosaik_cfw/releases/latest) e, sotto **Assets**, scarica **solo** l'immagine della tua console. Non serve decomprimerla.

   | Console | File da scaricare |
   |---|---|
   | TrimUI Smart Pro | `mosaik-<versione>-smartpro.img.gz` |
   | TrimUI Brick Pro | `mosaik-<versione>-brickpro.img.gz` |

   **Controlla il nome del file: con l'immagine dell'altro modello la console non parte.** Non si rovina nulla: basta scrivere quella giusta.

   > **Ignora tutti gli altri file** della release. `file-0`, `file-1`…, `update.txt`, `update.sig` e `store.cat` servono all'aggiornamento Wi-Fi e allo Store della console, che li scaricano da soli. I file `store-….zip` sono gli emulatori, solo per una console senza Wi-Fi, e vogliono accanto `store.json` e `store.sig` (punto 4). Gli archivi `.tar.gz` e `.tar.bz2` sono codice sorgente, pubblicato per le licenze open source.
2. Apri [balenaEtcher](https://etcher.balena.io/), scegli il file e la microSD, poi avvia la scrittura. Etcher controlla da solo che la copia sia corretta.

> **Tutto ciò che c'è sulla scheda viene cancellato.** Se il computer alla fine chiede di formattare una parte della scheda, rispondi di no.

## 2. Prima accensione

1. Spegni la console, inserisci la scheda e accendi.
2. La prima volta la partizione si allarga da sola a tutto lo spazio della scheda, fino a 256 GB: l'avvio dura un po' di più.
3. Compare il launcher. Dalle accensioni successive bastano circa 5 secondi.

## 3. Imposta data e lingua

- Apri le impostazioni con **Start**.
- La lingua si trova in Aspetto, data, ora e fuso orario in Sistema.
- Se colleghi il Wi-Fi l'ora si regola da sola (**Impostazioni → Sistema → Ora automatica**, accesa di partenza): vedi [Wi-Fi e aggiornamenti](Wi-Fi-e-aggiornamenti).

## 4. Installa gli emulatori

Una scheda nuova non ha emulatori. Collega il Wi-Fi (**Impostazioni → Sistema → Wi-Fi**): la console propone di aprire lo **Store**, dove scegli gli emulatori che ti servono. Vedi [Lo Store](Lo-Store).

Senza Wi-Fi, scarica dalla release i file `store-….zip` degli emulatori che vuoi e copiali nella cartella principale della scheda **insieme a `store.json` e `store.sig`** della stessa release: dimostrano che i pacchetti sono autentici, e senza un pacchetto viene rifiutato. Al prossimo avvio la console propone di installarli.

## 5. Copia i giochi

Spegni la console e collega la scheda al computer: compare un'unità chiamata `MOSAIK` (`ARCADE` sulle schede installate prima della 0.9.6). La guida [Caricare i giochi](Caricare-i-giochi) spiega dove mettere i file.

## Riscrivere la scheda senza perdere niente

La via più veloce: prima di scrivere, scarica un backup dalla pagina **Trasferisci file** ([Backup e ripristino](Wi-Fi-e-aggiornamenti#backup-e-ripristino)), con anche i giochi se ci stanno; dopo aver scritto, copia lo zip del backup nella cartella principale della scheda nuova e al primo avvio la console propone di ripristinarlo. Poi reinstalla gli emulatori dallo [Store](Lo-Store). A mano:

Alcune correzioni stanno nella parte della scheda da cui la console si avvia e arrivano solo scrivendo un'immagine nuova. In **Impostazioni → Aggiornamenti → Informazioni** la riga in fondo dice la generazione dell'**area di avvio**; se è vecchia compare un avviso arancione.

1. Spegni la console e collega la scheda al computer.
2. Dalla cartella `Arcade` copia sul computer: `Roms`, `Bios`, `Saves`, `Media`, `Music`, `Video`, `Bezels`, `Linux`, da `Dats` il file `arcadedb.tsv` e la cartella `history`, e da `System` i file `settings.json`, `wifi.conf`, `favorites.txt`, `recent.txt`, `hidden.txt`, `stats.tsv`, `core-options.txt`, `fuso-orario.txt`, `temi.txt`, `avvio-gioco.txt`, `genre-custom.tsv`, `genre-groups.tsv` e le cartelle `collections`, `console` e `chiavi` (copia quelli che ci sono).
3. Scrivi l'immagine nuova come al punto 1, accendi la console fino al menu e spegnila.
4. Ricopia sulla scheda, in `Arcade`, le cartelle e i file salvati, sostituendo quelli presenti. Non ricopiare il resto di `System`: è il sistema nuovo.
5. Reinstalla gli emulatori dallo [Store](Lo-Store).

## Tornare al sistema originale

Spegni la console e togli la scheda: alla riaccensione parte il sistema TrimUI, come prima.

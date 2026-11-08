Mosaik vive tutto sulla microSD. La memoria interna della console non viene toccata: togliendo la scheda riparte il sistema originale.

## 1. Scrivi l'immagine

1. [Scarica l'immagine](https://github.com/diapolon/mosaik_cfw/releases) del tuo modello. Non serve decomprimerla. **Controlla il nome del file: con l'immagine dell'altro modello la console non parte.** Non si rovina nulla: basta scrivere quella giusta.
2. Apri [balenaEtcher](https://etcher.balena.io/), scegli il file e la microSD, poi avvia la scrittura. Etcher controlla da solo che la copia sia corretta.

> **Tutto ciò che c'è sulla scheda viene cancellato.** Se il computer alla fine chiede di formattare una parte della scheda, rispondi di no.

## 2. Prima accensione

1. Spegni la console, inserisci la scheda e accendi.
2. La prima volta la partizione si allarga da sola a tutto lo spazio della scheda, fino a 256 GB: l'avvio dura un po' di più.
3. Compare il launcher. Dalle accensioni successive bastano circa 5 secondi.

## 3. Imposta data e lingua

- Apri le impostazioni con **Start**.
- La lingua si trova in Aspetto, data, ora e fuso orario in Sistema.
- Se colleghi il Wi-Fi l'ora si regola da sola: vedi [Wi-Fi e aggiornamenti](Wi-Fi-e-aggiornamenti).

## 4. Copia i giochi

Spegni la console e collega la scheda al computer: compare un'unità chiamata `MOSAIK` (`ARCADE` sulle schede installate prima della 0.9.6). La guida [Caricare i giochi](Caricare-i-giochi) spiega dove mettere i file.

## Tornare al sistema originale

Spegni la console e togli la scheda: alla riaccensione parte il sistema TrimUI, come prima.

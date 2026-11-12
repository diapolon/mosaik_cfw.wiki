Mosaik può avviare giochi nativi compilati per la console (Linux ARM a 64 bit). Non tutti funzioneranno: dipende da come è stato preparato il gioco.

## Come si aggiunge un gioco

Crea una cartella in `Arcade/Linux`, con dentro il gioco e un file `launch.sh` che lo avvia:

```
Arcade/Linux/MioGioco/
    launch.sh      obbligatorio: avvia il gioco
    game.json      facoltativo: titolo e opzioni
    cover.png      facoltativo: copertina
```

## Il file game.json

```
{
  "title": "Il mio gioco",
  "year": "2024",
  "author": "Autore",
  "env": { "NOME_VARIABILE": "valore" },
  "keys": { "A": "SPACE", "START": "ENTER" }
}
```

| Voce | Descrizione |
|---|---|
| `title`, `year`, `author` | Compaiono nella libreria e nella scheda del gioco. |
| `env` | Variabili d'ambiente impostate prima di avviare il gioco. |
| `keys` | Per i giochi che non leggono i controller: ogni tasto della console preme il tasto della tastiera indicato. |

## Durante il gioco

Tieni premuto **Menu** per 1 secondo per il menu con riprendi, volume, luminosità ed esci. La sospensione con il tasto di accensione funziona anche qui.

## App

I programmi che non sono giochi (strumenti, lettori, visualizzatori) vanno in `Arcade/Apps`, uno per cartella, preparati come un gioco Linux:

```
Arcade/Apps/MiaApp/
    launch.sh      obbligatorio: avvia l'app
    app.json       facoltativo: title, description, author, env, keys
    icon.png       facoltativo: icona
```

Quando c'è almeno un'app, la schermata iniziale mostra la voce **App** con l'elenco. Le app partono come i giochi Linux (tieni premuto **Menu** per uscire) e non finiscono nella libreria, tra i giochi recenti o nel tempo di gioco. Si copiano con Trasferisci file, vanno nel backup insieme ai giochi, e Cancella tutto le toglie.

## Se qualcosa non va

Con il registro diagnostico acceso, quello che il gioco scrive finisce in `Arcade/Logs/linux-games.log`.

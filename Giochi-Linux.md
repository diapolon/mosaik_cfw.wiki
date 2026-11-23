Mosaik può avviare giochi nativi compilati per la console (Linux ARM a 64 bit). Non tutti funzioneranno: dipende da come è stato preparato il gioco.

## Dallo Store

Dalla 0.9.58 la cartella **Giochi Linux** dello Store ha giochi pronti (Sperimentali). Si installano in `Arcade/Linux`, e i loro salvataggi restano in `Arcade/Saves` (e nel backup) anche togliendoli:

| Gioco | Cartella | Note |
|---|---|---|
| **Freedoom** (Fase 1 e 2), con [Crispy Doom](https://github.com/fabiangreffrath/crispy-doom) | `Freedoom`, `Freedoom2` | Dati del gioco liberi ([freedoom.github.io](https://freedoom.github.io)). **A** spara, **B** usa e apre, **X** mappa, **Y** + direzione passo laterale, **L**/**R** passo laterale, **L2**/**R2** cambia arma, **Start** menu, **Select** Invio. Salvataggi in `Saves/doom`. |
| **Mr.Boom** | `MrBoom` | Battaglie a bombe fino a 8 giocatori con i controller esterni. Gira con il menu di gioco di Mosaik, come un gioco di console. |
| **Diablo**, con [DevilutionX](https://github.com/diasurgical/devilutionX) | `Diablo` | I file del gioco non ci sono: copia `DIABDAT.MPQ` dal gioco originale (CD o GOG), oppure `spawn.mpq` della versione shareware gratuita, in `Arcade/Linux/Diablo` (per Hellfire anche `hellfire.mpq`, `hfmonk.mpq`, `hfmusic.mpq`, `hfvoice.mpq`). Se mancano, un messaggio dice cosa copiare. Salvataggi in `Saves/diablo`. |

Un gioco può anche essere un core libretro nella sua cartella: `"libretro": "nome_libretro"` in `game.json` (senza `.so`) lo avvia nel runner di Mosaik senza ROM, come Mr.Boom.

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
| `title`, `year`, `author` | Compaiono in Giochi e nella scheda del gioco. |
| `env` | Variabili d'ambiente impostate prima di avviare il gioco. |
| `keys` | Per i giochi che non leggono i controller: ogni tasto della console preme il tasto della tastiera indicato. |
| `cpu` | Velocità del processore mentre il gioco gira: 1 = 816, 2 = 1200, 3 = 1608, 4 = 2000 MHz (dalla 0.9.104). |
| `opaque` | `true` per un programma che mostra lo schermo nero con il solo audio: Mosaik rende opaco il display mentre gira (dalla 0.9.112). C'è anche in `app.json`. |
| `min_system` | La versione di Mosaik più vecchia che serve al gioco, per esempio `"0.9.58"`: con un sistema più vecchio non parte e lo dice (dalla 0.9.62). Obbligatorio per i pacchetti dello Store. C'è anche in `app.json`. |


### Standby automatico

Dalla 0.9.113 anche i giochi Linux vanno in standby da soli, come i menu: dopo i minuti di **Sospensione automatica** (Impostazioni → Sistema) senza toccare niente, anche con il gioco in pausa, la console si sospende e al risveglio riprendi da dov'eri. **Spegnimento automatico** chiude il gioco e spegne. Un gioco che deve restare sveglio, per esempio mentre scarica qualcosa, crea `/tmp/stay_awake` (come sul firmware originale) e lo toglie quando ha finito.

## Librerie che un gioco può usare

Un gioco trova queste sulla console senza portarle: la libreria C (glibc 2.33), `libstdc++` (GCC 10), `libgcc_s`, `libm`, `libpthread`, `libdl`, `libz`, **SDL2** (2.30.8, con la grafica PowerVR e l'audio), `libEGL` e `libGLESv2` (OpenGL ES 2.0), `libasound`, `libudev`. Dalla 0.9.59 anche **SDL2_image**, **SDL2_mixer** e **SDL2_ttf** (PNG, JPG, OGG, MP3, FLAC, WAV, TTF). Il resto va dentro il programma o in una cartella `lib` del gioco, con `export LD_LIBRARY_PATH="$PWD/lib:$LD_LIBRARY_PATH"` in `launch.sh`.

## Durante il gioco

Tieni premuto **Menu** per 1 secondo per il menu con riprendi, volume, luminosità ed esci. La sospensione con il tasto di accensione funziona anche qui.

## App

I programmi che non sono giochi (strumenti, lettori, visualizzatori) vanno in `Arcade/Apps`, uno per cartella, preparati come un gioco Linux:

```
Arcade/Apps/MiaApp/
    launch.sh      obbligatorio: avvia l'app
    app.json       facoltativo: title, description, author, env, keys, min_system
    icon.png       facoltativo: icona
```

Quando c'è almeno un'app, la schermata iniziale mostra la voce **App** con le app in una griglia, come lo Store (dalla 0.9.112; prima un elenco). Le app partono come i giochi Linux (tieni premuto **Menu** per uscire) e non finiscono in Giochi, tra i giochi recenti o nel tempo di gioco. Si copiano con Trasferisci file. Le app copiate da te vanno nel backup insieme ai giochi, e Cancella tutto le toglie; quelle dello Store restano e si reinstallano dopo un ripristino. Dalla 0.9.68 Cancella tutto tiene anche i giochi Linux dello Store.

## Se qualcosa non va

Con il registro diagnostico acceso, quello che il gioco scrive finisce in `Arcade/Logs/linux-games.log`.

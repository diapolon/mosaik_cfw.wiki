Un tema cambia l'aspetto di Mosaik: disposizione della schermata iniziale, colori, caratteri, misure e sfondo. Mosaik ha un tema di base, Tessera; gli altri sono nello [Store](Lo-Store), cartella Temi: Cabinato, Onda (nel sistema fino alla 0.9.54), Copertina, Stellato. Puoi anche crearne uno tuo.

![Il tema Stellato](https://raw.githubusercontent.com/diapolon/mosaik_cfw/main/docs/images/it/theme-stellato.png)

## Dove stanno i temi

Ogni tema è una cartella in `Arcade/Themes`, con almeno un file `theme.json`:

```
Arcade/Themes/miotema/theme.json
Arcade/Themes/miotema/sfondo.png      (facoltativo)
Arcade/Themes/miotema/MioFont.ttf     (facoltativo)
```

Il nome della cartella è l'identificativo del tema: lettere minuscole, numeri e `-`, niente spazi. I caratteri usati dai temi di base sono in `Arcade/Themes/_shared/fonts`.

## Creare un tema

Il modo più semplice è partire da una copia di un tema di base: copia `Arcade/Themes/tessera` in `Arcade/Themes/miotema` e modifica `theme.json`. Le righe che cominciano con `//` sono commenti.

```json
{
  "name": "Il mio tema",
  "author": "Il tuo nome",
  "version": "1.0",
  "title": "Mosaik",
  "layout": "carousel",
  "fonts": {
    "regular": "../_shared/fonts/Nunito.ttf:3",
    "title": "../_shared/fonts/Nunito.ttf:6"
  },
  "variants": {
    "giorno": {
      "label": { "it": "Giorno", "en": "Day" },
      "background": "#F0F0F0",
      "surface": "#FFFFFF",
      "text": "#202020",
      "text_dim": "#707070",
      "accent": "#1F5FD6",
      "accent_text": "#FFFFFF"
    }
  }
}
```

| Campo | Cosa fa |
|---|---|
| `name`, `author`, `version` | Compaiono nelle impostazioni e nello Store |
| `title`, `title_uppercase` | Il titolo in alto a sinistra ("Mosaik"), anche in maiuscolo |
| `layout` | `carousel` (Tessera: riquadri dei giochi e pulsanti rotondi), `list` (Cabinato: menu numerato con anteprima), `bar` (Onda: schede e elenco verticale), `vetrina` (Copertina, dalla 0.9.30: disegno grande della piattaforma e striscia sotto), `galleria` (Stellato, dalla 0.9.32: schede in alto e carosello di carte). Un sistema che non conosce il layout usa `carousel` |
| `fonts.regular`, `fonts.title` | File dei caratteri, rispetto alla cartella del tema. Con un carattere variabile `:N` sceglie lo spessore (Nunito: 3 normale, 6 grassetto, 8 nero) |
| `metrics` | Misure in frazioni dell'altezza dello schermo (lo stesso tema va bene a 1280×720 e 1024×768): `topbar_h`, `hintbar_h`, `margin`, `tile_size`, `tile_aspect`, `grid_tile`, `tile_gap`, `tile_radius`, `select_border`, `icon_size`, `font_small`, `font_normal`, `font_title`, `font_big`, `list_row_h`, `panel_radius` |
| `variants` | Una o più combinazioni di colori, scelte in **Impostazioni → Aspetto → Variante del tema**: `background`, `background2` (per una sfumatura), `surface`, `text`, `text_dim`, `accent`, `accent_text`, `tile`, `shadow`, `line`, `highlight` (il titolo grande della Copertina). Colori come `#RRGGBB` o `#RRGGBBAA`. `label` è il nome della variante, come testo o uno per lingua |
| `media.cover`, `media.cover_style` | Quali immagini dei giochi mostrano i riquadri (`title`, `snap`, `box`) e come (`fill` ritaglia, `fit` mostra l'immagine intera) |
| `background_image` | Un'immagine dietro a tutto, rispetto alla cartella del tema |
| `effects` | `waves` (onde animate), `stars` (cielo stellato con una fascia di `background2` sotto), `scanlines` |
| `sound_style`, `animation` | Suoni `soft` o `retro`; velocità e pulsazione delle animazioni |
| `texts` | Titolo e descrizione in ogni lingua, per lo Store: `{ "it": { "title": "...", "description": "..." }, "en": { ... } }` |

Le finestre a comparsa sono sempre piene: usano `surface` sopra `background`, anche se `surface` è trasparente (dalla 0.9.66).

Consigli: se puoi, prova il tema su entrambi gli schermi, tieni il testo leggibile sullo sfondo e controlla i quattro angoli dello schermo (batteria, ora, tasti).

## Caricare un tema sulla console

I temi che copi tu **non** vengono verificati dal sistema: la firma serve solo ai pacchetti dello Store. Per caricarne uno:

- con la scheda nel computer, copia la cartella del tema in `Arcade/Themes`;
- oppure via Wi-Fi, con **Trasferisci file** (dalla 0.9.37 la cartella `Themes` è scrivibile dalla pagina) o con l'app **Esplora file**.

Poi sceglilo in **Impostazioni → Aspetto → Tema**. Ogni tema ricorda variante e copertine in home (dalla 0.9.63); **Impostazioni → Aspetto → Ripristina il tema** le riporta come le prevede il tema. Se un tema ha un errore, la console usa i colori predefiniti per le parti che mancano; per toglierlo basta cancellare la cartella.

## Condividere un tema nello Store

Lo Store installa solo pacchetti firmati da Mosaik, quindi un tema arriva a tutti passando da noi:

1. Apri una [segnalazione su GitHub](https://github.com/diapolon/mosaik_cfw/issues/new) intitolata "Tema: nome".
2. Allega la cartella del tema in uno zip e una o due foto dello schermo.
3. Scrivi chi l'ha fatto e che caratteri e immagini si possono condividere: caratteri con licenza libera (per esempio OFL), immagini fatte da te. Niente loghi, personaggi o disegni di altri marchi o giochi.

Lo proviamo su entrambe le console, lo aggiungiamo allo Store con la sua versione e compare in **Store → Temi**. Per un aggiornamento manda la cartella nuova con una `version` più alta.

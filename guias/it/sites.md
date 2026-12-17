# WordPress e codice per siti

## WordPress

1. Scarica il plugin da [liveou.net/wordpress](https://liveou.net/wordpress) (file `liveou-player.zip`, non decomprimerlo).
2. Nella bacheca: **Plugin → Aggiungi nuovo → Carica plugin**, scegli il file e fai clic su **Installa ora** e **Attiva**.
3. In una pagina o articolo aggiungi un blocco **Shortcode** con:

```
[liveou channel="NomeCanale"]
```

Opzioni più usate:

| Opzione | Esempio | Cosa fa |
| --- | --- | --- |
| `width` | `width="100%"` | Larghezza in pixel o % |
| `height` | `height="360"` | Altezza in pixel |
| `ratio` | `ratio="9:16"` | Formato del video |
| `sticky` | `sticky="0"` | Disattiva la finestrella nell'angolo durante lo scorrimento |
| `corner` | `corner="bottom-left"` | Angolo della finestrella |
| `muted` | `muted="1"` | Parte senza audio |
| `server` | `server="mioserver.it:8000"` | Un altro server Liveou |

Quando il visitatore scorre la pagina e il video esce dallo schermo, continua piccolo in un angolo, con una × per chiuderlo.

La pagina del plugin elenca tutte le opzioni e le soluzioni ai problemi più comuni.

## Qualsiasi sito (HTML)

Incolla questo nella pagina e cambia il nome del canale:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="NomeCanale" controls></liveou-player>
```

I visitatori guardano direttamente nel browser e condividono il video tra loro: il tuo sito non consuma banda per il video.

**Sito con https (lucchetto):** anche il server del canale deve avere https. Un server con solo IP e porta viene bloccato dai browser dentro un sito https.

**Niente pubblicità sul tuo sito:** il Premium per siti toglie la pubblicità dal player per tutti i visitatori. Metti il codice nell'attributo `site-code` (HTML) o `code` (WordPress).

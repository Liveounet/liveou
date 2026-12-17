# WordPress en code voor websites

## WordPress

1. Download de plugin op [liveou.net/wordpress](https://liveou.net/wordpress) (bestand `liveou-player.zip`, niet uitpakken).
2. In het dashboard: **Plugins → Nieuwe plugin → Plugin uploaden**, kies het bestand en klik op **Nu installeren** en **Activeren**.
3. Voeg in een pagina of bericht een **Shortcode**-blok toe met:

```
[liveou channel="KanaalNaam"]
```

Meest gebruikte opties:

| Optie | Voorbeeld | Wat het doet |
| --- | --- | --- |
| `width` | `width="100%"` | Breedte in pixels of % |
| `height` | `height="360"` | Hoogte in pixels |
| `ratio` | `ratio="9:16"` | Videoformaat |
| `sticky` | `sticky="0"` | Zet het kleine hoekvenster bij scrollen uit |
| `corner` | `corner="bottom-left"` | Hoek van het kleine venster |
| `muted` | `muted="1"` | Begint zonder geluid |
| `server` | `server="mijnserver.nl:8000"` | Een andere Liveou-server |

Scrolt een bezoeker en verlaat de video het scherm, dan speelt hij klein door in een hoek, met een × om te sluiten.

De pluginpagina noemt alle opties en de oplossingen voor de meest voorkomende problemen.

## Elke website (HTML)

Plak dit in de pagina en verander de kanaalnaam:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="KanaalNaam" controls></liveou-player>
```

Bezoekers kijken direct in de browser en delen de video met elkaar: je website gebruikt geen bandbreedte voor de video.

**Website met https (slotje):** de server van het kanaal moet ook https hebben. Een server met alleen een IP en poort wordt door browsers binnen een https-site geblokkeerd.

**Geen advertenties op je website:** Premium voor websites haalt de advertenties uit de speler voor alle bezoekers. Zet de code in het attribuut `site-code` (HTML) of `code` (WordPress).

# WordPress och kod för webbplatser

## WordPress

1. Ladda ner tillägget från [liveou.net/wordpress](https://liveou.net/wordpress) (filen `liveou-player.zip`, packa inte upp den).
2. I adminpanelen: **Tillägg → Lägg till nytt → Ladda upp tillägg**, välj filen och klicka på **Installera nu** och **Aktivera**.
3. Lägg till ett **Kortkod**-block på en sida eller ett inlägg med:

```
[liveou channel="KanalNamn"]
```

Vanligaste alternativen:

| Alternativ | Exempel | Vad det gör |
| --- | --- | --- |
| `width` | `width="100%"` | Bredd i pixlar eller % |
| `height` | `height="360"` | Höjd i pixlar |
| `ratio` | `ratio="9:16"` | Videoformat |
| `sticky` | `sticky="0"` | Stänger av det lilla hörnfönstret vid scrollning |
| `corner` | `corner="bottom-left"` | Hörnet för det lilla fönstret |
| `muted` | `muted="1"` | Startar utan ljud |
| `server` | `server="minserver.se:8000"` | En annan Liveou-server |

När besökaren scrollar och videon lämnar skärmen fortsätter den smått i ett hörn, med ett × för att stänga.

Tilläggets sida listar alla alternativ och lösningarna på de vanligaste problemen.

## Vilken webbplats som helst (HTML)

Klistra in det här på sidan och ändra kanalnamnet:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="KanalNamn" controls></liveou-player>
```

Besökarna tittar direkt i webbläsaren och delar videon med varandra: din webbplats använder ingen bandbredd för videon.

**Webbplats med https (hänglås):** kanalens server måste också ha https. En server med bara IP och port blockeras av webbläsare på en https-sida.

**Inga annonser på din webbplats:** Premium för webbplatser tar bort annonserna i spelaren för alla besökare. Lägg koden i attributet `site-code` (HTML) eller `code` (WordPress).

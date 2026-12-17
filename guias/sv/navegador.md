# Titta i webbläsaren och QR-kod

Du behöver inte installera något för att titta.

## Via adressen

- Kanaler på liveou.net: `https://liveou.net/KanalNamn`, eller skriv namnet på [liveou.net](https://liveou.net).
- Kanaler på en inbyggd server: adressen som den sändande enheten visar, till exempel `http://192.168.0.15:8090/KanalNamn`.

Fungerar i Chrome, Safari, Firefox och Edge, på dator och telefon. Medan du tittar delar webbläsaren också streams av videon med andra tittare; i webbplatsens spelare kan det stängas av med kontrollen i videons hörn.

**Inget ljud?** Webbläsare spelar bara ljud efter ett tryck på sidan. Tryck på ljudknappen.

## Via QR-kod

Den som sänder trycker på **QR-kod** och visar skärmen. Tittarna riktar telefonens kamera mot den och öppnar länken.

- **Live:** öppnar kanalen i det live ögonblicket.
- **Från början:** öppnar från början av sändningen, om videon är sparad.
- I spelaren skapar knappen **QR-kod** en QR-kod för exakt det ställe du tittar på.

Förutom adressen innehåller QR-koden kanalens offentliga nyckel, så att appen kan kontrollera att videon verkligen kommer från den kanalen. Vid sändningar via en inbyggd server innehåller den också adressen i det lokala nätverket. Den offentliga nyckeln ger ingen rätt att sända på kanalen, och lösenord finns aldrig i QR-koden.

Med Liveou installerat öppnas QR-koden i appen, utan app i webbläsaren.

## Kanalkort

Ett kort är en liten `.liveou`-fil som skickas via WhatsApp eller e-post. När den öppnas, öppnas kanalen i appen.

| Kort | Öppnas vid |
| --- | --- |
| Livekort | Det live ögonblicket |
| Startkort | Början av sändningen |
| Kort från det här stället | Stället där avsändaren var |

Länken `liveou.net/KanalNamn?t=123` gör samma sak som ett ställekort och öppnas vid stream 123.

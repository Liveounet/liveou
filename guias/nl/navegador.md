# Kijken in de browser en QR-code

Om te kijken hoef je niets te installeren.

## Via het adres

- Kanalen op liveou.net: `https://liveou.net/KanaalNaam`, of typ de naam op [liveou.net](https://liveou.net).
- Kanalen op een ingebouwde server: het adres dat het uitzendende apparaat toont, bijvoorbeeld `http://192.168.0.15:8090/KanaalNaam`.

Werkt in Chrome, Safari, Firefox en Edge, op computer en telefoon. Terwijl je kijkt, deelt de browser ook streams van de video met andere kijkers; in de speler van de website kun je dat uitzetten met de knop in de hoek van de video.

**Geen geluid?** Browsers spelen pas geluid af na een tik op de pagina. Tik op de geluidsknop.

## Via de QR-code

Wie uitzendt, tikt op **QR-code** en laat het scherm zien. Kijkers richten de camera van hun telefoon erop en openen de link.

- **Live:** opent het kanaal op het live moment.
- **Vanaf het begin:** opent vanaf het begin van de uitzending, als de video bewaard is.
- In de speler maakt de knop **QR-code** de QR-code van het precieze punt dat je bekijkt.

Naast het adres bevat de QR-code de openbare sleutel van het kanaal, zodat de app kan controleren dat de video echt van dat kanaal komt. Bij uitzendingen via een ingebouwde server bevat hij ook het adres op het lokale netwerk. De openbare sleutel geeft geen toegang om op het kanaal uit te zenden, en wachtwoorden staan nooit in de QR-code.

Met Liveou geïnstalleerd opent de QR-code in de app, zonder app in de browser.

## Kanaalkaarten

Een kaart is een klein `.liveou`-bestand, verstuurd via WhatsApp of e-mail. Bij openen opent het kanaal in de app.

| Kaart | Opent bij |
| --- | --- |
| Livekaart | Het live moment |
| Startkaart | Het begin van de uitzending |
| Kaart van dit punt | Het punt waar de afzender was |

De link `liveou.net/KanaalNaam?t=123` doet hetzelfde als een puntkaart en opent bij stream 123.

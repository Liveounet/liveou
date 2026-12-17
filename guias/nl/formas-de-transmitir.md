# Manieren van uitzenden: met en zonder server

Liveou zendt op vijf manieren uit. Ze gebruiken allemaal dezelfde app (Liveou Broadcast), en kijkers gebruiken dezelfde link of QR-code. Het verschil is **langs welke weg de video** bij de kijkers komt.

| Manier | Wie kan kijken | Internet nodig? | Via liveou.net? |
| --- | --- | --- | --- |
| 1. Lokaal netwerk | Wie op dezelfde wifi zit | Nee | Nee |
| 2. Internet, automatisch openen | Iedereen | Ja | Nee |
| 3. Internet, poort doorgestuurd in de router | Iedereen | Ja | Nee |
| 4. Gratis tunnel | Iedereen, 60 minuten lang | Ja | Nee |
| 5. Server liveou.net | Iedereen | Ja | Ja |

Bij manier 1 tot 4 is het uitzendende apparaat zelf de server (**ingebouwde server**). Bij manier 5 is liveou.net het ontmoetingspunt (**externe server**).

In alle gevallen delen kijkers ook streams van de video met de andere kijkers. Daarom hoeft het uitzendende apparaat niet de hele video naar iedereen te sturen.

## 1. Lokaal netwerk (zonder internet)

Goed voor: kerk, school, evenement, thuis, winkel. Werkt zelfs zonder internet, zolang iedereen op dezelfde wifi zit.

1. Kies in Liveou Broadcast **Ingebouwde server (op dit apparaat)**.
2. Laat **Openen voor internet** uitgevinkt.
3. Tik op **Uitzending starten**.
4. Laat de **QR-code** zien of stuur het adres onder "Adres voor kijkers (dezelfde wifi)", zoiets als `http://192.168.0.15:8090/MijnKanaal`.

Wie op dezelfde wifi zit, opent het adres in de browser of in Liveou Player.

## 2. Internet zonder server: automatisch openen

Het uitzendende apparaat wordt bereikbaar vanaf internet zonder via liveou.net te gaan.

1. Kies **Ingebouwde server**.
2. Vink **Openen voor internet** aan. De poort staat op **automatisch**.
3. Tik op **Uitzending starten**.

De app vraagt de router een poort te openen (dat werkt bij de meeste thuisrouters). Lukt het, dan verschijnen twee adressen: een voor internet en een voor dezelfde wifi. De regel **Bereik** laat zien of het openen gelukt is.

Meldt Bereik dat het niet lukte, gebruik dan manier 3 of 4.

## 3. Internet zonder server: een poort doorsturen in de router

Als automatisch openen niet werkt, of als je liever een vaste poort hebt.

1. Kies **Ingebouwde server** en vink **Openen voor internet** aan.
2. Tik op het instellingenicoon ernaast en verander **automatisch** in **poort**. Typ een poort, bijvoorbeeld `8090`.
3. Zoek in het beheerscherm van je router "Port forwarding", "Poorten doorsturen" of "Virtuele server" en maak een regel:
   - externe poort: `8090-8091`
   - interne poort: `8090-8091`
   - intern adres: het IP van het uitzendende apparaat (staat in het wifi-adres, bijvoorbeeld `192.168.0.15`)
   - protocol: TCP en UDP
4. Tik op **Uitzending starten**.

Tip: reserveer in de router het IP van het uitzendende apparaat ("statische DHCP" of "IP-reservering"), zodat de regel na een herstart blijft werken.

Sommige providers geven je huis geen openbaar adres (CGNAT). Dan gaat er geen poort open en blijven manier 4 of 5 over.

## 4. Gratis tunnel (60 minuten)

Voor netwerken waar je geen poorten kunt openen: bedrijfsnetwerken, 4G, CGNAT.

1. Kies **Ingebouwde server**.
2. Vink **Geen toegang van buitenaf? Gratis tunnel opzetten (60 min)** aan.
3. Tik op **Uitzending starten**.

Het internetadres is 60 minuten geldig. Daarna ontvangen mensen buiten de wifi niets meer.

## 5. Server liveou.net

De eenvoudigste manier om iedereen te bereiken, zonder aan de router te komen.

1. Kies **Externe server** en laat `liveou.net` staan.
2. Tik op **Uitzending starten**.
3. Het kanaal staat op `https://liveou.net/MijnKanaal`.

Opties:

- **Geen video's naar de server sturen:** liveou.net stelt de apparaten alleen aan elkaar voor, en de video gaat alleen tussen hen. Wie met niemand direct verbinding krijgt, ontvangt misschien niets.
- **Terugspoelen:** als de video's naar de server gaan, kunnen kijkers terug in het kanaal en werkt de **startkaart**.
- Kanalen op liveou.net kunnen advertenties tonen. Premium haalt de advertenties weg.

Je kunt ook je eigen Liveou-server gebruiken in plaats van liveou.net: typ het adres in het veld van de externe server.

## Hetzelfde kanaal op meer dan één apparaat

Om hetzelfde kanaal soms vanaf je telefoon en soms vanaf je computer uit te zenden:

1. Open op het apparaat dat al uitzendt **Dit kanaal op meer dan één apparaat gebruiken** en tik op **Code genereren voor een ander apparaat**.
2. Typ de code op het nieuwe apparaat en tik op **Autoriseren**.

De code is enkele minuten en één keer geldig. Er zendt steeds maar één apparaat uit; gebruik **Uitzending overnemen op dit apparaat** om te wisselen.

## Wachtwoord

Een kanaal met wachtwoord heeft versleutelde video, en alleen wie het wachtwoord kent, kan kijken. Het wachtwoord blijft op de apparaten en gaat niet naar de server. Het staat nooit in de QR-code of de link: kijkers typen het zelf.

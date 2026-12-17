# Sätt att sända: med och utan server

Liveou sänder på fem sätt. Alla använder samma app (Liveou Broadcast), och tittarna använder samma länk eller QR-kod. Skillnaden är **vägen videon tar** till dem som tittar.

| Sätt | Vem kan titta | Behövs internet? | Via liveou.net? |
| --- | --- | --- | --- |
| 1. Lokalt nätverk | De som är på samma wifi | Nej | Nej |
| 2. Internet, automatisk öppning | Alla | Ja | Nej |
| 3. Internet, port vidarebefordrad i routern | Alla | Ja | Nej |
| 4. Gratis tunnel | Alla, i 60 minuter | Ja | Nej |
| 5. Servern liveou.net | Alla | Ja | Ja |

I sätt 1–4 är den sändande enheten själv servern (**inbyggd server**). I sätt 5 är liveou.net mötesplatsen (**extern server**).

I alla fall delar tittarna också streams av videon med de andra tittarna. Därför behöver den sändande enheten inte skicka hela videon till varje person.

## 1. Lokalt nätverk (utan internet)

Bra för: kyrka, skola, evenemang, hemma, butik. Fungerar även utan internet, så länge alla är på samma wifi.

1. Välj **Inbyggd server (på den här enheten)** i Liveou Broadcast.
2. Lämna **Öppna mot internet** omarkerad.
3. Tryck på **Starta sändning**.
4. Visa **QR-koden** eller skicka adressen under ”Adress för tittare (samma Wi-Fi)”, ungefär `http://192.168.0.15:8090/MinKanal`.

De som är på samma wifi öppnar adressen i webbläsaren eller i Liveou Player.

## 2. Internet utan server: automatisk öppning

Den sändande enheten blir nåbar från internet utan att gå via liveou.net.

1. Välj **Inbyggd server**.
2. Markera **Öppna mot internet**. Porten står på **automatisk**.
3. Tryck på **Starta sändning**.

Appen ber routern att öppna en port (det fungerar med de flesta hemroutrar). Om det lyckas visas två adresser: en för internet och en för samma wifi. Raden **Räckvidd** visar om öppningen fungerade.

Om Räckvidd säger att det inte gick att öppna, använd sätt 3 eller 4.

## 3. Internet utan server: vidarebefordra en port i routern

När den automatiska öppningen inte fungerar, eller när du vill ha en fast port.

1. Välj **Inbyggd server** och markera **Öppna mot internet**.
2. Tryck på inställningsikonen bredvid och ändra **automatisk** till **port**. Skriv en port, till exempel `8090`.
3. Leta efter ”Portvidarebefordran”, ”Port forwarding” eller ”Virtuell server” i routerns inställningar och skapa en regel:
   - extern port: `8090-8091`
   - intern port: `8090-8091`
   - intern adress: IP-adressen för den sändande enheten (den syns i adressen för samma wifi, till exempel `192.168.0.15`)
   - protokoll: TCP och UDP
4. Tryck på **Starta sändning**.

Tips: reservera den sändande enhetens IP i routern (”statisk DHCP” eller ”IP-reservation”) så att regeln fortsätter gälla efter en omstart.

Vissa leverantörer ger inte hemmet en offentlig adress (CGNAT). Då öppnas ingen port, och det som återstår är sätt 4 eller 5.

## 4. Gratis tunnel (60 minuter)

För nätverk där portar inte kan öppnas: företagsnät, 4G, CGNAT.

1. Välj **Inbyggd server**.
2. Markera **Ingen åtkomst utifrån? Skapa en gratis tunnel (60 min)**.
3. Tryck på **Starta sändning**.

Internetadressen gäller i 60 minuter. Därefter slutar de utanför wifi att ta emot.

## 5. Servern liveou.net

Det enklaste sättet att nå alla, utan att röra routern.

1. Välj **Extern server** och behåll `liveou.net`.
2. Tryck på **Starta sändning**.
3. Kanalen finns på `https://liveou.net/MinKanal`.

Alternativ:

- **Skicka inte videor till servern:** liveou.net presenterar bara enheterna för varandra, och videon går bara mellan dem. Den som inte kan ansluta direkt till någon kanske inte får något.
- **Spola tillbaka:** när videorna skickas till servern kan tittarna gå bakåt i kanalen och **startkortet** fungerar.
- Kanaler på liveou.net kan visa annonser. Premium tar bort annonserna.

Du kan också använda en egen Liveou-server i stället för liveou.net: skriv dess adress i fältet för extern server.

## Samma kanal på flera enheter

För att sända samma kanal ibland från telefonen och ibland från datorn:

1. På enheten som redan sänder, öppna **Använd den här kanalen på fler än en enhet** och tryck på **Skapa kod för en annan enhet**.
2. På den nya enheten, skriv koden och tryck på **Godkänn**.

Koden gäller några minuter och bara en gång. Bara en enhet sänder åt gången; använd **Ta över sändningen på den här enheten** för att byta.

## Lösenord

En kanal med lösenord har krypterad video, och bara den som kan lösenordet kan titta. Lösenordet stannar på enheterna och skickas inte till servern. Det finns aldrig i QR-koden eller länken: tittarna skriver in det själva.

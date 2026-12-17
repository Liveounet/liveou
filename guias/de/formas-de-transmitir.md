# Übertragungsarten: mit und ohne Server

Liveou überträgt auf fünf Arten. Alle nutzen dieselbe App (Liveou Broadcast), und Zuschauer nutzen denselben Link oder QR-Code. Der Unterschied ist, **auf welchem Weg das Video** bei den Zuschauern ankommt.

| Art | Wer zuschauen kann | Internet nötig? | Über liveou.net? |
| --- | --- | --- | --- |
| 1. Lokales Netz | Wer im selben WLAN ist | Nein | Nein |
| 2. Internet, automatische Öffnung | Alle | Ja | Nein |
| 3. Internet, Portweiterleitung im Router | Alle | Ja | Nein |
| 4. Kostenloser Tunnel | Alle, 60 Minuten lang | Ja | Nein |
| 5. Server liveou.net | Alle | Ja | Ja |

Bei den Arten 1 bis 4 ist das übertragende Gerät selbst der Server (**interner Server**). Bei Art 5 ist liveou.net der Treffpunkt (**externer Server**).

In allen Fällen teilen die Zuschauer auch Streams des Videos mit den anderen Zuschauern. Deshalb muss das übertragende Gerät nicht jedem das ganze Video schicken.

## 1. Lokales Netz (ohne Internet)

Gut für: Kirche, Schule, Veranstaltung, Zuhause, Laden. Funktioniert sogar ohne Internet, solange alle im selben WLAN sind.

1. Wähle in Liveou Broadcast **Interner Server (auf diesem Gerät)**.
2. Lass **Für das Internet öffnen** deaktiviert.
3. Tippe auf **Übertragung starten**.
4. Zeige den **QR-Code** oder schicke die Adresse unter „Adresse für Zuschauer (gleiches WLAN)“, etwa `http://192.168.0.15:8090/MeinKanal`.

Wer im selben WLAN ist, öffnet die Adresse im Browser oder in Liveou Player.

## 2. Internet ohne Server: automatische Öffnung

Das übertragende Gerät wird aus dem Internet erreichbar, ohne über liveou.net zu gehen.

1. Wähle **Interner Server**.
2. Aktiviere **Für das Internet öffnen**. Der Port steht auf **automatisch**.
3. Tippe auf **Übertragung starten**.

Die App bittet den Router, einen Port zu öffnen (das klappt bei den meisten Heimroutern). Wenn es funktioniert, erscheinen zwei Adressen: eine für das Internet und eine für dasselbe WLAN. Die Zeile **Reichweite** zeigt, ob die Öffnung geklappt hat.

Wenn die Reichweite meldet, dass sich nichts öffnen ließ, nimm Art 3 oder 4.

## 3. Internet ohne Server: Portweiterleitung im Router

Wenn die automatische Öffnung nicht klappt oder du einen festen Port bevorzugst.

1. Wähle **Interner Server** und aktiviere **Für das Internet öffnen**.
2. Tippe auf das Einstellungssymbol daneben und ändere **automatisch** in **Port**. Gib einen Port ein, zum Beispiel `8090`.
3. Suche in der Oberfläche deines Routers „Portweiterleitung“, „Port forwarding“ oder „Freigaben“ und lege eine Regel an:
   - externer Port: `8090-8091`
   - interner Port: `8090-8091`
   - interne Adresse: die IP des übertragenden Geräts (sie steht in der WLAN-Adresse, zum Beispiel `192.168.0.15`)
   - Protokoll: TCP und UDP
4. Tippe auf **Übertragung starten**.

Tipp: Reserviere im Router die IP des übertragenden Geräts („Statisches DHCP“ oder „IP-Reservierung“), damit die Regel auch nach einem Neustart gilt.

Manche Anbieter geben dem Haushalt keine öffentliche Adresse (CGNAT, DS-Lite). Dann öffnet sich kein Port, und es bleiben Art 4 oder 5.

## 4. Kostenloser Tunnel (60 Minuten)

Für Netze, in denen sich keine Ports öffnen lassen: Firmennetze, 4G, CGNAT.

1. Wähle **Interner Server**.
2. Aktiviere **Kein Zugriff von außen? Kostenlosen Tunnel einrichten (60 Min.)**.
3. Tippe auf **Übertragung starten**.

Die Internetadresse gilt 60 Minuten. Danach empfangen Leute außerhalb des WLANs nichts mehr.

## 5. Server liveou.net

Der einfachste Weg, alle zu erreichen, ohne den Router anzufassen.

1. Wähle **Externer Server** und lass `liveou.net` stehen.
2. Tippe auf **Übertragung starten**.
3. Der Kanal ist unter `https://liveou.net/MeinKanal` erreichbar.

Optionen:

- **Keine Videos an den Server senden:** liveou.net stellt die Geräte nur einander vor, und das Video läuft nur zwischen ihnen. Wer sich mit niemandem direkt verbinden kann, empfängt eventuell nichts.
- **Zurückspulen:** Wenn die Videos an den Server gehen, können Zuschauer zurückgehen und die **Start-Karte** funktioniert.
- Kanäle auf liveou.net können Werbung zeigen. Premium entfernt die Werbung.

Du kannst statt liveou.net auch deinen eigenen Liveou-Server nutzen: Gib seine Adresse im Feld für den externen Server ein.

## Denselben Kanal auf mehreren Geräten nutzen

Um denselben Kanal mal vom Handy, mal vom Computer zu übertragen:

1. Öffne auf dem Gerät, das bereits überträgt, **Diesen Kanal auf mehreren Geräten verwenden** und tippe auf **Code für ein anderes Gerät erzeugen**.
2. Gib den Code auf dem neuen Gerät ein und tippe auf **Autorisieren**.

Der Code gilt einige Minuten und nur einmal. Es überträgt immer nur ein Gerät; mit **Übertragung auf diesem Gerät übernehmen** wechselst du.

## Passwort

Ein Kanal mit Passwort hat verschlüsseltes Video, und nur wer das Passwort kennt, kann es sehen. Das Passwort bleibt auf den Geräten und wird nicht an den Server geschickt. Es steht nie im QR-Code oder im Link: Zuschauer geben es selbst ein.

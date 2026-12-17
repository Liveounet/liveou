# Im Browser zuschauen und QR-Code

Zum Zuschauen muss nichts installiert werden.

## Über die Adresse

- Kanäle auf liveou.net: `https://liveou.net/KanalName`, oder gib den Namen auf [liveou.net](https://liveou.net) ein.
- Kanäle auf einem internen Server: die Adresse, die das übertragende Gerät anzeigt, zum Beispiel `http://192.168.0.15:8090/KanalName`.

Funktioniert in Chrome, Safari, Firefox und Edge, auf Computer und Handy. Während du zuschaust, teilt der Browser auch Streams des Videos mit anderen Zuschauern; im Player der Website lässt sich das über das Steuerelement in der Ecke des Videos abschalten.

**Kein Ton?** Browser spielen Ton erst nach einem Tippen auf die Seite ab. Tippe auf die Ton-Taste.

## Über den QR-Code

Wer überträgt, tippt auf **QR-Code** und zeigt den Bildschirm. Zuschauer richten die Handykamera darauf und öffnen den Link.

- **Live:** öffnet den Kanal im Live-Moment.
- **Vom Anfang:** öffnet ab dem Beginn der Übertragung, wenn das Video gespeichert ist.
- Im Player erzeugt die Taste **QR-Code** den QR-Code der genauen Stelle, die du gerade schaust.

Neben der Adresse enthält der QR-Code den öffentlichen Schlüssel des Kanals, damit die App prüfen kann, dass das Video wirklich von diesem Kanal stammt. Bei Übertragungen über einen internen Server enthält er auch die Adresse im lokalen Netz. Der öffentliche Schlüssel erlaubt nicht, auf dem Kanal zu senden, und Passwörter stehen nie im QR-Code.

Mit installiertem Liveou öffnet sich der QR-Code in der App, ohne App im Browser.

## Kanalkarten

Eine Karte ist eine kleine `.liveou`-Datei, verschickt per WhatsApp oder E-Mail. Beim Öffnen öffnet sich der Kanal in der App.

| Karte | Öffnet bei |
| --- | --- |
| Live-Karte | Dem Live-Moment |
| Start-Karte | Dem Beginn der Übertragung |
| Karte dieser Stelle | Der Stelle, an der der Absender war |

Der Link `liveou.net/KanalName?t=123` wirkt wie eine Stellen-Karte und öffnet bei Stream 123.

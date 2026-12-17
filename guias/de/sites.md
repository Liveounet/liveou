# WordPress und Code für Websites

## WordPress

1. Lade das Plugin unter [liveou.net/wordpress](https://liveou.net/wordpress) herunter (Datei `liveou-player.zip`, nicht entpacken).
2. Im Dashboard: **Plugins → Neues Plugin hinzufügen → Plugin hochladen**, Datei wählen, dann **Jetzt installieren** und **Aktivieren**.
3. Füge in einer Seite oder einem Beitrag einen **Shortcode**-Block ein mit:

```
[liveou channel="KanalName"]
```

Meistgenutzte Optionen:

| Option | Beispiel | Wirkung |
| --- | --- | --- |
| `width` | `width="100%"` | Breite in Pixeln oder % |
| `height` | `height="360"` | Höhe in Pixeln |
| `ratio` | `ratio="9:16"` | Videoformat |
| `sticky` | `sticky="0"` | Schaltet das kleine Eckfenster beim Scrollen ab |
| `corner` | `corner="bottom-left"` | Ecke des kleinen Fensters |
| `muted` | `muted="1"` | Startet stumm |
| `server` | `server="meinserver.de:8000"` | Ein anderer Liveou-Server |

Wenn ein Besucher scrollt und das Video den Bildschirm verlässt, läuft es klein in einer Ecke weiter, mit einem × zum Schließen.

Die Plugin-Seite listet alle Optionen und die Lösungen für die häufigsten Probleme.

## Jede Website (HTML)

Füge das in die Seite ein und ändere den Kanalnamen:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="KanalName" controls></liveou-player>
```

Besucher schauen direkt im Browser und teilen das Video untereinander: Deine Website verbraucht keine Bandbreite für das Video.

**Website mit https (Schloss):** Der Server des Kanals braucht ebenfalls https. Ein Server nur mit IP und Port wird von Browsern innerhalb einer https-Seite blockiert.

**Keine Werbung auf deiner Website:** Premium für Websites entfernt die Werbung aus dem Player für alle Besucher. Trage den Code im Attribut `site-code` (HTML) oder `code` (WordPress) ein.

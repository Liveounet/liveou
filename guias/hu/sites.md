# WordPress és kód weboldalakhoz

## WordPress

1. Töltsd le a bővítményt innen: [liveou.net/wordpress](https://liveou.net/wordpress) (a `liveou-player.zip` fájlt ne csomagold ki).
2. A vezérlőpulton: **Bővítmények → Új hozzáadása → Bővítmény feltöltése**, válaszd ki a fájlt, majd kattints a **Telepítés most** és az **Aktiválás** gombra.
3. Egy oldalon vagy bejegyzésben adj hozzá egy **Shortcode** blokkot ezzel:

```
[liveou channel="CsatornaNev"]
```

A leggyakoribb beállítások:

| Beállítás | Példa | Mit csinál |
| --- | --- | --- |
| `width` | `width="100%"` | Szélesség pixelben vagy %-ban |
| `height` | `height="360"` | Magasság pixelben |
| `ratio` | `ratio="9:16"` | A videó formátuma |
| `sticky` | `sticky="0"` | Kikapcsolja a sarokban megjelenő kis ablakot görgetéskor |
| `corner` | `corner="bottom-left"` | A kis ablak sarka |
| `muted` | `muted="1"` | Hang nélkül indul |
| `server` | `server="szerverem.hu:8000"` | Másik Liveou-szerver |

Ha a látogató görget, és a videó kikerül a képernyőről, kicsiben folytatódik egy sarokban, egy ×-szel a bezáráshoz.

A bővítmény oldala felsorolja az összes beállítást és a leggyakoribb problémák megoldását.

## Bármilyen weboldal (HTML)

Illeszd be ezt az oldalba, és írd át a csatorna nevét:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="CsatornaNev" controls></liveou-player>
```

A látogatók közvetlenül a böngészőben néznek, és megosztják egymással a videót: a weboldalad nem használ sávszélességet a videóhoz.

**https-es weboldal (lakat):** a csatorna szerverének is https kell. A csak IP-címmel és porttal rendelkező szervert a böngészők https-es oldalon letiltják.

**Hirdetések nélkül a weboldaladon:** a Premium weboldalakhoz minden látogató számára eltávolítja a hirdetéseket a lejátszóból. Írd a kódot a `site-code` (HTML) vagy a `code` (WordPress) attribútumba.

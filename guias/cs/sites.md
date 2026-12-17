# WordPress a kód pro weby

## WordPress

1. Stáhněte plugin z [liveou.net/wordpress](https://liveou.net/wordpress) (soubor `liveou-player.zip`, nerozbalujte).
2. V administraci: **Pluginy → Instalace pluginů → Nahrát plugin**, vyberte soubor a klikněte na **Instalovat** a **Aktivovat**.
3. Na stránku nebo do příspěvku přidejte blok **Shortcode** s:

```
[liveou channel="NazevKanalu"]
```

Nejpoužívanější možnosti:

| Možnost | Příklad | Co dělá |
| --- | --- | --- |
| `width` | `width="100%"` | Šířka v pixelech nebo % |
| `height` | `height="360"` | Výška v pixelech |
| `ratio` | `ratio="9:16"` | Formát videa |
| `sticky` | `sticky="0"` | Vypne malé okénko v rohu při posouvání |
| `corner` | `corner="bottom-left"` | Roh malého okénka |
| `muted` | `muted="1"` | Spustí se bez zvuku |
| `server` | `server="mujserver.cz:8000"` | Jiný server Liveou |

Když návštěvník posune stránku a video zmizí z obrazovky, hraje dál malé v rohu, s × pro zavření.

Stránka pluginu uvádí všechny možnosti a řešení nejčastějších problémů.

## Jakýkoli web (HTML)

Vložte toto do stránky a změňte název kanálu:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="NazevKanalu" controls></liveou-player>
```

Návštěvníci sledují přímo v prohlížeči a sdílejí video navzájem: váš web nespotřebovává na video žádnou šířku pásma.

**Web s https (zámek):** server kanálu musí mít také https. Server jen s IP a portem prohlížeče na https webu blokují.

**Bez reklam na vašem webu:** Premium pro weby odstraní reklamy z přehrávače pro všechny návštěvníky. Kód vložte do atributu `site-code` (HTML) nebo `code` (WordPress).

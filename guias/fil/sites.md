# WordPress at code para sa mga website

## WordPress

1. I-download ang plugin sa [liveou.net/wordpress](https://liveou.net/wordpress) (ang file na `liveou-player.zip`, huwag itong i-unzip).
2. Sa dashboard: **Plugins → Add New → Upload Plugin**, piliin ang file, pagkatapos ay i-click ang **Install Now** at **Activate**.
3. Sa isang page o post, magdagdag ng **Shortcode** block na may:

```
[liveou channel="PangalanNgChannel"]
```

Mga pinakaginagamit na opsyon:

| Opsyon | Halimbawa | Ginagawa |
| --- | --- | --- |
| `width` | `width="100%"` | lapad sa pixel o % |
| `height` | `height="360"` | taas sa pixel |
| `ratio` | `ratio="9:16"` | format ng video |
| `sticky` | `sticky="0"` | ino-off ang maliit na window sa sulok habang nag-i-scroll |
| `corner` | `corner="bottom-left"` | sulok ng maliit na window |
| `muted` | `muted="1"` | nagsisimula nang walang tunog |
| `server` | `server="myserver.ph:8000"` | ibang Liveou server |

Kapag nag-scroll ang bisita at lumabas sa screen ang video, patuloy itong tumatakbo nang maliit sa isang sulok, may × para isara.

Nakalista sa pahina ng plugin ang lahat ng opsyon at ang solusyon sa mga karaniwang problema.

## Kahit anong website (HTML)

I-paste ito sa pahina at palitan ang pangalan ng channel:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="PangalanNgChannel" controls></liveou-player>
```

Direktang nanonood sa browser ang mga bisita at ibinabahagi nila ang video sa isa't isa: hindi gumagamit ng bandwidth para sa video ang iyong website.

**Website na may https (kandado):** kailangang may https din ang server ng channel. Hinaharang ng mga browser ang server na IP at port lang sa loob ng https na website.

**Walang ads sa iyong website:** tinatanggal ng Premium para sa mga website ang ads sa player para sa lahat ng bisita. Isulat ang code sa attribute na `site-code` (HTML) o `code` (WordPress).

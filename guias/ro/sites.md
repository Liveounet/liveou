# WordPress și cod pentru site-uri

## WordPress

1. Descarcă pluginul de la [liveou.net/wordpress](https://liveou.net/wordpress) (fișierul `liveou-player.zip`, nu-l dezarhiva).
2. În panou: **Module → Adaugă modul → Încarcă modul**, alege fișierul și dă clic pe **Instalează acum** și **Activează**.
3. Într-o pagină sau articol, adaugă un bloc **Shortcode** cu:

```
[liveou channel="NumeCanal"]
```

Opțiunile cele mai folosite:

| Opțiune | Exemplu | Ce face |
| --- | --- | --- |
| `width` | `width="100%"` | Lățime în pixeli sau % |
| `height` | `height="360"` | Înălțime în pixeli |
| `ratio` | `ratio="9:16"` | Formatul videoclipului |
| `sticky` | `sticky="0"` | Oprește fereastra mică din colț la derulare |
| `corner` | `corner="bottom-left"` | Colțul ferestrei mici |
| `muted` | `muted="1"` | Pornește fără sunet |
| `server` | `server="serverulmeu.ro:8000"` | Alt server Liveou |

Când vizitatorul derulează și videoclipul iese de pe ecran, continuă mic într-un colț, cu un × pentru închidere.

Pagina pluginului listează toate opțiunile și soluțiile la cele mai frecvente probleme.

## Orice site (HTML)

Lipește asta în pagină și schimbă numele canalului:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="NumeCanal" controls></liveou-player>
```

Vizitatorii se uită direct în browser și distribuie videoclipul între ei: site-ul tău nu consumă lățime de bandă pentru video.

**Site cu https (lacăt):** serverul canalului trebuie să aibă și el https. Un server doar cu IP și port este blocat de browsere într-un site https.

**Fără reclame pe site-ul tău:** Premium pentru site-uri elimină reclamele din player pentru toți vizitatorii. Pune codul în atributul `site-code` (HTML) sau `code` (WordPress).

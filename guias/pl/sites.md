# WordPress i kod dla stron

## WordPress

1. Pobierz wtyczkę z [liveou.net/wordpress](https://liveou.net/wordpress) (plik `liveou-player.zip`, nie rozpakowuj).
2. W kokpicie: **Wtyczki → Dodaj nową → Wyślij wtyczkę na serwer**, wybierz plik i kliknij **Zainstaluj teraz** oraz **Włącz**.
3. Na stronie lub we wpisie dodaj blok **Shortcode** z:

```
[liveou channel="NazwaKanalu"]
```

Najczęściej używane opcje:

| Opcja | Przykład | Co robi |
| --- | --- | --- |
| `width` | `width="100%"` | Szerokość w pikselach lub % |
| `height` | `height="360"` | Wysokość w pikselach |
| `ratio` | `ratio="9:16"` | Format wideo |
| `sticky` | `sticky="0"` | Wyłącza małe okienko w rogu przy przewijaniu |
| `corner` | `corner="bottom-left"` | Róg małego okienka |
| `muted` | `muted="1"` | Startuje bez dźwięku |
| `server` | `server="mojserwer.pl:8000"` | Inny serwer Liveou |

Gdy odwiedzający przewinie stronę i wideo zniknie z ekranu, odtwarza się dalej w małym okienku w rogu, z × do zamknięcia.

Strona wtyczki opisuje wszystkie opcje i rozwiązania najczęstszych problemów.

## Dowolna strona (HTML)

Wklej to na stronie i zmień nazwę kanału:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="NazwaKanalu" controls></liveou-player>
```

Odwiedzający oglądają bezpośrednio w przeglądarce i udostępniają sobie wideo nawzajem: twoja strona nie zużywa transferu na wideo.

**Strona z https (kłódka):** serwer kanału również musi mieć https. Serwer z samym IP i portem jest blokowany przez przeglądarki na stronie https.

**Bez reklam na twojej stronie:** Premium dla stron usuwa reklamy z odtwarzacza dla wszystkich odwiedzających. Wpisz kod w atrybucie `site-code` (HTML) lub `code` (WordPress).

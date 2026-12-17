# Oglądanie w przeglądarce i kod QR

Do oglądania nie trzeba niczego instalować.

## Przez adres

- Kanały liveou.net: `https://liveou.net/NazwaKanalu`, albo wpisz nazwę na [liveou.net](https://liveou.net).
- Kanały na serwerze wbudowanym: adres pokazany przez nadające urządzenie, np. `http://192.168.0.15:8090/NazwaKanalu`.

Działa w Chrome, Safari, Firefoksie i Edge, na komputerze i telefonie. Podczas oglądania przeglądarka także udostępnia streamy wideo innym widzom; w odtwarzaczu na stronie można to wyłączyć przyciskiem w rogu wideo.

**Brak dźwięku?** Przeglądarki odtwarzają dźwięk dopiero po dotknięciu strony. Dotknij przycisku dźwięku.

## Przez kod QR

Osoba nadająca dotyka **Kod QR** i pokazuje ekran. Widzowie kierują na niego aparat telefonu i otwierają link.

- **Na żywo:** otwiera kanał w chwili na żywo.
- **Od początku:** otwiera od początku transmisji, jeśli wideo jest przechowywane.
- W odtwarzaczu przycisk **Kod QR** tworzy kod QR dokładnie tego miejsca, które oglądasz.

Oprócz adresu kod QR zawiera klucz publiczny kanału, dzięki czemu aplikacja sprawdza, czy wideo naprawdę pochodzi z tego kanału. Przy transmisjach z serwera wbudowanego zawiera też adres w sieci lokalnej. Klucz publiczny nie daje możliwości nadawania na kanale, a hasła nigdy nie trafiają do kodu QR.

Z zainstalowanym Liveou kod QR otwiera się w aplikacji, bez niej w przeglądarce.

## Karty kanału

Karta to mały plik `.liveou` wysyłany przez WhatsApp lub e-mail. Po otwarciu kanał otwiera się w aplikacji.

| Karta | Otwiera w |
| --- | --- |
| Karta na żywo | Chwili na żywo |
| Karta początku | Początku transmisji |
| Karta tego miejsca | Miejscu, w którym był nadawca |

Link `liveou.net/NazwaKanalu?t=123` działa jak karta miejsca i otwiera stream 123.

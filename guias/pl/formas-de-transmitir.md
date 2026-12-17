# Sposoby nadawania: z serwerem i bez

Liveou nadaje na pięć sposobów. Wszystkie korzystają z tej samej aplikacji (Liveou Broadcast), a widzowie używają tego samego linku lub kodu QR. Różnica polega na tym, **którędy wideo dociera** do widzów.

| Sposób | Kto może oglądać | Potrzebny internet? | Przez liveou.net? |
| --- | --- | --- | --- |
| 1. Sieć lokalna | Osoby w tej samej sieci Wi-Fi | Nie | Nie |
| 2. Internet, otwarcie automatyczne | Każdy | Tak | Nie |
| 3. Internet, port przekierowany w routerze | Każdy | Tak | Nie |
| 4. Darmowy tunel | Każdy, przez 60 minut | Tak | Nie |
| 5. Serwer liveou.net | Każdy | Tak | Tak |

W sposobach od 1 do 4 serwerem jest samo nadające urządzenie (**serwer wbudowany**). W sposobie 5 punktem spotkań jest liveou.net (**serwer zewnętrzny**).

W każdym przypadku widzowie także udostępniają streamy wideo innym widzom. Dlatego nadające urządzenie nie musi wysyłać całego wideo każdej osobie.

## 1. Sieć lokalna (bez internetu)

Dobre na: kościół, szkołę, wydarzenie, dom, sklep. Działa nawet bez internetu, o ile wszyscy są w tej samej sieci Wi-Fi.

1. W Liveou Broadcast wybierz **Serwer wbudowany (na tym urządzeniu)**.
2. Zostaw **Otwórz na internet** niezaznaczone.
3. Dotknij **Rozpocznij transmisję**.
4. Pokaż **kod QR** albo wyślij adres z pola „Adres dla widzów (ta sama sieć Wi-Fi)”, np. `http://192.168.0.15:8090/MojKanal`.

Osoby w tej samej sieci Wi-Fi otwierają adres w przeglądarce lub w Liveou Player.

## 2. Internet bez serwera: otwarcie automatyczne

Nadające urządzenie staje się dostępne z internetu bez pośrednictwa liveou.net.

1. Wybierz **Serwer wbudowany**.
2. Zaznacz **Otwórz na internet**. Port jest ustawiony na **automatyczny**.
3. Dotknij **Rozpocznij transmisję**.

Aplikacja prosi router o otwarcie portu (działa to w większości domowych routerów). Jeśli się uda, pojawią się dwa adresy: dla internetu i dla tej samej sieci Wi-Fi. Wiersz **Zasięg** mówi, czy otwarcie się powiodło.

Jeśli Zasięg informuje, że nie udało się otworzyć portu, użyj sposobu 3 lub 4.

## 3. Internet bez serwera: przekierowanie portu w routerze

Gdy otwarcie automatyczne nie działa albo wolisz stały port.

1. Wybierz **Serwer wbudowany** i zaznacz **Otwórz na internet**.
2. Dotknij ikony ustawień obok i zmień **automatyczny** na **port**. Wpisz port, na przykład `8090`.
3. W panelu routera znajdź „Przekierowanie portów”, „Port forwarding” lub „Serwer wirtualny” i utwórz regułę:
   - port zewnętrzny: `8090-8091`
   - port wewnętrzny: `8090-8091`
   - adres wewnętrzny: IP nadającego urządzenia (widać go w adresie dla tej samej sieci Wi-Fi, np. `192.168.0.15`)
   - protokół: TCP i UDP
4. Dotknij **Rozpocznij transmisję**.

Wskazówka: w routerze zarezerwuj IP nadającego urządzenia („statyczny DHCP” lub „rezerwacja IP”), żeby reguła działała także po restarcie.

Niektórzy dostawcy nie dają domowi publicznego adresu (CGNAT). Wtedy żaden port się nie otworzy i zostaje sposób 4 lub 5.

## 4. Darmowy tunel (60 minut)

Dla sieci, w których nie można otwierać portów: sieci firmowe, 4G, CGNAT.

1. Wybierz **Serwer wbudowany**.
2. Zaznacz **Brak dostępu z zewnątrz? Utwórz darmowy tunel (60 min)**.
3. Dotknij **Rozpocznij transmisję**.

Adres internetowy jest ważny 60 minut. Potem osoby spoza Wi-Fi przestają odbierać.

## 5. Serwer liveou.net

Najprostszy sposób, żeby dotrzeć do każdego, bez ruszania routera.

1. Wybierz **Serwer zewnętrzny** i zostaw `liveou.net`.
2. Dotknij **Rozpocznij transmisję**.
3. Kanał jest pod adresem `https://liveou.net/MojKanal`.

Opcje:

- **Nie wysyłaj filmów na serwer:** liveou.net tylko przedstawia urządzenia sobie nawzajem, a wideo płynie wyłącznie między nimi. Kto nie połączy się z nikim bezpośrednio, może nic nie odebrać.
- **Cofanie w czasie:** gdy filmy trafiają na serwer, widzowie mogą cofać kanał, a **karta początku** działa.
- Kanały liveou.net mogą wyświetlać reklamy. Premium usuwa reklamy.

Zamiast liveou.net możesz też użyć własnego serwera Liveou: wpisz jego adres w polu serwera zewnętrznego.

## Ten sam kanał na więcej niż jednym urządzeniu

Aby nadawać ten sam kanał raz z telefonu, raz z komputera:

1. Na urządzeniu, które już nadaje, otwórz **Używaj tego kanału na więcej niż jednym urządzeniu** i dotknij **Wygeneruj kod dla innego urządzenia**.
2. Na nowym urządzeniu wpisz kod i dotknij **Autoryzuj**.

Kod jest ważny kilka minut i tylko raz. Naraz nadaje tylko jedno urządzenie; użyj **Przejmij transmisję na tym urządzeniu**, aby zmienić.

## Hasło

Kanał z hasłem ma zaszyfrowane wideo i oglądać go mogą tylko osoby znające hasło. Hasło zostaje na urządzeniach i nie jest wysyłane na serwer. Nigdy nie trafia do kodu QR ani do linku: widzowie wpisują je sami.

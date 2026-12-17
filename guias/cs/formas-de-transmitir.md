# Způsoby vysílání: se serverem a bez něj

Liveou vysílá pěti způsoby. Všechny používají stejnou aplikaci (Liveou Broadcast) a diváci používají stejný odkaz nebo QR kód. Rozdíl je v tom, **jakou cestou video přichází** k divákům.

| Způsob | Kdo může sledovat | Je potřeba internet? | Přes liveou.net? |
| --- | --- | --- | --- |
| 1. Místní síť | Kdo je ve stejné Wi-Fi | Ne | Ne |
| 2. Internet, automatické otevření | Kdokoli | Ano | Ne |
| 3. Internet, port přesměrovaný v routeru | Kdokoli | Ano | Ne |
| 4. Bezplatný tunel | Kdokoli, po dobu 60 minut | Ano | Ne |
| 5. Server liveou.net | Kdokoli | Ano | Ano |

Ve způsobech 1 až 4 je serverem samo vysílající zařízení (**vestavěný server**). Ve způsobu 5 je místem setkání liveou.net (**externí server**).

Ve všech případech diváci také sdílejí streamy videa s ostatními diváky. Proto vysílající zařízení nemusí posílat celé video každému.

## 1. Místní síť (bez internetu)

Vhodné pro: kostel, školu, akci, domov, obchod. Funguje i bez internetu, pokud jsou všichni ve stejné Wi-Fi.

1. V Liveou Broadcast zvolte **Vestavěný server (na tomto zařízení)**.
2. Nechte **Otevřít do internetu** nezaškrtnuté.
3. Klepněte na **Spustit vysílání**.
4. Ukažte **QR kód** nebo pošlete adresu z pole „Adresa pro diváky (stejná Wi-Fi)“, třeba `http://192.168.0.15:8090/MujKanal`.

Kdo je ve stejné Wi-Fi, otevře adresu v prohlížeči nebo v Liveou Player.

## 2. Internet bez serveru: automatické otevření

Vysílající zařízení je dostupné z internetu, aniž by šlo přes liveou.net.

1. Zvolte **Vestavěný server**.
2. Zaškrtněte **Otevřít do internetu**. Port je nastaven na **automatický**.
3. Klepněte na **Spustit vysílání**.

Aplikace požádá router o otevření portu (funguje to u většiny domácích routerů). Pokud se to podaří, objeví se dvě adresy: jedna pro internet a jedna pro stejnou Wi-Fi. Řádek **Dosah** ukazuje, zda otevření proběhlo.

Pokud Dosah hlásí, že otevřít nešlo, použijte způsob 3 nebo 4.

## 3. Internet bez serveru: přesměrování portu v routeru

Když automatické otevření nefunguje, nebo když chcete pevný port.

1. Zvolte **Vestavěný server** a zaškrtněte **Otevřít do internetu**.
2. Klepněte na ikonu nastavení vedle a změňte **automatický** na **port**. Napište port, například `8090`.
3. V rozhraní routeru najděte „Přesměrování portů“, „Port forwarding“ nebo „Virtuální server“ a vytvořte pravidlo:
   - vnější port: `8090-8091`
   - vnitřní port: `8090-8091`
   - vnitřní adresa: IP vysílajícího zařízení (je vidět v adrese pro stejnou Wi-Fi, např. `192.168.0.15`)
   - protokol: TCP a UDP
4. Klepněte na **Spustit vysílání**.

Tip: v routeru si rezervujte IP vysílajícího zařízení („statické DHCP“ nebo „rezervace IP“), aby pravidlo platilo i po restartu.

Někteří poskytovatelé nedávají domácnosti veřejnou adresu (CGNAT). Pak se žádný port neotevře a zbývá způsob 4 nebo 5.

## 4. Bezplatný tunel (60 minut)

Pro sítě, kde nejde otevírat porty: firemní sítě, 4G, CGNAT.

1. Zvolte **Vestavěný server**.
2. Zaškrtněte **Žádný přístup zvenčí? Vytvořit bezplatný tunel (60 min)**.
3. Klepněte na **Spustit vysílání**.

Internetová adresa platí 60 minut. Poté lidé mimo Wi-Fi přestanou přijímat.

## 5. Server liveou.net

Nejjednodušší způsob, jak oslovit kohokoli, bez zásahu do routeru.

1. Zvolte **Externí server** a ponechte `liveou.net`.
2. Klepněte na **Spustit vysílání**.
3. Kanál je na adrese `https://liveou.net/MujKanal`.

Možnosti:

- **Neposílat videa na server:** liveou.net jen představí zařízení navzájem a video jde pouze mezi nimi. Kdo se nedokáže s nikým spojit přímo, nemusí nic přijmout.
- **Návrat v čase:** když se videa posílají na server, diváci mohou kanál přetáčet zpět a **karta začátku** funguje.
- Kanály na liveou.net mohou zobrazovat reklamy. Premium reklamy odstraní.

Místo liveou.net můžete použít i vlastní server Liveou: napište jeho adresu do pole externího serveru.

## Stejný kanál na více zařízeních

Chcete-li vysílat stejný kanál jednou z telefonu, jindy z počítače:

1. Na zařízení, které už vysílá, otevřete **Používat tento kanál na více zařízeních** a klepněte na **Vygenerovat kód pro jiné zařízení**.
2. Na novém zařízení zadejte kód a klepněte na **Autorizovat**.

Kód platí několik minut a jen jednou. Vysílá vždy jen jedno zařízení; ke změně použijte **Převzít vysílání na tomto zařízení**.

## Heslo

Kanál s heslem má šifrované video a vidět ho může jen ten, kdo heslo zná. Heslo zůstává v zařízeních a neposílá se na server. Nikdy není v QR kódu ani v odkazu: diváci ho zadávají sami.

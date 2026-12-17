# Közvetítési módok: szerverrel és anélkül

A Liveou ötféleképpen közvetít. Mindegyik ugyanazt az alkalmazást (Liveou Broadcast) használja, és a nézők ugyanazt a linket vagy QR-kódot használják. A különbség az, hogy **milyen úton jut el a videó** a nézőkhöz.

| Mód | Ki nézheti | Kell internet? | A liveou.net-en át? |
| --- | --- | --- | --- |
| 1. Helyi hálózat | Aki ugyanazon a Wi-Fin van | Nem | Nem |
| 2. Internet, automatikus megnyitás | Bárki | Igen | Nem |
| 3. Internet, a routerben továbbított port | Bárki | Igen | Nem |
| 4. Ingyenes alagút | Bárki, 60 percig | Igen | Nem |
| 5. liveou.net szerver | Bárki | Igen | Igen |

Az 1–4. módban maga a közvetítő eszköz a szerver (**beépített szerver**). Az 5. módban a liveou.net a találkozási pont (**külső szerver**).

Minden esetben a nézők is megosztják a videó streamjeit a többi nézővel. Ezért a közvetítő eszköznek nem kell mindenkinek a teljes videót elküldenie.

## 1. Helyi hálózat (internet nélkül)

Jó: templomba, iskolába, rendezvényre, otthonra, üzletbe. Internet nélkül is működik, ha mindenki ugyanazon a Wi-Fin van.

1. A Liveou Broadcastban válaszd a **Beépített szerver (ezen az eszközön)** lehetőséget.
2. Hagyd bejelöletlenül a **Megnyitás az internet felé** opciót.
3. Koppints a **Közvetítés indítása** gombra.
4. Mutasd meg a **QR-kódot**, vagy küldd el a „Cím a nézőknek (ugyanaz a Wi-Fi)” alatti címet, például `http://192.168.0.15:8090/Csatornam`.

Aki ugyanazon a Wi-Fin van, megnyitja a címet a böngészőben vagy a Liveou Playerben.

## 2. Internet szerver nélkül: automatikus megnyitás

A közvetítő eszköz elérhetővé válik az internetről, a liveou.net nélkül.

1. Válaszd a **Beépített szerver** lehetőséget.
2. Jelöld be a **Megnyitás az internet felé** opciót. A port **automatikus**.
3. Koppints a **Közvetítés indítása** gombra.

Az alkalmazás kéri a routert, hogy nyisson meg egy portot (a legtöbb otthoni routernél működik). Ha sikerül, két cím jelenik meg: egy az internetnek és egy ugyanannak a Wi-Finek. Az **Elérés** sor mutatja, sikerült-e a megnyitás.

Ha az Elérés szerint nem sikerült, használd a 3. vagy 4. módot.

## 3. Internet szerver nélkül: porttovábbítás a routerben

Ha az automatikus megnyitás nem működik, vagy fix portot szeretnél.

1. Válaszd a **Beépített szerver** lehetőséget, és jelöld be a **Megnyitás az internet felé** opciót.
2. Koppints a mellette lévő beállítás ikonra, és állítsd át az **automatikus** értéket **port**-ra. Írj be egy portot, például `8090`.
3. A router felületén keresd a „Porttovábbítás”, „Port forwarding” vagy „Virtuális szerver” menüt, és hozz létre egy szabályt:
   - külső port: `8090-8091`
   - belső port: `8090-8091`
   - belső cím: a közvetítő eszköz IP-címe (látszik a Wi-Fi-címben, például `192.168.0.15`)
   - protokoll: TCP és UDP
4. Koppints a **Közvetítés indítása** gombra.

Tipp: a routerben foglald le a közvetítő eszköz IP-címét („statikus DHCP” vagy „IP-foglalás”), hogy a szabály újraindítás után is érvényes maradjon.

Egyes szolgáltatók nem adnak nyilvános címet az otthonnak (CGNAT). Ilyenkor egyetlen port sem nyílik meg, és a 4. vagy 5. mód marad.

## 4. Ingyenes alagút (60 perc)

Olyan hálózatokhoz, ahol nem lehet portot nyitni: céges hálózatok, 4G, CGNAT.

1. Válaszd a **Beépített szerver** lehetőséget.
2. Jelöld be a **Nincs külső hozzáférés? Ingyenes alagút létrehozása (60 perc)** opciót.
3. Koppints a **Közvetítés indítása** gombra.

Az internetes cím 60 percig érvényes. Utána a Wi-Fin kívüliek már nem kapnak semmit.

## 5. liveou.net szerver

A legegyszerűbb mód bárki elérésére, a router érintése nélkül.

1. Válaszd a **Külső szerver** lehetőséget, és hagyd meg a `liveou.net` értéket.
2. Koppints a **Közvetítés indítása** gombra.
3. A csatorna címe: `https://liveou.net/Csatornam`.

Lehetőségek:

- **Ne küldjön videót a szerverre:** a liveou.net csak bemutatja egymásnak az eszközöket, a videó csak közöttük halad. Aki senkihez sem tud közvetlenül kapcsolódni, lehet, hogy nem kap semmit.
- **Visszatekerés:** ha a videók a szerverre kerülnek, a nézők visszaléphetnek, és a **kezdőkártya** működik.
- A liveou.net csatornái hirdetéseket jeleníthetnek meg. A Premium eltávolítja a hirdetéseket.

A liveou.net helyett saját Liveou-szervert is használhatsz: írd be a címét a külső szerver mezőbe.

## Ugyanaz a csatorna több eszközön

Ha ugyanazt a csatornát hol telefonról, hol számítógépről közvetítenéd:

1. A már közvetítő eszközön nyisd meg **A csatorna használata több eszközön** részt, és koppints a **Kód létrehozása másik eszközhöz** gombra.
2. Az új eszközön írd be a kódot, és koppints az **Engedélyezés** gombra.

A kód néhány percig és csak egyszer érvényes. Egyszerre csak egy eszköz közvetít; váltáshoz használd a **Közvetítés átvétele ezen az eszközön** gombot.

## Jelszó

A jelszavas csatorna videója titkosított, és csak az láthatja, aki ismeri a jelszót. A jelszó az eszközökön marad, és nem kerül a szerverre. Soha nincs benne a QR-kódban vagy a linkben: a nézők maguk írják be.

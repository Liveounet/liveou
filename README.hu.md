# Liveou

[English](README.md) · [Português](README.pt.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Svenska](README.sv.md) · [Čeština](README.cs.md) · **Magyar** · [Ελληνικά](README.el.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [עברית](README.he.md) · [فارسی](README.fa.md) · [اردو](README.ur.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.fil.md) · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

**Élő videó, amelyet a nézők is megosztanak.** Közvetíts telefonról, tévéről vagy számítógépről, szerverrel vagy anélkül, helyi hálózaton vagy az interneten, és nézd bármilyen eszközön, akár böngészőben is.

Ez a tároló a Liveou használati útmutatóit és tesztprogramját tartalmazza. Kód nincs benne: elmagyarázza a használat minden módját, és gyűjti a kipróbálók jelentéseit.

- Weboldal: https://liveou.net
- Súgó: https://liveou.net/help
- WordPress-bővítmény: https://liveou.net/wordpress
- [Közvetítsd az istentiszteletet a meglévő telefonoddal](https://liveou.net/go/church-hu.html)
- [Hozd létre saját élő csatornádat percek alatt](https://liveou.net/go/channel-hu.html)
- [Nyiss meg egy csatornát, és nézd, bárhol is vagy](https://liveou.net/go/watch-hu.html)

## Mit tehetsz

- **Közvetítés szerver nélkül, helyi hálózaton.** A közvetítő eszköz (telefon, tévé vagy számítógép) kiszolgál mindenkit, aki ugyanazon a Wi-Fin néz. Nem kell fiók és internet sem.
- **Közvetítés szerver nélkül, az interneten.** Ugyanaz az eszköz kiszolgálhatja a hálózatodon kívülieket is, a liveou.net nélkül. Három módja van:
  - **Automatikusan:** jelöld be a „Megnyitás az internet felé” lehetőséget, és az alkalmazás magától kéri a routertől a port megnyitását.
  - **Porttovábbítással a routerben:** válassz fix portot az alkalmazásban, és a routerben továbbítsd ezt a portot a közvetítő eszközre.
  - **Ingyenes alagút:** olyan hálózatokhoz, ahol nem lehet portot nyitni; 60 percig tart.
- **Közvetítés a liveou.net-tel.** Használd a Liveou szerverét találkozási pontként, ha nem akarod vagy nem tudod megnyitni a hálózatodat.
- **Nézés telepítés nélkül.** Egy link vagy QR-kód megnyitja a csatornát a böngészőben.
- **Visszatekerés.** A nézők visszaléphetnek a csatornában, amíg a videó tárolva van.
- **Folyamatos csatorna.** Egy csatorna napokig adásban maradhat; a képernyő mutatja, mióta.
- **A csatorna a saját weboldaladon.** A WordPress-bővítménnyel vagy egy rövid kóddal.
- **Jelszavas védelem.** A csatorna csak annak nyílik meg, aki tudja a jelszót.

## Alkalmazások

Két alkalmazás, 31 nyelven:

- **Liveou Player**: nézéshez.
- **Liveou Broadcast**: közvetítéshez (és nézéshez is).

| Platform | Letöltés |
| --- | --- |
| Android (telefon és tablet) | [Player](https://liveou.net/dl/Liveou_Player_Android) · [Broadcast](https://liveou.net/dl/Liveou_Broadcast_Android) |
| Android TV és Google TV | Ugyanazok az Android-alkalmazások, a tévé áruházából |
| iPhone és iPad | [Player](https://liveou.net/dl/Liveou_Player_iOS) · [Broadcast](https://liveou.net/dl/Liveou_Broadcast_iOS) |
| Mac, Windows és Linux | https://liveou.net |
| Böngésző | Nyisd meg: `liveou.net/CsatornaNev` |
| WordPress | https://liveou.net/wordpress |

## Kezdés 2 perc alatt

**Nézés:** nyisd meg a https://liveou.net/TestChannel44 oldalt a böngészőben. Ez egy éjjel-nappal adó tesztcsatorna.

**Közvetítés:**

1. Telepítsd a Liveou Broadcastot.
2. Válassz csatornanevet és kamerát (vagy az eszköz képernyőjét).
3. Válassz szervert: **beépített** (maga az eszköz, a helyi hálózathoz és az internethez is) vagy **külső** (liveou.net).
4. Koppints a **Közvetítés indítása** gombra.
5. Mutasd meg a **QR-kódot**, vagy küldd el a linket a nézőknek.

## Útmutatók

- [Közvetítési módok: szerverrel és anélkül](guias/hu/formas-de-transmitir.md)
- [Android és Android TV](guias/hu/android.md)
- [iPhone és iPad](guias/hu/iphone.md)
- [Mac, Windows és Linux](guias/hu/computador.md)
- [Nézés böngészőben és QR-kód](guias/hu/navegador.md)
- [WordPress és kód weboldalakhoz](guias/hu/sites.md)

## Próbáld ki, és meséld el, hogy ment

Használd a Liveou-t, ahogy szeretnéd: nincs kötelező forgatókönyv és nincs fix időpont. A legtöbbet az segít, ha megtudjuk, hogyan viselkedik sok nézővel, különböző hálózatokon és eszközökön, szerverrel és anélkül.

- [Tesztötletek](testes/hu/ideias.md): olyan helyzetek, amelyeket még kevéssé ismerünk, ha kiindulópontot szeretnél.
- [Hogyan jelents](testes/hu/como-relatar.md): mit írj bele, hogy a jelentés hasznos legyen.

Hiba vagy teszteredmény jelentéséhez nyiss egy *issue*-t az egyik sablonnal. Kérdésekhez és ötletekhez használd a *Discussions* fület.

**Soha ne tegyél közzé jelentésben csatornajelszót, Premium kódot vagy párosítási kódot.**

## Nyelvek

Ez az oldal az alkalmazás 31 nyelvén elérhető. Az útmutatók a `guias/` mappában vannak, nyelvenként egy almappában.

[English](README.md) · [Português](README.pt.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Svenska](README.sv.md) · [Čeština](README.cs.md) · **Magyar** · [Ελληνικά](README.el.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [עברית](README.he.md) · [فارسی](README.fa.md) · [اردو](README.ur.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.fil.md) · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

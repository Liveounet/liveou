# Nézés böngészőben és QR-kód

A nézéshez semmit sem kell telepíteni.

## Címmel

- liveou.net csatornák: `https://liveou.net/CsatornaNev`, vagy írd be a nevet a [liveou.net](https://liveou.net) oldalon.
- Beépített szerver csatornái: a közvetítő eszköz által mutatott cím, például `http://192.168.0.15:8090/CsatornaNev`.

Működik Chrome-ban, Safariban, Firefoxban és Edge-ben, számítógépen és telefonon. Nézés közben a böngésző is megosztja a videó streamjeit más nézőkkel; a weboldal lejátszójában ez kikapcsolható a videó sarkában lévő vezérlővel.

**Nincs hang?** A böngészők csak egy, az oldalra tett koppintás után játszanak le hangot. Koppints a hang gombra.

## QR-kóddal

Aki közvetít, koppint a **QR-kód** gombra, és megmutatja a képernyőt. A nézők ráirányítják a telefon kameráját, és megnyitják a linket.

- **Élő:** az élő pillanatnál nyitja meg a csatornát.
- **Az elejétől:** a közvetítés elejétől nyitja meg, ha a videó tárolva van.
- A lejátszóban a **QR-kód** gomb annak a pontnak a QR-kódját készíti el, amelyet éppen nézel.

A cím mellett a QR-kód a csatorna nyilvános kulcsát is tartalmazza, hogy az alkalmazás ellenőrizhesse: a videó tényleg attól a csatornától jön. Beépített szerveres közvetítésnél a helyi hálózati címet is tartalmazza. A nyilvános kulcs nem ad jogot a csatornán való közvetítéshez, jelszó pedig soha nem kerül a QR-kódba.

Telepített Liveou esetén a QR-kód az alkalmazásban nyílik meg, nélküle a böngészőben.

## Csatornakártyák

A kártya egy kis `.liveou` fájl, amelyet WhatsAppon vagy e-mailben küldenek. Megnyitásakor a csatorna megnyílik az alkalmazásban.

| Kártya | Itt nyílik meg |
| --- | --- |
| Élő kártya | Az élő pillanatnál |
| Kezdőkártya | A közvetítés elején |
| Ennek a pontnak a kártyája | Ahol a küldő éppen nézte |

A `liveou.net/CsatornaNev?t=123` link ugyanazt teszi, mint egy pontkártya, és a 123. streamnél nyílik meg.

# Sledování v prohlížeči a QR kód

Ke sledování není potřeba nic instalovat.

## Přes adresu

- Kanály liveou.net: `https://liveou.net/NazevKanalu`, nebo napište název na [liveou.net](https://liveou.net).
- Kanály na vestavěném serveru: adresa, kterou ukazuje vysílající zařízení, např. `http://192.168.0.15:8090/NazevKanalu`.

Funguje v Chrome, Safari, Firefoxu a Edge, na počítači i telefonu. Během sledování prohlížeč také sdílí streamy videa s ostatními diváky; v přehrávači na webu to lze vypnout ovládacím prvkem v rohu videa.

**Bez zvuku?** Prohlížeče přehrají zvuk až po klepnutí na stránku. Klepněte na tlačítko zvuku.

## Přes QR kód

Kdo vysílá, klepne na **QR kód** a ukáže obrazovku. Diváci na něj namíří fotoaparát telefonu a otevřou odkaz.

- **Živě:** otevře kanál v živém okamžiku.
- **Od začátku:** otevře od začátku vysílání, pokud je video uložené.
- V přehrávači tlačítko **QR kód** vytvoří QR kód přesného místa, které sledujete.

Kromě adresy obsahuje QR kód veřejný klíč kanálu, aby aplikace ověřila, že video skutečně pochází z toho kanálu. U vysílání přes vestavěný server obsahuje i adresu v místní síti. Veřejný klíč nedává oprávnění na kanálu vysílat a hesla v QR kódu nikdy nejsou.

S nainstalovaným Liveou se QR kód otevře v aplikaci, bez ní v prohlížeči.

## Karty kanálu

Karta je malý soubor `.liveou` poslaný přes WhatsApp nebo e-mail. Po otevření se kanál otevře v aplikaci.

| Karta | Otevře se v |
| --- | --- |
| Živá karta | Živém okamžiku |
| Karta začátku | Začátku vysílání |
| Karta tohoto místa | Místě, kde byl odesílatel |

Odkaz `liveou.net/NazevKanalu?t=123` funguje jako karta místa a otevře stream 123.

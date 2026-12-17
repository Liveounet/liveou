# Vizionare în browser și cod QR

Pentru vizionare nu trebuie instalat nimic.

## Prin adresă

- Canale liveou.net: `https://liveou.net/NumeCanal`, sau scrie numele pe [liveou.net](https://liveou.net).
- Canale de pe un server intern: adresa afișată de dispozitivul care transmite, de exemplu `http://192.168.0.15:8090/NumeCanal`.

Funcționează în Chrome, Safari, Firefox și Edge, pe computer și telefon. În timp ce te uiți, browserul distribuie și el stream-uri ale videoclipului către alți spectatori; în playerul site-ului poți opri asta din controlul din colțul videoclipului.

**Fără sunet?** Browserele redau sunetul doar după o atingere pe pagină. Atinge butonul de sunet.

## Prin cod QR

Cine transmite atinge **Cod QR** și arată ecranul. Spectatorii îndreaptă camera telefonului spre el și deschid linkul.

- **În direct:** deschide canalul în momentul live.
- **De la început:** deschide de la începutul transmisiei, dacă videoclipul este păstrat.
- În player, butonul **Cod QR** creează codul QR al momentului exact pe care îl urmărești.

Pe lângă adresă, codul QR conține cheia publică a canalului, ca aplicația să verifice că videoclipul vine chiar de la acel canal. La transmisiile cu server intern conține și adresa din rețeaua locală. Cheia publică nu dă acces la transmisie pe canal, iar parolele nu apar niciodată în codul QR.

Cu Liveou instalat, codul QR se deschide în aplicație; fără ea, în browser.

## Cardurile canalului

Un card este un mic fișier `.liveou` trimis pe WhatsApp sau e-mail. La deschidere, canalul se deschide în aplicație.

| Card | Se deschide la |
| --- | --- |
| Card live | Momentul live |
| Card de început | Începutul transmisiei |
| Cardul acestui moment | Momentul la care era expeditorul |

Linkul `liveou.net/NumeCanal?t=123` face același lucru ca un card de moment și se deschide la stream-ul 123.

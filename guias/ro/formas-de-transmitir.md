# Moduri de a transmite: cu și fără server

Liveou transmite în cinci moduri. Toate folosesc aceeași aplicație (Liveou Broadcast), iar spectatorii folosesc același link sau cod QR. Diferența este **pe ce drum ajunge videoclipul** la cei care se uită.

| Mod | Cine poate urmări | Trebuie internet? | Trece prin liveou.net? |
| --- | --- | --- | --- |
| 1. Rețea locală | Cei din aceeași rețea Wi-Fi | Nu | Nu |
| 2. Internet, deschidere automată | Oricine | Da | Nu |
| 3. Internet, port redirecționat în router | Oricine | Da | Nu |
| 4. Tunel gratuit | Oricine, timp de 60 de minute | Da | Nu |
| 5. Server liveou.net | Oricine | Da | Da |

În modurile 1–4, dispozitivul care transmite este chiar serverul (**server intern**). În modul 5, liveou.net este punctul de întâlnire (**server extern**).

În toate cazurile, spectatorii distribuie și ei stream-uri ale videoclipului către ceilalți spectatori. De aceea dispozitivul care transmite nu trebuie să trimită videoclipul întreg fiecărei persoane.

## 1. Rețea locală (fără internet)

Potrivit pentru: biserică, școală, eveniment, acasă, magazin. Funcționează chiar și fără internet, dacă toți sunt în aceeași rețea Wi-Fi.

1. În Liveou Broadcast, alege **Server intern (pe acest dispozitiv)**.
2. Lasă **Deschide către internet** nebifat.
3. Atinge **Pornește transmisia**.
4. Arată **codul QR** sau trimite adresa afișată la „Adresă pentru spectatori (același Wi-Fi)”, ceva de genul `http://192.168.0.15:8090/CanalulMeu`.

Cei din aceeași rețea Wi-Fi deschid adresa în browser sau în Liveou Player.

## 2. Internet fără server: deschidere automată

Dispozitivul care transmite devine accesibil de pe internet fără să treacă prin liveou.net.

1. Alege **Server intern**.
2. Bifează **Deschide către internet**. Portul este pe **automat**.
3. Atinge **Pornește transmisia**.

Aplicația îi cere routerului să deschidă un port (funcționează la majoritatea routerelor de casă). Dacă reușește, apar două adrese: una pentru internet și una pentru aceeași rețea Wi-Fi. Linia **Acoperire** arată dacă deschiderea a reușit.

Dacă Acoperirea spune că nu s-a putut deschide, folosește modul 3 sau 4.

## 3. Internet fără server: redirecționarea unui port în router

Când deschiderea automată nu funcționează sau preferi un port fix.

1. Alege **Server intern** și bifează **Deschide către internet**.
2. Atinge pictograma de reglaj de alături și schimbă **automat** în **port**. Scrie un port, de exemplu `8090`.
3. În panoul routerului caută „Redirecționare porturi”, „Port forwarding” sau „Server virtual” și creează o regulă:
   - port extern: `8090-8091`
   - port intern: `8090-8091`
   - adresă internă: IP-ul dispozitivului care transmite (apare în adresa pentru același Wi-Fi, de exemplu `192.168.0.15`)
   - protocol: TCP și UDP
4. Atinge **Pornește transmisia**.

Sfat: în router, rezervă IP-ul dispozitivului care transmite („DHCP static” sau „Rezervare IP”), ca regula să rămână valabilă după o repornire.

Unii furnizori nu dau locuinței o adresă publică (CGNAT). În acest caz niciun port nu se deschide, iar soluția este modul 4 sau 5.

## 4. Tunel gratuit (60 de minute)

Pentru rețelele care nu permit deschiderea porturilor: rețele de firmă, 4G, CGNAT.

1. Alege **Server intern**.
2. Bifează **Fără acces din exterior? Creează un tunel gratuit (60 min)**.
3. Atinge **Pornește transmisia**.

Adresa pentru internet este valabilă 60 de minute. După aceea, cei din afara Wi-Fi-ului nu mai primesc nimic.

## 5. Server liveou.net

Cel mai simplu mod de a ajunge la oricine, fără să atingi routerul.

1. Alege **Server extern** și păstrează `liveou.net`.
2. Atinge **Pornește transmisia**.
3. Canalul se află la `https://liveou.net/CanalulMeu`.

Opțiuni:

- **Nu trimite videoclipuri la server:** liveou.net doar prezintă dispozitivele unele altora, iar videoclipul circulă numai între ele. Cine nu se poate conecta direct cu nimeni s-ar putea să nu primească nimic.
- **Întoarcere în timp:** când videoclipurile sunt trimise la server, spectatorii pot derula înapoi, iar **cardul de început** funcționează.
- Canalele liveou.net pot afișa reclame. Premium elimină reclamele.

Poți folosi și propriul server Liveou în locul liveou.net: scrie adresa lui în câmpul serverului extern.

## Același canal pe mai multe dispozitive

Ca să transmiți același canal uneori de pe telefon, alteori de pe computer:

1. Pe dispozitivul care transmite deja, deschide **Folosește acest canal pe mai multe dispozitive** și atinge **Generează cod pentru alt dispozitiv**.
2. Pe dispozitivul nou, scrie codul și atinge **Autorizează**.

Codul este valabil câteva minute și o singură dată. Transmite un singur dispozitiv odată; folosește **Preia transmisia pe acest dispozitiv** pentru a schimba.

## Parolă

Un canal cu parolă are videoclipul criptat și doar cine știe parola îl poate vedea. Parola rămâne pe dispozitive și nu este trimisă la server. Nu apare niciodată în codul QR sau în link: spectatorii o scriu singuri.

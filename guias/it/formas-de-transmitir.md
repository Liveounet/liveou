# Modi di trasmettere: con e senza server

Liveou trasmette in cinque modi. Tutti usano la stessa app (Liveou Broadcast) e chi guarda usa lo stesso link o codice QR. La differenza è **da dove arriva il video** a chi guarda.

| Modo | Chi può guardare | Serve internet? | Passa da liveou.net? |
| --- | --- | --- | --- |
| 1. Rete locale | Chi è sulla stessa Wi-Fi | No | No |
| 2. Internet, apertura automatica | Chiunque | Sì | No |
| 3. Internet, porta inoltrata nel router | Chiunque | Sì | No |
| 4. Tunnel gratuito | Chiunque, per 60 minuti | Sì | No |
| 5. Server liveou.net | Chiunque | Sì | Sì |

Nei modi da 1 a 4 il dispositivo che trasmette è esso stesso il server (**server interno**). Nel modo 5 liveou.net è il punto d'incontro (**server esterno**).

In tutti i casi chi guarda condivide anche stream del video con gli altri spettatori. Per questo il dispositivo che trasmette non deve inviare il video intero a ciascuno.

## 1. Rete locale (senza internet)

Ideale per: chiesa, scuola, eventi, casa, negozio. Funziona anche senza internet, purché tutti siano sulla stessa Wi-Fi.

1. In Liveou Broadcast scegli **Server interno (su questo dispositivo)**.
2. Lascia **Apri a internet** non spuntato.
3. Tocca **Avvia trasmissione**.
4. Mostra il **codice QR** o invia l'indirizzo che appare in "Indirizzo per gli spettatori (stesso Wi-Fi)", tipo `http://192.168.0.15:8090/MioCanale`.

Chi è sulla stessa Wi-Fi apre l'indirizzo nel browser o in Liveou Player.

## 2. Internet senza server: apertura automatica

Il dispositivo che trasmette diventa raggiungibile da internet senza passare da liveou.net.

1. Scegli **Server interno**.
2. Spunta **Apri a internet**. La porta è su **automatica**.
3. Tocca **Avvia trasmissione**.

L'app chiede al router di aprire una porta (funziona con la maggior parte dei router domestici). Se riesce, compaiono due indirizzi: uno per internet e uno per la stessa Wi-Fi. La riga **Portata** dice se l'apertura è riuscita.

Se la Portata dice che non è stato possibile aprire, usa il modo 3 o 4.

## 3. Internet senza server: inoltrare una porta del router

Per quando l'apertura automatica non funziona, o se preferisci una porta fissa.

1. Scegli **Server interno** e spunta **Apri a internet**.
2. Tocca l'icona di regolazione accanto e cambia **automatica** in **porta**. Scrivi una porta, per esempio `8090`.
3. Nel pannello del router cerca "Inoltro porte", "Port forwarding" o "Virtual server" e crea una regola:
   - porta esterna: `8090-8091`
   - porta interna: `8090-8091`
   - indirizzo interno: l'IP del dispositivo che trasmette (compare nell'indirizzo della stessa Wi-Fi, per esempio `192.168.0.15`)
   - protocollo: TCP e UDP
4. Tocca **Avvia trasmissione**.

Consiglio: nel router riserva l'IP del dispositivo che trasmette ("DHCP statico" o "Prenotazione IP"), così la regola resta valida dopo un riavvio.

Alcuni operatori non danno alla casa un indirizzo pubblico (CGNAT). In quel caso nessuna porta si apre e la soluzione è il modo 4 o 5.

## 4. Tunnel gratuito (60 minuti)

Per reti che non permettono di aprire porte: reti aziendali, 4G, CGNAT.

1. Scegli **Server interno**.
2. Spunta **Nessun accesso esterno? Crea un tunnel gratuito (60 min)**.
3. Tocca **Avvia trasmissione**.

L'indirizzo per internet vale 60 minuti. Dopo, chi è fuori dalla Wi-Fi smette di ricevere.

## 5. Server liveou.net

Il modo più semplice per raggiungere chiunque, senza toccare il router.

1. Scegli **Server esterno** e lascia `liveou.net`.
2. Tocca **Avvia trasmissione**.
3. Il canale è su `https://liveou.net/MioCanale`.

Opzioni:

- **Non inviare video al server:** liveou.net si limita a presentare i dispositivi tra loro, e il video passa solo tra di essi. Chi non riesce a collegarsi direttamente a nessuno potrebbe non riceverlo.
- **Tornare indietro:** con i video inviati al server, chi guarda può riavvolgere il canale e la **scheda dell'inizio** funziona.
- I canali di liveou.net possono mostrare pubblicità. Premium la toglie.

Puoi anche usare un tuo server Liveou al posto di liveou.net: scrivi il suo indirizzo nel campo del server esterno.

## Usare lo stesso canale su più dispositivi

Per trasmettere lo stesso canale a volte dal telefono e a volte dal computer:

1. Sul dispositivo che già trasmette apri **Usa questo canale su più dispositivi** e tocca **Genera codice per un altro dispositivo**.
2. Sul nuovo dispositivo scrivi il codice e tocca **Autorizza**.

Il codice vale pochi minuti e una sola volta. Trasmette un solo dispositivo alla volta; usa **Prendi la trasmissione su questo dispositivo** per cambiare.

## Password

Un canale con password ha il video cifrato e solo chi conosce la password può vederlo. La password resta sui dispositivi e non viene inviata al server. Non va mai nel codice QR né nel link: chi guarda la digita.

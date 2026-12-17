# Guardare nel browser e codice QR

Per guardare non serve installare nulla.

## Con l'indirizzo

- Canali di liveou.net: `https://liveou.net/NomeCanale`, oppure scrivi il nome su [liveou.net](https://liveou.net).
- Canali di un server interno: l'indirizzo mostrato dal dispositivo che trasmette, per esempio `http://192.168.0.15:8090/NomeCanale`.

Funziona in Chrome, Safari, Firefox ed Edge, su computer e telefono. Mentre guardi, il browser condivide anche stream del video con altri spettatori; nel player del sito si può disattivare con il controllo nell'angolo del video.

**Niente audio?** I browser riproducono l'audio solo dopo un tocco sulla pagina. Tocca il pulsante dell'audio.

## Con il codice QR

Chi trasmette tocca **Codice QR** e mostra lo schermo. Chi guarda inquadra con la fotocamera del telefono e apre il link.

- **In diretta:** apre il canale nel momento in diretta.
- **Dall'inizio:** apre dall'inizio della trasmissione, se il video è conservato.
- Nel player, il pulsante **Codice QR** crea il QR del punto esatto che stai guardando.

Oltre all'indirizzo, il QR contiene la chiave pubblica del canale, così l'app verifica che il video venga davvero da quel canale. Per le trasmissioni con server interno contiene anche l'indirizzo della rete locale. La chiave pubblica non permette di trasmettere sul canale, e le password non vanno mai nel QR.

Con Liveou installato, il QR si apre nell'app. Senza app, si apre nel browser.

## Schede del canale

Una scheda è un piccolo file `.liveou` inviato via WhatsApp o e-mail. Aprendolo, il canale si apre nell'app.

| Scheda | Si apre su |
| --- | --- |
| Scheda in diretta | Il momento in diretta |
| Scheda dell'inizio | L'inizio della trasmissione |
| Scheda di questo punto | Il punto in cui era chi l'ha inviata |

Il link `liveou.net/NomeCanale?t=123` fa la stessa cosa di una scheda di un punto, e apre allo stream 123.

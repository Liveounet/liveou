# Assistir pelo navegador e QR code

Para assistir não é preciso instalar nada.

## Pelo endereço

- Canais do liveou.net: `https://liveou.net/NomeDoCanal`, ou digite o nome em [liveou.net](https://liveou.net).
- Canais de um servidor interno: o endereço que o aparelho que transmite mostra, por exemplo `http://192.168.0.15:8090/NomeDoCanal`.

Funciona no Chrome, no Safari, no Firefox e no Edge, no computador e no celular. Enquanto assiste, o navegador também compartilha streams do vídeo com outros espectadores; no player do site isso pode ser desligado pelo controle no canto do vídeo.

**Sem som?** Os navegadores só tocam com som depois de um toque na página. Toque no botão de som.

## Pelo QR code

Quem transmite toca em **QR code** e mostra a tela. Quem assiste aponta a câmera do celular e abre o link.

- **Ao vivo:** abre o canal no momento ao vivo.
- **Do início:** abre desde o começo da transmissão, se o vídeo estiver guardado.
- No player, o botão **QR code** gera o QR do ponto exato que você está assistindo.

O QR leva, além do endereço, a chave pública do canal, para o app conferir que o vídeo vem mesmo daquele canal. Em transmissões pelo servidor interno ele leva também o endereço da rede local. A chave pública não dá acesso para transmitir no canal, e senhas nunca vão no QR.

Com o Liveou instalado, o QR abre no app. Sem o app, abre no navegador.

## Cartões do canal

Um cartão é um arquivo `.liveou` pequeno, enviado pelo WhatsApp ou por e-mail. Ao abrir, o canal abre no app.

| Cartão | Abre em |
| --- | --- |
| Cartão ao vivo | O momento ao vivo |
| Cartão do início | O começo da transmissão |
| Cartão deste ponto | O ponto em que estava quem enviou |

O link `liveou.net/NomeDoCanal?t=123` faz o mesmo que um cartão de ponto, abrindo no trecho 123.

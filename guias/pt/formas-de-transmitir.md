# Formas de transmitir: com e sem servidor

O Liveou transmite de quatro jeitos. Todos usam o mesmo aplicativo (Liveou Broadcast) e quem assiste usa o mesmo link ou QR code. A diferença é **por onde o vídeo chega** a quem está assistindo.

| Forma | Quem consegue assistir | Precisa de internet? | Passa pelo liveou.net? |
| --- | --- | --- | --- |
| 1. Rede local | Quem está no mesmo Wi-Fi | Não | Não |
| 2. Internet, abertura automática | Qualquer pessoa | Sim | Não |
| 3. Internet, porta redirecionada no roteador | Qualquer pessoa | Sim | Não |
| 4. Túnel gratuito | Qualquer pessoa, por 60 minutos | Sim | Não |
| 5. Servidor liveou.net | Qualquer pessoa | Sim | Sim |

Nas formas 1 a 4 o próprio aparelho que transmite é o servidor (**servidor interno**). Na forma 5 o liveou.net é o ponto de encontro (**servidor externo**).

Em todas elas, quem assiste também compartilha streams do vídeo com os outros espectadores. Por isso o aparelho que transmite não precisa enviar o vídeo inteiro para cada pessoa.

## 1. Rede local (sem internet)

Bom para: igreja, escola, evento, casa, loja. Funciona até sem internet, desde que todos estejam no mesmo Wi-Fi.

1. No Liveou Broadcast, escolha **Servidor interno (neste aparelho)**.
2. Deixe **Abrir para a internet** desmarcado.
3. Toque em **Iniciar transmissão**.
4. Mostre o **QR code** ou envie o endereço que aparece em "Endereço para quem assiste (mesmo Wi-Fi)", algo como `http://192.168.0.15:8090/MeuCanal`.

Quem estiver no mesmo Wi-Fi abre o endereço no navegador ou no Liveou Player.

## 2. Internet sem servidor: abertura automática

O aparelho que transmite fica acessível pela internet sem passar pelo liveou.net.

1. Escolha **Servidor interno**.
2. Marque **Abrir para a internet**. A porta fica em **automática**.
3. Toque em **Iniciar transmissão**.

O aplicativo pede ao roteador que abra uma porta (isso funciona na maioria dos roteadores domésticos). Se der certo, aparecem dois endereços: um para a internet e outro para o mesmo Wi-Fi. A linha **Alcance** diz se a abertura funcionou.

Se o Alcance disser que não foi possível abrir, use a forma 3 ou a 4.

## 3. Internet sem servidor: redirecionando uma porta do roteador

Para quando a abertura automática não funciona, ou quando você prefere uma porta fixa.

1. Escolha **Servidor interno** e marque **Abrir para a internet**.
2. Toque no ícone de ajuste ao lado e troque **automática** por **porta**. Digite uma porta, por exemplo `8090`.
3. No painel do seu roteador, procure "Redirecionamento de portas", "Port forwarding" ou "Servidor virtual" e crie uma regra:
   - porta externa: `8090-8091`
   - porta interna: `8090-8091`
   - endereço interno: o IP do aparelho que transmite (aparece no endereço do mesmo Wi-Fi, por exemplo `192.168.0.15`)
   - protocolo: TCP e UDP
4. Toque em **Iniciar transmissão**.

Dica: no roteador, reserve o IP do aparelho que transmite (opção "DHCP estático" ou "Reserva de IP"), para a regra continuar valendo depois que ele reiniciar.

Algumas operadoras não entregam um endereço público para a casa (rede com CGNAT). Nesse caso nenhuma porta abre, e a saída é a forma 4 ou a 5.

## 4. Túnel gratuito (60 minutos)

Para redes que não deixam abrir portas: redes de empresa, 4G, CGNAT.

1. Escolha **Servidor interno**.
2. Marque **Sem acesso externo? Montar túnel gratuito (60 min)**.
3. Toque em **Iniciar transmissão**.

O endereço para a internet vale por 60 minutos. Depois disso, quem está fora do Wi-Fi para de receber.

## 5. Servidor liveou.net

O jeito mais simples para alcançar qualquer pessoa, sem mexer no roteador.

1. Escolha **Servidor externo** e deixe `liveou.net`.
2. Toque em **Iniciar transmissão**.
3. O canal fica em `https://liveou.net/MeuCanal`.

Opções:

- **Não enviar vídeos para o servidor:** o liveou.net só apresenta os aparelhos uns aos outros, e o vídeo passa só entre eles. Quem não consegue se ligar direto a ninguém pode não receber.
- **Voltar no tempo:** com os vídeos enviados ao servidor, quem assiste consegue recuar no canal e o **cartão do início** funciona.
- Canais do liveou.net podem mostrar anúncios. O Premium tira os anúncios.

Também dá para usar o seu próprio servidor Liveou no lugar do liveou.net: digite o endereço dele no campo do servidor externo.

## Usar o mesmo canal em mais de um aparelho

Para transmitir o mesmo canal ora do celular, ora do computador:

1. No aparelho que já transmite, abra **Usar este canal em mais de um aparelho** e toque em **Gerar código para outro aparelho**.
2. No aparelho novo, digite o código e toque em **Autorizar**.

O código vale por alguns minutos e uma vez só. Só um aparelho transmite por vez; use **Assumir a transmissão neste aparelho** para trocar.

## Senha

Um canal com senha tem o vídeo criptografado, e só quem sabe a senha consegue ver. A senha fica nos aparelhos e não é enviada ao servidor. Ela nunca vai no QR code nem no link: quem assiste digita.

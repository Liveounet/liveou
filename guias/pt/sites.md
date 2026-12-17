# WordPress e código para sites

## WordPress

1. Baixe o plugin em [liveou.net/wordpress](https://liveou.net/wordpress) (arquivo `liveou-player.zip`, não descompacte).
2. No painel: **Plugins → Adicionar novo → Enviar plugin**, escolha o arquivo e clique em **Instalar agora** e **Ativar**.
3. Numa página ou post, adicione um bloco **Shortcode** com:

```
[liveou channel="NomeDoCanal"]
```

Opções mais usadas:

| Opção | Exemplo | O que faz |
| --- | --- | --- |
| `width` | `width="100%"` | Largura em pixels ou % |
| `height` | `height="360"` | Altura em pixels |
| `ratio` | `ratio="9:16"` | Formato do vídeo |
| `sticky` | `sticky="0"` | Desliga a janelinha no canto ao rolar |
| `corner` | `corner="bottom-left"` | Canto da janelinha |
| `muted` | `muted="1"` | Começa sem som |
| `server` | `server="meuservidor.com:8000"` | Outro servidor Liveou |

Quando o visitante rola a página e o vídeo sai da tela, ele continua tocando pequeno num canto, com um × para fechar.

A página do plugin tem todas as opções e a solução dos problemas mais comuns.

## Qualquer site (HTML)

Cole na página e troque o nome do canal:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="NomeDoCanal" controls></liveou-player>
```

Os visitantes assistem direto no navegador e compartilham o vídeo uns com os outros: o seu site não gasta banda com o vídeo.

**Site com https (cadeado):** o servidor do canal também precisa ter https. Um servidor só com IP e porta é bloqueado pelos navegadores dentro de um site https.

**Sem anúncios no seu site:** o Premium para sites tira os anúncios do player para todos os visitantes. Coloque o código no atributo `site-code` (HTML) ou `code` (WordPress).

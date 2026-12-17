# WordPress y código para sitios

## WordPress

1. Descarga el plugin en [liveou.net/wordpress](https://liveou.net/wordpress) (archivo `liveou-player.zip`, no lo descomprimas).
2. En el panel: **Plugins → Añadir nuevo → Subir plugin**, elige el archivo y haz clic en **Instalar ahora** y **Activar**.
3. En una página o entrada, añade un bloque **Shortcode** con:

```
[liveou channel="NombreDelCanal"]
```

Opciones más usadas:

| Opción | Ejemplo | Qué hace |
| --- | --- | --- |
| `width` | `width="100%"` | Ancho en píxeles o % |
| `height` | `height="360"` | Alto en píxeles |
| `ratio` | `ratio="9:16"` | Formato del video |
| `sticky` | `sticky="0"` | Desactiva la ventanita en la esquina al desplazar |
| `corner` | `corner="bottom-left"` | Esquina de la ventanita |
| `muted` | `muted="1"` | Empieza sin sonido |
| `server` | `server="miservidor.com:8000"` | Otro servidor Liveou |

Cuando el visitante desplaza la página y el video sale de la pantalla, sigue reproduciéndose pequeño en una esquina, con una × para cerrarlo.

La página del plugin tiene todas las opciones y la solución de los problemas más comunes.

## Cualquier sitio (HTML)

Pega esto en la página y cambia el nombre del canal:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="NombreDelCanal" controls></liveou-player>
```

Los visitantes miran directo en el navegador y comparten el video entre sí: tu sitio no gasta ancho de banda con el video.

**Sitio con https (candado):** el servidor del canal también necesita https. Un servidor solo con IP y puerto es bloqueado por los navegadores dentro de un sitio https.

**Sin anuncios en tu sitio:** el Premium para sitios quita los anuncios del reproductor para todos los visitantes. Pon el código en el atributo `site-code` (HTML) o `code` (WordPress).

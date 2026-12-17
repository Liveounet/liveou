# Mirar en el navegador y código QR

Para mirar no hace falta instalar nada.

## Por la dirección

- Canales de liveou.net: `https://liveou.net/NombreDelCanal`, o escribe el nombre en [liveou.net](https://liveou.net).
- Canales de un servidor interno: la dirección que muestra el dispositivo que transmite, por ejemplo `http://192.168.0.15:8090/NombreDelCanal`.

Funciona en Chrome, Safari, Firefox y Edge, en computadora y celular. Mientras miras, el navegador también comparte streams del video con otros espectadores; en el reproductor del sitio esto se puede desactivar con el control de la esquina del video.

**¿Sin sonido?** Los navegadores solo reproducen sonido después de un toque en la página. Toca el botón de sonido.

## Por código QR

Quien transmite toca **Código QR** y muestra la pantalla. Quien mira apunta la cámara del celular y abre el enlace.

- **En vivo:** abre el canal en el momento en vivo.
- **Desde el inicio:** abre desde el comienzo de la transmisión, si el video está guardado.
- En el reproductor, el botón **Código QR** genera el QR del punto exacto que estás mirando.

Además de la dirección, el QR lleva la clave pública del canal, para que la aplicación compruebe que el video viene realmente de ese canal. En transmisiones por el servidor interno también lleva la dirección de la red local. La clave pública no da acceso para transmitir en el canal, y las contraseñas nunca van en el QR.

Con Liveou instalado, el QR abre en la aplicación. Sin la aplicación, abre en el navegador.

## Tarjetas del canal

Una tarjeta es un archivo `.liveou` pequeño, enviado por WhatsApp o por correo. Al abrirlo, el canal se abre en la aplicación.

| Tarjeta | Abre en |
| --- | --- |
| Tarjeta en vivo | El momento en vivo |
| Tarjeta del inicio | El comienzo de la transmisión |
| Tarjeta de este punto | El punto donde estaba quien la envió |

El enlace `liveou.net/NombreDelCanal?t=123` hace lo mismo que una tarjeta de punto, y abre en el stream 123.

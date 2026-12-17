# Formas de transmitir: con y sin servidor

Liveou transmite de cinco maneras. Todas usan la misma aplicación (Liveou Broadcast) y quien mira usa el mismo enlace o código QR. La diferencia es **por dónde llega el video** a quien está mirando.

| Forma | Quién puede mirar | ¿Necesita internet? | ¿Pasa por liveou.net? |
| --- | --- | --- | --- |
| 1. Red local | Quien está en la misma Wi-Fi | No | No |
| 2. Internet, apertura automática | Cualquier persona | Sí | No |
| 3. Internet, puerto redirigido en el router | Cualquier persona | Sí | No |
| 4. Túnel gratuito | Cualquier persona, por 60 minutos | Sí | No |
| 5. Servidor liveou.net | Cualquier persona | Sí | Sí |

En las formas 1 a 4 el propio dispositivo que transmite es el servidor (**servidor interno**). En la forma 5, liveou.net es el punto de encuentro (**servidor externo**).

En todas, quien mira también comparte streams del video con los demás espectadores. Por eso el dispositivo que transmite no necesita enviar el video completo a cada persona.

## 1. Red local (sin internet)

Ideal para: iglesia, escuela, eventos, casa, tienda. Funciona incluso sin internet, siempre que todos estén en la misma Wi-Fi.

1. En Liveou Broadcast, elige **Servidor interno (en este dispositivo)**.
2. Deja **Abrir a internet** sin marcar.
3. Toca **Iniciar transmisión**.
4. Muestra el **código QR** o envía la dirección que aparece en "Dirección para los espectadores (misma Wi-Fi)", algo como `http://192.168.0.15:8090/MiCanal`.

Quien esté en la misma Wi-Fi abre la dirección en el navegador o en Liveou Player.

## 2. Internet sin servidor: apertura automática

El dispositivo que transmite queda accesible desde internet sin pasar por liveou.net.

1. Elige **Servidor interno**.
2. Marca **Abrir a internet**. El puerto queda en **automático**.
3. Toca **Iniciar transmisión**.

La aplicación le pide al router que abra un puerto (funciona en la mayoría de los routers domésticos). Si funciona, aparecen dos direcciones: una para internet y otra para la misma Wi-Fi. La línea **Alcance** indica si la apertura funcionó.

Si el Alcance dice que no se pudo abrir, usa la forma 3 o la 4.

## 3. Internet sin servidor: redirigiendo un puerto del router

Para cuando la apertura automática no funciona, o cuando prefieres un puerto fijo.

1. Elige **Servidor interno** y marca **Abrir a internet**.
2. Toca el icono de ajuste al lado y cambia **automático** por **puerto**. Escribe un puerto, por ejemplo `8090`.
3. En el panel de tu router, busca "Redirección de puertos", "Port forwarding" o "Servidor virtual" y crea una regla:
   - puerto externo: `8090-8091`
   - puerto interno: `8090-8091`
   - dirección interna: la IP del dispositivo que transmite (aparece en la dirección de la misma Wi-Fi, por ejemplo `192.168.0.15`)
   - protocolo: TCP y UDP
4. Toca **Iniciar transmisión**.

Consejo: en el router, reserva la IP del dispositivo que transmite ("DHCP estático" o "Reserva de IP"), para que la regla siga valiendo después de que se reinicie.

Algunos proveedores de internet no le dan a tu casa una dirección pública (red con CGNAT). En ese caso ningún puerto se abre, y la salida es la forma 4 o la 5.

## 4. Túnel gratuito (60 minutos)

Para redes que no dejan abrir puertos: redes de empresa, 4G, CGNAT.

1. Elige **Servidor interno**.
2. Marca **¿Sin acceso externo? Crear un túnel gratuito (60 min)**.
3. Toca **Iniciar transmisión**.

La dirección para internet vale por 60 minutos. Después, quien está fuera de la Wi-Fi deja de recibir.

## 5. Servidor liveou.net

La forma más simple de llegar a cualquier persona, sin tocar el router.

1. Elige **Servidor externo** y deja `liveou.net`.
2. Toca **Iniciar transmisión**.
3. El canal queda en `https://liveou.net/MiCanal`.

Opciones:

- **No enviar videos al servidor:** liveou.net solo presenta los dispositivos entre sí, y el video pasa solo entre ellos. Quien no logre conectarse directamente con nadie puede no recibirlo.
- **Volver en el tiempo:** con los videos enviados al servidor, quien mira puede retroceder en el canal y la **tarjeta del inicio** funciona.
- Los canales de liveou.net pueden mostrar anuncios. Premium quita los anuncios.

También puedes usar tu propio servidor Liveou en lugar de liveou.net: escribe su dirección en el campo del servidor externo.

## Usar el mismo canal en más de un dispositivo

Para transmitir el mismo canal a veces desde el celular y a veces desde la computadora:

1. En el dispositivo que ya transmite, abre **Usar este canal en más de un dispositivo** y toca **Generar código para otro dispositivo**.
2. En el dispositivo nuevo, escribe el código y toca **Autorizar**.

El código vale por unos minutos y una sola vez. Solo un dispositivo transmite a la vez; usa **Tomar la transmisión en este dispositivo** para cambiar.

## Contraseña

Un canal con contraseña tiene el video cifrado, y solo quien conoce la contraseña puede verlo. La contraseña queda en los dispositivos y no se envía al servidor. Nunca va en el código QR ni en el enlace: quien mira la escribe.

# Watching in the browser and QR codes

You don't need to install anything to watch.

## By address

- liveou.net channels: `https://liveou.net/ChannelName`, or type the name at [liveou.net](https://liveou.net).
- Channels on a built-in server: the address the streaming device shows, for example `http://192.168.0.15:8090/ChannelName`.

It works in Chrome, Safari, Firefox and Edge, on computers and phones. While you watch, the browser also shares streams of the video with other viewers; in the website player this can be turned off with the control in the corner of the video.

**No sound?** Browsers only play sound after a tap on the page. Tap the sound button.

## By QR code

The person streaming taps **QR code** and shows the screen. Viewers point their phone camera at it and open the link.

- **Live:** opens the channel at the live moment.
- **From the start:** opens from the beginning of the stream, if the video is stored.
- In the player, the **QR code** button creates a QR code for the exact point you are watching.

Besides the address, the QR code carries the channel's public key, so the app can check that the video really comes from that channel. For streams on a built-in server it also carries the local network address. The public key does not give access to stream on the channel, and passwords never go in the QR code.

With Liveou installed, the QR code opens in the app. Without it, it opens in the browser.

## Channel cards

A card is a small `.liveou` file sent by WhatsApp or email. When opened, the channel opens in the app.

| Card | Opens at |
| --- | --- |
| Live card | The live moment |
| Start card | The beginning of the stream |
| Card from this point | The point where the sender was watching |

The link `liveou.net/ChannelName?t=123` does the same as a point card, opening at stream 123.

# Ways to stream: with and without a server

Liveou streams in five ways. All of them use the same app (Liveou Broadcast), and viewers use the same link or QR code. The difference is **how the video reaches** the people watching.

| Way | Who can watch | Needs internet? | Goes through liveou.net? |
| --- | --- | --- | --- |
| 1. Local network | People on the same Wi-Fi | No | No |
| 2. Internet, automatic opening | Anyone | Yes | No |
| 3. Internet, port forwarded on the router | Anyone | Yes | No |
| 4. Free tunnel | Anyone, for 60 minutes | Yes | No |
| 5. liveou.net server | Anyone | Yes | Yes |

In ways 1 to 4 the streaming device itself is the server (**built-in server**). In way 5, liveou.net is the meeting point (**external server**).

In every case, viewers also share streams of the video with the other viewers. That is why the streaming device does not need to send the whole video to each person.

## 1. Local network (no internet)

Good for: church, school, events, home, shops. It works even without internet, as long as everyone is on the same Wi-Fi.

1. In Liveou Broadcast, choose **Built-in server (on this device)**.
2. Leave **Open to the internet** unticked.
3. Tap **Start broadcast**.
4. Show the **QR code** or send the address shown under "Address for viewers (same Wi-Fi)", something like `http://192.168.0.15:8090/MyChannel`.

People on the same Wi-Fi open the address in a browser or in Liveou Player.

## 2. Internet without a server: automatic opening

The streaming device becomes reachable from the internet without going through liveou.net.

1. Choose **Built-in server**.
2. Tick **Open to the internet**. The port is set to **automatic**.
3. Tap **Start broadcast**.

The app asks the router to open a port (this works on most home routers). If it works, two addresses appear: one for the internet and one for the same Wi-Fi. The **Reach** line tells you whether the opening worked.

If Reach says the port could not be opened, use way 3 or 4.

## 3. Internet without a server: forwarding a router port

For when automatic opening does not work, or when you prefer a fixed port.

1. Choose **Built-in server** and tick **Open to the internet**.
2. Tap the settings icon next to it and change **automatic** to **port**. Type a port, for example `8090`.
3. In your router's settings, look for "Port forwarding", "Virtual server" or "NAT" and create a rule:
   - external port: `8090-8091`
   - internal port: `8090-8091`
   - internal address: the IP of the streaming device (it appears in the same-Wi-Fi address, for example `192.168.0.15`)
   - protocol: TCP and UDP
4. Tap **Start broadcast**.

Tip: on the router, reserve the streaming device's IP ("static DHCP" or "IP reservation"), so the rule keeps working after the device restarts.

Some internet providers do not give your home a public address (CGNAT). In that case no port will open, and the way out is way 4 or 5.

## 4. Free tunnel (60 minutes)

For networks that do not allow opening ports: company networks, 4G, CGNAT.

1. Choose **Built-in server**.
2. Tick **No outside access? Set up a free tunnel (60 min)**.
3. Tap **Start broadcast**.

The internet address is valid for 60 minutes. After that, people outside the Wi-Fi stop receiving.

## 5. liveou.net server

The simplest way to reach anyone, without touching the router.

1. Choose **External server** and keep `liveou.net`.
2. Tap **Start broadcast**.
3. The channel is at `https://liveou.net/MyChannel`.

Options:

- **Don't send videos to the server:** liveou.net only introduces the devices to each other, and the video flows only between them. Viewers who cannot connect directly to anyone may not receive it.
- **Go back in time:** when videos are sent to the server, viewers can rewind the channel and the **start card** works.
- liveou.net channels may show ads. Premium removes the ads.

You can also use your own Liveou server instead of liveou.net: type its address in the external server field.

## Using the same channel on more than one device

To stream the same channel sometimes from your phone, sometimes from your computer:

1. On the device that already streams, open **Use this channel on more than one device** and tap **Generate a code for another device**.
2. On the new device, type the code and tap **Authorize**.

The code is valid for a few minutes and only once. Only one device streams at a time; use **Take over the broadcast on this device** to switch.

## Password

A password-protected channel has encrypted video, and only people who know the password can watch. The password stays on the devices and is not sent to the server. It never goes in the QR code or the link: viewers type it.

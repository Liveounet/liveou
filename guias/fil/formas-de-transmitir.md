# Mga paraan ng pag-broadcast: may server at wala

Nagbo-broadcast ang Liveou sa limang paraan. Iisang app ang gamit ng lahat (Liveou Broadcast), at iisang link o QR code ang gamit ng mga manonood. Ang pagkakaiba ay ang **dinadaanan ng video** para makarating sa mga manonood.

| Paraan | Sino ang makakapanood | Kailangan ng internet? | Dumadaan sa liveou.net? |
| --- | --- | --- | --- |
| 1. Lokal na network | ang mga nasa parehong Wi-Fi | hindi | hindi |
| 2. Internet, awtomatikong pagbukas | kahit sino | oo | hindi |
| 3. Internet, port na naka-forward sa router | kahit sino | oo | hindi |
| 4. Libreng tunnel | kahit sino, sa loob ng 60 minuto | oo | hindi |
| 5. Server ng liveou.net | kahit sino | oo | oo |

Sa mga paraang 1 hanggang 4, ang device na nagbo-broadcast ang server (**built-in na server**). Sa paraang 5, ang liveou.net ang tagpuan (**panlabas na server**).

Sa lahat ng kaso, ibinabahagi rin ng mga manonood ang mga stream ng video sa ibang manonood. Kaya hindi na kailangang ipadala ng device na nagbo-broadcast ang buong video sa bawat tao.

## 1. Lokal na network (walang internet)

Bagay para sa: simbahan, paaralan, event, bahay, tindahan. Gumagana kahit walang internet, basta't nasa parehong Wi-Fi ang lahat.

1. Sa Liveou Broadcast, piliin ang **Built-in na server (sa device na ito)**.
2. Huwag lagyan ng check ang **Buksan sa internet**.
3. I-tap ang **Simulan ang broadcast**.
4. Ipakita ang **QR code** o ipadala ang address sa ilalim ng "Address para sa mga manonood (parehong Wi-Fi)", halimbawa `http://192.168.0.15:8090/MyChannel`.

Binubuksan ng mga nasa parehong Wi-Fi ang address sa browser o sa Liveou Player.

## 2. Internet nang walang server: awtomatikong pagbukas

Naaabot mula sa internet ang device na nagbo-broadcast nang hindi dumadaan sa liveou.net.

1. Piliin ang **Built-in na server**.
2. Lagyan ng check ang **Buksan sa internet**. Ang port ay nasa **awtomatiko**.
3. I-tap ang **Simulan ang broadcast**.

Hinihiling ng app sa router na magbukas ng port (gumagana sa karamihan ng router sa bahay). Kapag nagtagumpay, dalawang address ang lalabas: isa para sa internet at isa para sa parehong Wi-Fi. Ipinapakita ng linyang **Abot** kung nagtagumpay ang pagbukas.

Kung sinasabi ng Abot na hindi ito nabuksan, gamitin ang paraang 3 o 4.

## 3. Internet nang walang server: pag-forward ng port sa router

Kapag hindi gumagana ang awtomatikong pagbukas, o gusto mo ng nakapirming port.

1. Piliin ang **Built-in na server** at lagyan ng check ang **Buksan sa internet**.
2. I-tap ang icon ng setting sa tabi nito at palitan ang **awtomatiko** ng **port**. Isulat ang isang port, halimbawa `8090`.
3. Sa panel ng router, hanapin ang "Port forwarding" o "Virtual server" at gumawa ng patakaran:
   - panlabas na port: `8090-8091`
   - panloob na port: `8090-8091`
   - panloob na address: ang IP ng device na nagbo-broadcast (makikita sa address ng parehong Wi-Fi, halimbawa `192.168.0.15`)
   - protocol: TCP at UDP
4. I-tap ang **Simulan ang broadcast**.

Tip: sa router, i-reserve ang IP ng device na nagbo-broadcast ("static DHCP" o "IP reservation") para gumana pa rin ang patakaran pagkatapos mag-restart.

May ilang internet provider na hindi nagbibigay ng pampublikong address sa bahay (CGNAT). Sa ganitong kaso walang port na mabubuksan, at ang solusyon ay paraang 4 o 5.

## 4. Libreng tunnel (60 minuto)

Para sa mga network na hindi pumapayag magbukas ng port: network ng kumpanya, 4G, CGNAT.

1. Piliin ang **Built-in na server**.
2. Lagyan ng check ang **Walang access mula sa labas? Gumawa ng libreng tunnel (60 min)**.
3. I-tap ang **Simulan ang broadcast**.

May bisa ang address sa internet nang 60 minuto. Pagkatapos nito, hindi na makakatanggap ng video ang mga nasa labas ng Wi-Fi.

## 5. Server ng liveou.net

Ang pinakamadaling paraan para maabot ang lahat, nang hindi ginagalaw ang router.

1. Piliin ang **Panlabas na server** at iwanan ang `liveou.net`.
2. I-tap ang **Simulan ang broadcast**.
3. Ang channel ay nasa `https://liveou.net/MyChannel`.

Mga opsyon:

- **Huwag ipadala ang mga video sa server:** ipinapakilala lang ng liveou.net ang mga device sa isa't isa, at sa pagitan lang nila dumadaan ang video. Ang hindi makakonekta nang direkta sa kahit sino ay maaaring walang matanggap.
- **Bumalik sa nakaraan:** kapag ipinapadala ang mga video sa server, makakabalik ang mga manonood at gumagana ang **card ng simula**.
- Puwedeng magpakita ng ads ang mga channel sa liveou.net. Tinatanggal ng Premium ang ads.

Puwede mo ring gamitin ang sarili mong Liveou server sa halip na liveou.net: isulat ang address nito sa field ng panlabas na server.

## Isang channel sa higit sa isang device

Para i-broadcast ang parehong channel minsan mula sa phone, minsan mula sa computer:

1. Sa device na nagbo-broadcast na, buksan ang **Gamitin ang channel na ito sa higit sa isang device** at i-tap ang **Gumawa ng code para sa ibang device**.
2. Sa bagong device, isulat ang code at i-tap ang **Pahintulutan**.

May bisa ang code nang ilang minuto at isang beses lang. Isang device lang ang nagbo-broadcast sa bawat pagkakataon; para lumipat, gamitin ang **Kunin ang broadcast sa device na ito**.

## Password

Naka-encrypt ang video ng channel na may password, at ang may alam lang ng password ang makakakita nito. Nananatili ang password sa mga device at hindi ipinapadala sa server. Hindi ito kailanman napupunta sa QR code o link: ang mga manonood mismo ang nagta-type nito.

# Cara menyiarkan: dengan dan tanpa pelayan

Liveou menyiarkan dengan lima cara. Semuanya menggunakan aplikasi yang sama (Liveou Broadcast), dan penonton menggunakan pautan atau kod QR yang sama. Perbezaannya ialah **laluan yang diambil video** untuk sampai kepada penonton.

| Cara | Siapa boleh menonton | Perlu internet? | Melalui liveou.net? |
| --- | --- | --- | --- |
| 1. Rangkaian setempat | yang berada pada Wi-Fi yang sama | tidak | tidak |
| 2. Internet, buka automatik | sesiapa | ya | tidak |
| 3. Internet, port dimajukan dalam penghala | sesiapa | ya | tidak |
| 4. Terowong percuma | sesiapa, selama 60 minit | ya | tidak |
| 5. Pelayan liveou.net | sesiapa | ya | ya |

Dalam cara 1 hingga 4, peranti yang menyiarkan ialah pelayan (**pelayan terbina dalam**). Dalam cara 5, liveou.net ialah titik temu (**pelayan luaran**).

Dalam semua keadaan, penonton juga berkongsi stream video dengan penonton lain. Sebab itu peranti yang menyiarkan tidak perlu menghantar keseluruhan video kepada setiap orang.

## 1. Rangkaian setempat (tanpa internet)

Sesuai untuk: masjid atau gereja, sekolah, acara, rumah, kedai. Tetap berfungsi tanpa internet, asalkan semua berada pada Wi-Fi yang sama.

1. Dalam Liveou Broadcast, pilih **Pelayan terbina dalam (pada peranti ini)**.
2. Biarkan **Buka kepada internet** tidak bertanda.
3. Ketik **Mulakan siaran**.
4. Tunjukkan **kod QR** atau hantar alamat di bawah "Alamat untuk penonton (Wi-Fi yang sama)", contohnya `http://192.168.0.15:8090/MyChannel`.

Yang berada pada Wi-Fi yang sama membuka alamat itu dalam pelayar atau dalam Liveou Player.

## 2. Internet tanpa pelayan: buka automatik

Peranti yang menyiarkan boleh dicapai dari internet tanpa melalui liveou.net.

1. Pilih **Pelayan terbina dalam**.
2. Tandakan **Buka kepada internet**. Port berada pada **automatik**.
3. Ketik **Mulakan siaran**.

Aplikasi meminta penghala membuka satu port (berfungsi pada kebanyakan penghala rumah). Jika berjaya, dua alamat muncul: satu untuk internet dan satu untuk Wi-Fi yang sama. Baris **Capaian** menunjukkan sama ada pembukaan berjaya.

Jika Capaian menyatakan port tidak dapat dibuka, gunakan cara 3 atau 4.

## 3. Internet tanpa pelayan: memajukan port dalam penghala

Apabila buka automatik tidak berfungsi, atau anda mahu port tetap.

1. Pilih **Pelayan terbina dalam** dan tandakan **Buka kepada internet**.
2. Ketik ikon tetapan di sebelahnya dan tukar **automatik** kepada **port**. Tulis satu port, contohnya `8090`.
3. Dalam panel penghala, cari "Pemajuan port", "Port forwarding" atau "Pelayan maya", dan buat satu peraturan:
   - port luaran: `8090-8091`
   - port dalaman: `8090-8091`
   - alamat dalaman: IP peranti yang menyiarkan (kelihatan dalam alamat Wi-Fi yang sama, contohnya `192.168.0.15`)
   - protokol: TCP dan UDP
4. Ketik **Mulakan siaran**.

Petua: dalam penghala, simpan IP peranti yang menyiarkan ("DHCP statik" atau "tempahan IP") supaya peraturan kekal sah selepas dimulakan semula.

Sesetengah penyedia internet tidak memberi alamat awam kepada rumah (CGNAT). Dalam keadaan itu tiada port boleh dibuka, dan penyelesaiannya ialah cara 4 atau 5.

## 4. Terowong percuma (60 minit)

Untuk rangkaian yang tidak membenarkan port dibuka: rangkaian syarikat, 4G, CGNAT.

1. Pilih **Pelayan terbina dalam**.
2. Tandakan **Tiada akses dari luar? Sediakan terowong percuma (60 min)**.
3. Ketik **Mulakan siaran**.

Alamat internet sah selama 60 minit. Selepas itu, orang di luar Wi-Fi tidak lagi menerima video.

## 5. Pelayan liveou.net

Cara paling mudah untuk sampai kepada semua orang, tanpa menyentuh penghala.

1. Pilih **Pelayan luaran** dan kekalkan `liveou.net`.
2. Ketik **Mulakan siaran**.
3. Saluran berada di `https://liveou.net/MyChannel`.

Pilihan:

- **Jangan hantar video ke pelayan:** liveou.net hanya memperkenalkan peranti antara satu sama lain, dan video hanya bergerak antara mereka. Sesiapa yang tidak dapat bersambung terus dengan sesiapa mungkin tidak menerima apa-apa.
- **Kembali dalam masa:** apabila video dihantar ke pelayan, penonton boleh berundur dan **kad permulaan** berfungsi.
- Saluran di liveou.net boleh memaparkan iklan. Premium membuang iklan.

Anda juga boleh menggunakan pelayan Liveou anda sendiri sebagai ganti liveou.net: tulis alamatnya dalam medan pelayan luaran.

## Satu saluran pada lebih daripada satu peranti

Untuk menyiarkan saluran yang sama kadangkala dari telefon, kadangkala dari komputer:

1. Pada peranti yang sudah menyiarkan, buka **Gunakan saluran ini pada lebih daripada satu peranti** dan ketik **Jana kod untuk peranti lain**.
2. Pada peranti baharu, tulis kod itu dan ketik **Benarkan**.

Kod sah untuk beberapa minit dan sekali sahaja. Hanya satu peranti menyiarkan pada satu masa; untuk bertukar, gunakan **Ambil alih siaran pada peranti ini**.

## Kata laluan

Video saluran berkata laluan disulitkan, dan hanya yang tahu kata laluan boleh melihatnya. Kata laluan kekal pada peranti dan tidak dihantar ke pelayan. Ia tidak pernah masuk ke dalam kod QR atau pautan: penonton menaipnya sendiri.

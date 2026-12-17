# Cara menyiarkan: dengan dan tanpa server

Liveou menyiarkan dengan lima cara. Semuanya memakai aplikasi yang sama (Liveou Broadcast), dan penonton memakai tautan atau kode QR yang sama. Bedanya adalah **jalur yang ditempuh video** untuk sampai ke penonton.

| Cara | Siapa yang bisa menonton | Perlu internet? | Lewat liveou.net? |
| --- | --- | --- | --- |
| 1. Jaringan lokal | yang berada di Wi-Fi yang sama | tidak | tidak |
| 2. Internet, buka otomatis | siapa saja | ya | tidak |
| 3. Internet, port diteruskan di router | siapa saja | ya | tidak |
| 4. Terowongan gratis | siapa saja, selama 60 menit | ya | tidak |
| 5. Server liveou.net | siapa saja | ya | ya |

Pada cara 1 sampai 4, perangkat yang menyiarkan adalah servernya (**server bawaan**). Pada cara 5, liveou.net menjadi titik temu (**server eksternal**).

Dalam semua kasus, penonton juga membagikan stream video kepada penonton lain. Karena itu perangkat yang menyiarkan tidak perlu mengirim seluruh video ke setiap orang.

## 1. Jaringan lokal (tanpa internet)

Cocok untuk: masjid atau gereja, sekolah, acara, rumah, toko. Tetap berjalan tanpa internet, asalkan semua ada di Wi-Fi yang sama.

1. Di Liveou Broadcast, pilih **Server bawaan (di perangkat ini)**.
2. Biarkan **Buka ke internet** tidak dicentang.
3. Ketuk **Mulai siaran**.
4. Tunjukkan **kode QR** atau kirim alamat di bawah "Alamat untuk penonton (Wi-Fi yang sama)", misalnya `http://192.168.0.15:8090/MyChannel`.

Yang berada di Wi-Fi yang sama membuka alamat itu di browser atau di Liveou Player.

## 2. Internet tanpa server: buka otomatis

Perangkat yang menyiarkan bisa dijangkau dari internet tanpa melewati liveou.net.

1. Pilih **Server bawaan**.
2. Centang **Buka ke internet**. Port pada posisi **otomatis**.
3. Ketuk **Mulai siaran**.

Aplikasi meminta router membuka sebuah port (berfungsi di sebagian besar router rumah). Jika berhasil, muncul dua alamat: satu untuk internet dan satu untuk Wi-Fi yang sama. Baris **Jangkauan** menunjukkan apakah pembukaan berhasil.

Jika Jangkauan menyatakan port tidak bisa dibuka, gunakan cara 3 atau 4.

## 3. Internet tanpa server: meneruskan port di router

Saat buka otomatis tidak berfungsi, atau Anda menginginkan port tetap.

1. Pilih **Server bawaan** dan centang **Buka ke internet**.
2. Ketuk ikon pengaturan di sebelahnya dan ganti **otomatis** menjadi **port**. Tulis sebuah port, misalnya `8090`.
3. Di panel router, cari "Penerusan port", "Port forwarding", atau "Server virtual", lalu buat aturan:
   - port eksternal: `8090-8091`
   - port internal: `8090-8091`
   - alamat internal: IP perangkat yang menyiarkan (terlihat di alamat Wi-Fi yang sama, misalnya `192.168.0.15`)
   - protokol: TCP dan UDP
4. Ketuk **Mulai siaran**.

Tips: di router, cadangkan IP perangkat yang menyiarkan ("DHCP statis" atau "reservasi IP") agar aturan tetap berlaku setelah dinyalakan ulang.

Sebagian penyedia internet tidak memberi alamat publik ke rumah (CGNAT). Dalam hal itu tidak ada port yang bisa dibuka, dan jalan keluarnya adalah cara 4 atau 5.

## 4. Terowongan gratis (60 menit)

Untuk jaringan yang tidak mengizinkan membuka port: jaringan kantor, 4G, CGNAT.

1. Pilih **Server bawaan**.
2. Centang **Tidak ada akses dari luar? Buat terowongan gratis (60 mnt)**.
3. Ketuk **Mulai siaran**.

Alamat internet berlaku 60 menit. Setelah itu, orang di luar Wi-Fi tidak lagi menerima video.

## 5. Server liveou.net

Cara paling mudah menjangkau semua orang, tanpa menyentuh router.

1. Pilih **Server eksternal** dan biarkan `liveou.net`.
2. Ketuk **Mulai siaran**.
3. Kanal berada di `https://liveou.net/MyChannel`.

Opsi:

- **Jangan kirim video ke server:** liveou.net hanya memperkenalkan perangkat satu sama lain, dan video hanya berpindah di antara perangkat itu. Orang yang tidak bisa terhubung langsung dengan siapa pun mungkin tidak menerima apa-apa.
- **Kembali ke masa lalu:** saat video dikirim ke server, penonton bisa mundur dan **kartu awal** berfungsi.
- Kanal di liveou.net bisa menampilkan iklan. Premium menghapus iklan.

Anda juga bisa memakai server Liveou milik sendiri sebagai pengganti liveou.net: tulis alamatnya di kolom server eksternal.

## Satu kanal di lebih dari satu perangkat

Untuk menyiarkan kanal yang sama kadang dari ponsel, kadang dari komputer:

1. Di perangkat yang sudah menyiarkan, buka **Gunakan kanal ini di lebih dari satu perangkat** dan ketuk **Buat kode untuk perangkat lain**.
2. Di perangkat baru, tulis kodenya dan ketuk **Izinkan**.

Kode berlaku beberapa menit dan hanya sekali. Hanya satu perangkat yang menyiarkan dalam satu waktu; untuk berpindah, gunakan **Ambil alih siaran di perangkat ini**.

## Kata sandi

Video kanal berkata sandi dienkripsi, dan hanya yang tahu kata sandinya yang bisa melihatnya. Kata sandi tetap di perangkat dan tidak dikirim ke server. Kata sandi tidak pernah masuk ke kode QR atau tautan: penonton mengetiknya sendiri.

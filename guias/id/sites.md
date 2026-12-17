# WordPress dan kode untuk situs

## WordPress

1. Unduh plugin di [liveou.net/wordpress](https://liveou.net/wordpress) (berkas `liveou-player.zip`, jangan diekstrak).
2. Di dasbor: **Plugin → Tambah Baru → Unggah Plugin**, pilih berkas, lalu klik **Pasang Sekarang** dan **Aktifkan**.
3. Di halaman atau pos, tambahkan blok **Shortcode** dengan:

```
[liveou channel="NamaKanal"]
```

Opsi yang paling sering dipakai:

| Opsi | Contoh | Fungsi |
| --- | --- | --- |
| `width` | `width="100%"` | lebar dalam piksel atau % |
| `height` | `height="360"` | tinggi dalam piksel |
| `ratio` | `ratio="9:16"` | format video |
| `sticky` | `sticky="0"` | mematikan jendela kecil di sudut saat menggulir |
| `corner` | `corner="bottom-left"` | sudut jendela kecil |
| `muted` | `muted="1"` | mulai tanpa suara |
| `server` | `server="servers.id:8000"` | server Liveou lain |

Saat pengunjung menggulir dan video keluar dari layar, video terus berjalan kecil di sudut, dengan × untuk menutup.

Halaman plugin mencantumkan semua opsi dan solusi masalah yang paling umum.

## Situs apa pun (HTML)

Tempel ini di halaman dan ganti nama kanal:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="NamaKanal" controls></liveou-player>
```

Pengunjung menonton langsung di browser dan membagikan video di antara mereka: situs Anda tidak memakai bandwidth untuk video.

**Situs dengan https (gembok):** server kanal juga harus memakai https. Browser memblokir server yang hanya berupa IP dan port di dalam situs https.

**Tanpa iklan di situs Anda:** Premium untuk situs menghapus iklan dari pemutar bagi semua pengunjung. Tulis kodenya di atribut `site-code` (HTML) atau `code` (WordPress).

# WordPress dan kod untuk laman web

## WordPress

1. Muat turun pemalam di [liveou.net/wordpress](https://liveou.net/wordpress) (fail `liveou-player.zip`, jangan nyahzip).
2. Dalam papan pemuka: **Pemalam → Tambah Baharu → Muat Naik Pemalam**, pilih fail, kemudian klik **Pasang Sekarang** dan **Aktifkan**.
3. Dalam halaman atau kiriman, tambah blok **Shortcode** dengan:

```
[liveou channel="NamaSaluran"]
```

Pilihan yang paling kerap digunakan:

| Pilihan | Contoh | Fungsi |
| --- | --- | --- |
| `width` | `width="100%"` | lebar dalam piksel atau % |
| `height` | `height="360"` | tinggi dalam piksel |
| `ratio` | `ratio="9:16"` | format video |
| `sticky` | `sticky="0"` | mematikan tetingkap kecil di sudut semasa menatal |
| `corner` | `corner="bottom-left"` | sudut tetingkap kecil |
| `muted` | `muted="1"` | bermula tanpa bunyi |
| `server` | `server="pelayan.my:8000"` | pelayan Liveou lain |

Apabila pelawat menatal dan video keluar dari skrin, ia terus dimainkan kecil di sudut, dengan × untuk menutup.

Halaman pemalam menyenaraikan semua pilihan dan penyelesaian masalah yang paling biasa.

## Mana-mana laman web (HTML)

Tampal ini dalam halaman dan tukar nama saluran:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="NamaSaluran" controls></liveou-player>
```

Pelawat menonton terus dalam pelayar dan berkongsi video sesama mereka: laman web anda tidak menggunakan lebar jalur untuk video.

**Laman web dengan https (mangga):** pelayan saluran juga mesti menggunakan https. Pelayar menyekat pelayan yang hanya IP dan port di dalam laman https.

**Tiada iklan di laman web anda:** Premium untuk laman web membuang iklan daripada pemain bagi semua pelawat. Tulis kod dalam atribut `site-code` (HTML) atau `code` (WordPress).

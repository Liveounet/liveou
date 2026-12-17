# WordPress ve web siteleri için kod

## WordPress

1. Eklentiyi [liveou.net/wordpress](https://liveou.net/wordpress) adresinden indirin (`liveou-player.zip` dosyasını açmayın).
2. Yönetim panelinde: **Eklentiler → Yeni ekle → Eklenti yükle**, dosyayı seçin, ardından **Şimdi kur** ve **Etkinleştir**'e tıklayın.
3. Bir sayfaya veya yazıya şu içerikle bir **Kısa kod** bloğu ekleyin:

```
[liveou channel="KanalAdi"]
```

En çok kullanılan seçenekler:

| Seçenek | Örnek | Ne yapar |
| --- | --- | --- |
| `width` | `width="100%"` | Piksel veya % olarak genişlik |
| `height` | `height="360"` | Piksel olarak yükseklik |
| `ratio` | `ratio="9:16"` | Video biçimi |
| `sticky` | `sticky="0"` | Kaydırırken köşedeki küçük pencereyi kapatır |
| `corner` | `corner="bottom-left"` | Küçük pencerenin köşesi |
| `muted` | `muted="1"` | Sessiz başlar |
| `server` | `server="sunucum.com:8000"` | Başka bir Liveou sunucusu |

Ziyaretçi sayfayı kaydırıp video ekrandan çıktığında, köşede küçük olarak oynamaya devam eder; kapatmak için bir × vardır.

Eklenti sayfası tüm seçenekleri ve en yaygın sorunların çözümlerini listeler.

## Herhangi bir site (HTML)

Bunu sayfaya yapıştırın ve kanal adını değiştirin:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="KanalAdi" controls></liveou-player>
```

Ziyaretçiler doğrudan tarayıcıda izler ve videoyu birbirleriyle paylaşır: siteniz video için bant genişliği harcamaz.

**https'li site (kilit):** kanalın sunucusunda da https olmalıdır. Yalnızca IP ve bağlantı noktası olan bir sunucu, https sitesi içinde tarayıcılar tarafından engellenir.

**Sitenizde reklam yok:** Siteler için Premium, oynatıcıdaki reklamları tüm ziyaretçiler için kaldırır. Kodu `site-code` (HTML) veya `code` (WordPress) özniteliğine yazın.

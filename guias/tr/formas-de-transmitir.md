# Yayın yolları: sunucuyla ve sunucusuz

Liveou beş şekilde yayın yapar. Hepsi aynı uygulamayı (Liveou Broadcast) kullanır ve izleyiciler aynı bağlantıyı veya QR kodunu kullanır. Fark, **videonun izleyicilere hangi yoldan ulaştığıdır**.

| Yol | Kim izleyebilir | İnternet gerekir mi? | liveou.net üzerinden mi? |
| --- | --- | --- | --- |
| 1. Yerel ağ | Aynı Wi-Fi'dekiler | Hayır | Hayır |
| 2. İnternet, otomatik açma | Herkes | Evet | Hayır |
| 3. İnternet, yönlendiricide yönlendirilmiş bağlantı noktası | Herkes | Evet | Hayır |
| 4. Ücretsiz tünel | Herkes, 60 dakika boyunca | Evet | Hayır |
| 5. liveou.net sunucusu | Herkes | Evet | Evet |

1–4. yollarda sunucu, yayın yapan cihazın kendisidir (**dahili sunucu**). 5. yolda buluşma noktası liveou.net'tir (**harici sunucu**).

Her durumda izleyiciler de videonun stream'lerini diğer izleyicilerle paylaşır. Bu yüzden yayın yapan cihazın videonun tamamını herkese göndermesi gerekmez.

## 1. Yerel ağ (internetsiz)

Uygun olduğu yerler: kilise, okul, etkinlik, ev, mağaza. Herkes aynı Wi-Fi'de olduğu sürece internet olmadan da çalışır.

1. Liveou Broadcast'te **Dahili sunucu (bu cihazda)** seçeneğini seçin.
2. **İnternete aç** seçeneğini işaretsiz bırakın.
3. **Yayını başlat**'a dokunun.
4. **QR kodunu** gösterin veya "İzleyiciler için adres (aynı Wi-Fi)" altında görünen adresi gönderin; örneğin `http://192.168.0.15:8090/Kanalim`.

Aynı Wi-Fi'deki kişiler adresi tarayıcıda veya Liveou Player'da açar.

## 2. Sunucusuz internet: otomatik açma

Yayın yapan cihaz, liveou.net'e uğramadan internetten erişilebilir hale gelir.

1. **Dahili sunucu**'yu seçin.
2. **İnternete aç**'ı işaretleyin. Bağlantı noktası **otomatik** olur.
3. **Yayını başlat**'a dokunun.

Uygulama yönlendiriciden bir bağlantı noktası açmasını ister (çoğu ev yönlendiricisinde çalışır). Başarılı olursa iki adres görünür: biri internet, diğeri aynı Wi-Fi için. **Erişim** satırı açmanın başarılı olup olmadığını gösterir.

Erişim açılamadığını söylerse 3. veya 4. yolu kullanın.

## 3. Sunucusuz internet: yönlendiricide bağlantı noktası yönlendirme

Otomatik açma çalışmadığında veya sabit bir bağlantı noktası tercih ettiğinizde.

1. **Dahili sunucu**'yu seçin ve **İnternete aç**'ı işaretleyin.
2. Yanındaki ayar simgesine dokunun ve **otomatik**'i **bağlantı noktası** olarak değiştirin. Bir bağlantı noktası yazın, örneğin `8090`.
3. Yönlendiricinizin panelinde "Bağlantı noktası yönlendirme", "Port forwarding" veya "Sanal sunucu" bölümünü bulun ve bir kural oluşturun:
   - dış bağlantı noktası: `8090-8091`
   - iç bağlantı noktası: `8090-8091`
   - iç adres: yayın yapan cihazın IP'si (aynı Wi-Fi adresinde görünür, örneğin `192.168.0.15`)
   - protokol: TCP ve UDP
4. **Yayını başlat**'a dokunun.

İpucu: yönlendiricide yayın yapan cihazın IP'sini ayırın ("statik DHCP" veya "IP rezervasyonu"), böylece kural yeniden başlatmadan sonra da geçerli kalır.

Bazı servis sağlayıcılar eve genel bir adres vermez (CGNAT). Bu durumda hiçbir bağlantı noktası açılmaz; geriye 4. veya 5. yol kalır.

## 4. Ücretsiz tünel (60 dakika)

Bağlantı noktası açılamayan ağlar için: şirket ağları, 4G, CGNAT.

1. **Dahili sunucu**'yu seçin.
2. **Dışarıdan erişim yok mu? Ücretsiz tünel kur (60 dk)** seçeneğini işaretleyin.
3. **Yayını başlat**'a dokunun.

İnternet adresi 60 dakika geçerlidir. Sonrasında Wi-Fi dışındakiler artık almaz.

## 5. liveou.net sunucusu

Yönlendiriciye dokunmadan herkese ulaşmanın en basit yolu.

1. **Harici sunucu**'yu seçin ve `liveou.net`'i bırakın.
2. **Yayını başlat**'a dokunun.
3. Kanal `https://liveou.net/Kanalim` adresindedir.

Seçenekler:

- **Videoları sunucuya gönderme:** liveou.net yalnızca cihazları birbirine tanıştırır, video sadece onların arasında dolaşır. Kimseye doğrudan bağlanamayan kişi hiçbir şey alamayabilir.
- **Geri sarma:** videolar sunucuya gönderildiğinde izleyiciler geri gidebilir ve **başlangıç kartı** çalışır.
- liveou.net kanalları reklam gösterebilir. Premium reklamları kaldırır.

liveou.net yerine kendi Liveou sunucunuzu da kullanabilirsiniz: adresini harici sunucu alanına yazın.

## Aynı kanalı birden fazla cihazda kullanma

Aynı kanalı bazen telefondan, bazen bilgisayardan yayınlamak için:

1. Zaten yayın yapan cihazda **Bu kanalı birden fazla cihazda kullan**'ı açın ve **Başka bir cihaz için kod oluştur**'a dokunun.
2. Yeni cihazda kodu yazın ve **Yetkilendir**'e dokunun.

Kod birkaç dakika ve yalnızca bir kez geçerlidir. Aynı anda yalnızca bir cihaz yayın yapar; değiştirmek için **Yayını bu cihazda devral**'ı kullanın.

## Parola

Parolalı bir kanalın videosu şifrelidir ve yalnızca parolayı bilenler izleyebilir. Parola cihazlarda kalır ve sunucuya gönderilmez. QR kodunda veya bağlantıda asla bulunmaz: izleyiciler kendileri yazar.

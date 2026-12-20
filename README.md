# 25 Ultra — S25 Ultra'da çevrimdışı yapay zeka asistanı

## Kurulum
1. Android Studio'da aç, telefonu USB ile bağla, Run ▶.
2. Model: Hugging Face > litert-community'den MediaPipe `.task` dosyası (Gemma 3n / Qwen int4).
   `adb push model.task /sdcard/Android/data/com.example.yerelai/files/model.task`
3. İlk açılışta izinleri ver (mikrofon, arama, SMS, rehber, bildirim).

## Ses
- 🎤: eller serbest sohbet (dinler → cevaplar → sesli okur → tekrar dinler). ⏹ ile kapanır.
- Android 13+ ta Türkçe çevrimdışı konuşma paketini uygulama ilk açılışta kendisi indirir (bir kez Wi-Fi). Sonrası internetsiz.
- "Hey: kapalı" tuşu → "Hey: açık": arka planda "Hey 25 Ultra" dinler, duyunca uygulamayı açıp "Efendim?" der.
  Ekran kapalıyken/arka plandan açılması için bir kez: "üstte göster" de → "Diğer uygulamaların üzerinde göster"i aç.
  Pil harcar; Google tanıyıcısı kullanıldığı için bazen bip sesi gelebilir.

## Görüntü
- 📷 kamerayla çek, 🖼 galeriden en fazla 4 fotoğraf seç, sonra sor: "bu kıyafet nasıl?", "hangisi daha yakışıklı?", "bu kombine ne gider?"
- Sesle de olur: "fotoğraf çek" de, kamera açılır; çekince "bu nasıl?" de.
- Görüntü için model çok kipli olmalı: Gemma 3n E2B/E4B `.task` (litert-community). Yalnızca metin modeliyle uygulama bunu söyler.
- Yüzden kimlik tanımaz; yorumlar kıyafet, stil, ışık gibi görünenlere dayanır.

## Canlı kamera, ekran, kod
- "Canlı" tuşu: kamera önizlemesi açılır; yazdığın ya da söylediğin her soruya o anki kare eklenir ("bu ne?", "bu kıyafet nasıl?", "bunu nasıl tamir ederim?"). Komutlar ("ara", "alarm kur") yine normal çalışır.
- Ekranına bak: "ekranıma bak", "ekranda ne var, anlat" de. Önce "erişilebilirliği aç" deyip 25 Ultra'yı etkinleştir (Android 11+). Uygulama arkaya geçer, ekran görüntüsü alır, geri gelip cevaplar. Banka gibi korumalı ekranlar siyah görünür.
- Kod: "Python'da ... yaz", "bu hatayı düzelt" de. Kod, kopyalanabilir kutuda gelir; sesli modda kodu okumaz.
  Cihaz içi model küçüktür: küçük/orta görevlerde iyidir, büyük projelerde hata yapar. Bellek yeterliyse daha büyük bir .task modeli dene; yükleme hatası olursa LlmEngine.kt'de setMaxTokens'ı 4096'ya indir.

## Komutlar
- Arama (sormadan): "Ali'yi ara", "Ali'yi WhatsApp üzerinden ara", "Ali'yi görüntülü WhatsApp'tan ara"
- Mesaj (sorar, sen "at/evet" dersin): "anneme geliyorum diye mesaj at", "Ali WhatsApp'tan nerdesin yaz"
- WhatsApp mesajını otomatik göndermek için: "erişilebilirliği aç" de → 25 Ultra'yı etkinleştir.
- Alarm, sayaç, fener, ses, uygulama aç, yol tarifi, arama motoru, ayarlar, "hatırla: ..." de çalışır.
- Telefon numarası 0 ile başlıyorsa Türkiye (+90) kabul edilir.

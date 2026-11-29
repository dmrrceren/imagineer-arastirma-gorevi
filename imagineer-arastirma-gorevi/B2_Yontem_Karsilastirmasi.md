# B2 - Hedef Tespit Yöntemlerinin Karşılaştırılması

Görüntü içinde hedef bulmak için üç yaklaşım incelenmiştir: renk eşikleme ve kontur bulma, hareket tespiti ve derin öğrenme tabanlı YOLO. Her yöntemin başarısı görüntü, kamera, ışık, eğitim verisi ve donanım koşullarına bağlıdır. Bu nedenle aşağıdaki hız ve doğruluk ifadeleri genel niteliktedir; belirli bir sistem üzerinde yapılmış ölçüm sonucu değildir.

## 1. Renk eşikleme ve kontur bulma

**Çalışma prensibi:** Görüntü seçilen renk uzayına dönüştürülür. RGB veya sıklıkla HSV uzayında belirli alt-üst renk sınırlarına uyan pikseller seçilir. Böylece ikili bir maske oluşturulur. Maske üzerindeki bağlı şekillerin dış sınırları kontur bulma yöntemiyle çıkarılabilir.

**İyi çalıştığı durumlar:** Hedefin rengi arka plandan belirgin biçimde ayrılıyorsa, ortam görece sabitse ve hedef rengi önceden biliniyorsa hızlı bir başlangıç yöntemidir. Hesaplama yükü çoğu zaman düşüktür.

**Başarısız olabileceği durumlar:** Işık veya gölge değişimleri piksel renklerini değiştirebilir. Arka planda benzer renkte nesneler varsa yanlış pozitifler oluşabilir. Hedefin bir bölümü kapandığında kontur parçalanabilir; benzer renkteki alanlar tek nesne gibi birleşebilir. Renk eşikleme tek başına nesnenin ne olduğunu anlamaz.

**Hız/doğruluk:** Basit eşikleme işlemleri genellikle hızlıdır. Ancak doğruluk, seçilen renk aralığının ortama uygun olmasına güçlü biçimde bağlıdır.

## 2. Hareket tespiti: kare farkı ve arka plan çıkarma

**Kare farkı:** Ardışık video kareleri piksel bazında karşılaştırılır. Değişim belirli bir eşik değeri aşarsa ilgili alan hareket olarak kabul edilir.

**Arka plan çıkarma:** Sabit kameradan alınan görüntülerle arka plan modeli oluşturulur. Güncel kare bu modelle karşılaştırılır ve arka plandan farklı kalan bölgeler ön plan maskesi olarak elde edilir. Arka plan modeli zaman içinde güncellenebilir.

**İyi çalıştığı durumlar:** Kamera sabitse, arka plan çoğunlukla değişmiyorsa ve amaç hareketli bölgeleri ayırmaksa kullanışlıdır. Özellikle değişen pikselleri bulmak için sınıf etiketi gerektirmeyen bir başlangıç yöntemidir.

**Başarısız olabileceği durumlar:** Kamera sarsılırsa görüntünün çok büyük kısmı değişmiş görünür. Işıkların açılıp kapanması, gölgeler, yansıma veya hareketli arka plan yanlış hareket maskeleri üretebilir. Hedef durduğunda arka plan modeline karışabilir. Hareket maskesi, nesnenin sınıfını tek başına söylemez.

**Hız/doğruluk:** Basit kare farkı çoğu zaman hafiftir. Arka plan modelleme daha fazla hesaplama gerektirebilir. Başarı sabit kamera ve kararlı arka plan varsayımına bağlıdır.

## 3. Derin öğrenme ile nesne tespiti: YOLO

YOLO (You Only Look Once), görüntüden nesne konumlarını ve sınıflarını tek bir tespit ağı akışında tahmin etmeyi amaçlayan tek aşamalı nesne tespit yaklaşımıdır. Ultralytics dokümantasyonunda genel model mimarisi; görüntü özelliklerini çıkaran **backbone**, farklı ölçeklerdeki özellikleri birleştiren **neck** ve kutu/sınıf tahminlerini üreten **head** bölümleriyle açıklanır. Tespit çıktısında sınırlayıcı kutular, sınıf etiketleri ve güven skorları bulunur.

**İyi çalıştığı durumlar:** Uygun ve temsil gücü yüksek eğitim verisi olduğunda farklı nesne sınıflarını, şekilleri ve birden fazla nesneyi aynı görüntüde bulabilir. Gerçek zamanlı uygulamalarda tercih edilebilen model boyutları bulunur.

**Başarısız olabileceği durumlar:** Eğitim verisinden çok farklı ışık, açı veya arka plan koşulları performansı düşürebilir. Çok küçük, uzaktaki, bulanık veya kısmen kapanmış nesneler zor tespit edilebilir. Büyük modeller daha fazla işlem gücü ve bellek isteyebilir.

**Hız/doğruluk:** Tek aşamalı yaklaşım, gerçek zamanlı kullanım için avantaj sağlayabilir. Ancak gerçek hız; model boyutu, giriş çözünürlüğü, işlemci/GPU ve yazılım ortamına bağlıdır. Doğruluk ise model ve eğitim verisinin kalitesiyle ilişkilidir.

## 4. Karşılaştırma tablosu

| Özellik | Renk eşikleme + kontur | Hareket tespiti | YOLO |
|---|---|---|---|
| Temel veri | Piksel rengi | Ardışık kareler / arka plan modeli | Öğrenilmiş görüntü özellikleri |
| Nesne sınıfını belirleme | Tek başına sınıflandıramaz | Tek başına sınıflandıramaz | Sınıf tahmini yapar |
| Kamera hareketinden etkilenme | Doğrudan değil; görüntü değişirse etkilenebilir | Yüksek | Eğitim ve görüntü koşullarına bağlı |
| Işık değişiminden etkilenme | Yüksek olabilir | Yüksek olabilir | Eğitim verisine bağlı; etkilenebilir |
| Sabit arka plan gereksinimi | Gerekmez ama sade arka plan faydalıdır | Özellikle arka plan çıkarma için önemlidir | Gerekmez |
| İşlem yükü | Genellikle düşük | Kare farkı düşük, arka plan modeli düşük-orta | Model ve cihaza göre orta-yüksek |
| Temel güçlü yanı | Basit ve hızlı renk segmentasyonu | Hareketli bölgeleri ayırma | Konum ve sınıfı birlikte tahmin etme |
| Temel sınırlaması | Benzer renkler ve ışık | Hareket etmeyen hedefleri kaçırabilme; sınıfı bilememe | Veri ve donanım ihtiyacı; dağılım değişiminde hata |

## 5. Genel değerlendirme

Tek bir yöntemin her koşulda en iyi olduğunu söylemek doğru değildir. Rengi belirgin ve arka planı sade bir hedefte renk eşikleme hızlı bir başlangıç olabilir. Sabit kamera ile hareketli bölgeleri bulmak için hareket tespiti uygundur. Hedefin hangi sınıfa ait olduğunu da belirlemek gerekiyorsa YOLO daha kapsamlı bir seçenek sunar. Sabit kamera senaryosunda hareket tespiti, hedef bölgesini önceden ayırmak için; YOLO ise sınıf tahmini için birlikte değerlendirilebilir. Hangi yaklaşımın seçileceği test verisi ve gerçek çalışma koşullarında ölçülmelidir.

## Kaynakça

- OpenCV. *Thresholding Operations using inRange*. https://docs.opencv.org/4.x/da/d97/tutorial_threshold_inRange.html. Erişim: 29.11.2026.
- OpenCV. *How to Use Background Subtraction Methods*. https://docs.opencv.org/4.x/d1/dc5/tutorial_background_subtraction.html. Erişim: 29.11.2026.
- Ultralytics. *Object Detection*. https://docs.ultralytics.com/tasks/detect/. Erişim: 29.11.2026.
- Ultralytics. *YOLO Architecture Explained*. https://docs.ultralytics.com/guides/yolo-architecture/. Erişim: 29.11.2026.

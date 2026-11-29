# B1 - Görüntü İşleme Kavramları

Bu bölümde ödev kılavuzunda istenen dokuz başlık açıklanmıştır. RGB ve HSV, aynı başlık içinde iki ayrı renk uzayı olarak ele alınmıştır.

## 1. Piksel (Pixel)

Piksel, dijital görüntüyü meydana getiren en küçük örnekleme birimidir. Her piksel, görüntünün renk veya parlaklık bilgisinin bir bölümünü taşır. Pikseller bir araya gelerek görüntüyü oluşturur.

**Örnek:** Bir balonun dijital fotoğrafında balonun rengi ve kenarları, çok sayıda pikselin değerleriyle temsil edilir.

## 2. Çözünürlük (Resolution)

Çözünürlük, görüntünün yatay ve dikey piksel sayısıdır. Genellikle genişlik × yükseklik şeklinde belirtilir. Daha yüksek çözünürlük daha fazla görüntü ayrıntısı taşıyabilir; fakat işlenecek veri miktarını da artırır.

**Örnek:** 1920 × 1080 çözünürlüklü görüntü, 640 × 480 çözünürlüklü görüntüden daha fazla piksel içerir.

## 3. FPS (Frames Per Second)

FPS, bir saniyede alınan veya görüntülenen kare sayısını ifade eder. Video akışının zamansal akıcılığını ve görüntü işleme sisteminin kareleri ne sıklıkla değerlendirebildiğini anlatmak için kullanılır.

**Örnek:** 30 FPS çalışan kamera saniyede 30 kare üretir. Kareler arasındaki ideal zaman aralığı 1/30 saniye, yani yaklaşık 33,33 milisaniyedir.

## 4. RGB ve HSV renk uzayları

### RGB

RGB, kırmızı (Red), yeşil (Green) ve mavi (Blue) kanallarından oluşan renk modelidir. Her kanalın yoğunluğu farklı değerler alarak renkleri meydana getirir.

**Örnek:** Bir görüntüdeki kırmızı nesnenin piksellerinde kırmızı kanalının değeri, uygun koşullarda diğer kanallara göre daha yüksek olabilir.

### HSV

HSV; renk tonu (Hue), doygunluk (Saturation) ve parlaklık/değer (Value) bileşenlerini kullanır. Renk bilgisini parlaklık bileşeninden ayrı ele aldığı için renk aralığına göre nesne ayırma çalışmalarında kullanışlıdır. Bununla birlikte ışık değişimlerinden tamamen etkilenmez anlamına gelmez.

**Örnek:** OpenCV'deki `inRange` işlemiyle görüntü HSV uzayına dönüştürülüp seçilen Hue-Saturation-Value aralığındaki pikseller maske hâline getirilebilir.

## 5. Hareket bulanıklığı (Motion Blur)

Hareket bulanıklığı, kamera pozlama süresince nesnenin veya kameranın hareket etmesi nedeniyle görüntüde oluşan iz ve netlik kaybıdır. Nesnenin kenarları ve ayrıntıları belirsizleşebilir.

**Örnek:** Hızlı hareket eden küçük bir nesnenin fotoğrafında nesne keskin kenarlarla değil, uzamış ve bulanık bir şekille görünebilir.

## 6. Nesne tespiti (Object Detection)

Nesne tespiti, bir görüntü veya video karesindeki nesnelerin sınıfını ve konumunu belirleme işlemidir. Bir nesne tespit sistemi genellikle nesne sınıfı, sınırlayıcı kutu ve güven skoru üretir.

**Örnek:** Bir görüntüdeki balonun yerini bulup çevresine kutu çizmek ve sınıfını “balon” olarak etiketlemek.

## 7. Sınırlayıcı kutu (Bounding Box)

Sınırlayıcı kutu, tespit edilen nesneyi çevreleyen dikdörtgendir. Kutunun koordinatları nesnenin görüntüdeki yaklaşık konumunu ve boyutunu gösterir.

**Örnek:** Bir tespit modelinin nesneyi sol üst ve sağ alt köşe koordinatlarıyla tanımlanan bir dikdörtgen içine alması.

## 8. IoU (Intersection over Union)

IoU, modelin tahmin ettiği sınırlayıcı kutu ile gerçek kutunun ne kadar örtüştüğünü ölçer. Kesişim alanının iki kutunun birleşim alanına bölünmesiyle hesaplanır. Değer 0 ile 1 arasında değişir; 1 tam örtüşmeyi, 0 hiç örtüşme olmamasını ifade eder.

**Formül:** `IoU = Kesişim Alanı / Birleşim Alanı`

**Örnek:** Tahmin kutusu gerçek kutuyla büyük ölçüde örtüşüyorsa IoU değeri 1'e yaklaşır.

## 9. Güven skoru (Confidence Score)

Güven skoru, modelin bir tespiti hangi güven düzeyinde yaptığına ilişkin tahmin değeridir. Birçok nesne tespit modelinde 0 ile 1 arasında gösterilir. Yüksek skor, modelin tahminine daha fazla güven duyduğunu belirtir; fakat tahminin kesinlikle doğru olduğunu garanti etmez.

**Örnek:** Modelin bir nesne için “balon” sınıfı ve 0,92 güven skoru üretmesi, bu sınıf tahminine yüksek güven atadığını gösterir.

## Kaynakça

- OpenCV. *Thresholding Operations using inRange*. https://docs.opencv.org/4.x/da/d97/tutorial_threshold_inRange.html. Erişim: 29.11.2026.
- Ultralytics. *Object Detection*. https://docs.ultralytics.com/tasks/detect/. Erişim: 29.11.2026.
- Ultralytics. *Model Evaluation and Fine-Tuning*. https://docs.ultralytics.com/guides/model-evaluation-insights/. Erişim: 29.11.2026.

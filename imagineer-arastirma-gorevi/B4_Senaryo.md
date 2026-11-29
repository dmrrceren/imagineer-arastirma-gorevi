# B4 - Senaryo Değerlendirmesi

**Senaryo:** Kapalı bir alanda sabit bir kamerayla 5-15 metre uzaklıkta hareket eden balon ve maket hedefleri tespit edilmek istenmektedir.

## İlk olarak hangi yöntemi denerdim?

İlk deneme için sabit kamera varsayımından yararlanarak **arka plan çıkarma tabanlı hareket tespitini** seçerdim. Kamera sabit olduğu ve hedefler hareket ettiği için arka plan modeli ile değişen bölgeler ayrıştırılabilir. Bu yöntem, sahnede hareketli alanların nerede olduğunu hızlıca görmeye yarayan bir başlangıç çizgisi sağlar.

Ancak hareket tespiti tek başına bir bölgenin balon mu, maket mi veya başka bir nesne mi olduğunu söylemez. Nesne sınıfının belirlenmesi gerektiğinde, uygun görüntülerle eğitilmiş bir nesne tespit modeli (örneğin YOLO) ikinci aşamada değerlendirilebilir. Böylece hareket tespiti hareketli alanı ayırırken, nesne tespiti sınıf ve konum tahmini yapar. Bu öneri bir araştırma yaklaşımıdır; ölçülmüş bir performans sonucu değildir.

## Işık değişirse nasıl etkilenir?

Işık değişimi, kameranın gördüğü piksel değerlerini değiştirerek arka plan modelinde yanlış hareket bölgeleri oluşturabilir. Ani parlaklık değişimi veya gölge, gerçek bir nesne hareketi olmasa bile fark üretir. Renk eşikleme de bu değişimden etkilenebilir; YOLO da eğitimde görmediği aşırı ışık koşullarında daha fazla hata yapabilir.

**Değerlendirme ve önlem:** Farklı ışık düzeylerinde test görüntüleri alınmalı; yanlış ön plan alanları ve kaçırılan hedefler kaydedilmelidir. Model kullanılıyorsa eğitim ve doğrulama verilerinde farklı aydınlatma koşulları temsil edilmelidir.

## Hedefin bir kısmı kapanırsa nasıl etkilenir?

Hedefin bir bölümü başka bir nesne tarafından kapatıldığında görünür şekil ve özellikler azalır. Kontur eksik kalabilir, hareket maskesi hedefi parçalara ayırabilir ve nesne tespit modeli sınıf tahmininde zorlanabilir.

**Değerlendirme ve önlem:** Kısmi kapanma içeren örnek görüntülerle sistem test edilmeli; hedefi hiç bulamama ve yanlış sınıflandırma durumları ayrı kaydedilmelidir. Birden fazla ardışık kareyi incelemek, bazı durumlarda hedefin tekrar görünür olduğu karelerden yararlanmayı sağlayabilir.

## Görüntü bulanıklaşırsa nasıl etkilenir?

Hareket bulanıklığı hedefin sınırlarını ve küçük ayrıntılarını belirsizleştirir. Bu durum kontur çıkarmayı ve nesne sınıflandırmasını zorlaştırır. Küçük veya uzaktaki hedefler daha fazla etkilenebilir.

**Değerlendirme ve önlem:** Net ve bulanık karelerde tespit sonuçları karşılaştırılmalı; kamera konumu, pozlama ve aydınlatma koşulları gözden geçirilmelidir. Bulanık örnekler sistemin dayanıklılığını ölçmek için test kümesine eklenebilir.

## Sorunları nasıl fark eder ve ne yapardım?

Sistemin çıktıları; tespit sayısı, kaçırılan hedefler, yanlış tespitler, güven skorları ve farklı koşullardaki Precision/Recall sonuçları üzerinden izlenebilir. Görüntü kalitesi ve işlem süresi de kaydedilmelidir. Bir sorun fark edildiğinde önce ilgili koşul (ışık, kapanma, bulanıklık veya kamera sabitliği) belirlenir; ardından aynı koşulda tekrar test yapılarak değişikliğin etkisi karşılaştırılır.

**Sonuç:** Sabit kamera ve hareketli hedef senaryosunda arka plan çıkarma iyi bir ilk temel yöntemdir. Hedef türlerinin de ayırt edilmesi gerekiyorsa bu yaklaşım nesne tespiti modeliyle tamamlanabilir. Nihai seçim, 5-15 metre aralığında ve gerçek ortam koşullarında yapılacak testlerle verilmelidir.

## Kaynakça

- OpenCV. *How to Use Background Subtraction Methods*. https://docs.opencv.org/4.x/d1/dc5/tutorial_background_subtraction.html. Erişim: 29.11.2026.
- Ultralytics. *Object Detection*. https://docs.ultralytics.com/tasks/detect/. Erişim: 29.11.2026.
- Ultralytics. *Model Evaluation and Fine-Tuning*. https://docs.ultralytics.com/guides/model-evaluation-insights/. Erişim: 29.11.2026.

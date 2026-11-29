# B3 - Kısa Teknik Sorular

## Soru 1 - IoU hesabı

A kutusunun köşeleri (0,0) ve (4,4); B kutusunun köşeleri (2,2) ve (6,6) olarak verilmiştir.

**1. Kutu alanları**

Her iki kutunun genişliği 4, yüksekliği 4 birimdir:

- A alanı = 4 × 4 = 16
- B alanı = 4 × 4 = 16

**2. Kesişim alanı**

Ortak bölge x yönünde 2 birim, y yönünde 2 birimdir:

- Kesişim = 2 × 2 = 4

**3. Birleşim alanı**

Birleşim alanı = A alanı + B alanı - kesişim alanı

- Birleşim = 16 + 16 - 4 = 28

**4. IoU**

IoU = Kesişim / Birleşim = 4 / 28 = 1/7, yani **yaklaşık 0,143**

**Yorum:** Kutuların kesişim oranı yaklaşık %14,3'tür. Bu, tahmin kutusuyla gerçek kutunun düşük düzeyde örtüştüğünü gösterir.

## Soru 2 - FPS ve kare işleme süresi

30 FPS kamera için ardışık kareler arasındaki süre:

- 1000 ms / 30 = **33,33 ms**

Bir kareyi işlemek 50 ms sürüyorsa bir saniyede teorik olarak işlenebilecek kare sayısı:

- 1000 ms / 50 ms = **20 kare/saniye (20 FPS)**

**Yorum:** Kamera saniyede 30 kare üretirken işlem hattı saniyede 20 kare işleyebilmektedir. Başka bir deyişle işleme hızı kameranın kare üretim hızından düşüktür; sistem bütün kareleri aynı hızda işleyemez.

## Soru 3 - %95 doğruluğun yanıltıcı olması

Test görüntülerinin %95'inde hedef bulunmuyorsa, her görüntüye “hedef yok” diyen bir sistem görüntülerin %95'ini doğru etiketleyerek %95 Accuracy elde edebilir. Buna rağmen sistem hiçbir gerçek hedefi bulamamıştır. Bu nedenle sınıf dağılımı dengesiz olduğunda tek başına Accuracy yeterli bir ölçüt değildir.

Bakılması gereken ölçütler:

- **Precision (Kesinlik):** Pozitif tahminlerin ne kadarının gerçekten pozitif olduğunu gösterir: TP / (TP + FP).
- **Recall (Duyarlılık):** Gerçek pozitif örneklerin ne kadarının bulunduğunu gösterir: TP / (TP + FN).
- **F1-Score:** Precision ve Recall değerlerinin harmonik ortalamasıdır.
- **Confusion Matrix (Karışıklık Matrisi):** Doğru ve yanlış tahminlerin sınıflara göre dağılımını gösterir.

**Sonuç:** Hedef tespitinde hedefleri kaçırmamak ve yanlış alarm üretmemek birlikte değerlendirilmelidir. Bu nedenle Precision, Recall, F1 ve karışıklık matrisi Accuracy ile birlikte incelenmelidir.

## Kaynakça

- Ultralytics. *Model Evaluation and Fine-Tuning* (IoU ve güven skoru açıklamaları). https://docs.ultralytics.com/guides/model-evaluation-insights/. Erişim: 29.11.2026.
- scikit-learn. *Metrics and scoring: quantifying the quality of predictions*. https://scikit-learn.org/stable/modules/model_evaluation.html. Erişim: 29.11.2026.
- scikit-learn. *confusion_matrix*. https://scikit-learn.org/stable/modules/generated/sklearn.metrics.confusion_matrix.html. Erişim: 29.11.2026.

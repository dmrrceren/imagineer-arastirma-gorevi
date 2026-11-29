# A3 - Temsili Sistem Şeması (İsteğe Bağlı)

Aşağıdaki şema, görüntü işleme temelli bir sistemin üst düzey ve eğitim amaçlı akışını gösterir. Gerçek bir sistem tasarımı veya çalıştırma talimatı değildir.

```mermaid
flowchart TD
    A[Kamera görüntüsü] --> B[Görüntü ön işleme]
    B --> C[Nesne tespiti]
    C --> D[Sınıf ve konum bilgisinin değerlendirilmesi]
    D --> E{Güvenlik koşulları uygun mu?}
    E -- Hayır --> F[Güvenli duruş]
    E -- Evet --> G[Kontrollü test için izinli sistem durumu]
    H[Acil durdurma girişi] --> F
    G --> I[Durum ve sonuç kaydı]
    F --> I
```

- **Kamera görüntüsü:** Ortamdaki görüntüyü sisteme aktarır.
- **Görüntü ön işleme:** Kareyi analiz için hazırlar.
- **Nesne tespiti:** Görüntüdeki nesnelerin yerini belirler.
- **Sınıf ve konum değerlendirmesi:** Model çıktısını yorumlar.
- **Güvenlik koşulu:** Sistem durumunun güvenli olup olmadığını denetleyen bağımsız kontrol katmanıdır.
- **Acil durdurma:** Herhangi bir aşamada güvenli duruşa geçilmesini sağlayan ayrı bir girdi olarak gösterilmiştir.
- **Durum kaydı:** Sonuçların ve duruş nedenlerinin sonradan incelenebilmesi için kayıt oluşturur.

**Not:** Şema, ödevde istenen kamera-karar-hareket/işlem-emniyet kavramlarını genel düzeyde ilişkilendirir. Yarışmanın resmî sistem mimarisi olarak değerlendirilmemelidir.

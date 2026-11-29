# Ek-1 - Yapay Zekâ Kullanım Beyanı

Bu araştırma görevinin hazırlanması sırasında ChatGPT kullanılmıştır. Araç; konuların anlaşılmasına, bölüm taslağının oluşturulmasına, açıklamaların sadeleştirilmesine ve sayısal soruların çözüm adımlarının kontrol edilmesine yardımcı olmuştur. Yarışma şartnamesine ilişkin bilgiler, TEKNOFEST'in resmî sayfasında bağlantısı verilen teknik PDF ile karşılaştırılmış; görüntü işleme açıklamaları OpenCV ve Ultralytics dokümantasyonlarıyla desteklenmiştir. Sınıflandırma metrikleri için scikit-learn dokümantasyonundan yararlanılmıştır.

| Bölüm | Kullanılan araç | Ne için kullanıldı? | Nasıl kontrol edildi? | Düzeltilen / dikkat edilen nokta |
|---|---|---|---|---|
| A1 | ChatGPT | Şartname maddelerini anlaşılır bir özete dönüştürme | TEKNOFEST'in resmî şartname PDF'sindeki görev ve puanlama maddeleriyle karşılaştırma | Dosya adındaki V1.5 ile PDF içindeki son sürüm kaydının V1.4 olması ve takvim tablosundaki geçersiz başvuru tarihi yazımı not edildi; şartnamede belirtilmeyen hız bilgisi tahmin edilmedi. |
| A2 | ChatGPT | README, dosya yapısı ve commit mesajlarına ilişkin taslak oluşturma | GitHub üzerinde depo ve commitlerin gerçekten oluşup oluşmadığını kontrol etme | Depo ve commitler kullanıcının GitHub hesabında ayrıca oluşturulmalıdır. |
| B1 | ChatGPT | Görüntü işleme kavramlarını açıklama | OpenCV ve Ultralytics dokümantasyonlarını inceleme | Güven skorunun kesin doğruluk anlamına gelmediği açıklandı. |
| B2 | ChatGPT | Üç tespit yaklaşımını karşılaştırma | OpenCV ve Ultralytics dokümantasyonlarını inceleme | Hız/doğruluk için ölçülmemiş sayısal değerler verilmedi; genel değerlendirme olduğu belirtildi. |
| B3 | ChatGPT | IoU, FPS ve dengesiz veri sorularını çözme | İşlemleri yeniden hesaplama ve metrik tanımlarını kontrol etme | IoU sonucu 4/28 = 0,143 olarak gösterildi; yalnızca Accuracy kullanmanın sakıncası açıklandı. |
| B4 | ChatGPT | Senaryoya uygun yöntemi tartışma | OpenCV arka plan çıkarma ve Ultralytics nesne tespiti açıklamalarını inceleme | Hareket tespitinin nesne sınıfını tek başına belirlemediği belirtildi. |
| A3 | ChatGPT | Temsili sistem akış şeması hazırlama | Şemanın ödevde istenen kamera, karar ve emniyet adımlarını içerdiğini kontrol etme | Şemanın yarışmanın resmî mimarisi olmadığı açıkça belirtildi. |

## Kısa değerlendirme

Yapay zekâ, araştırma ve yazım sürecini desteklemek için yardımcı araç olarak kullanılmıştır. Nihai teslimden önce metinler ve kaynaklar kullanıcı tarafından kontrol edilmelidir.

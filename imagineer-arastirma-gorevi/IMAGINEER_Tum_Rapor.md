# IMAGINEER - Araştırma Görevi

**Hazırlayan:** Ceren Demirer  
**Teslim:** GitHub deposu bağlantısı ile

---

# A1 - TEKNOFEST Çelikkubbe Hava Savunma Sistemleri Yarışması 2026

## 1. İncelenen şartname ve sürüm bilgisi

İncelenen belge, kullanıcı tarafından sağlanan **2026 Çelikkubbe Hava Savunma Sistemleri Yarışması Teknik Şartnamesi** PDF'sidir. Yüklenen dosyanın adı `2026_Şartname_TR_v1.5_Y0WSf.pdf` biçimindedir. Ancak PDF'nin 5. sayfasındaki “Versiyonlar” tablosunda listelenen son kayıt **V1.4 - 23.06.2026** olarak görünmektedir. Bu nedenle dosya adındaki V1.5 ifadesi ile belgenin içindeki sürüm tablosu arasında bir uyumsuzluk vardır. Bu özet, kullanıcının sağladığı 22 sayfalık PDF'nin içeriğine dayanmaktadır.

**Belge:** 2026 Çelikkubbe Hava Savunma Sistemleri Yarışması Teknik Şartnamesi  
**Dosya adı:** `2026_Şartname_TR_v1.5_Y0WSf.pdf`  
**PDF içindeki son sürüm kaydı:** V1.4 - 23.06.2026 (PDF sayfa 5)  
**Resmî yarışma sayfası:** https://www.teknofest.org/tr/yarismalar/celikkubbe-hava-savunma-sistemleri-yarismasi/  
**Erişim tarihi:** 29.11.2026

## 2. Yarışmanın amacı ve genel işleyişi

Şartnamenin 1. maddesine göre yarışmanın amacı, takımların verilen senaryolardaki görevleri başarıyla yerine getirebilecek hava savunma sistemleri geliştirmesini ve üretmesini teşvik etmektir. Yarışma, hava savunma sistemlerinin öneminin yaygın biçimde anlaşılmasını ve özgün, yerli ve yetenekli sistemlerin geliştirilmesini hedeflemektedir.

Şartnamenin 2.4. maddesinde yarışma değerlendirme süreci; Ön Tasarım Raporu, Kritik Tasarım Raporu ve yarışma final puanlaması olarak üç bölümde açıklanır. Kritik Tasarım Raporu aşamasını geçen takımlardan ayrıca Görev Kabiliyet Gösterimi Videosu istenir. Final etabının ardından takımlar, tasarım ve uygulama süreçlerini, yaşanan sorunları ve çözüm yollarını içeren Final Değerlendirme Sunumu/Raporu ile değerlendirilir. (Madde 2.4.1-2.4.5)

## 3. Görev aşamaları ve manuel/otonom çalışma

Yarışma üç görev aşamasından oluşur. Manuel modda sistem işlevleri kullanıcı arayüzü üzerinden kullanıcı komutlarıyla yürütülür. Otonom modda ise sistem açılıp bu moda alındıktan sonra tanımlanmış görevleri otomatik olarak gerçekleştirir. Modlar arasındaki geçiş kullanıcı denetimindedir. (Madde 5 ve 6)

| Aşama | Şartnamedeki görev | Çalışma biçimi | Sistemden beklenen temel görev |
|---|---|---|---|
| 1 | Farklı menzillerde duran hedef imhası | Tamamen manuel | Kullanıcı komutuyla sistemi yönlendirme, hedefe nişan alma ve atış görevini yürütme |
| 2 | Sürü saldırısı ve hedeflerin imhası | Otonom | Yaklaşan hedefleri otomatik tespit ve takip ederek parkurdan çıkmadan imha etme |
| 3 | Farklı katmanlardaki hareketli hedeflerin imhası | Otonom | Renk/şekil algısıyla doğru hedefi bulma; hedef türüne ve menziline uygun görev davranışını gerçekleştirme |

Birinci aşamada yönlendirme ve ateş emri kullanıcı komutuyla verilir. İkinci aşamada sistem otonom moda alındıktan sonra hedef tespit, takip ve imha görevlerini kendisi yürütür. Üçüncü aşamada ise sistemin doğru düşman hedefi bulması ve hedef türüne göre uygun mesafede imha etmesi beklenir. (Madde 5.1-5.3 ve 6)

## 4. Aşamalar arası geçiş koşulları ve puanlama

Bir önceki aşamada belirlenen asgari puanı alamayan takım bir üst aşamaya geçemez. Geçiş ve başarı eşikleri şöyledir:

- **1. aşamadan 2. aşamaya geçiş:** En az 20 puan. (Madde 6.1)
- **2. aşamadan 3. aşamaya geçiş:** En az 20 puan. (Madde 6.2)
- **3. aşamada başarılı sayılma:** En az 10 puan. (Madde 6.3)

Genel puan toplamı **500 puandır**. Dağılım şu şekildedir: Ön Tasarım Raporu 10, Kritik Tasarım Raporu 50, Final Değerlendirme Sunumu 40; ebat puanı 20; birinci aşama 100; ikinci aşama 120; üçüncü aşama 160 puan. (Madde 4.4 ve 6.4)

Ebat puanlamasında sistemin en uzun boyutu 60 cm veya altındaysa 20 puan, 60 cm'den büyük ve 100 cm'den küçükse 0 puan verilir. Ayrıca sistemin her boyutunun 100 cm'den küçük olması gerekir. (Madde 4.1 ve 4.4.2)

**Aşama 1 puanlaması:** Yakın menzil hedef imhası 5, orta menzil 10, uzun menzil 20 puandır. Temel görev puanının üst sınırı 80 puandır. 80 puan alan takımlara kalan süreleriyle orantılı, 20 puanın altında bonus verilir. Şartnamedeki formül: `Bonus Süre Puanı = 20 × (parkurda kalan süre / 300)`. Yanlış hedefin imhası için 5 puan ceza uygulanır. Görev süresi 5 dakikadır. (Madde 6.1)

**Aşama 2 puanlaması:** Her turda bir hedef imhası 5, iki hedef imhası 15, üç hedef imhası 30 puandır. Dört turun tamamı için maksimum puan 120'dir. Tur başına hedef vuramama cezası 5 puandır. Süre sınırı olmaksızın dört tur tamamlandığında aşama biter. (Madde 6.2)

**Aşama 3 puanlaması:** F-16 hedefi 30, helikopter ve balistik füze hedefleri 20, mini/mikro İHA hedefi 10 puandır. Sekiz tur için maksimum puan 160'tır. Dost hedefin vurulması ve/veya düşman hedefin vurulamaması durumunda tur başına en fazla 10 puan ceza uygulanır. (Madde 6.3)

## 5. Hedef türleri, mesafeler, hareket ve hız bilgisi

Şartnamenin 5.4. maddesinde dört hedef maketi belirtilir: **balistik füze, helikopter, savaş uçağı (F-16) ve mini/mikro İHA**. Hedef maketlerinin altına kırmızı balon yerleştirilir. Balon patlatıldığında hedef imha edilmiş kabul edilir; maketler hedef teşhisi amacıyla kullanılır ve değerlendirme balonun imhası üzerinden yapılır. (Madde 5.4)

| Aşama | Hedef ve hareket bilgisi | Mesafe bilgisi | Hız bilgisi |
|---|---|---|---|
| 1 | Dört farklı hedef tipi kullanılır. Hedefler durağandır. Aynı hedef seti tüm menzillerde yer alır. Dört hedefin imha sırası yarışmacı takıma zarfla bildirilir. | Yaklaşık 5, 10 ve 15 metre | Hedefler durağan olduğu için hareket hızı söz konusu değildir. |
| 2 | Dört tur süren sürü saldırısı yapılır; bu aşamada süre sınırı yoktur. Üç farklı kolda toplam üç hedef, A noktasından B noktasına önceden tanımlı yolda hareket eder. Balistik füze ve mini/mikro İHA maketlerinin kullanılması planlanır. Bu aşamada hedef tipi sınıflandırması beklenmez. | Parkur üzerinde yaklaşan hedefler; şartnamede ayrıca sayısal bir hedef mesafe aralığı verilmemiştir. | Sayısal hedef hızı belirtilmemiştir. |
| 3 | Sekiz tur gerçekleştirilir. Her turda bir düşman hedef ve iki dost unsur sisteme doğru yaklaşır. Düşman hedefin bulunduğu kol rastgele seçilir. | F-16: 10-15 m; helikopter ve balistik füze: 5-15 m; mini/mikro İHA: 0-15 m | Sayısal hedef hızı belirtilmemiştir. |

Aşama 1'de hedefler durağandır ve 5, 10, 15 metre menzillerde bulunur. Aşama 2'de hedefler üç ayrı koldan tanımlı parkur üzerinde hareket eder. Aşama 3'te de hedefler hareketlidir. Şartname hareketli hedefler için sayısal hız değeri vermemektedir; bu nedenle hız konusunda tahmin yapılmamıştır. (Madde 6.1-6.3)

## 6. Dost ve düşman hedeflerin ayrılması; yanlış hedefin sonucu

Birinci ve ikinci aşamalarda yalnızca kırmızı renkli hedef maketleri bulunur. Üçüncü aşamada hedef renkleri dost-düşman ayrımında kullanılır: **mavi dost hedefi, kırmızı düşman hedefi** temsil eder. (Madde 5.4)

Üçüncü aşamada dost hedefin vurulması ve/veya düşman hedefin vurulamaması ceza puanı doğurur. Bu ceza tur başına en fazla 10 puanla sınırlandırılmıştır. Dört ardışık tur boyunca düşman hedefi vuramayan takım aşamada başarısız sayılır ve 0 puan alır. (Madde 6.3)

Diğer aşamalarda da hatalı sonuçların puan etkisi vardır: birinci aşamada hedeflerin zarfla verilen sıraya göre imha edilmesi gerekir; yanlış sıradaki hedefin imhası 5 puan ceza getirir. İkinci aşamada ise tur başına hedef vuramama cezası 5 puandır. (Madde 6.1 ve 6.2)

## 7. Emniyet kuralları

Şartnamenin 4.2, 6 ve 3. maddelerinde açıklanan güvenlik hükümlerinin öne çıkanları şöyledir:

- Sistem yalnızca hedeflerin bulunduğu tarafa bakabilecek şekilde konumlandırılmalı ve tanımlanan yasak bölgeye dönememelidir. Hareket yasağı olan alan ile atış yasağı olan alan ayrı ayrı tanımlanmalıdır. (Madde 4.2)
- Gerekli güvenlik kuralları uygulanmadan sisteme enerji verilmemelidir. Kabloların elektrik yalıtımı tam olmalı; açıkta kablo veya elektrik bağlantısı bulunmamalıdır. (Madde 4.2)
- Sistemin ana gövdesinde keskin noktalar bulunmamalı, keskin noktalar yuvarlatılmalıdır. Güvenlik koşullarını sağlamayan ve hakem onayı almayan sistemin yarışmasına izin verilmez. (Madde 4.2)
- Sistem üzerinde, dışarı uzanan bir kabloyla güvenli konumda bulunan acil durdurma butonu zorunludur. Buton basmalı, çevirmeli veya manyetik tipte olabilir. Acil durdurma sonrasında yarışmanın devam edip etmeyeceği hakem heyetinin değerlendirmesine bağlıdır. (Madde 6)
- Hakemler güvenlik endişesi veya sorununda yarışmayı durdurma ve sistemin gücünü kesme yetkisine sahiptir. (Madde 3)
- Hedef imha çözümü olarak patlayıcı kullanılması yasaktır. (Madde 6)

## 8. Takvim ve teslim edilmesi gerekenler

Şartnamede yarışma süreci için rapor, video ve final değerlendirme çıktıları tanımlanır:

1. **Ön Tasarım Raporu:** En fazla 10 sayfa; kapak, içindekiler, görseller ve kaynakça bu sınıra dahildir. (Madde 2.4.1)
2. **Kritik Tasarım Raporu:** En fazla 30 sayfa; kapak, içindekiler, teknik görseller ve kaynakça bu sınıra dahildir. (Madde 2.4.3)
3. **Görev Kabiliyet Gösterimi Videosu:** En az 720p çözünürlükte ve 2-5 dakika uzunluğunda tek video hazırlanır. YouTube'a yüklenir; bağlantı KYS formuna eklenir. Videoda istenen yetenekler şartnamede sıralanan sırayla gösterilmelidir. (Madde 2.4.4.1-2.4.4.2)
4. **Final Değerlendirme Sunumu/Raporu:** Final etabından sonra hakemlere sunulur. Tasarım planlarının uygulamayla karşılaştırılmasını, yaşanan sorunları ve çözüm yollarını içermelidir. (Madde 2.4.5)

**Şartnamede yer alan takvim:**

| Tarih | Açıklama |
|---|---|
| `28.20.2026` | Yarışma son başvuru tarihi (Tablo 2'de bu şekilde yazılmıştır; tarih biçimi geçersizdir.) |
| 17.03.2026 - 17:00 | Ön Tasarım Raporu son teslim tarihi |
| 13.04.2026 | Ön Tasarım Raporu sonuçlarının açıklanması |
| 02.06.2026 - 17:00 | Kritik Tasarım Raporu son teslim tarihi (Tablo 2'de `2.06.2026` biçiminde yazılmıştır.) |
| 25.06.2026 | Kritik Tasarım Raporu sonuçlarının açıklanması |
| 17.08.2026 - 17:00 | Sistem kabiliyeti videolarının son teslim tarihi |
| 31.08.2026 | Finale kalan takımların açıklanması |
| 30 Eylül - 4 Ekim 2026 | Yarışma finalleri / TEKNOFEST |

**Tarih tutarsızlığı notu:** Tablo 2'de başvuru tarihi `28.20.2026` olarak yazılmıştır; bu geçerli bir takvim tarihi değildir. Buna karşılık 2.1. maddede başvuruların **28 Şubat 2026** tarihine kadar yapılacağı belirtilmektedir. Bu nedenle tabloda yer alan hatalı yazım sessizce düzeltilmemiş, tutarsızlık burada açıklanmıştır. Tarihlerde değişiklik yapma hakkının TEKNOFEST Yarışmalar Komitesinde olduğu da şartnamede belirtilir. (Madde 2.1 ve 2.2)

## 9. Şartnamede açıkça yazmayan, takımın bilmesi yararlı üç konu

Aşağıdaki üç madde şartnamede yer alan zorunlu kurallar değil, şartnameden hareketle geliştirilmiş takım çalışma önerileridir:

1. **Görev ve sorumluluk dağılımı:** Yazılım, elektronik, mekanik, test ve dokümantasyon işlerinin takım üyeleri arasında önceden paylaşılması ekip koordinasyonunu artırabilir.
2. **Test kayıtlarının tutulması:** Testlerde tarih, ortam koşulu, kullanılan görüntü/veri, gözlenen hata ve sonuçların kaydedilmesi sorunların karşılaştırılmasını kolaylaştırabilir.
3. **Sürüm ve iletişim takibi:** Rapor ve yazılım dosyalarının sürüm kontrolüyle saklanması; KYS, resmî yarışma sayfası ve soru-cevap kanalının düzenli takip edilmesi duyuru veya değişikliklerin kaçırılmasını önleyebilir.

## Kaynakça

- TEKNOFEST. (2026). *Çelikkubbe Hava Savunma Sistemleri Yarışması Teknik Şartnamesi*. Kullanıcı tarafından sağlanan PDF: `2026_Şartname_TR_v1.5_Y0WSf.pdf` (22 sayfa). Erişim: 29.11.2026.
- TEKNOFEST. *Çelikkubbe Hava Savunma Sistemleri Yarışması - 2026*. https://www.teknofest.org/tr/yarismalar/celikkubbe-hava-savunma-sistemleri-yarismasi/. Erişim: 29.11.2026.

---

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

---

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

---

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

---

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

---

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

---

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

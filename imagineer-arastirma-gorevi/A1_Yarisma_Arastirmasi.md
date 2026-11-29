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

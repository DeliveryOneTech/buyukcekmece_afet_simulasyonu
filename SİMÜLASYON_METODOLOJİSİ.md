# Afet Sonrası Lojistik Simülasyonu: Metodoloji ve Senaryo Tasarımı

*Büyükçekmece Pilot Bölgesi — Mw 7,5 Deprem Senaryosu*

---

## 1. Giriş

Bu simülasyon, olası bir Mw 7,5 büyüklüğündeki deprem sonrasında Büyükçekmece ilçesinde acil yardım malzemelerinin toplanma alanlarına nasıl ulaştırılacağını modellemektedir. Altı farklı senaryo üzerinden, Delivery One ürünlerinin (Picksy Pro otonom kargo dolabı ve Picksy Air teslimat droneları) afet lojistiğine katkısı analiz edilmektedir.

Amaç, drone destekli dağıtım ile yalnızca kara lojistiğine dayalı dağıtım arasındaki farkı somut verilerle ortaya koymaktır.

---

## 2. Veri Kaynakları

Simülasyonda kullanılan tüm veriler kamuya açık kaynaklardan elde edilmiştir:

| Veri | Kaynak | Kullanım Amacı |
|------|--------|----------------|
| Bina hasar oranları | İBB-Kandilli Deprem Kayıp Tahmini Projesi (2019) | Yapısal hasar ve can kaybı tahminleri |
| Nüfus verileri | TÜİK / Türkiye API | Mahalle bazında nüfus yoğunluğu |
| Toplanma alanları | e-Devlet / AFAD | Toplanma alanı konumları ve kapasiteleri |
| Acil ulaşım yolları | UKOME / İBB Açık Veri Portalı | 1. Derece acil ulaşım yol ağı |
| Eczane konumları | OpenStreetMap | Tıbbi malzeme kaynak noktaları |
| İtfaiye istasyonları | itfaiye.ibb.gov.tr / OpenStreetMap | Arama-kurtarma ekipmanı kaynak noktaları |
| Yaralanma oranları | İBB-Kandilli raporu + HAZUS (FEMA) metodolojisi | P2 talep hesabı |
| Yerinden edilme davranışı | 2023 Kahramanmaraş depremi gözlemleri | Gerçekçi yerinden edilme oranı |

### 2.1 Deprem Senaryosu

Simülasyon, İBB-Kandilli Rasathanesi'nin 2019 yılında yayınladığı **"İstanbul İli Olası Deprem Kayıp Tahminlerinin Güncellenmesi"** projesindeki **Mw 7,5 gece senaryosunu** temel almaktadır. Bu senaryo, İstanbul'un en kötümser deprem senaryosu olup, bina içi doluluk oranının en yüksek olduğu gece saatlerini modellemektedir.

---

## 3. Paket Türleri ve Talep Hesabı

Simülasyonda üç öncelik seviyesinde malzeme paketi tanımlanmıştır:

### P1 — Arama-Kurtarma Ekipmanları (Kritik Öncelik)

**İçerik:** Portatif jeneratör, kırıcı-delici alet, termal kamera, akustik dinleme cihazı

**Talep hesabı:** Çöken bina sayısına bağlıdır. İBB-Kandilli raporuna göre İstanbul'daki binaların yaklaşık %1'inin çok ağır hasar göreceği (kısmi veya tam çökme) tahmin edilmektedir. Her çöken bina bir arama-kurtarma noktası oluşturur ve bir adet SAR ekipman paketi gerektirir.

> *Örnek: 10.000 nüfuslu bir mahallede yaklaşık 625 bina bulunur (bina başına ortalama 16 kişi — TÜİK verisi). Bunların %1'i olan ~6 bina çökme riski taşır. Dolayısıyla 6 adet P1 paketi gerekir.*

### P2 — Tıbbi Malzeme (Yüksek Öncelik)

**İçerik:** İlk yardım çantası, tıbbi sarf malzeme, telsiz

**Talep hesabı:** Yaralı kişi sayısına bağlıdır. İBB-Kandilli raporu İstanbul genelinde ~8.100 ağır yaralı ve ~39.650 hastanede tedavi gerektiren yaralı öngörmektedir. Bu oranlar nüfusa göre ölçeklenerek her mahalle için P2 talebi hesaplanır.

Büyükçekmece, Kuzey Marmara Fay Hattı'na yakınlığı nedeniyle İstanbul ortalamasının yaklaşık 1,5 katı risk taşımaktadır. Bu faktör yaralanma oranlarına uygulanmıştır.

### P3 — Temel İhtiyaç Malzemeleri (Orta Öncelik)

**İçerik:** Battaniye, gıda paketi, su, hijyen malzemesi

**Talep hesabı:** Yerinden edilen kişi sayısına bağlıdır. Nüfusun **%30**'unun yerinden edileceği varsayılmaktadır. Bu oran, yapısal hasar oranının (%17 — orta + ağır + çok ağır hasarlı binalar) üzerindedir; çünkü 2023 Kahramanmaraş depremi ve Nisan 2025 İstanbul depremi sonrası gözlemlenen davranışsal faktör hesaba katılmıştır: hasarsız binalarda yaşayan kişilerin önemli bir bölümü de artçı deprem korkusuyla binalarına girmeyerek açık alanlarda geçici barınma aramaktadır.

### 3.1 Büyükçekmece Toplam Talep Tahmini

Büyükçekmece nüfusu: ~276.000 kişi

| Paket Türü | Tahmini Toplam Talep | Hesaplama Temeli |
|------------|---------------------|------------------|
| P1 (SAR) | ~173 paket | ~17.250 bina × %1 çökme |
| P2 (Tıbbi) | ~927 paket | ~276.000 × %0,335 yaralanma |
| P3 (Temel) | ~82.900 paket | ~276.000 × %30 yerinden edilme |

> P3 talebi, mevcut kapasitenin çok üzerindedir. Bu beklenen bir durumdur — simülasyon, kısıtlı kaynakların önceliklendirme ile nasıl dağıtılacağını göstermektedir.

---

## 4. Talep Dağıtımı

### 4.1 Mahalleden Toplanma Alanına Dağıtım

Her mahallenin talep miktarı, çevresindeki toplanma alanlarına **mesafe ile ters orantılı** olarak dağıtılır. Yakın toplanma alanları daha fazla talep alır. Bu hesaplamada mahalle merkezinden toplanma alanı merkezine olan kuş uçuşu mesafesi kullanılır.

### 4.2 Kapasite Taşması

Toplanma alanlarının fiziksel kapasiteleri, e-Devlet'ten alınan poligon alanlarından hesaplanır (FEMA standardı: kişi başına 2 m²). Kapasite aşıldığında, taşan nüfus en yakın boş kapasiteli toplanma alanına yönlendirilir. Tüm alanlar dolduğunda kalan nüfus "ulaşılamaz" olarak sınıflandırılır.

---

## 5. Zamana Bağlı Talep Evrimi

Talep sabit değildir. 48 saatlik simülasyon boyunca her paket türü farklı bir zaman profili izler:

| Saat | P1 (SAR) | P2 (Tıbbi) | P3 (Temel İhtiyaç) |
|------|----------|------------|---------------------|
| 0 | %100 — deprem anında hemen gerekli | %10 — yaralılar henüz ulaşmıyor | %5 — yerinden edilme başlangıcı |
| 2 | %100 — kurtarma operasyonları başladı | %30 — ilk yaralılar ulaşmaya başlıyor | %10 — yerinden edilme devam ediyor |
| 6 | %100 — kurtarma operasyonları yoğun | %60 — yaralılar toplanma alanlarına ulaşıyor | %25 — barınma ihtiyacı artıyor |
| 12 | %100 — operasyonlar devam ediyor | %90 — çoğu yaralı ulaştı | %50 — nüfusun yarısı toplanma alanlarında |
| 24 | %100 — azalan ihtiyaç | %100 — tam kapasite | %90 — neredeyse tüm yerinden edilenler ulaştı |
| 48 | %100 — sürdürme | %100 | %100 — tam talep |

**Tekrarlayan talep:** Her 6 saatte bir ek talep oluşur (P1: +%20, P2: +%10, P3: +%5). Bu, bozulan koşullar, yeni gelenler ve tükenen malzemelerin yenilenmesi ihtiyacını yansıtır.

> *Bu profiller, 2023 Kahramanmaraş depremi sonrası AFAD müdahale zaman çizelgeleri ve operasyonel gözlemlerden uyarlanmıştır.*

---

## 6. Senaryo Tasarımı

Simülasyon, altı senaryo üzerinden çalışır. İlk üç senaryo (A/B/C) Delivery One drone teknolojisinin kullanıldığı durumları, son üç senaryo (D/E/F) yalnızca mevcut kara altyapısına dayalı durumları temsil eder.

### 6.1 Delivery One Drone'lu Senaryolar

#### Senaryo A — Tüm Yollar Açık + Drone

**Varsayım:** Deprem sonrasında tüm ana yollar ve acil ulaşım yolları açıktır. Hem kara hem hava lojistiği birlikte çalışır.

| Parametre | Değer | Gerekçe |
|-----------|-------|---------|
| Ulaşım oranı | %90 | Yollar açık, nüfusun büyük çoğunluğu toplanma alanlarına ulaşabilir |
| Acil yollar | Açık | UKOME 1. Derece yol ağı kullanılabilir |
| Diğer yollar | Açık | Tüm yol ağı fonksiyonel |
| Drone rolü | Uzak/erişilmez alanlara hızlı teslimat | Kara teslimatını tamamlayıcı rol |

**Amaç:** Referans ölçümü. En iyi durum senaryosunda sistemin performansını belirler.

#### Senaryo B — Kısmi Yıkım + Drone

**Varsayım:** Deprem sonrası hasar nedeniyle normal yollar kullanılamaz durumda. Yalnızca 1. Derece acil ulaşım yolları kısmen açıktır ve zamanla bozulma gösterir.

| Parametre | Değer | Gerekçe |
|-----------|-------|---------|
| Ulaşım oranı | %60 → %35 (zamanla azalan) | Yol hasarı ve trafik yoğunluğu artar |
| Acil yollar | Açık ama bozulan | UKOME yolları kısmen kullanılabilir, zamanla moloz ve trafik nedeniyle daralır |
| Diğer yollar | Kapalı | Hasarlı veya molozla tıkalı |
| Drone rolü | Zamanla artan öneme sahip | Kara ulaşımı bozuldukça drone birincil teslimat aracı olur |

**Yol bozulma modeli:** İBB-Kandilli raporundaki yol kapanma analizine dayalıdır. İlk saatlerde acil yolların %80'i kullanılabilirken, 24 saat sonra bu oran %20'ye düşer. Bu, hem yapısal hasar hem de acil müdahale trafiğinden kaynaklanır.

**Amaç:** Gerçekçi deprem sonrası koşulları temsil eder. Drone'ların kısıtlı altyapıda nasıl fark yarattığını gösterir.

#### Senaryo C — Tam Yıkım (Stres Testi) + Drone

**Varsayım:** Tüm yollar kapalıdır. Malzeme yalnızca deniz yoluyla gelir ve drone ile dağıtılır.

| Parametre | Değer | Gerekçe |
|-----------|-------|---------|
| Ulaşım oranı | %30 | Yalnızca yürüme mesafesindekiler ulaşabilir |
| Acil yollar | Kapalı | Tam altyapı çöküşü varsayımı |
| Diğer yollar | Kapalı | Tam altyapı çöküşü varsayımı |
| Drone rolü | %100 teslimat | Tek dağıtım yöntemi |

**Amaç:** Sistemin stres testi. Drone filosunun kendi başına ne kadar alanı kapsayabildiğini ölçer.

### 6.2 Drone'suz Senaryolar (Karşılaştırma)

Bu senaryolar, aynı deprem koşullarını Delivery One teknolojisi **olmadan** modelleyerek drone katkısının etkisini ortaya koyar.

#### Senaryo D — Tüm Yollar Açık (Drone Yok)

Senaryo A ile aynı yol koşulları, ancak drone ve depo altyapısı yoktur. Yalnızca eczane ve itfaiye istasyonlarından kara yoluyla teslimat yapılır.

#### Senaryo E — Acil Yollar (Drone Yok)

Senaryo B ile aynı yol koşulları, ancak drone yoktur. Kısıtlı yol ağında yalnızca kara teslimatı.

#### Senaryo F — Altyapı Yok (Stres Testi)

En kötü durum senaryosu. Ne yol ne de drone erişimi vardır. Hiçbir teslimat yapılamaz.

**Amaç:** Drone'lu ve drone'suz senaryoların karşılaştırmasıyla, Delivery One teknolojisinin afet müdahalesine katma değeri somutlaştırılır.

---

## 7. Teslimat Kaynakları ve Mekanikleri

### 7.1 Deniz İkmali (Marina — Yalnızca A/B/C)

Mimar Sinan Marinası üzerinden her 4 saatte bir toplu malzeme gönderimi yapılır:

| Paket Türü | Parti Büyüklüğü | Gerekçe |
|------------|-----------------|---------|
| P1 (SAR) | 40 paket / 4 saat | AFAD lojistik kapasitesi tahmini |
| P2 (Tıbbi) | 80 paket / 4 saat | Sağlık Bakanlığı acil tedarik kapasitesi |
| P3 (Temel) | 200 paket / 4 saat | Kızılay/sivil toplum yardım kapasitesi |

Bu malzemeler, marinaya bitişik konumdaki Picksy Pro (Depo 1) dolabına yüklenir ve drone'lar aracılığıyla toplanma alanlarına dağıtılır. İkinci depo, birinci depodan drone transferiyle beslenir.

### 7.2 Drone Teslimatı (Picksy Air — Yalnızca A/B/C)

| Özellik | Değer |
|---------|-------|
| Filo büyüklüğü | 4 drone (her depoda 2 adet) |
| Taşıma kapasitesi | 7 kg (sefer başına 1 paket) |
| Menzil | 3 km (tek yön), 6 km gidiş-dönüş |
| Hız | ~40 km/saat |
| Sefer süresi | ~15 dakika (yükleme + uçuş + boşaltma + dönüş) |

Drone'lar öncelik sırasına göre çalışır: önce P1, sonra P2, en son P3. Her seferde bir paketi en yakın talep noktasına taşır.

### 7.3 Kara Teslimatı — Eczaneden P2 Tıbbi Malzeme

Bölgedeki eczaneler, tıbbi malzeme kaynağı olarak kullanılır. Her toplanma alanı, 10 km yarıçap içindeki en yakın eczaneden P2 paketi alır.

| Parametre | Değer | Gerekçe |
|-----------|-------|---------|
| Başlangıç stoku | 20 paket / eczane | Ortalama eczane deposu kapasitesine göre tahmin |
| Yenileme | 12 saatte bir, 20 pakete tamamlanır | Tedarik zinciri yenileme süresi tahmini |
| Teslimat hızı | Alan başına adım başına maks. 10 paket | Lojistik kapasite sınırlaması |
| Erişim koşulu | Yolların açık olduğu senaryolarda (A/B/D/E) | Yol durumuna bağlı |

### 7.4 Kara Teslimatı — İtfaiyeden P1 SAR Ekipmanı

İtfaiye istasyonları, arama-kurtarma ekipmanı kaynağı olarak modellenmiştir. Gerçek hayatta itfaiye istasyonları, deprem sonrası SAR operasyonlarında aktif rol alır ve kurtarma ekipmanları bulundurur.

| Parametre | Değer | Gerekçe |
|-----------|-------|---------|
| Başlangıç stoku | 10 paket / istasyon | İtfaiye istasyonu ekipman deposu kapasitesi |
| Yenileme | 12 saatte bir, 10 pakete tamamlanır | Merkezi depodan yenileme süresi |
| Teslimat hızı | Alan başına adım başına maks. 5 paket | Araç ve personel kapasitesi |
| Menzil | 15 km yarıçap | İtfaiye müdahale menzili |
| Erişim koşulu | Yolların açık olduğu senaryolarda | Yol durumuna bağlı |

---

## 8. Yol Erişilebilirlik Modeli

### 8.1 Veri Kaynağı

1. Derece Acil Ulaşım Yolları, UKOME (Ulaşım Koordinasyon Merkezi) tarafından belirlenen ve deprem sırasında açık tutulması gereken yollardır. Bu yollarda 7/24 park yasağı uygulanmakta olup, seçim kriterleri şunlardır:

- Yol kapanma risk analizi
- Bina yola yıkılma risk analizi
- Yol kalitesi değerlendirmesi

### 8.2 Erişilebilirlik Sınıflandırması

Her toplanma alanının 1. Derece acil ulaşım yoluna olan mesafesi hesaplanır:

- **500 metre içinde** olan toplanma alanları kara yoluyla erişilebilir kabul edilir
- **500 metrenin üzerinde** olan alanlar, yalnızca drone ile erişilebilir

Bu eşik değeri, deprem sonrası yol durumu ve araç erişim kapasitesi göz önünde bulundurularak belirlenmiştir.

### 8.3 Senaryolara Göre Yol Kullanımı

| Senaryo | Acil Ulaşım Yolları | Diğer Yollar | Drone |
|---------|---------------------|--------------|-------|
| A | Açık | Açık | Var |
| B | Açık (zamanla bozulan) | Kapalı | Var |
| C | Kapalı | Kapalı | Var |
| D | Açık | Açık | Yok |
| E | Açık (zamanla bozulan) | Kapalı | Yok |
| F | Kapalı | Kapalı | Yok |

---

## 9. Ulaşım (Escape) Oranı

"Ulaşım oranı", yerinden edilen nüfusun toplanma alanlarına fiilen ulaşabilme yüzdesini ifade eder. Ulaşamayan kişiler kendi mahallelerinde kalır ve yalnızca drone ile ulaşılabilir.

| Senaryo | Başlangıç | 12. saat | 24. saat | Gerekçe |
|---------|-----------|----------|----------|---------|
| A / D | %90 (sabit) | %90 | %90 | Yollar açık, çoğu kişi ulaşabilir |
| B / E | %60 (azalan) | %45 | %35 | Yollar zamanla kapanır, trafik ve moloz artar |
| C / F | %30 (sabit) | %30 | %30 | Yalnızca yürüme mesafesindekiler ulaşabilir |

**Büyükçekmece için etki:**

~82.900 yerinden edilen kişi üzerinden:

| Senaryo | Toplanma Alanına Ulaşan | Mahallede Kalan (Ulaşılamaz) |
|---------|------------------------|------------------------------|
| A / D | ~74.600 | ~8.300 |
| B / E (başlangıç) | ~49.700 | ~33.200 |
| C / F | ~24.900 | ~58.000 |

---

## 10. Depo Altyapısı (Yalnızca A/B/C)

### 10.1 Picksy Pro Konumları

İki adet otonom kargo dolabı stratejik konumlara yerleştirilmiştir:

| Depo | Konum | Stratejik Avantaj |
|------|-------|-------------------|
| Depo 1 | Mübadele Parkı (Mimar Sinan Marinası yanı) | Deniz ikmal hattına bitişik, doğrudan yükleme |
| Depo 2 | Kültürpark (Kanuni Sultan Süleyman Köprüsü aksı) | İlçe merkezinde konumlanma, geniş kapsama |

**Başlangıç envanteri (depo başına):** 100 P1 + 40 P2 + 60 P3 = 200 paket (tam kapasite)

### 10.2 Neden Bu Konumlar?

- **Depo 1**, marinanın hemen yanında konumlanarak deniz ikmal hattından kesintisiz beslenir. Malzeme aktarımı için ayrıca araç veya drone gerekmez.
- **Depo 2**, ilçenin iç kesimlerinde konumlanarak drone menzilini genişletir. Birinci depodan drone transferiyle beslenir.
- İki deponun birlikte kapsama alanı, Büyükçekmece'nin büyük bölümünü drone menzili içine almaktadır.

---

## 11. Sonuç Göstergeleri (KPI)

Simülasyon sonucunda her senaryo için aşağıdaki göstergeler hesaplanır:

| Gösterge | Açıklama |
|----------|----------|
| P1 tamamlanma süresi | Tüm arama-kurtarma ekipmanlarının ulaştırılma süresi |
| P2 tamamlanma süresi | Tüm tıbbi malzemelerin ulaştırılma süresi |
| P3 karşılama oranı (12/24/48 saat) | 12, 24 ve 48 saat sonunda temel ihtiyaç talebinin karşılanan yüzdesi |
| Toplam sefer sayısı | Drone ve kara teslimat sefer sayıları |
| Filo kullanım oranı | Drone'ların aktif çalışma yüzdesi |
| Ulaşılamaz alan sayısı | Ne drone ne kara ile erişilemeyen toplanma alanları |
| Kapasite aşımı olan alanlar | Fiziksel kapasitesini aşmış toplanma alanları |

Bu göstergeler, A/B/C ile D/E/F karşılaştırmasında Delivery One teknolojisinin afet müdahalesine katkısını nicel olarak ortaya koyar.

---

## 12. Simülasyonun Sınırlılıkları

Bu çalışma bir **kavram kanıtlaması (Proof of Concept)** olup aşağıdaki sınırlılıkları taşır:

- Bina hasar oranları İstanbul geneli ortalamalarıdır; mahalle bazlı mikrobölgeleme verisi kullanılmamıştır
- Drone uçuş koşulları (rüzgar, yağış, görüş mesafesi) modellenmemiştir
- Gerçek yol ağı yerine kuş uçuşu mesafe kullanılmıştır
- Eczane ve itfaiye stok değerleri tahminidir; gerçek envanter verisi bulunmamaktadır
- Nüfus verileri TÜİK genel verilerine dayanmaktadır; gece/gündüz nüfus farkı kısmen yansıtılmıştır
- Simülasyon 48 saatlik bir pencereyi kapsar; daha uzun vadeli lojistik operasyonlar modellenmemiştir

---

## 13. Kaynaklar

1. İBB Deprem ve Zemin İnceleme Müdürlüğü & Boğaziçi Üniversitesi Kandilli Rasathanesi, *"İstanbul İli Olası Deprem Kayıp Tahminlerinin Güncellenmesi Projesi"*, 2019. https://depremzemin.ibb.istanbul/tr/olasi-deprem-kayip-tahminleri-ilce-kitapciklari

2. FEMA, *HAZUS Earthquake Model Technical Manual*, Federal Emergency Management Agency, ABD.

3. TÜİK, *Adrese Dayalı Nüfus Kayıt Sistemi Sonuçları*, Türkiye İstatistik Kurumu.

4. UKOME, *1. Derece Acil Ulaşım Yolları Kararı* (UKOME2024/2-1, 15.02.2024), İBB Açık Veri Portalı.

5. ScienceDirect, *"Drones for Relief Logistics under Uncertainty after an Earthquake"*, European Journal of Operational Research, 2023. DOI: 10.1016/j.ejor.2023.03.009

6. JICA-İBB, *"Turkish Republic Istanbul Province Disaster Prevention/Mitigation Basic Plan Study"*, 2002.

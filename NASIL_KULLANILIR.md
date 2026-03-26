# Simülasyon Görüntüleme Rehberi

*Harita üzerinde simülasyon sonuçlarını nasıl inceleyeceğinizi adım adım açıklar.*

---

## 1. Uygulamayı Açtığınızda

Uygulama açıldığında standart harita görünümü yüklenir. Sol tarafta kenar çubuğu (sidebar) bulunur; burada farklı sekmeler yer alır.

Daha önce çalıştırılmış simülasyon sonuçları varsa, bunlar arka planda otomatik olarak yüklenir. Haritanın sağ üst köşesinde koyu renkli bir bilgi çubuğu görünür:

> **"Önceki sonuçlar yükleniyor..."**

Bu süre genellikle birkaç saniye sürer. Yükleme tamamlandığında çubuk kaybolur ve senaryo seçimine geçebilirsiniz.

---

## 2. Simülasyon Sekmesine Geçiş

Sol kenar çubuğundaki **"Simülasyon"** sekmesine tıklayın. Simülasyon paneli iki alt sekmeden oluşur:

- **Sonuçlar** — senaryo seçimi, talep özeti ve KPI göstergeleri
- **Metodoloji** — simülasyonun nasıl çalıştığına dair açıklama

Varsayılan olarak "Sonuçlar" sekmesi açılır.

---

## 3. Senaryo Seçimi

Sonuçlar sekmesinde altı senaryo listelenir:

| Senaryo | Açıklama |
|---------|----------|
| **A** | Tüm Yollar + Drone |
| **B** | Acil Yollar + Drone |
| **C** | Sadece Drone |
| **D** | Tüm Yollar (Drone Yok) |
| **E** | Acil Yollar (Drone Yok) |
| **F** | Altyapı Yok |

Her senaryonun yanında durum simgesi görünür:

- ✅ Sonuç hazır — tıklayarak görüntüleyebilirsiniz
- ⏳ Hesaplanıyor — bekleyiniz
- ❌ Hata oluştu

**Bir senaryoya tıkladığınızda**, harita otomatik olarak o senaryonun simülasyon görünümüne geçer. Standart harita katmanları (tesis ikonları, cihazlar, toplanma alanı işaretçileri) gizlenir ve simülasyon katmanı aktif olur.

---

## 4. Harita Üzerindeki Simülasyon Görünümü

Bir senaryoyu seçtiğinizde haritada şunları görürsünüz:

### 4.1 Toplanma Alanı Durumları (Renkli Daireler)

Her toplanma alanı, teslimat durumuna göre renklendirilmiş bir daire ile gösterilir:

| Renk | Durum | Anlam |
|------|-------|-------|
| 🟢 Yeşil | Karşılandı | Tüm talep karşılanmış |
| 🟡 Sarı | Kısmi | Talebin bir kısmı karşılanmış |
| 🔴 Kırmızı | Karşılanmamış | Hiç teslimat yapılamamış |
| ⚫ Gri | Ulaşılamaz | Ne drone ne kara yoluyla erişilemiyor |

Bir daireye fareyi getirdiğinizde araç ipucu (tooltip) görünür:
- Alan adı
- Nüfus
- Durum
- P1 / P2 / P3 talep ve teslim sayıları

### 4.2 Teslimat Çizgileri

Kesikli çizgiler, o andaki aktif teslimatları gösterir:

- **Kısa kesikli (4-6):** Kara yolu teslimatı (eczane/itfaiye → toplanma alanı)
- **Uzun kesikli (6-4):** Drone teslimatı (depo → toplanma alanı)

Çizgi renkleri varsayılan olarak **öncelik modunda**dır:
- 🔴 Kırmızı: P1 (arama-kurtarma)
- 🟠 Turuncu: P2 (tıbbi malzeme)
- 🔵 Koyu mavi: P3 (temel ihtiyaç)

### 4.3 Tesis İşaretçileri

Simülasyonda aktif olan teslimat kaynakları haritada görünür:

- **Mor ✚ ikonu:** Teslimat yapan eczane (P2 kaynağı)
- **Turuncu 🚒 ikonu:** Teslimat yapan itfaiye istasyonu (P1 kaynağı)
- **Mavi etiket:** Picksy Pro depoları (depo adı ve mevcut envanter sayısı)

### 4.4 Kamyon İkonları

Kara yoluyla teslimat alan toplanma alanlarının üzerinde küçük bir kamyon (🚛) ikonu görünür. Bu ikon yalnızca o anki zaman adımında aktif teslimatlar için gösterilir.

### 4.5 Altyapı Çizgileri

- **Camgöbeği kesikli çizgi:** Deniz tedarik hattı (marina → Depo 1)
- **Mor kesikli çizgi:** Depolar arası drone transfer hattı (Depo 1 → Depo 2)

---

## 5. Zaman Çizelgesi Kullanımı

Bir senaryo seçtiğinizde haritanın alt kısmında **zaman çizelgesi çubuğu** belirir. Bu çubuk, 48 saatlik simülasyonu 30 dakikalık adımlarla incelemenizi sağlar.

### 5.1 Çubuk Bileşenleri (Soldan Sağa)

| Öğe | İşlev |
|-----|-------|
| ▶ / ⏸ butonu | Otomatik oynatmayı başlatır veya duraklatır |
| 1x / 2x / 4x butonları | Oynatma hızını ayarlar |
| Renk modu butonu | Teslimat çizgilerinin renklendirmesini değiştirir |
| "Simülasyon Zaman Çizelgesi" başlığı | — |
| Saat göstergesi | Mevcut zaman adımı (ör. "12s", "30dk") |
| Teslimat sayacı | O ana kadar yapılan toplam teslimat ve P1/P2/P3 dağılımı |

### 5.2 Kaydırıcıyı Kullanma

Çubuğun altındaki **kaydırıcıyı (slider)** sürükleyerek istediğiniz zaman noktasına atlayabilirsiniz. Ayrıca alt kısımdaki etiketlere (0, 1s, 2s, 6s, 12s, 24s, 48s) tıklayarak kilit saatlere doğrudan gidebilirsiniz.

Kaydırıcıyı hareket ettirdiğinizde:
- Haritadaki toplanma alanı renkleri **o ana kadarki kümülatif durumu** gösterir
- Teslimat çizgileri **yalnızca son 30 dakikadaki aktif teslimatları** gösterir
- Depo envanter sayıları güncellenir
- Eczane ve itfaiye ikonları **kümülatif olarak** kalır (ilk teslimatlarından itibaren görünürler)
- Kamyon ikonları **yalnızca o adımda** aktif olan teslimatlar için görünür

### 5.3 Otomatik Oynatma

▶ butonuna bastığınızda simülasyon otomatik olarak ilerler. Her saniyede bir adım atlar (1x hızda). Hızı 2x veya 4x yaparak daha hızlı izleyebilirsiniz.

- Oynatma son kareye ulaştığında otomatik olarak durur
- Duraklatıp kaydırıcıyı istediğiniz yere çekip tekrar oynatabilirsiniz
- Son karedeyken ▶ butonuna basarsanız başa döner ve yeniden başlar

### 5.4 Renk Modu Değiştirme

Zaman çizelgesindeki renk modu butonuyla teslimat çizgilerinin renklendirmesini değiştirebilirsiniz:

**Öncelik modu (varsayılan):**
- 🔴 P1, 🟠 P2, 🔵 P3

**Yöntem modu:**
- 🔵 Koyu mavi: Kara yolu teslimatları
- 🟠 Turuncu: Drone teslimatları

Bu, drone ve kara teslimatlarının dağılımını görsel olarak karşılaştırmanızı sağlar.

---

## 6. Kenar Çubuğunda Sonuçlar

Simülasyon panelinde senaryo seçiminin altında şu bilgiler yer alır:

### 6.1 Toplam Talep

Büyükçekmece ilçesi için hesaplanan toplam paket talebi:
- **P1 (SAR Ekipmanı):** Kırmızı nokta ile gösterilir
- **P2 (Tıbbi Malzeme):** Turuncu nokta ile gösterilir
- **P3 (Temel İhtiyaç):** Mavi nokta ile gösterilir

Bu değerler tüm senaryolarda aynıdır — değişen yalnızca teslimat kapasitesidir.

### 6.2 KPI Gösterge Paneli

Seçili senaryonun sonuçları şu bölümlerle gösterilir:

**Tamamlanma Süresi:**
- P1 ve P2 için tüm başlangıç talebinin karşılanma süresi
- ℹ ikonuna tıklayarak detaylı açıklama okuyabilirsiniz

**P3 Karşılama Oranı:**
- 12, 24 ve 48 saat sonunda temel ihtiyaç talebinin yüzde kaçının karşılandığı
- Her 6 saatte tekrarlayan talep eklendiği için oran %100'e ulaşamayabilir — bu beklenen bir durumdur

**Teslimat Kanalı:**
- Kara yolu (eczane/itfaiye) ve drone ile yapılan teslimat sayıları
- Senaryo A'da kara yolu baskındır; Senaryo C'de yalnızca drone çalışır

**Operasyon:**
- Toplam sorti sayısı (drone uçuş + kara teslimat)
- İkmal sorti sayısı (depo dolumu)

**Verimlilik (paket/saat):**
- 0-12, 12-24 ve 24-48 saat dilimlerinde ortalama teslimat hızı
- İlk saatlerde talep yoğun olduğu için hız yüksektir; talep karşılandıkça düşer

**Filo Kullanımı:**
- Drone filosunun aktif uçuş yüzdesi (dönemsel)
- Senaryo A'da kara teslimat drone ihtiyacını azaltır; Senaryo C'de drone kullanımı çok yüksektir

**Etki Analizi:**
- Drone menzili dışında kalan alan sayısı
- Nüfus kapasitesini aşmış alan sayısı

**Zaman Dilimine Göre İlerleme:**
- 1, 2, 6, 12, 24 ve 48 saat kontrol noktalarında kümülatif tablo
- Her satırda: toplam teslimat, P1/P2/P3 yüzdeleri, kara/drone dağılımı, saatlik hız

### 6.3 Metodoloji Sekmesi

"Metodoloji" alt sekmesine geçerek simülasyonun teknik detaylarını okuyabilirsiniz:
- 6 senaryonun tanımları
- Paket türleri ve renk kodları
- Drone ve kara teslimat kuralları
- Depo bilgileri
- KPI açıklamaları

---

## 7. Senaryolar Arası Karşılaştırma

Farklı senaryoları hızlıca karşılaştırmak için:

1. Bir senaryoya tıklayın ve KPI değerlerini not edin
2. Başka bir senaryoya tıklayın — harita ve KPI'lar anında güncellenir
3. Özellikle **A ile D**, **B ile E** ve **C ile F** karşılaştırmaları anlamlıdır:
   - A vs D → Aynı yol koşulları, drone'un katkısı
   - B vs E → Kısıtlı yollarda drone etkisi
   - C vs F → Altyapı yokken drone'un kritik rolü

---

## 8. Simülasyonu Kapatma

KPI panelinin altındaki **"Simülasyonu Kapat"** butonuna tıklayarak simülasyon görünümünden çıkabilirsiniz. Bu durumda:
- Harita standart görünüme döner
- Tesis ikonları, cihazlar ve toplanma alanı işaretçileri yeniden görünür
- Zaman çizelgesi kaybolur

Simülasyon sonuçları silinmez — istediğiniz zaman tekrar bir senaryoya tıklayarak görüntüleyebilirsiniz.

---

## 9. Ek Harita Katmanları

Simülasyon görünümü sırasında bazı harita katmanları hala kullanılabilir:

- **Nüfus Yoğunluğu:** Harita filtre panelinden açılabilir. Zoom 13+ seviyesinde mahalle düzeyinde görünür. Simülasyon aktifken, toplanma alanı nüfusunu da gösterir (ör. "19K/8K" — mahalle nüfusu / simülasyona dahil toplanma alanı nüfusu).
- **Acil Ulaşım Yolları:** Senaryoya göre otomatik olarak gösterilir veya gizlenir.
- **Standart Yol Katmanı:** Senaryoya göre otomatik. Yalnızca A ve D senaryolarında görünür (opaklık %50'ye düşürülür). B, C, E, F senaryolarında tamamen gizlenir.
- **Bölge Poligonları:** Toplanma alanı poligonları görünür kalır (ikonları gizlenir).

---

## 10. İpuçları

- **Zaman çizelgesini sürüklerken** harita kaymaz — çubuk harita etkileşimini engeller
- **Zoom seviyesini değiştirerek** farklı detay düzeylerini görebilirsiniz
- **Tooltip'ler** için fare imlecini toplanma alanı dairelerinin, tesis ikonlarının veya çizgilerin üzerine getirin
- **KPI tablolarındaki ℹ ikonları** her metriğin ne anlama geldiğini açıklar — üzerine geldiğinizde araç ipucu görünür

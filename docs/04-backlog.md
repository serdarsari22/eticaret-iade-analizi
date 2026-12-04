# 04 · Product Backlog ve User Story'ler

> **Bu doküman ne işe yarar?** BRD'deki gereksinimleri, Scrum ekibinin sprint'lerde geliştirebileceği küçük parçalara böler. Jira'daki **Epic → Story → Sub-task** yapısının yazılı halidir. Aynı backlog [`jira/backlog-import.csv`](../jira/backlog-import.csv) dosyasıyla Jira'ya aktarılabilir.

- **User story kalıbı:** *Bir [rol] olarak, [amaç] istiyorum, böylece [fayda].*
- **Kabul kriteri kalıbı (Gherkin):** *Given* (ön koşul) · *When* (eylem) · *Then* (beklenen sonuç)
- **İyi story (INVEST):** Independent · Negotiable · Valuable · Estimable · Small · Testable

---

## Epic'ler

| Epic | Ad | BR |
|---|---|---|
| E1 | İade talebi | BR-01, BR-05 |
| E2 | İade kargosu | BR-01 |
| E3 | Depo kabul ve kalite kontrol | BR-03 |
| E4 | Para iadesi | BR-04 |
| E5 | Takip ve bildirim | BR-02 |
| E6 | Raporlama | BR-05 |

## Product Backlog (öncelik sırasıyla)

Story point (SP) Fibonacci ile tahmin edildi (1, 2, 3, 5, 8, 13). Puan *süre* değil, story'lerin birbirine göre *büyüklüğüdür*.

| Sıra | Kod | Epic | Story | SP | MoSCoW | FR | Sprint |
|---|---|---|---|---|---|---|---|
| 1 | US-01 | E1 | Siparişlerim'den iade talebi oluşturmak | 8 | Must | FR-01 | 1 |
| 2 | US-02 | E1 | İade nedeni seçmek | 2 | Must | FR-02 | 1 |
| 3 | US-03 | E1 | Uygun olmayan üründe nedenini görmek | 3 | Must | FR-03 | 1 |
| 4 | US-05 | E2 | Ücretsiz iade kargo kodu almak | 5 | Must | FR-04 | 1 |
| 5 | US-04 | E1 | Kargoya vermeden talebi iptal etmek | 2 | Should | FR-05 | 1 |
| 6 | US-06 | E3 | Paketi barkodla okutup talebi bulmak | 5 | Must | FR-06 | 2 |
| 7 | US-07 | E3 | Kalite kontrol sonucunu girmek | 5 | Must | FR-07 | 2 |
| 8 | US-08 | E4 | Onaylanan iadede otomatik para iadesi | 8 | Must | FR-08 | 2 |
| 9 | US-10 | E5 | İade durumunu takip etmek | 3 | Must | FR-10 | 3 |
| 10 | US-11 | E5 | Durum değişince bildirim almak | 3 | Should | FR-11 | 3 |
| 11 | US-13 | E4 | Kampanyalı siparişte kısmi iade tutarını hesaplamak | 5 | Should | FR-13 | 3 |
| 12 | US-09 | E4 | Başarısız para iadelerini listelemek | 3 | Should | FR-09 | 3 |
| 13 | US-12 | E6 | Ürün bazında iade nedenleri raporu | 5 | Should | FR-12 | 3 |

**Toplam 57 SP.** Ekibin hızı (velocity) sprint başına ~20 SP → 3 sprint.

> US-13, ilk tahminde 13 SP gelen US-08'in refinement toplantısında bölünmesiyle doğdu → [05-scrum-ve-jira.md](05-scrum-ve-jira.md#2-refinement-toplantı-notu)

## Sprint planı

| Sprint (2 hafta) | Sprint hedefi | Story'ler | SP |
|---|---|---|---|
| Sprint 1 | Müşteri online iade talebi oluşturup kargo kodu alabilsin. | US-01, 02, 03, 05, 04 | 20 |
| Sprint 2 | Depo iadeyi sisteme işleyebilsin ve para otomatik iade edilsin. | US-06, 07, 08 | 18 |
| Sprint 3 | Müşteri iadesini takip edebilsin, yönetim nedenleri görebilsin. | US-10, 11, 13, 09, 12 | 19 |

Her sprint sonunda kullanıcıya değer veren, çalışan bir parça çıkar: Sprint 1 sonunda müşteri talep açabilir, depo henüz eski yöntemle çalışsa bile.

---

## Story detayları

### E1 · İade talebi

#### US-01 · İade talebi oluşturmak · 8 SP
**Bir** müşteri **olarak**, "Siparişlerim" sayfasından iade talebi oluşturmak **istiyorum**, **böylece** müşteri hizmetlerini aramadan, istediğim saatte iade başlatabilirim.

1. **Given** müşterinin 3 ürünlü bir siparişi 5 gün önce teslim edilmiştir, **When** "İade et"e basıp 2 ürünü seçer ve onaylar, **Then** yalnızca seçilen 2 ürün için iade talebi "Talep alındı" durumunda oluşur. *(BKR-04)*
2. **Given** müşteri iade edilecek ürünleri seçmiştir, **When** onay adımına gelir, **Then** iade edilecek toplam tutar gösterilir. *(BKR-05)*
3. **Given** sipariş henüz "Teslim edildi" durumunda değildir, **When** müşteri siparişi açar, **Then** "İade et" butonu görünmez.
4. Talep en fazla 4 adımda tamamlanır: ürün seç → neden seç → tutarı onayla → kargo kodunu al. *(NFR-01)*

**Sub-task'lar (Jira):** Ürün seçim ekranı · Talep oluşturma servisi · Tutar özeti bileşeni · Test case'ler

#### US-02 · İade nedeni seçmek · 2 SP
**Bir** kategori yöneticisi **olarak**, müşterinin her iade için neden seçmesini **istiyorum**, **böylece** ürünlerin neden iade edildiğini analiz edebilirim.

1. **Given** müşteri iade edilecek ürünü seçmiştir, **When** neden seçmeden ilerlemeye çalışır, **Then** "Lütfen iade nedenini seçiniz" uyarısı gösterilir.
2. Neden listesi: Beden küçük · Beden büyük · Ürün görseldekinden farklı · Kusurlu / hasarlı ürün · Yanlış ürün gönderildi · Vazgeçtim · Diğer.
3. **Given** "Diğer" seçilmiştir, **When** açıklama 10 karakterden kısadır, **Then** ilerlenemez.

#### US-03 · Uygun olmayan üründe nedenini görmek · 3 SP
**Bir** müşteri **olarak**, iade edemediğim ürünlerde nedenini açıkça görmek **istiyorum**, **böylece** müşteri hizmetlerini arayıp sormam gerekmez.

1. **Given** ürün 15 gün önce teslim edilmiştir, **When** müşteri iade ekranını açar, **Then** ürün seçilemez ve "14 günlük cayma süresi doldu" yazar. *(BKR-01)*
2. **Given** ürün iç giyim kategorisindedir, **When** müşteri ürünü seçer, **Then** "Ambalajı açılmamış olmalıdır" onay kutusu çıkar; işaretlenmeden ilerlenemez. *(BKR-02)*
3. **Given** ürün için açık veya tamamlanmış bir iade talebi vardır, **When** müşteri iade ekranını açar, **Then** ürün seçilemez ve "Bu ürün için zaten iade talebi var" yazar. *(aktivite diyagramından eklendi)*

#### US-04 · Talebi iptal etmek · 2 SP
**Bir** müşteri **olarak**, fikrimi değiştirirsem iade talebimi iptal etmek **istiyorum**, **böylece** ürünü elimde tutabilirim.

1. **Given** talep "Talep alındı" durumundadır, **When** müşteri "Talebi iptal et"e basar ve onaylar, **Then** talep "İptal edildi" olur ve kargo kodu geçersizleşir. *(BKR-08)*
2. **Given** talep "Kargoda" durumundadır, **When** müşteri talebi açar, **Then** "İptal et" butonu görünmez.

### E2 · İade kargosu

#### US-05 · Ücretsiz iade kargo kodu almak · 5 SP
**Bir** müşteri **olarak**, iade talebim oluşunca kargo kodu almak **istiyorum**, **böylece** kargo ücreti ödemeden ürünü gönderebilirim.

1. **Given** talep oluşmuştur, **When** onay ekranı açılır, **Then** kargo kodu, son kargoya verme tarihi (bugün + 7 gün) ve en yakın kargo şubesi bağlantısı gösterilir. *(BKR-09)*
2. **Given** kargo kodu üretilmiştir, **When** talep tamamlanır, **Then** kod e-posta ve SMS ile de gönderilir.
3. **Given** kargo firması yanıt vermemektedir, **When** talep oluşturulur, **Then** talep yine oluşur ve "Kargo kodunuz en geç 1 saat içinde SMS ile gelecek" mesajı gösterilir. *(UC-01 istisna akışı 6a)*

### E3 · Depo kabul ve kalite kontrol

#### US-06 · Paketi barkodla tanımak · 5 SP
**Bir** depo personeli **olarak**, iade paketinin kargo barkodunu okuttuğumda ilgili talebin açılmasını **istiyorum**, **böylece** paketi hangi siparişe ait olduğunu aramakla vakit kaybetmem.

1. **Given** paket geçerli bir iade kargo koduna sahiptir, **When** barkod okutulur, **Then** 2 saniye içinde müşteri adı, sipariş no, iade edilen ürünler ve iade nedenleri görünür ve talep "Depo kontrolünde" olur. *(NFR-02)*
2. **Given** barkod hiçbir taleple eşleşmemektedir, **When** okutulur, **Then** "Talep bulunamadı" uyarısı ve sipariş no ile arama alanı gösterilir.

#### US-07 · Kalite kontrol sonucunu girmek · 5 SP
**Bir** depo personeli **olarak**, her ürün için kalite kontrol sonucunu girmek **istiyorum**, **böylece** para iadesi doğru ürünler için yapılır.

1. **Given** talep "Depo kontrolünde"dir, **When** personel tüm ürünleri "Onay" olarak işaretler, **Then** talep "Onaylandı" olur.
2. **Given** bir ürün kullanılmıştır, **When** personel "Red" seçer, **Then** gerekçe (Kullanılmış · Etiketi koparılmış · Yıkanmış · Eksik parça) ve en az 1 fotoğraf zorunludur. *(BKR-06)*
3. **Given** 2 ürünlü talepte 1 ürün onaylanmış, 1 ürün reddedilmiştir, **When** kontrol kaydedilir, **Then** para iadesi yalnızca onaylanan ürün için başlatılır ve reddedilen ürün "Müşteriye geri gönderilecek" listesine düşer.
4. **Given** paket depoya ulaşalı 2 iş günü olmuştur ve kontrol yapılmamıştır, **When** gün sonu gelir, **Then** depo sorumlusuna uyarı gider. *(BKR-06)*

### E4 · Para iadesi

#### US-08 · Otomatik para iadesi · 8 SP
**Bir** müşteri **olarak**, iadem onaylandığında paramın beklemeden iade edilmesini **istiyorum**, **böylece** haftalarca beklemem.

1. **Given** talep "Onaylandı" durumuna geçmiştir, **When** en geç 1 iş günü dolmadan, **Then** onaylanan ürünlerin tutarı ödemenin yapıldığı karta iade edilir ve talep "Para iade edildi" olur. *(BKR-07)*
2. **Given** ödeme sistemi hata döndürmüştür, **When** iade denenir, **Then** sistem 3 kez yeniden dener; yine başarısızsa talep "İade hatası" olur ve finans listesine düşer. *(US-09)*
3. **Given** sipariş kapıda ödemeyle alınmıştır, **When** talep onaylanır, **Then** otomatik iade yapılmaz; talep finans listesine "Manuel iade gerekli" notuyla düşer. *(Açık soru S3 kapanana kadar geçici çözüm)*

#### US-13 · Kampanyalı siparişte kısmi iade tutarı · 5 SP
**Bir** finans uzmanı **olarak**, kampanyalı siparişlerde kısmi iade tutarının kurala göre hesaplanmasını **istiyorum**, **böylece** müşteriye fazla veya eksik para iade edilmez.

1. **Given** 600 TL ve 400 TL'lik iki üründen oluşan siparişe sepette %20 indirim uygulanmış ve 800 TL ödenmiştir, **When** 600 TL'lik ürün iade edilir, **Then** iade tutarı **480 TL** olarak hesaplanır (600 × 800 / 1000). *(BKR-05)*
2. **Given** siparişte kargo ücreti ödenmiştir, **When** siparişin tüm ürünleri "Kusurlu" veya "Yanlış ürün" nedeniyle iade edilir, **Then** kargo ücreti de iade edilir.

#### US-09 · Başarısız iadeleri listelemek · 3 SP
**Bir** finans uzmanı **olarak**, otomatik yapılamayan iadeleri tek listede görmek **istiyorum**, **böylece** hiçbir müşterinin parası unutulmaz.

1. **Given** "İade hatası" veya "Manuel iade gerekli" durumunda talepler vardır, **When** finans listesi açılır, **Then** talep no, müşteri, tutar, hata nedeni ve bekleme süresi listelenir; en uzun bekleyen en üstte.
2. **Given** finans iadeyi elle yapmıştır, **When** "Elle tamamlandı" işaretlenir, **Then** talep "Para iade edildi" olur ve müşteriye bildirim gider.

### E5 · Takip ve bildirim

#### US-10 · İade durumunu takip etmek · 3 SP
**Bir** müşteri **olarak**, iademin hangi aşamada olduğunu görmek **istiyorum**, **böylece** müşteri hizmetlerini aramam gerekmez.

1. **Given** müşterinin açık bir iade talebi vardır, **When** "İadelerim" sayfasını açar, **Then** talebin durumu, geçtiği adımlar ve tarihleri zaman çizelgesi olarak görünür.
2. Durum adları ve mesajları durum diyagramındaki tabloyla aynıdır → [03-UML.md](03-UML.md#4-durum-diyagramı--iade-talebinin-yaşam-döngüsü)

#### US-11 · Bildirim almak · 3 SP
**Bir** müşteri **olarak**, iademin durumu değiştiğinde haberdar olmak **istiyorum**, **böylece** uygulamayı sürekli kontrol etmem.

1. **Given** talebin durumu değişmiştir, **When** değişiklik kaydedilir, **Then** durum tablosunda belirtilen kanaldan (e-posta / SMS / uygulama içi) bildirim gönderilir.
2. **Given** müşteri SMS iznini kapatmıştır, **When** bildirim gönderilir, **Then** SMS gönderilmez, yalnızca e-posta gider.

### E6 · Raporlama

#### US-12 · İade nedenleri raporu · 5 SP
**Bir** kategori yöneticisi **olarak**, ürün bazında iade nedenlerini görmek **istiyorum**, **böylece** beden tablosu veya ürün görseli sorunlarını fark edip düzeltebilirim.

1. **Given** tarih aralığı ve kategori seçilmiştir, **When** rapor çalıştırılır, **Then** ürün, satış adedi, iade adedi, iade oranı ve en sık iade nedeni listelenir.
2. **Given** bir ürünün iade oranı %30'un üzerindedir, **When** rapor açılır, **Then** ürün kırmızı ile işaretlenir.
3. Rapor Excel olarak indirilebilir.

---

## Definition of Ready (DoR)

Bir story, ancak şu koşullar sağlandığında sprint'e alınabilir. **DoR'u sağlamak iş analistinin sorumluluğudur.**
- [ ] Story kalıbına uygun yazıldı; rol, amaç ve fayda net
- [ ] Kabul kriterleri Given/When/Then ile yazıldı ve PO onayladı
- [ ] İlgili iş kuralları (BKR) ve diyagramlar bağlandı
- [ ] Açık soru kalmadı (veya geçici çözüm kabul kriterine yazıldı, ör. US-08/3)
- [ ] Ekip tahminledi (SP verildi) ve story bir sprint'e sığıyor (≤ 8 SP)

## Definition of Done (DoD)

- [ ] Kod yazıldı ve kod incelemesinden geçti
- [ ] Tüm kabul kriterleri test edildi ve geçti
- [ ] Kritik veya yüksek öncelikli açık hata yok
- [ ] Sprint review'da PO onayladı
- [ ] Kullanıcı yardım metinleri güncellendi

# 01 · İş Gereksinimleri Dokümanı (BRD)

> **Bu doküman ne işe yarar?** Projenin *neden* yapıldığını ve *ne* yapması gerektiğini iş diliyle anlatır. Paydaşların "evet, istediğimiz bu" diye onayladığı ilk dokümandır ve SDLC'nin **Analiz** aşamasının ana çıktısıdır. Agile projelerde BRD kısa tutulur; ayrıntı user story'lerde yaşar ([04-backlog.md](04-backlog.md)).

| Alan | Değer |
|---|---|
| Proje | Online İade Sürecinin Dijitalleştirilmesi |
| Kurum | Orta ölçekli bir online giyim mağazası *(kurgusal)* |
| Sürüm | 1.1 |
| Hazırlayan | İş Analisti |
| Durum | Paydaş onayına hazır |

**Sürüm geçmişi**

| Sürüm | Değişiklik |
|---|---|
| 1.0 | İlk taslak |
| 1.1 | Kargo kodu geçerlilik süresi (BKR-09) ve kampanyalı ürün iade tutarı (BKR-05) netleştirildi; açık sorular güncellendi |

---

## 1. Yönetici özeti

Mağaza her ay yaklaşık 4.000 iade alıyor. Bugün iade talebi telefon veya e-postayla başlıyor, müşteri paketin içine kâğıt form koyuyor, depo formu okuyup siparişi elle buluyor, finans ekibi de para iadesini Excel listesinden tek tek yapıyor. Müşterinin parasını geri alması ortalama **14 gün** sürüyor ve müşteri hizmetlerine gelen çağrıların **%35'i** "iadem nerede?" sorusu.

Bu proje ile müşteri iadeyi "Siparişlerim" sayfasından başlatacak, ücretsiz kargo kodu alacak, iadesinin her adımını takip edebilecek; depo paketi barkodla tanıyacak ve onaylanan iadelerde para otomatik iade edilecek.

## 2. Mevcut durum (as-is) ve problemler

| # | Problem | Etkisi | Kaynak |
|---|---|---|---|
| P1 | İade talebi telefon / e-posta ile alınıyor | Müşteri hizmetleri yükü; mesai dışında talep alınamıyor | MH çağrı raporları |
| P2 | Müşteri iadenin durumunu göremiyor | Çağrıların %35'i "iadem nerede?" | MH çağrı kategorileri |
| P3 | Paketteki kâğıt form sık sık eksik veya okunaksız | Depo paketi hangi siparişe ait bulmak için ortalama 6 dk harcıyor; %12 paket "kimliksiz" bekliyor | Depo gözlemi (2 gün) |
| P4 | Para iadesi finans tarafından Excel listesinden elle yapılıyor | Ortalama 14 gün; hatalı tutar iadeleri | Finans görüşmesi |
| P5 | İade nedenleri kaydedilmiyor | Hangi ürünün neden iade edildiği bilinmiyor; beden tablosu sorunları fark edilmiyor | Kategori yöneticileri |

> As-is süreç modeli ve problemlerin süreçteki yeri: [02-surec-analizi.md](02-surec-analizi.md)

**Problemler nasıl toplandı?** Müşteri hizmetleri, depo ve finans ekipleriyle birebir görüşmeler; depoda 2 günlük gözlem (iş gölgeleme); son 3 ayın çağrı merkezi kategorisi raporlarının incelenmesi.

## 3. İş hedefleri

| Kod | Hedef | Ölçüt (bugün → hedef) | Ne zaman? |
|---|---|---|---|
| H1 | Para iadesini hızlandırmak | Talepten para iadesine: 14 gün → **5 iş günü** | Canlıdan 3 ay sonra |
| H2 | Müşteri hizmetleri yükünü azaltmak | "İadem nerede?" çağrı oranı: %35 → **%10** | Canlıdan 3 ay sonra |
| H3 | Self-servis iadeyi yaygınlaştırmak | Online başlatılan iade oranı: %0 → **%90** | Canlıdan 6 ay sonra |
| H4 | İade nedenlerini görünür yapmak | Nedeni kayıtlı iade oranı: %0 → **%100**; aylık rapor | Canlıya geçişte |

## 4. Kapsam

**Kapsam içi**
- Web ve mobil uygulamada "Siparişlerim"den iade talebi oluşturma (sipariş içinden ürün bazında)
- İade uygunluk kontrolü (süre, ürün kategorisi, daha önce iade)
- Anlaşmalı kargo için ücretsiz iade kodu
- Depoda barkodla paket kabulü ve kalite kontrol kaydı
- Onaylanan iadelerde otomatik para iadesi
- İade durumu takibi ve bildirimler (e-posta, SMS, uygulama içi)
- İade nedenleri raporu

**Kapsam dışı**
- Ürün değişimi (beden / renk değişimi) → *Faz 2*
- Fiziksel mağazadan iade
- Pazaryeri satıcılarının ürünlerinin iadesi

## 5. Paydaşlar

| Paydaş | Rolü | Beklentisi | Etki / ilgi |
|---|---|---|---|
| E-ticaret Direktörü | Sponsor | Müşteri memnuniyeti, maliyet düşüşü | Yüksek / Yüksek |
| Product Owner | Backlog sahibi | Önceliklerin net olması | Yüksek / Yüksek |
| Müşteri Hizmetleri Müdürü | Etkilenen birim | Çağrı yükünün azalması | Orta / Yüksek |
| Depo Operasyon Sorumlusu | Kullanıcı birim | Paketi hızlı tanıma, basit ekran | Orta / Yüksek |
| Finans (Muhasebe) Uzmanı | Kullanıcı birim | Doğru tutar, izlenebilir iade | Orta / Orta |
| Hukuk | Danışman | Mesafeli Sözleşmeler Yönetmeliği'ne uyum | Yüksek / Düşük |
| Müşteri | Son kullanıcı | Kolay ve hızlı iade, şeffaflık | – |
| Yazılım ekibi | Geliştirici | Net, test edilebilir gereksinimler | – |

## 6. İş gereksinimleri (BR)

| Kod | İş gereksinimi | Hedef |
|---|---|---|
| BR-01 | Müşteri iadesini, kimseyle görüşmeden ve günün her saatinde başlatabilmelidir. | H2, H3 |
| BR-02 | Müşteri iadesinin hangi aşamada olduğunu her an görebilmelidir. | H2 |
| BR-03 | Depo gelen iade paketini anında tanıyabilmelidir. | H1 |
| BR-04 | Onaylanan iadelerde para iadesi insan müdahalesi olmadan başlatılmalıdır. | H1 |
| BR-05 | Her iadenin nedeni kayıt altına alınmalı ve raporlanabilmelidir. | H4 |

## 7. Fonksiyonel gereksinimler (FR)

Önceliklendirme **MoSCoW**: **M**ust (olmazsa olmaz) · **S**hould (olmalı) · **C**ould (olsa iyi olur) · **W**on't (bu fazda yok)

| Kod | Sistem şunu yapabilmelidir… | Öncelik | BR |
|---|---|---|---|
| FR-01 | Müşteri, teslim edilmiş siparişlerinden bir veya birden fazla ürünü seçerek iade talebi oluşturabilmeli | M | BR-01 |
| FR-02 | İade talebinde iade nedeni seçimi zorunlu olmalı | M | BR-05 |
| FR-03 | Sistem talebi iş kurallarına göre kontrol etmeli; uygun değilse nedenini göstermeli | M | BR-01 |
| FR-04 | Uygun taleplerde anlaşmalı kargo için iade kodu üretilmeli | M | BR-01 |
| FR-05 | Müşteri, kargoya vermeden talebini iptal edebilmeli | S | BR-01 |
| FR-06 | Depo personeli paketi kargo barkoduyla okutarak iade talebini bulabilmeli | M | BR-03 |
| FR-07 | Depo personeli kalite kontrol sonucunu (onay / red, gerekçe, fotoğraf) girebilmeli | M | BR-03 |
| FR-08 | Kalite kontrolde onaylanan iadelerde para iadesi otomatik başlatılmalı | M | BR-04 |
| FR-09 | Başarısız para iadeleri finans ekibine listelenmeli | S | BR-04 |
| FR-10 | Müşteri iade durumunu "Siparişlerim"de görebilmeli | M | BR-02 |
| FR-11 | Her durum değişikliğinde müşteriye bildirim gönderilmeli | S | BR-02 |
| FR-12 | Ürün ve kategori bazında iade nedeni raporu alınabilmeli | S | BR-05 |
| FR-13 | Kampanyalı siparişlerde kısmi iade tutarı kurala göre hesaplanmalı | S | BR-04 |
| FR-14 | Müşteri iade yerine değişim talep edebilmeli | W | – |

## 8. İş kuralları (BKR)

| Kod | Kural | Kaynak |
|---|---|---|
| BKR-01 | İade talebi, ürünün teslim tarihinden itibaren **14 gün** içinde oluşturulabilir. | Mesafeli Sözleşmeler Yönetmeliği (cayma hakkı) |
| BKR-02 | Hijyen gereği iç giyim, mayo ve küpe, ambalajı açılmışsa iade edilemez. Müşteri talep sırasında ambalajın açılmadığını onaylar. | Hukuk |
| BKR-03 | Anlaşmalı kargo ile gönderilen iadeler müşteri için ücretsizdir; başka kargo firmasıyla gönderimde kargo ücreti müşteriye aittir. | Şirket politikası |
| BKR-04 | Sipariş içindeki ürünler ayrı ayrı iade edilebilir (kısmi iade). | Şirket politikası |
| BKR-05 | Para iadesi, ödemenin yapıldığı yönteme ve **müşterinin ödediği tutar** üzerinden yapılır. Kampanyalı siparişlerde (ör. sepette %20 indirim) indirim ürünlere fiyatları oranında dağıtılır. | Finans · *v1.1'de netleşti* |
| BKR-06 | Depo kalite kontrolü, paket depoya ulaştıktan sonra **2 iş günü** içinde yapılır. Kullanılmış, yıkanmış veya etiketi koparılmış ürünün iadesi reddedilir ve ürün müşteriye geri gönderilir. | Depo · Hukuk |
| BKR-07 | Para iadesi kalite kontrol onayından sonra en geç **1 iş günü** içinde başlatılır. *(Yasal üst sınır 14 gündür.)* | Finans |
| BKR-08 | Müşteri, ürünü kargoya vermediği sürece talebini iptal edebilir. | Şirket politikası |
| BKR-09 | İade kargo kodu **7 gün** geçerlidir; bu sürede kargoya verilmeyen talep otomatik kapanır. | Kargo sözleşmesi · *v1.1'de netleşti* |

## 9. Fonksiyonel olmayan gereksinimler (NFR)

| Kod | Kategori | Gereksinim |
|---|---|---|
| NFR-01 | Kullanılabilirlik | Müşteri iade talebini en fazla 4 adımda tamamlayabilmeli |
| NFR-02 | Performans | Depo ekranında barkod okutulduktan sonra talep 2 saniyede açılmalı |
| NFR-03 | Güvenlik / KVKK | Kalite kontrol fotoğraflarında müşteri kişisel verisi bulunmamalı; fotoğraflar 1 yıl sonra silinmeli |
| NFR-04 | Erişilebilirlik | Müşteri ekranları mobil uyumlu olmalı |

## 10. Varsayımlar, kısıtlar, riskler

**Varsayımlar**
- Anlaşmalı kargo firması iade kodu üretme ve "teslim alındı" bilgisini gönderme imkânı sunuyor.
- Ödeme altyapısı (sanal POS) kısmi iadeyi destekliyor.

**Kısıtlar**
- Canlıya geçiş, iadelerin en yoğun olduğu Ocak dönemi öncesinde (Aralık ilk hafta) olmalı.
- Ekip: 1 PO, 1 iş analisti, 3 geliştirici, 1 test uzmanı; 2 haftalık sprintler.

**Riskler**

| Risk | Olasılık | Etki | Önlem |
|---|---|---|---|
| Kargo firmasının entegrasyonu gecikir | Orta | Yüksek | Erken entegrasyon testi; geçici çözüm olarak manuel kargo kodu |
| Depo personeli yeni ekrana direnç gösterir | Orta | Orta | Ekran tasarımına depo ekibini dahil etmek; UAT'de depo kullanıcıları |
| Kampanya kurallarındaki çeşitlilik tutar hesabını karmaşıklaştırır | Yüksek | Orta | BKR-05 ile tek kural; istisnalar Faz 2 |

## 11. Açık sorular

İş analisti cevabı bilinmeyen soruları gizlemez; sahibini ve tarihini yazarak takip eder.

| # | Soru | Sorumlu | Durum |
|---|---|---|---|
| S1 | Kargo kodu ne kadar süre geçerli olmalı? | Operasyon | ✅ Kapandı: 7 gün (BKR-09) |
| S2 | "Sepette %20 indirim" kampanyasında tek ürün iade edilirse ne kadar iade edilir? | Finans | ✅ Kapandı: indirim fiyat oranında dağıtılır (BKR-05) |
| S3 | Kapıda ödeme ile alınan siparişlerde para nereye iade edilecek? | Finans | ⏳ Açık: IBAN isteme seçeneği değerlendiriliyor |
| S4 | Reddedilen iadede ürünün müşteriye geri gönderim ücretini kim öder? | Hukuk | ⏳ Açık |

## 12. Onay

| İsim | Rol | Tarih | Onay |
|---|---|---|---|
| | E-ticaret Direktörü | | |
| | Product Owner | | |
| | Müşteri Hizmetleri Müdürü | | |

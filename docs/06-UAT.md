# 06 · Kullanıcı Kabul Testi (UAT)

> **Bu doküman ne işe yarar?** Sistemi canlıya almadan önce, onu kullanacak **iş birimlerinin** gerçek senaryolarla "evet, işimizi görüyor" demesini sağlar. Test ekibinin yaptığı sistem testi "doğru mu yapıldı?" sorusuna cevap verir; UAT ise "doğru şey mi yapıldı?" sorusuna. UAT'yi planlamak, senaryoları hazırlamak ve iş birimlerine eşlik etmek genellikle iş analistinin görevidir.

## 1. Plan

| Alan | İçerik |
|---|---|
| **Kapsam** | Sprint 1–3'te tamamlanan story'ler (US-01 … US-13) |
| **Ortam** | UAT ortamı · test kartları ve test siparişleri hazırlandı · kargo firmasının test ortamı |
| **Süre** | 3 iş günü |
| **Katılımcılar** | 2 müşteri hizmetleri temsilcisi (müşteri rolünde), 2 depo personeli, 1 finans uzmanı, 1 kategori yöneticisi |
| **Koordinasyon** | İş analisti (senaryolar, sonuç takibi), test uzmanı (hata kayıtları) |

**Giriş kriterleri (UAT başlayabilir mi?)**
- [x] Sistem testleri tamamlandı, kritik ve yüksek öncelikli açık hata yok
- [x] UAT ortamı ve test verisi hazır
- [x] Katılımcılara 1 saatlik ekran tanıtımı yapıldı

**Çıkış kriterleri (UAT bitti mi?)**
- [x] Senaryoların %100'ü koşuldu
- [x] Senaryoların en az %95'i geçti
- [x] Kritik veya yüksek öncelikli açık hata yok
- [x] İş birimi yöneticileri onay verdi

## 2. Senaryolar ve sonuçlar

Senaryolar kabul kriterlerinden türetildi, ama story story değil **uçtan uca iş akışı** olarak yazıldı: kullanıcı işini baştan sona yapabiliyor mu?

| Kod | Senaryo | Kullanıcı | Story | Beklenen | 1. tur | 2. tur |
|---|---|---|---|---|---|---|
| UAT-01 | 3 ürünlü siparişten 2 ürünü "Beden küçük" nedeniyle iade et | Müşteri | US-01, 02, 05 | Talep oluşur, kargo kodu e-posta ve SMS ile gelir | ✅ | – |
| UAT-02 | 16 gün önce teslim edilen ürünü iade etmeyi dene | Müşteri | US-03 | Ürün seçilemez, "cayma süresi doldu" yazar | ✅ | – |
| UAT-03 | Mayo iadesinde "ambalaj açılmadı" onayını vermeden ilerlemeyi dene | Müşteri | US-03 | İlerlenemez | ✅ | – |
| UAT-04 | Talebi oluşturduktan sonra iptal et | Müşteri | US-04 | Talep "İptal edildi", kargo kodu geçersiz | ✅ | – |
| UAT-05 | Paketi barkodla okut; bir ürünü onayla, diğerini "Etiketi koparılmış" diye reddet | Depo | US-06, 07 | Yalnızca onaylanan ürün için para iadesi başlar | ❌ BUG-21 | ✅ |
| UAT-06 | Onaylanan iadede paranın karta otomatik iadesi | Finans | US-08 | 1 iş günü içinde "Para iade edildi" | ✅ | – |
| UAT-07 | %20 sepet indirimli siparişte tek ürün iadesi | Finans | US-13 | İade tutarı kurala göre (480 TL) | ✅ | – |
| UAT-08 | Ödeme sistemi hatası verdiğinde iadeyi elle tamamla | Finans | US-09 | Talep listede görünür, "Elle tamamlandı" sonrası müşteriye bildirim gider | ✅ | – |
| UAT-09 | İadeyi "İadelerim" sayfasından adım adım takip et | Müşteri | US-10, 11 | Her durum değişikliği zaman çizelgesinde görünür, bildirim gelir | ✅ | – |
| UAT-10 | Geçen ayın iade nedenleri raporunu al, Excel'e indir | Kategori yöneticisi | US-12 | İade oranı %30 üzeri ürünler kırmızı | ✅ | – |

**Özet:** 1. turda 10 senaryodan 9'u geçti (%90, çıkış kriterinin altında). BUG-21 düzeltildikten sonra 2. turda 10/10 (%100).

## 3. Bulgular

**BUG-21 · Kısmi redde tüm ürünlerin parası iade ediliyor** · Önem: **Kritik**

| Alan | Değer |
|---|---|
| Senaryo / story | UAT-05 / US-07 kabul kriteri 3 |
| Adımlar | 1. 2 ürünlü iade paketini okut 2. Ürün A: Onay 3. Ürün B: Red, "Etiketi koparılmış", fotoğraf ekle 4. Kaydet |
| Beklenen | Para iadesi yalnızca Ürün A için başlar; Ürün B "Müşteriye geri gönderilecek" listesine düşer |
| Gerçekleşen | Para iadesi A ve B için başladı |
| Kök neden | Para iadesi talep bazında tetikleniyordu, ürün bazında değil |
| Çözüm | Ürün bazında tetiklemeye çevrildi; 2. turda yeniden test edildi ✅ |

> **Analist notu:** Bu hata sistem testinde yakalanmadı, çünkü test verisinde hep tek ürünlü iadeler vardı. Retrospektifte "kabul kriterlerindeki her senaryo için ayrı test verisi" kuralı eklendi.

**Değişiklik talebi (hata değil)**

| Talep | Kimden | Karar |
|---|---|---|
| "Gün sonunda 50+ paket geliyor; paketleri tek tek değil, art arda okutup sonra kontrol etmek istiyoruz." | Depo | Canlıya geçişi engellemiyor. Yeni story olarak backlog'a eklendi (US-15, toplu paket kabulü). |

## 4. Onay (sign-off)

| Birim | Onaylayan | Karar | Tarih |
|---|---|---|---|
| Müşteri Hizmetleri | | ✅ Onaylandı | |
| Depo Operasyon | | ✅ Onaylandı (US-15 not edildi) | |
| Finans | | ✅ Onaylandı | |
| Product Owner | | ✅ Canlıya geçiş onaylandı | |

# 05 · Scrum Akışı ve Jira

> **Bu doküman ne işe yarar?** Backlog'un sprint'lerde nasıl yürüdüğünü iş analistinin gözünden gösterir: hangi toplantıda ne yapar, ne üretir. Örnek toplantı notları, Sprint 1 panosu ve backlog'un Jira'ya aktarılması burada.

**Büyük resim:** SDLC yazılımın yaşam döngüsüdür (analiz → tasarım → geliştirme → test → yayın). **Agile**, bu döngüyü tek seferde değil, kısa tekrarlarla yürütmektir. **Scrum**, Agile'ı uygulamanın belirli kuralları olan bir çerçevesidir (sprint, roller, toplantılar). **Jira** ise bütün bunların takip edildiği araçtır. Bu projede her 2 haftalık sprint, küçük bir SDLC turudur.

---

## 1. İş analistinin Scrum'daki yeri

Scrum Guide'da "iş analisti" diye bir rol yoktur. Analist pratikte ya **Product Owner'ı destekler** (gereksinimleri araştırır, story ve kabul kriteri yazar) ya da ekibin (Developers) bir üyesi olarak çalışır. Bu projede analist, PO'yu destekleyen roldedir.

| Scrum etkinliği | Ne zaman? | Analistin yaptığı | Çıktısı |
|---|---|---|---|
| **Backlog refinement** | Sprint ortasında, haftada 1 | Gelecek sprint'in story'lerini hazırlar, ekibin sorularını cevaplar, büyük story'leri böler | DoR'u sağlayan story'ler |
| **Sprint planning** | Sprint'in 1. günü | Story'leri ve kabul kriterlerini ekibe anlatır | Sprint backlog |
| **Daily scrum** | Her gün, 15 dk | Ekibin gereksinimle ilgili engellerini dinler, toplantı sonrası çözer | Cevaplanmış sorular |
| **Sprint review** | Sprint'in son günü | Demoyu kabul kriterlerine göre takip eder, paydaş geri bildirimini backlog'a yazar | Yeni / güncellenmiş story'ler |
| **Retrospektif** | Review'dan sonra | Gereksinim sürecindeki sorunları konuşur | İyileştirme aksiyonları |

---

## 2. Refinement toplantı notu

| | |
|---|---|
| **Toplantı** | Backlog refinement · Sprint 1, 2. hafta |
| **Katılımcılar** | Product Owner, İş Analisti, 3 geliştirici, test uzmanı, Finans uzmanı (davetli) |
| **Gündem** | Sprint 2 adayları: US-06, US-07, US-08 |

**Konuşulanlar ve kararlar**

| Story | Konu | Karar / aksiyon |
|---|---|---|
| US-06 | Barkodu okunamayan paketler ne olacak? | Sipariş no ile manuel arama alanı eklendi (KK-2). |
| US-07 | Kısmi onay (bir ürün onay, bir ürün red) mümkün mü? | Evet. KK-3 eklendi; para iadesi ürün bazında yapılacak. |
| US-08 | İlk tahmin **13 SP** geldi: kampanya indirimlerinin dağıtılması çok belirsiz. | Story bölündü: kampanya hesabı **US-13** (5 SP) olarak ayrıldı, US-08 yeniden tahminlendi: **8 SP**. |
| US-08 | Kapıda ödemeli siparişlerde iade nereye yapılacak? | Cevap yok (BRD açık soru S3). Geçici çözüm: finans listesine düşsün (KK-3). Aksiyon: Analist, Finans ile 1 hafta içinde netleştirecek. |

**Sonuç:** US-06, US-07 ve US-08 DoR'u sağladı ve Sprint 2'ye hazır. US-13 backlog'a eklendi (Sprint 3).

---

## 3. Sprint 1 panosu (6. gün)

**Sprint hedefi:** Müşteri online iade talebi oluşturup kargo kodu alabilsin. · **Kapasite:** 20 SP

| Yapılacak (To Do) | Geliştiriliyor (In Progress) | Testte (In Test) | Tamamlandı (Done) |
|---|---|---|---|
| US-04 Talebi iptal etmek · 2 | US-01 İade talebi oluşturmak · 8 | US-02 İade nedeni seçmek · 2 | US-03 Uygunluk nedenini görmek · 3 |
| | US-05 Kargo kodu almak · 5 | | |

**Burndown (kalan SP)**

| Gün | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| İdeal | 20 | 18 | 16 | 14 | 12 | 10 | 8 | 6 | 4 | 2 |
| Gerçekleşen | 20 | 20 | 20 | 17 | 17 | 17 | 15 | 7 | 2 | 0 |

> İlk günlerde düz kalan çizgi, kargo firmasının test ortamının geç açılmasından (US-05). Daily scrum'da engel olarak kaydedildi; analist kargo firmasıyla toplantı ayarladı.

---

## 4. Sprint 1 review ve retrospektif

**Review'da paydaş geri bildirimi**

| Geri bildirim | Kimden | Backlog'a etkisi |
|---|---|---|
| "Neden listesinde 'Kalitesiz ürün' de olsun." | Kategori yöneticisi | US-02 neden listesi güncellendi (PO onayıyla, Sprint 2'de 1 SP'lik iş) |
| "Müşteri hizmetleri, telefonla arayan müşteri adına talep açabilmeli." | MH Müdürü | Yeni story **US-14** yazıldı, PO önceliklendirecek |

**Retrospektif**

| İyi gitti 👍 | Geliştirilmeli 🔧 | Aksiyon |
|---|---|---|
| Kabul kriterleri net olduğu için test hızlı geçti | Dış firma (kargo) bağımlılığı geç fark edildi | Analist, refinement'ta her story için "dış bağımlılık var mı?" sorusunu soracak |
| Story bölme (US-08 → US-13) belirsizliği azalttı | Finans soruları refinement'a yetişmedi | Finans uzmanı refinement'lara düzenli davet edilecek |

---

## 5. Backlog'u Jira'ya aktarmak

[`jira/backlog-import.csv`](../jira/backlog-import.csv) dosyası 6 epic ve 13 story'yi kabul kriterleriyle birlikte içerir. Ücretsiz bir Jira hesabında panoyu gerçekten kurmak için:

1. [Jira](https://www.atlassian.com/software/jira/free)'da ücretsiz hesap aç ve **Scrum** şablonuyla bir proje oluştur.
2. Jira ayarlarındaki **CSV içe aktarma (external system import → CSV)** ekranını aç *(menü adı Jira sürümüne göre değişebilir)* ve dosyayı yükle.
3. Alan eşleştirmesi:

| CSV sütunu | Jira alanı |
|---|---|
| Summary | Summary |
| Issue Type | Issue Type (Epic / Story) |
| Description | Description |
| Priority | Priority |
| Story Points | Story point estimate *(veya Story Points)* |
| Labels | Labels |
| Issue Id / Parent Id | Issue Id / Parent Id *(story'leri epic'e bağlar)* |

4. Story'leri `sprint-1`, `sprint-2`, `sprint-3` etiketlerine göre sprint'lere taşı, Sprint 1'i başlat.
5. Pano ve backlog ekran görüntülerini `jira/` klasörüne ekle.

> Epic bağlantısı içe aktarmada oluşmazsa, story'leri backlog ekranında epic'lerine sürükleyerek bağlayabilirsin. Her story'nin `E1`…`E6` etiketi hangi epic'e ait olduğunu gösterir.

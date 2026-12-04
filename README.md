# 📦 Online İade Sürecinin Dijitalleştirilmesi · İş Analizi

Bir online giyim mağazasının telefon, kâğıt form ve Excel ile yürüyen iade sürecini self-servis, takip edilebilir ve otomatik bir sürece dönüştüren **kurgusal** bir projenin iş analizi çalışması.

Bu repo bir yazılım değil, **bir iş analistinin Agile bir projede ürettiği dokümanların** örnek setidir: problemi ölçmekten süreci yeniden tasarlamaya, backlog'u yazmaktan kullanıcı kabul testini yönetmeye kadar.

## Proje bir bakışta

| | Bugün (as-is) | Hedef (to-be) |
|---|---|---|
| İade nasıl başlıyor? | Telefon / e-posta | "Siparişlerim"den, 7/24 |
| Paranın iadesi | Ortalama 14 gün | **5 iş günü** |
| "İadem nerede?" çağrıları | Tüm çağrıların %35'i | **%10** |
| Depo paketi nasıl tanıyor? | Kâğıt formdan arayarak (6 dk) | Kargo barkoduyla (2 sn) |
| İade nedenleri | Bilinmiyor | Her iadede kayıtlı, aylık rapor |

---

## Dokümanlar

| # | Doküman | İçerik | SDLC aşaması |
|---|---|---|---|
| 01 | [İş Gereksinimleri (BRD)](docs/01-BRD.md) | Problemler ve kanıtları, ölçülebilir hedefler, kapsam, paydaş analizi, MoSCoW önceliklendirme, iş kuralları, riskler, açık sorular | Analiz |
| 02 | [Süreç Analizi (BPMN)](docs/02-surec-analizi.md) | As-is ve to-be süreç modelleri, problem noktaları, gap analizi, rollerin değişimi | Analiz |
| 03 | [UML Modelleri](docs/03-UML.md) | Use case diyagramı ve senaryosu, aktivite diyagramı, durum diyagramı | Analiz → Tasarım |
| 04 | [Product Backlog](docs/04-backlog.md) | 6 epic, 13 user story, Given/When/Then kabul kriterleri, story point, sprint planı, DoR ve DoD | Geliştirme (sprint'ler) |
| 05 | [Scrum Akışı ve Jira](docs/05-scrum-ve-jira.md) | Analistin Scrum toplantılarındaki rolü, refinement notu, sprint panosu ve burndown, review ve retrospektif, Jira'ya aktarma | Geliştirme (sprint'ler) |
| 06 | [Kullanıcı Kabul Testi (UAT)](docs/06-UAT.md) | UAT planı, giriş/çıkış kriterleri, uçtan uca senaryolar, bulgular, onay | Test |
| – | [`diagrams/iade-to-be.bpmn`](diagrams/iade-to-be.bpmn) | To-be sürecin standart BPMN 2.0 dosyası ([demo.bpmn.io](https://demo.bpmn.io) ile açılır) | – |
| – | [`jira/backlog-import.csv`](jira/backlog-import.csv) | Backlog'un Jira'ya aktarılabilir hali | – |

> Diyagramlar Mermaid ile yazıldığı için GitHub'da doğrudan görüntülenir.

## Dokümanlar birbirine nasıl bağlanıyor?

```mermaid
flowchart LR
    BRD["01 BRD<br/>problem · hedef · kural"] --> BPMN["02 BPMN<br/>as-is → to-be"]
    BRD --> UML["03 UML<br/>use case · aktivite · durum"]
    BPMN --> UML
    BRD --> BL["04 Backlog<br/>epic · story · kabul kriteri"]
    UML --> BL
    BL --> SCR["05 Scrum + Jira<br/>sprint'ler"]
    BL --> UAT["06 UAT<br/>kabul testi"]
    SCR --> UAT
```

Her öğenin bir kodu vardır (`P3`, `H1`, `BR-03`, `FR-06`, `BKR-06`, `US-07`, `UAT-05`). Dokümanlar bu kodlarla birbirine referans verir; bir iş kuralı değiştiğinde hangi story'nin ve testin etkilendiği izlenebilir.

---

## Kullanılan yöntem ve araçlar

| Alan | Bu projede |
|---|---|
| **SDLC** | Dokümanlar analizden teste kadar yaşam döngüsünü izler; her sprint küçük bir SDLC turudur |
| **Agile / Scrum** | 2 haftalık 3 sprint, product backlog, story point, refinement, review, retrospektif, DoR / DoD |
| **Jira** | Epic → Story → Sub-task yapısı, sprint panosu, CSV ile içe aktarılabilir backlog |
| **BPMN** | As-is / to-be süreç modelleri, standart `.bpmn` dosyası |
| **UML** | Use case, aktivite ve durum diyagramları |
| **Visio / draw.io** | Modeller bu araçlarla da çizilebilir; burada GitHub'da görünmesi için metin tabanlı Mermaid kullanıldı |
| **Analiz teknikleri** | Paydaş görüşmesi, iş gölgeleme (depo gözlemi), doküman analizi, MoSCoW, gap analizi, paydaş etki/ilgi matrisi |

## Öne çıkan analist kararları

- **Diyagram, gözden kaçan kuralı buldu.** Aktivite diyagramı çizilirken "aynı ürün iki kez iade edilebilir mi?" kontrolünün eksik olduğu fark edildi ve kabul kriterlerine eklendi.
- **Büyük story bölündü.** 13 puan gelen otomatik para iadesi story'si, belirsiz kısmı (kampanya indirimi hesabı) ayrı bir story'ye alınarak 8 + 5 puana bölündü.
- **Cevapsız soru saklanmadı.** Kapıda ödemeli siparişlerin iadesi netleşmeden geliştirme durmadı: geçici çözüm kabul kriterine yazıldı, soru sahibiyle takip edildi.
- **UAT, sistem testinin kaçırdığını yakaladı.** Kısmi red senaryosundaki kritik hata yalnızca uçtan uca iş senaryosunda ortaya çıktı; test verisi kuralı güncellendi.

---

**Hazırlayan:** [Ad Soyad] · İş Analisti adayı · [LinkedIn bağlantısı]

*Bu çalışmadaki kurum, kişi ve veriler kurgusaldır.*

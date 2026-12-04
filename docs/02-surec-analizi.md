# 02 · Süreç Analizi (BPMN)

> **Bu doküman ne işe yarar?** İade sürecinin bugün nasıl işlediğini (**as-is**) ve yeni sistemle nasıl işleyeceğini (**to-be**) çizer. Aradaki fark (**gap analizi**) projenin neyi değiştirdiğini ve hangi ekibin işinin nasıl etkileneceğini gösterir.

| BPMN öğesi | Anlamı | Görünümü |
|---|---|---|
| Kulvar (lane) | Süreçteki rol, ekip veya sistem | Her kulvar ayrı bir kutu |
| Başlangıç / bitiş olayı | Sürecin başladığı ve bittiği an | Yuvarlak |
| Görev (task) | Yapılan iş | Dikdörtgen |
| Karar noktası (XOR gateway) | Yollardan yalnızca biri seçilir | Eşkenar dörtgen |

> **Not:** Diyagramlar GitHub'da doğrudan görünsün diye Mermaid ile çizildi; Mermaid BPMN notasyonunu birebir desteklemez. To-be sürecin **standart BPMN 2.0** hali [`diagrams/iade-to-be.bpmn`](../diagrams/iade-to-be.bpmn) dosyasındadır: [demo.bpmn.io](https://demo.bpmn.io) sitesine sürükleyip bırakarak veya Camunda Modeler ile açılabilir. Aynı modeller Visio'da da (BPMN şablonuyla) çizilebilir.

---

## 1. As-is: bugünkü iade süreci

```mermaid
flowchart LR
    subgraph MUS["Müşteri"]
        A(("İade etmek<br/>istiyor"))
        B["Müşteri hizmetlerini<br/>arar / e-posta atar<br/>⚠ P1"]
        G["Formu doldurur,<br/>pakete koyar,<br/>kargoya verir"]
        Q["'İadem nerede?'<br/>diye tekrar arar<br/>⚠ P2"]
    end
    subgraph MH["Müşteri Hizmetleri"]
        C["Siparişi bulur,<br/>uygunluğu elle kontrol eder"]
        D{"Uygun<br/>mu?"}
        E(("Talep<br/>reddedildi"))
        F["İade formunu<br/>e-postayla gönderir"]
    end
    subgraph DEP["Depo"]
        H["Paketi açar,<br/>formdan siparişi arar<br/>⚠ P3"]
        I{"Form<br/>okunuyor mu?"}
        J["'Kimliksiz' rafına koyar,<br/>MH'ye e-posta atar"]
        K["Ürünü kontrol eder,<br/>Excel'e yazar"]
    end
    subgraph FIN["Finans"]
        L["Haftalık Excel<br/>listesini alır"]
        M["Sanal POS'tan<br/>iadeyi elle yapar<br/>⚠ P4"]
        N(("Para iade<br/>edildi"))
    end

    A --> B --> C --> D
    D -- Hayır --> E
    D -- Evet --> F --> G --> H --> I
    I -- Hayır --> J -.-> C
    I -- Evet --> K --> L --> M --> N
    G -.-> Q -.-> C
```

**Bu süreçteki sorunlar** *(⚠ işaretleri BRD'deki problem kodlarıdır)*

| Kod | Nerede? | Kök neden |
|---|---|---|
| P1 | Talep başlatma | Self-servis kanal yok; her talep bir insan üzerinden geçiyor |
| P2 | Bekleme süresince | Müşterinin göreceği bir durum bilgisi yok |
| P3 | Depo kabul | Paketi siparişe bağlayan tek şey elle doldurulan kâğıt form |
| P4 | Para iadesi | Depo → finans aktarımı haftalık Excel; iade elle yapılıyor |
| P5 | Tüm süreç | İade nedeni hiçbir adımda sorulmuyor |

**Ölçümler (gözlem ve raporlardan):** talepten para iadesine ortalama 14 gün · depo kabulünde paket başına 6 dk · paketlerin %12'si "kimliksiz" · MH çağrılarının %35'i iade durumu sorusu.

---

## 2. To-be: yeni iade süreci

```mermaid
flowchart LR
    subgraph MUS["Müşteri"]
        A(("İade etmek<br/>istiyor"))
        B["'Siparişlerim'den ürün<br/>ve iade nedeni seçer"]
        X(("Talep reddedildi<br/>(nedeniyle)"))
        F["Paketi anlaşmalı<br/>kargoya verir"]
        Z(("Para iade edildi,<br/>bildirim aldı"))
    end
    subgraph SIS["E-ticaret Sistemi"]
        C["İade uygunluğunu<br/>kontrol eder"]
        D{"Uygun<br/>mu?"}
        E["Ücretsiz iade kargo<br/>kodu üretir ve gönderir"]
    end
    subgraph DEP["Depo"]
        G["Kargo barkodunu okutur,<br/>talep otomatik açılır"]
        H["Kalite kontrol yapar"]
        I{"Ürün<br/>sağlam mı?"}
        R(("İade reddedildi,<br/>ürün geri gönderildi"))
    end
    subgraph ODE["Ödeme Sistemi"]
        K["Para iadesini otomatik<br/>başlatır (ödenen tutar)"]
    end

    A --> B --> C --> D
    D -- Hayır --> X
    D -- Evet --> E --> F --> G --> H --> I
    I -- Hayır --> R
    I -- Evet --> K --> Z
```

Her adımda durum değişir ve müşteriye bildirim gider. Durumlar ve aralarındaki geçişler [03-UML.md](03-UML.md#4-durum-diyagramı--iade-talebinin-yaşam-döngüsü) dosyasındaki durum diyagramında modellenmiştir.

---

## 3. Gap analizi (as-is → to-be)

| Adım | As-is | To-be | Değişiklik türü | Etkilenen ekip |
|---|---|---|---|---|
| Talep başlatma | Telefon / e-posta, mesai saatinde | "Siparişlerim"den, 7/24 | Yeni kanal | Müşteri, MH |
| Uygunluk kontrolü | MH temsilcisi elle | Sistem iş kurallarıyla otomatik | Otomasyon | MH |
| İade nedeni | Sorulmuyor | Seçimi zorunlu | Yeni veri | Kategori yönetimi |
| Kargo | Müşteri kendi seçer ve öder | Anlaşmalı kargo kodu, ücretsiz | Politika + entegrasyon | Müşteri, Operasyon |
| Depo kabul | Kâğıt formdan sipariş arama | Kargo barkodu ile otomatik eşleşme | Otomasyon | Depo |
| Kalite kontrol kaydı | Excel | Sistemde onay / red + fotoğraf | Dijitalleşme | Depo |
| Para iadesi | Haftalık Excel, elle | Onaydan sonra otomatik | Otomasyon | Finans |
| Durum bilgisi | Yok (müşteri arar) | Her adımda bildirim + takip ekranı | Yeni özellik | Müşteri, MH |

**Rollerin değişimi**
- **Müşteri hizmetleri** iade talebi almayı bırakır; yalnızca istisnaları (ör. kapıda ödemeli siparişler) yönetir. Gerekirse müşteri adına talep oluşturabilir.
- **Finans** her iadeyi tek tek yapmak yerine yalnızca başarısız otomatik iadeleri takip eder.
- **Depo**'nun yeni bir ekran kullanması gerekir → eğitim ve UAT'de depo kullanıcılarının yer alması planlandı ([06-UAT.md](06-UAT.md)).

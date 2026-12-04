# 03 · UML Modelleri

> **Bu doküman ne işe yarar?** BPMN *işin* nasıl aktığını gösteriyordu; UML ise *sistemin* ne yapacağını modeller. İş analisti en çok şu üç UML diyagramını kullanır:

| Diyagram | Cevapladığı soru | Bu projede |
|---|---|---|
| Use case | Sistemi kim, ne için kullanıyor? | Kapsamı paydaşlarla netleştirmek |
| Aktivite | Bir işin adımları ve kararları neler? | İade uygunluk kontrolü |
| Durum (state) | Bir kayıt hangi durumlardan geçiyor? | İade talebinin yaşam döngüsü |

*(Sequence ve class diyagramları daha çok sistem analisti ve geliştiricinin alanıdır; bu çalışmanın kapsamına alınmadı.)*

---

## 1. Use case diyagramı

> Mermaid'de use case diyagramı tipi yoktur; aktörler yuvarlak, use case'ler oval kutu, sistem sınırı çerçeve olarak çizilmiştir.

```mermaid
flowchart LR
    Mus(("Müşteri"))
    MH(("Müşteri Hizmetleri<br/>Temsilcisi"))
    Dep(("Depo<br/>Personeli"))
    Fin(("Finans<br/>Uzmanı"))
    Kat(("Kategori<br/>Yöneticisi"))
    Kargo(("Kargo Firması<br/>«sistem»"))
    Pos(("Ödeme Sistemi<br/>«sistem»"))

    subgraph SB["E-ticaret İade Modülü"]
        UC1(["UC-01 İade talebi oluştur"])
        UCU(["Uygunluğu kontrol et"])
        UCK(["Kargo kodu üret"])
        UC2(["UC-02 Talebi iptal et"])
        UC3(["UC-03 İade durumunu takip et"])
        UC4(["UC-04 Paketi kabul et ve kontrol et"])
        UC5(["UC-05 Para iadesi yap"])
        UC6(["UC-06 Başarısız iadeleri yönet"])
        UC7(["UC-07 İade nedenleri raporu al"])
    end

    Mus --- UC1
    Mus --- UC2
    Mus --- UC3
    MH --- UC1
    Dep --- UC4
    Fin --- UC6
    Kat --- UC7
    UCK --- Kargo
    UC5 --- Pos

    UC1 -.->|"«include»"| UCU
    UC1 -.->|"«include»"| UCK
    UC4 -.->|"«include» onaylanırsa"| UC5
```

- **İki aktör, aynı use case:** Müşteri hizmetleri temsilcisi de UC-01'i kullanabilir (telefonla arayan müşteri adına talep oluşturmak için). Böylece eski kanal tamamen kapanmaz.
- **«include»:** UC-01 her çalıştığında uygunluk kontrolü ve kargo kodu üretimi de çalışır.
- **Sistem aktörleri:** Kargo firması ve ödeme sistemi insan değildir ama sistemle etkileşime girdikleri için aktör olarak gösterilir.

---

## 2. Use case senaryosu · UC-01 İade talebi oluştur

| Alan | İçerik |
|---|---|
| **Birincil aktör** | Müşteri |
| **İkincil aktörler** | Kargo firması (kod üretimi) |
| **Ön koşullar** | Müşteri giriş yapmıştır. En az bir siparişi "Teslim edildi" durumundadır. |
| **Tetikleyici** | Müşteri "Siparişlerim"de bir siparişin "İade et" butonuna basar. |
| **Başarılı son koşul** | İade talebi "Talep alındı" durumunda oluşmuş, müşteriye kargo kodu gönderilmiştir. |
| **İlgili story'ler** | US-01, US-02, US-03, US-05 |

**Ana akış**
1. Müşteri siparişteki iade etmek istediği ürünleri ve adetlerini seçer.
2. Sistem seçilen her ürün için uygunluğu kontrol eder *(include: Uygunluğu kontrol et — bkz. aktivite diyagramı)*.
3. Müşteri her ürün için iade nedenini listeden seçer.
4. Sistem iade edilecek tutarı gösterir (BKR-05).
5. Müşteri talebi onaylar.
6. Sistem kargo firmasından iade kodu alır *(include: Kargo kodu üret)*.
7. Sistem talebi oluşturur; kargo kodunu ekranda, e-postada ve SMS'te gösterir.

**Alternatif akışlar**
- **2a. Ürün uygun değil:** Sistem ürünü seçilemez yapar ve nedenini gösterir ("Cayma süresi doldu", "Hijyen ürünü" vb.). Başka ürün seçilmişse akış devam eder; hiç uygun ürün yoksa use case sona erer.
- **2b. Hijyen kategorisindeki ürün:** Sistem "Ambalajı açılmamış olmalıdır" uyarısı gösterir ve müşteriden onay ister. Onay verilmezse ürün seçilemez (BKR-02).
- **3a. Neden "Diğer":** Sistem en az 10 karakterlik açıklama ister.

**İstisna akışı**
- **6a. Kargo firmasından kod alınamıyor:** Sistem talebi yine oluşturur, durumu "Kargo kodu bekleniyor" olarak işaretler, müşteriye "Kodunuz en geç 1 saat içinde SMS ile gelecek" der ve sistem 15 dakikada bir yeniden dener.

---

## 3. Aktivite diyagramı · İade uygunluk kontrolü

Use case senaryosunun 2. adımında sistemin her ürün için verdiği karar:

```mermaid
flowchart TD
    S(("Başla")) --> A["Müşteri ürünü seçer"]
    A --> B{"Teslimden bu yana<br/>14 gün geçti mi?"}
    B -- Evet --> X1["'Cayma süresi doldu'<br/>(BKR-01)"]
    B -- Hayır --> C{"Ürün için açık veya<br/>tamamlanmış iade var mı?"}
    C -- Evet --> X2["'Bu ürün için zaten<br/>iade talebi var'"]
    C -- Hayır --> D{"Hijyen kategorisinde mi?<br/>(iç giyim, mayo, küpe)"}
    D -- Evet --> E{"Müşteri 'ambalaj açılmadı'<br/>onayını verdi mi?"}
    E -- Hayır --> X3["'Ambalajı açılmış hijyen ürünü<br/>iade edilemez' (BKR-02)"]
    E -- Evet --> OK["Ürün iadeye uygun"]
    D -- Hayır --> OK
    OK --> Z(("Bitir"))
    X1 --> Z
    X2 --> Z
    X3 --> Z
```

> **Analist notu:** Bu diyagramı çizerken "ürün için zaten iade talebi var mı?" kontrolünün BRD'de olmadığı fark edildi: aynı ürün iki kez iade edilebilirdi. Kontrol, US-03'ün kabul kriterlerine eklendi. Diyagram çizmek gözden kaçan kuralları bulmanın en etkili yollarından biridir.

---

## 4. Durum diyagramı · İade talebinin yaşam döngüsü

Bir iade talebinin geçebileceği bütün durumlar ve her geçişin tetikleyicisi. Müşterinin "İadelerim" ekranında gördüğü durumlar (US-10) ve gönderilen bildirimler (US-11) bu diyagramdan türetilir.

```mermaid
stateDiagram-v2
    state "Talep alındı" as TalepAlindi
    state "Kargoda" as Kargoda
    state "Depo kontrolünde" as DepoKontrolunde
    state "Onaylandı" as Onaylandi
    state "Para iade edildi" as ParaIadeEdildi
    state "İade hatası" as IadeHatasi
    state "Reddedildi" as Reddedildi
    state "İptal edildi" as IptalEdildi
    state "Süresi doldu" as SuresiDoldu

    [*] --> TalepAlindi : Müşteri talebi onayladı
    TalepAlindi --> IptalEdildi : Müşteri iptal etti (BKR-08)
    TalepAlindi --> SuresiDoldu : 7 gün içinde kargoya verilmedi (BKR-09)
    TalepAlindi --> Kargoda : Kargo firması paketi teslim aldı
    Kargoda --> DepoKontrolunde : Depo barkodu okuttu
    DepoKontrolunde --> Onaylandi : Kalite kontrol geçti
    DepoKontrolunde --> Reddedildi : Kullanılmış / etiketsiz (BKR-06)
    Onaylandi --> ParaIadeEdildi : Ödeme sistemi onayladı
    Onaylandi --> IadeHatasi : Ödeme sistemi hata verdi
    IadeHatasi --> ParaIadeEdildi : Finans elle tamamladı (US-09)
    ParaIadeEdildi --> [*]
    Reddedildi --> [*]
    IptalEdildi --> [*]
    SuresiDoldu --> [*]
```

**Durum → müşteriye gösterilen mesaj → bildirim**

| Durum | Müşterinin gördüğü | Bildirim |
|---|---|---|
| Talep alındı | "Kargo kodunuz: XXXX. 7 gün içinde kargoya veriniz." | E-posta + SMS |
| Kargoda | "Paketiniz depomuza doğru yolda." | Uygulama içi |
| Depo kontrolünde | "Paketiniz depomuzda, kontrol ediliyor (en geç 2 iş günü)." | Uygulama içi |
| Onaylandı | "İadeniz onaylandı, para iadeniz başlatılıyor." | E-posta |
| Para iade edildi | "X TL kartınıza iade edildi. Bankanıza göre hesabınıza yansıması 1–7 gün sürebilir." | E-posta + SMS |
| İade hatası | *(müşteriye "Onaylandı" görünmeye devam eder; finans çözer)* | – |
| Reddedildi | "İadeniz reddedildi: [gerekçe]. Ürün adresinize geri gönderilecek." | E-posta + SMS |
| İptal edildi / Süresi doldu | "İade talebiniz kapatıldı." | E-posta |

> **Analist notu:** "İade hatası" durumunun müşteriye gösterilip gösterilmeyeceği PO ile tartışıldı. Karar: teknik bir hata müşteriyi gereksiz yere endişelendirmesin; finans 1 iş günü içinde çözmezse müşteri hizmetleri müşteriyi arar.

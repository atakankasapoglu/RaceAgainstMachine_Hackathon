# 🏎️ Race Against The Machine — Otonom Sürücü Projesi

Bu depo, **5 Kasım Cumartesi (13.00 – 19.00)** tarihinde düzenlenen **Race Against The Machine** yarışması için geliştirilen otonom yarış aracı algoritmasını, araç ayar stratejisini ve takım içi çalışma planını içerir.

---

## 🎯 Temel Yarışma Stratejisi

Yarışmada pistler önceden bilinmemekte, yol koşulları her yarışta değişmekte ve puanlama **yarışı tamamlama başarısına** göre yapılmaktadır.

> **Ana Prensip:** *Bitiremediğin yarışı kazanamazsın.*  
> 6 saatlik sürede belirli bir piste ezberletilmiş (overfit) agresif bir yapay zekâ yerine; **her pistte ve kaygan/kuru zeminde yolda kalan, kararlı, kendi tutunmasını ölçen fizik tabanlı adaptif bir kontrolcü** kullanıyoruz.

---

## 🏁 Beklenen Pist Tipleri ve Önlemler

| Pist Tipi | Karakteristik | Risk / DNF Sebebi | Algoritma Önlemi |
| :--- | :--- | :--- | :--- |
| **Yüksek Hızlı (Monza / Oval)** | Uzun düzlükler, sert frenaj | Boost sonrası fren mesafesini kaçırmak | Hız ve yol durumuna göre dinamik fren noktası hesabı |
| **Teknik / Virajlı (Monaco)** | Dar şikanlar, S-virajlar, U-dönüşleri | Uzun ileri bakış (lookahead) ile iç duvara çarpmak | Hıza duyarlı dinamik lookahead mesafesi |
| **Karma / Dayanıklılık** | Değişken genişlik, kör apeksler, trafik | Rakiple çarpışıp duvara sıkışmak | Şerit kaydırma (offset) ile kaçınma ve *Unstuck* modu |

---

## ⚙️ Araç Ayarları (Setup) Stratejisi

Ayarlar sabit kalacaksa her koşula uyum sağlayan **dengeli (all-rounder)** paket, yarış bazlı değişebiliyorsa pist/hava durumuna göre aşağıdaki tablo uygulanır:

| Ayar | Sabit / Bilinmeyen Koşul | Kuru ve Hızlı Pist | Islak / Teknik Pist |
| :--- | :--- | :--- | :--- |
| **Kanat (Downforce)** | Orta - Yüksek | Düşük - Orta | Maksimum |
| **Lastik (Hamur)** | Orta (Medium / All-Weather) | Yumuşak (kısa yarış) / Orta | Yağmur / Oluklu |
| **Gövde (Şasi)** | Dengeli / Darbe Toleranslı | Hafif - Dengeli | Dayanıklı / Ağır |

---

## 🧠 Sürücü Algoritması Mimarisi

```text
Sensör Verileri (LIDAR / Hız / Kayma / Rakip Konumu)
        │
        ▼
[1. Algılama & Zemin Tahmini] ──► Beklenen vs. Gerçek Yavaşlama (Tutunma Katsayısı μ)
        │
        ▼
[2. Durum Makinesi (State Machine)]
   ├── NORMAL     ──► Pure Pursuit / PID Direksiyon + Dinamik Hız Kontrolü
   ├── BOOST      ──► Düzlük + Düşük Direksiyon Açısı + Yüksek Tutunma
   ├── KAÇINMA    ──► Öndeki rakibe göre boş koridora yumuşak offset
   └── KURTARMA   ──► (Unstuck) 1.5 sn hız ≈ 0 ise geri vites + ters direksiyon
        │
        ▼
Araç Kontrolleri (Gaz, Fren, Direksiyon, Boost)
```

### Temel Modüller
1. **Direksiyon (Pure Pursuit / PID):** Aracın önündeki hedef noktaya yönelir. Düzlüklerde yalpalamayı önlemek için hız arttıkça ileri bakış mesafesi uzatılır.
2. **Dinamik Zemin Algılama:** İlk frenajda beklenen yavaşlama ile gerçek yavaşlama karşılaştırılır. Araç beklenenden geç yavaşlıyorsa otomatik olarak **Kaygan Zemin Modu** aktif edilir (viraj hız limitleri `%25–30` düşürülür).
3. **Akıllı Boost:** Yalnızca direksiyon açısı sıfıra çok yakınken, ön sensörler uzun bir düzlük gösteriyorsa ve zemin kuruysa tetiklenir.
4. **Kurtarma (Unstuck) Döngüsü:** Gaz komutuna rağmen araç 1.5 saniyeden uzun süre hareketsiz kalırsa otomatik geri vites ve ters direksiyon uygulanarak bariyerden kurtulunur.

---

## ⏱️ 6 Saatlik Zaman Planı ve İş Bölümü (13.00 – 19.00)

| Saat | Aşama | Hedef |
| :--- | :--- | :--- |
| **13.00 – 13.30** | Ortam Keşfi & Kurulum | API/sensör sınırlarını çıkarmak, Git reposunu ve takım rollerini belirlemek |
| **13.30 – 15.00** | İlk Çalışan Sürüm (Baseline) | Düşük ve sabit hızda, kaza yapmadan pisti tamamlayan ilk sürüş kodunu çalıştırmak |
| **15.00 – 17.00** | Dinamik Fizik & Zemin Uyumu | Hıza bağlı fren mesafesi, dinamik lookahead ve kaygan zemin algılamasını eklemek |
| **17.00 – 18.30** | Güvenlik Ağı & Araç Ayarları | Akıllı boost, rakip araçtan kaçınma, *unstuck* kurtarma modu ve kanat/lastik testleri |
| **18.30 – 19.00** | Stres Testi & Kod Dondurma | Kod eklemeyi durdurup en zorlu koşullarda test yapmak ve final sürümünü kilitlemek |

### Takım Rolleri
* **Kişi 1 — Direksiyon & Yörünge:** Şerit takibi, viraj açı analizi, PID / Pure Pursuit ayarı.
* **Kişi 2 — Hız, Fren & Boost:** Hız limitleri, fren mesafesi formülü, zemin sürtünme tahmini ve boost kuralları.
* **Kişi 3 — Kurtarma, Trafik & Setup:** *Unstuck* algoritması, araç kaçınma ve kanat/lastik/gövde kombinasyon testleri.

---

## 📁 Önerilen Proje Yapısı

```text
race-against-the-machine/
├── README.md
├── src/
│   ├── driver.py          # Ana kontrol döngüsü ve durum makinesi
│   ├── steering.py        # Pure Pursuit / PID direksiyon kontrolcüsü
│   ├── speed_control.py   # Frenleme, zemin tahmini ve boost mantığı
│   └── recovery.py        # Unstuck ve trafikten kaçınma modülü
└── configs/
    └── vehicle_setup.json # Kanat, lastik ve gövde ayar profilleri
```

---

## ✅ Final Öncesi Kontrol Listesi (18.30)

- [ ] Araç farklı pist tiplerinde duvara çarpmadan tam tur atabiliyor mu?
- [ ] Kaygan zemin senaryosunda viraj hızları otomatik düşüyor mu?
- [ ] Duvara veya rakibe takıldığında *Unstuck* modu devreye girip aracı kurtarıyor mu?
- [ ] Boost yalnızca güvenli düzlüklerde kullanılıyor mu?
- [ ] Kodda zaman aşımına (timeout) veya `Exception` fırlatmaya neden olabilecek bir satır var mı?
- [ ] Kanat, lastik ve gövde ayarları final sürümüyle uyumlu seçildi mi?
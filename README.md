# 🏁 Street Unbound

Tarayıcıda çalışan, **Three.js** ile geliştirilmiş neon temalı 3D arcade drift ve sokak yarışı oyunu. Tek bir HTML dosyasından oluşur; kurulum, derleme veya sunucu gerektirmez.

> Gece şehrinde drift at, polisten kaç, rakiplerle yarış.

---

## ✨ Özellikler

- **2 oyun modu**
  - **Serbest Drift:** Açık arenada drift yaparak puan topla. Puanın arttıkça aranma seviyen yükselir ve daha fazla polis peşine düşer.
  - **Yarış · NPC:** 3 yapay zekâ rakibe karşı 3 turluk yarış. Sıralaman ve süren ekranda görünür, en iyi süren tarayıcıda saklanır.
- **3 araç:** Vektor GT, Drift King, Zephyr R (hız, hızlanma ve tutuş değerleri farklı)
- **3 karakter** ve **6 araç rengi** seçimi
- **NOS** (nitro) sistemi, el freni, ramplar ve havada uçuş
- **Polis kovalamacası:** 1–5 yıldız aranma seviyesi, siren sesi, ekran kenarında kırmızı/mavi ışık efekti
- **Toplanabilir NOS paketleri** ve polisten kaçınca bonus puan
- **Dinamik ortam:** Gece/gündüz döngüsü, yağmur, yıldızlar ve ay
- **Mini radar** (oyuncu, polis ve rakipler)
- **Prosedürel ses:** Motor, rüzgâr, NOS, siren ve müzik Web Audio API ile üretilir, ses dosyası yoktur
- **Mobil destek:** Dokunmatik tuşlar, titreşim geri bildirimi, tam ekran ve yatay mod desteği
- **Otomatik performans ayarı:** FPS düşerse çözünürlük kendiliğinden ayarlanır

---

## 🎮 Kontroller

### Klavye (PC)

| Tuş | İşlev |
|---|---|
| `W` / `↑` | Gaz |
| `S` / `↓` | Fren / geri vites |
| `A` `D` / `←` `→` | Direksiyon |
| `Boşluk` | El freni |
| `Shift` | NOS |
| `R` | Aracı başlangıca sıfırla |
| `M` | Müziği aç/kapat |
| `G` | Yağmuru aç/kapat |
| `T` | Günün saatini ilerlet |
| `Esc` | Menüye dön |

### Mobil

Ekrandaki tuşlar otomatik olarak görünür: **◀ ▶** direksiyon, **GAZ**, **FREN**, **NOS**, **EL** (el freni) ve **II** (menü). En iyi deneyim için telefonu yatay çevirmeni ve **Tam ekran** düğmesini kullanmanı öneririz.

---

## 🕹️ Nasıl Oynanır?

### Serbest Drift
- Yan kayarak drift yap, drift bitince puanın hesabına eklenir.
- Puanın 1500'ün katlarına ulaştıkça aranma seviyesi (en fazla 5 yıldız) ve polis sayısı artar.
- Altın renkli halkaları toplayarak NOS'unu doldur ve **+250** puan kazan.
- Polisten uzun süre uzak kalırsan **+500** puanla kaçmış olursun.
- Polis seni çok yakından çevirirse **YAKALANDIN** ekranı gelir ve oyun yeniden başlar.
- Arenadaki rampalarla zıplayabilirsin.

### Yarış
- Geri sayımdan sonra 3 tur at, rakipleri geç.
- Pistten çıkarsan aracın yavaşlar.
- Bitişte sıran ve süren gösterilir. 1. olursan en iyi süren kaydedilir.

---

## 🚀 Çalıştırma

### Yerel olarak
1. Bu repoyu klonla veya indir:
   ```bash
   git clone https://github.com/KULLANICI_ADIN/Street-Unbound.git
   ```
2. `index.html` dosyasını tarayıcıda aç.

> Not: Three.js ve yazı tipi CDN üzerinden yüklendiği için internet bağlantısı gerekir.

### GitHub Pages ile yayınlama
1. Oyun dosyasının adının `index.html` olduğundan emin ol.
2. Repo → **Settings** → **Pages** bölümüne git.
3. **Source** olarak `main` dalını ve `/ (root)` klasörünü seç, kaydet.
4. Birkaç dakika sonra oyun `https://KULLANICI_ADIN.github.io/Street-Unbound/` adresinde yayında olur.

---

## 🛠️ Kullanılan Teknolojiler

- [Three.js](https://threejs.org/) (r128), 3D grafik
- Web Audio API, prosedürel ses ve müzik
- HTML5 Canvas, radar ve dokular
- Vanilla JavaScript ve CSS, harici framework yok
- [Chakra Petch](https://fonts.google.com/specimen/Chakra+Petch) yazı tipi (Google Fonts)

---

## 📁 Proje Yapısı

```
Street-Unbound/
├── index.html   # Oyunun tamamı (HTML + CSS + JS)
└── README.md
```

---

## 💡 Notlar

- En iyi yarış süren tarayıcının `localStorage` alanında saklanır.
- Ses, tarayıcı kuralları gereği ilk dokunuş veya tıklamadan sonra başlar.

---

## 📄 Lisans

Lisans eklemek istersen repo oluştururken **Add license** bölümünden (ör. MIT) seçebilirsin.

---

İyi sürüşler! 🏎️💨

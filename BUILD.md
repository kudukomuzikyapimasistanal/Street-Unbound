# 📦 Uygulama Olarak Derleme (exe · apk · ipa)

Oyun bir web oyunudur. Aşağıdaki yöntemlerle her platformda kullanılabilir.

## En kolay yol: Tarayıcıdan "yükle" (PWA)

GitHub Pages ile yayınladıktan sonra (Settings → Pages):

| Cihaz | Yapılacak |
|---|---|
| **Android (Chrome)** | Açılış ekranındaki **Uygulamayı yükle** düğmesi veya menü ▸ *Ana ekrana ekle* |
| **iPhone / iPad (Safari)** | **Paylaş** ▸ **Ana Ekrana Ekle** |
| **Windows / Mac (Chrome, Edge)** | Adres çubuğundaki **Yükle** simgesi |

Çevrimdışı da çalışır, tam ekran açılır, ikonu telefonda görünür.

## exe, apk, ipa dosyaları

Bu dosyaları kendi bilgisayarında kurulum yapmadan **GitHub Actions** üretir:

1. Bu klasördeki her şeyi (`.github` klasörü dahil) GitHub reposuna yükle.
2. Repo → **Actions** → **Uygulamaları derle** → **Run workflow**.
3. 5–15 dakika sonra bitince sayfanın altındaki **Artifacts** bölümünden indir:
   - `StreetUnbound-Windows-exe` → taşınabilir `.exe` (kurulum gerekmez)
   - `StreetUnbound-Android-apk` → `.apk`
   - `StreetUnbound-iOS-ipa-imzasiz` → imzasız `.ipa`

### Bilmen gerekenler

- **APK:** "Debug" sürümüdür. Telefonda *bilinmeyen kaynaklardan yüklemeye* izin vererek kurulur. **Google Play'e yüklemek** için imzalı `.aab` ve Play Console hesabı (tek seferlik 25 $) gerekir.
- **IPA:** iPhone'lar imzasız `.ipa` kurmaz. Seçenekler:
  - Ücretsiz: **AltStore** veya **Sideloadly** ile kendi Apple ID'nle imzalayıp kur (7 günde bir yenilemek gerekir).
  - Resmî: Apple Developer hesabı (yıllık 99 $) ile imzalayıp TestFlight / App Store'a yükle.
- **EXE:** İmzasız olduğu için Windows SmartScreen "bilinmeyen yayıncı" uyarısı verebilir. *Yine de çalıştır* de.
- Derleme dosyaları (workflow) GitHub'da ilk çalıştırmada küçük düzeltme isteyebilir. Hata olursa Actions günlüğünü bana yapıştır.

## Yerelde derlemek istersen

**Windows exe:** `desktop/app` klasörüne `index.html`, `manifest.json`, `icons` ve `three.min.js` kopyala, sonra `cd desktop && npm install && npm run build:win`.

**Android / iOS:** `mobile/www` klasörüne aynı dosyaları kopyala, `cd mobile && npm install && npx cap add android` (veya `ios`) ardından `npx cap open android` (Android Studio) ya da `npx cap open ios` (Xcode, sadece Mac).

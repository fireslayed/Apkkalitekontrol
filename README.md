# Kalite Checker - Android APK

## APK Olusturma (GitHub Actions ile)

### 1. GitHub'a Yukle
- GitHub'da yeni repo olustur: `kalite-checker-android`
- `android-app/` klasorunun ICINDEKI tum dosyalari yukle (android-app/ klasorunu degil, icindeki dosyalari)
- Yani repo kok dizininde: `app/`, `build.gradle`, `settings.gradle`, `gradle/` olmali

### 2. GitHub Actions Ayarla
Repo icinde `.github/workflows/build.yml` dosyasi olustur:

```yaml
name: Build APK

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v3

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Build Debug APK
        run: ./gradlew assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: kalite-checker-debug
          path: app/build/outputs/apk/debug/app-debug.apk
```

### 3. Gradlew Dosyasi
GitHub'a yuklemeden once, repo kok dizininde Terminal'den:
```bash
gradle wrapper --gradle-version 8.0
```
Bu komut `gradlew`, `gradlew.bat` ve `gradle/wrapper/` dosyalarini olusturur.

Alternatif: Android Studio'da projeyi acip "Build > Generate Signed APK" kullanabilirsiniz.

### 4. APK Indirme
- GitHub repo > Actions > Build APK > son calistirma > Artifacts > `kalite-checker-debug` indir
- APK dosyasini tablete yukle ve kur

## Proje Yapisi
```
app/
  src/main/
    java/com/kalite/checker/
      MainActivity.java      - WebView + kamera + dosya yukleme
      SettingsActivity.java   - Sunucu URL ayari
    res/
      layout/                 - UI tasarimlari
      drawable/               - Ikon ve buton tasarimlari
      values/                 - Renkler, temalar, stringler
      mipmap-*/               - Uygulama ikonu (tum boyutlar)
      xml/                    - FileProvider ayarlari
    AndroidManifest.xml       - Izinler ve ayarlar
build.gradle                  - Gradle yapilandirma
```

## Ozellikler
- Tam ekran WebView (localhost:8080'e baglanir)
- Kamera destegi (foto cekip yukleme)
- Dosya secme (galeriden resim secme)
- Asagi cekerek yenileme (swipe refresh)
- Baglanti hatasi ekrani (otomatik)
- Sunucu URL ayari (sag ust kose ayarlar butonu)
- Geri tusu: onceki sayfaya gider, son sayfadaysa cikis sorar
- Cookie/session destegi
- Ekran acik kalir (otokapanamaz)

## Web Sisteminde Degisiklik Yapinca
Sistem Termux'ta localhost:8080'de calisiyor. Web kodlarini (PHP) guncelleyince:
1. Termux'ta ZIP indir ve guncelleyin (wget ile)
2. PHP sunucusunu yeniden baslat
3. APK'yi yeniden kurmaya GEREK YOK - WebView her zaman en guncel sayfayi gosterir

APK'yi sadece su durumlarda yeniden build etmeniz gerekir:
- Uygulama ikonunu degistirmek istiyorsaniz
- Yeni Android izinleri eklemeniz gerekiyorsa
- Ayarlar ekraninda degisiklik yapmaniz gerekiyorsa

## Ikon Degistirme
`app/src/main/res/drawable/` icindeki dosyalari degistirin:
- `ic_launcher_foreground.xml` - On plan ikonu (beyaz checklist)
- `ic_launcher_background.xml` - Arka plan rengi (mavi)

PNG ikon kullanmak icin:
1. Her boyut icin PNG olusturun:
   - mipmap-mdpi: 48x48px
   - mipmap-hdpi: 72x72px
   - mipmap-xhdpi: 96x96px
   - mipmap-xxhdpi: 144x144px
   - mipmap-xxxhdpi: 192x192px
2. PNG dosyalarini ilgili mipmap klasorune `ic_launcher.png` olarak koyun
3. mipmap XML dosyalarini silin

Online ikon olusturucu: https://icon.kitchen veya https://romannurik.github.io/AndroidAssetStudio/

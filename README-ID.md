# Sanad App — Android WebView (tanpa Median)

Project Android Studio untuk membuka `https://bersanad.tahfizh.com/login` dalam aplikasi WebView mandiri. Logo yang diberikan pengguna sudah dipasang sebagai ikon launcher.

- Nama aplikasi: Sanad App
- Application ID: `com.tahfizh.bersanad`
- Versi: 1.0.0 (versionCode 1)
- Minimum Android: Android 6.0 (API 23)
- Tidak menggunakan SDK, bridge, atau layanan Median.

## Cara menghasilkan APK
1. Instal Android Studio versi stabil di komputer.
2. Ekstrak ZIP ini.
3. Android Studio > **Open** > pilih folder `sanad-webview-android`.
4. Tunggu Gradle Sync dan izinkan Android Studio memasang Android SDK Platform 35 jika diminta.
5. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. APK debug muncul di `app/build/outputs/apk/debug/app-debug.apk`.

Untuk APK rilis: **Build > Generate Signed Bundle / APK > APK**, lalu buat keystore. Simpan keystore dan password secara aman. APK yang ditandatangani dengan kunci berbeda tidak dapat dipasang sebagai pembaruan atas APK sebelumnya dengan package ID yang sama.

## Fitur dalam project
- JavaScript dan DOM storage untuk aplikasi Laravel.
- Cookie/session WebView.
- Pemilih berkas untuk upload.
- Download melalui Android Download Manager.
- Tombol Back Android.
- Tautan eksternal dibuka di aplikasi lain; subdomain `tahfizh.com` tetap di WebView.

## Catatan pengujian
Ini adalah project sumber, bukan APK hasil kompilasi. APK belum dibangun atau diuji pada perangkat dalam lingkungan ini karena Android SDK/Gradle tidak tersedia. Uji login, CSRF/session, upload, download, tautan eksternal, dan orientasi di perangkat nyata sebelum distribusi.

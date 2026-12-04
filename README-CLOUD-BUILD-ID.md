# Sanad App Android — build APK melalui cloud

Project ini dapat dibangun tanpa memasang Android Studio atau Android SDK di komputer Windows 32-bit.
Build dilakukan di GitHub Actions (komputer cloud GitHub).

## Cara mendapatkan APK

1. Buat akun GitHub gratis di https://github.com/ jika belum punya.
2. Buat repository baru, misalnya `sanad-app-android`.
   - Pilih Private jika ingin source code tidak publik.
3. Ekstrak ZIP ini di perangkat Anda.
4. Upload **isi folder `sanad-webview-android`** ke repository GitHub (bukan folder luarnya).
   Pastikan file `.github/workflows/build-apk.yml` ikut ter-upload.
   Jika upload lewat web GitHub, aktifkan tampilan hidden files atau upload folder `.github` secara terpisah.
5. Buka tab **Actions** di repository.
6. Pilih workflow **Build Sanad App APK** lalu klik **Run workflow**.
   Jika workflow sudah berjalan otomatis setelah commit, tunggu saja.
7. Tunggu sampai proses berstatus hijau (Success).
8. Buka hasil run, cari bagian **Artifacts**, lalu unduh `Sanad-App-debug-APK`.
9. Ekstrak ZIP artifact. Di dalamnya ada `app-debug.apk`.
10. Kirim `app-debug.apk` ke HP Android dan instal. Jika diminta, izinkan instalasi dari sumber ini.

## Catatan penting

- APK yang dihasilkan adalah **debug APK untuk pengujian**, bukan release APK final untuk Google Play.
- Debug APK dapat diinstal langsung untuk uji coba. Jangan hapus keystore/identitas signing bila nanti membuat release.
- Build cloud memerlukan akun GitHub dan koneksi internet. GitHub Actions menyediakan kuota gratis terbatas untuk repository private; repository public umumnya mendapat runner standar gratis sesuai kebijakan GitHub.
- Jangan unggah password hosting, file `.env`, kredensial, atau data pengguna ke repository.
- Jika tombol Actions tidak muncul, buka Settings > Actions > General dan izinkan Actions.
- Jika workflow gagal, kirim screenshot atau salin pesan error dari bagian log merah; jangan menebak-nebak perbaikannya.

## Konfigurasi aplikasi

- Nama: Sanad App
- Package: `com.tahfizh.bersanad`
- URL: `https://bersanad.tahfizh.com/login`
- Minimum Android: 6.0 (API 23)

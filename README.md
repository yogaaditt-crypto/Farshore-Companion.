# Farshore Companion — Android starter

Paket starter Android sederhana untuk mencatat harga market dan menghitung estimasi laba.
Ini **belum APK siap instal**. APK debug dibuat melalui GitHub Actions.

## Cara membuat APK
1. Ekstrak ZIP ini.
2. Buat repository baru di GitHub.
3. Upload seluruh isi folder hasil ekstrak ke repository (pastikan folder `.github` ikut terunggah).
4. Buka tab **Actions** lalu pilih workflow **Build Farshore Companion APK**.
5. Tekan **Run workflow** dan tunggu sampai selesai.
6. Jika berhasil, buka hasil run dan unduh artifact `Farshore-Companion-debug-apk`.
7. Ekstrak artifact, lalu pasang `app-debug.apk` di Android.

Aplikasi ini masih prototipe: pencatatan harga manual dan kalkulator sederhana. Belum membaca market game secara otomatis, belum OCR, dan bukan bot yang mengendalikan game.

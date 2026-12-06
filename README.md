# FaFaFa Jackpot Analyzer Android — v1.0

Aplikasi pendamping lokal untuk Android. Fitur:
- Memilih screenshot HGI dari galeri / file picker.
- OCR teks pada screenshot menggunakan Google ML Kit on-device.
- Menampilkan hasil OCR agar pengguna dapat memeriksa angka yang terbaca.
- Pencatatan manual taruhan, kemenangan, dan jumlah Scatter yang terlihat.
- Statistik sesi dan saldo simulasi dimulai dari 1.000.000.000 chip.

## Batasan penting
Aplikasi ini bukan cheat dan tidak berkomunikasi dengan server HGI. OCR teks tidak mengenali secara andal simbol grafis slot. Jumlah Scatter perlu dikonfirmasi dan dimasukkan manual. Hasil masa lalu tidak memprediksi RNG atau menjamin jackpot. Saldo aplikasi hanya simulasi dan tidak mengubah saldo HGI.

## Build APK di Android Studio
1. Instal Android Studio pada PC/laptop.
2. Buka folder project ini melalui **Open**.
3. Pastikan Android SDK Platform 35 terpasang.
4. Tunggu Gradle Sync selesai dan izinkan unduhan dependency ML Kit.
5. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. APK debug akan berada di `app/build/outputs/apk/debug/app-debug.apk`.

## Persyaratan
- Android Studio dengan JDK 17.
- Android SDK 35.
- Koneksi internet saat Gradle pertama kali mengunduh dependency.
- minSdk 23 (Android 6.0).

## Privasi
Gambar dipilih oleh pengguna melalui system file picker dan diproses pada perangkat dengan ML Kit. Project ini tidak mengunggah screenshot ke server.

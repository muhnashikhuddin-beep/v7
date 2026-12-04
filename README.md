# Kalender Falak v27 (Perbaikan Stabilitas, Performa, Alarm MP3 & Tab Ijtima')

Proyek Android siap build otomatis melalui **GitHub Actions** (tanpa perlu install Android Studio).

## Perbaikan Utama (v27)
- **Hilangkan Lag & Macet Menu:** Cabut sinkronisasi widget dari detak 1 detik, hentikan pembersihan cache hisab berulang, hilangkan inisialisasi ganda saat startup, dan nonaktifkan konflik `history.go()` di WebView Android.
- **Perbaiki Crash & Freeze Alarm/MP3:** Pemutaran audio MP3 menggunakan `prepareAsync()` di *background thread* (anti macet), `MainActivity.onPause()` tidak membebani UI saat membuka *file picker*, `FalakWidgetProvider` dibungkus `try-catch` penuh dengan batas ukuran bitmap aman, serta pembersihan `WebView` dan `JobService` diperbaiki.
- **Perbaiki Menu Slide Ijtima':** Mengganti geseran samping yang sering bentrok dengan gestur *back* Android menjadi **2 tombol tab (`Sore ke-29` | `Sore ke-30`)** pada metode Hisab Qath'i maupun Jean Meeus, dengan rincian kitab tetap mengarah ke hari masing-masing.
- **Perbaiki Gesture Panel Atas:** Menambahkan penanganan `touchcancel` dan mengabaikan sentuhan pada dropdown/tombol agar panel tidak menutup sendiri.

## Cara Build APK di GitHub
1. Unggah seluruh isi folder proyek ini ke repositori GitHub Anda.
2. Buka tab **Actions** pada repositori GitHub Anda.
3. Pilih workflow **Build Kalender Falak APK** lalu tunggu selesai (hijau).
4. Unduh file **`Kalender-Falak-APK`** (`Kalender-Falak-v27.apk`) pada bagian **Artifacts**.

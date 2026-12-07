KASBOT SIMPLE - PROYEK ANDROID

Isi:
- app/src/main/assets/index.html : aplikasi KasBot dari file HTML yang dikirim.
- WebView Android dengan JavaScript dan DOM Storage aktif agar localStorage menyimpan transaksi/chat di perangkat.
- Export PDF diarahkan ke dialog simpan Android.
- Nama aplikasi: KasBot Simple
- Application ID: com.kasbot.simple
- Minimum Android: 8.0 (API 26)

CARA MEMBUAT APK:
1. Instal Android Studio versi stabil.
2. Ekstrak ZIP ini.
3. Android Studio > Open > pilih folder KasBotAndroid.
4. Tunggu Gradle Sync. Pastikan internet aktif agar Android Gradle Plugin dan SDK dapat diunduh.
5. Jika diminta, instal Android SDK Platform 35 dan Build Tools yang direkomendasikan.
6. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
7. APK debug akan berada di app/build/outputs/apk/debug/app-debug.apk.

CATATAN:
- Proyek ini disiapkan sebagai Android WebView; belum dikompilasi menjadi APK di lingkungan pembuat.
- HTML masih memakai CDN untuk Tailwind CSS, Google Fonts, Lucide, dan jsPDF. Karena itu, koneksi internet diperlukan untuk memuat tampilan/library tersebut dan membuat PDF.
- Data transaksi dan chat disimpan memakai localStorage WebView pada perangkat. Menghapus data aplikasi dapat menghapus catatan lokal.
- Untuk rilis publik, lakukan pengujian di beberapa perangkat dan siapkan penandatanganan APK/AAB.

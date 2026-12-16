# ♚ EvalChess (v1000 beta)

Aplikasi Android native (Java) buat analisis game catur pakai Stockfish —
dibuild manual lewat Termux (`aapt` + `javac` + `d8`, tanpa Gradle/Android Studio).

## Fitur

- **Import game** lewat file PGN atau paste langsung dari clipboard
- **Analisis per-langkah** dengan evaluation bar & grafik eval sepanjang game
- **Klasifikasi langkah** ala chess.com (Best, Good, Inaccuracy, Mistake, Blunder,
  Brilliant, Great, Miss, Excellent, Book) beserta skor akurasi tiap pemain
- **Stockfish 18 Lite** (WebAssembly, jalan lokal lewat WebView tersembunyi,
  tanpa koneksi internet) — atau pasang engine binary kamu sendiri lewat menu
  Kelola Engine
- **Papan interaktif**: mode bebas (free mode) buat coba variasi, flip board,
  navigasi langkah (awal/mundur/maju/akhir)
- **Multi-bahasa** (Indonesia & English) lewat `I18n.java`
- Riwayat game tersimpan (menang/kalah/remi) di **GamesActivity**

## Struktur project

```
.
├── src/com/EvalChess/     # Source Java (Activity, engine wrapper, logika papan)
├── res/                   # Layout, drawable, string resources
├── assets/                # Aset tambahan
├── AndroidManifest.xml
├── debug.keystore         # Keystore debug default (password: android)
├── build.sh               # Build APK manual via aapt/javac/d8 (Termux)
├── tools/cr_i18n.py       # Util bantu kelola string terjemahan
└── install_cr_translator.sh
```

## Build (Termux)

Butuh `aapt`, `javac`, `d8`, `apksigner`, `zip` terpasang, plus `android.jar`
(default dicari di `/data/data/com.termux/files/usr/share/java/android.jar`,
bisa di-override lewat env var `ANDROID_JAR`).

```bash
./build.sh
```

Output: `Evalchees-v1000-beta.apk` di root project.

### Build dengan proteksi (opsional)

Ada `cr-sec.sh` (terpisah, tidak di-commit ke repo ini) buat obfuscate nama
class, enkripsi file sensitif, bersihin log, dan compile APK sekaligus —
pakai kalau mau build rilis yang lebih "dikeraskan".

## Status

Beta — `v1000 beta`. Engine Lite (depth default 20) masih bisa salah baca
kombinasi taktis kompleks dibanding analisis cloud yang lebih dalam (mis.
chess.com); lihat catatan di `MainActivity.java` soal threshold klasifikasi.

## Lisensi

Belum ditentukan.

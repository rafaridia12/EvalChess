# ♚ EvalChess `v1000 beta` 🧪 BETA

Aplikasi Android buat analisis game catur pakai Stockfish. Repo ini cuma
berisi **file APK siap-install**, bukan source code.

> ⚠️ **Status: BETA.** Ini belum rilis stabil — masih ada kemungkinan bug,
> dan fitur/tampilan bisa berubah di versi berikutnya.

## Fitur

- **Import game** lewat file PGN atau paste langsung dari clipboard
- **Analisis per-langkah** dengan evaluation bar & grafik eval sepanjang game
- **Klasifikasi langkah** ala chess.com (Best, Good, Inaccuracy, Mistake, Blunder,
  Brilliant, Great, Miss, Excellent, Book) beserta skor akurasi tiap pemain
- **Stockfish 18 Lite** (jalan lokal di HP, tanpa koneksi internet) — atau
  pasang engine binary kamu sendiri lewat menu Kelola Engine
- **Papan interaktif**: mode bebas buat coba variasi, flip board, navigasi
  langkah (awal/mundur/maju/akhir)
- **Multi-bahasa**: Indonesia & English
- Riwayat game tersimpan (menang/kalah/remi)

## Instalasi

1. Download file `.apk` di halaman [Releases](../../releases) (atau file di
   repo ini kalau belum ada Releases).
2. Di HP Android, buka file APK-nya lewat File Manager.
3. Kalau muncul peringatan "Install blocked"/"Unknown sources", izinkan
   install dari sumber ini (**Settings → Security/Apps → Install unknown apps**).
4. Ketuk **Install**, tunggu sampai selesai, lalu buka aplikasinya.

> Aplikasi ini nggak didistribusikan lewat Google Play, jadi Android bakal
> nampilin peringatan standar buat APK di luar Play Store — itu wajar.

## Requirement

- Android 7.0 (API 24) ke atas

## Status

🧪 **Beta** — `v1000 beta`. Engine Lite bawaan masih bisa salah baca
kombinasi taktis yang kompleks dibanding analisis cloud yang lebih dalam
(mis. chess.com). Laporkan bug lewat tab **Issues** kalau nemu masalah.

## Lisensi

Belum ditentukan.

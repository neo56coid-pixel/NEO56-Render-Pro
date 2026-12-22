# NEO56 - Render Pro

![Unduhan](https://img.shields.io/github/downloads/neo56coid-pixel/NEO56-Render-Pro/total)

Aplikasi Android untuk membuat **video musik panjang** (mix lagu 30–60
menit) dengan teknik **stream copy**: yang benar-benar di-encode hanya
cache visual 30 detik, sisanya disalin paket datanya. Hasilnya render
jauh lebih cepat daripada render biasa — di pengukuran kami, pekerjaan
yang biasanya ±122 menit selesai dalam ±10 menit.

**Versi terbaru: v1.4.5** —
[unduh APK langsung](https://github.com/neo56coid-pixel/NEO56-Render-Pro/releases/download/v1.4.5/NEO56-Render-Pro.apk)

![Mockup NEO56 - Render Pro](mockup-v13.png)

## Fitur

- **Wizard 4 langkah** Media → Efek → Audio → Render, menu di bawah
  (Beranda · Buat · Proyek · Tema)
- **Batch render** — antrean proyek dirender berurutan di latar
  belakang, satu gagal lanjut berikutnya, cache visual yang sama
  dipakai ulang antar proyek
- **Preset channel** — simpan kombinasi latar, spektrum, tema,
  kualitas, dan teks intro; pakai sekali ketuk, batch bisa campur
  preset
- **Paket upload YouTube** — timestamp otomatis dari daftar lagu dan
  loop-nya, judul dan tag usulan, salin deskripsi lengkap sekali ketuk
- **Teks intro** — judul dan tagline muncul di awal video (judul dulu,
  tagline mengikuti), 5 pilihan animasi, 5 gaya font (Futuristik
  Lebar, Script Elegan, Serif Klasik, Brush Santai, Futuristik +
  Spektrum), efek neon glow, durasi 3/5/8 detik
- **Mode Turbo** — preset render tercepat (720p 25fps, normalisasi
  mati, AAC 128k, fade mati) dan **cache audio per lagu**, lagu yang
  sama tidak di-encode ulang
- **Latar gambar atau video** — video di-loop/dipotong jadi cache
  visual 30 detik, transisi Mix 1 detik di sambungan dan restart
  latar video agar halus tanpa lompatan
- **Spektrum elegan** Bar Classic, Wave Line, Circle Spectrum,
  Dual Wave, Minimal Bars, Particle Wave (+ Tidak Ada), animasi
  smooth, grid pratinjau animasi langsung
- **Overlay suasana** Salju, Hujan, Cahaya, Bintik, Asap dan
  **Filter Warna** latar (Normal, Hangat, Dingin, Senja, Mono)
- **Loop audio pakai isian angka** — ketik langsung berapa kali loop
  per lagu dan loop semua audio (1–99), total durasi terhitung live
- **Samakan volume** antar lagu dan **fade** di sambungan lagu
- **Kualitas output** 720p/1080p, 25/30 FPS, audio AAC 128/192/320 kbps
- **6 tema aplikasi penuh**, tidak hanya gelap: Ungu Gelap, Terang,
  Biru Malam, Hijau Hutan, Emas Klasik, Merah Muda Terang
- **Render di latar belakang** dengan notifikasi progres — aplikasi
  boleh ditutup, layar boleh mati
- Proyek Saya, Cache Visual, laporan render yang bisa disalin
- Ukuran APK kecil (±242 KB), tanpa FFmpeg, Android 9+

Catatan jujur: overlay spektrum adalah animasi loop dekoratif 30 detik,
bukan spektrum yang mengikuti lagu — itu konsekuensi teknik stream
copy yang membuatnya cepat.

## Cara install

1. Unduh `NEO56-Render-Pro.apk` dari halaman **Releases** repo ini.
2. Buka file-nya di HP Android (9 ke atas), izinkan install dari
   sumber ini bila diminta.
3. Buka aplikasi, ketuk **Buat**, ikuti wizard-nya: pilih latar,
   tambah lagu, atur efek, atur audio, render.

Update berikutnya cukup install APK baru menimpa yang lama — preset,
antrean, dan hasil render lama tidak hilang.

## Tentang repo ini

Repo ini hanya berisi README, gambar mockup, dan APK di Releases.
Kode sumber tidak dibagikan.

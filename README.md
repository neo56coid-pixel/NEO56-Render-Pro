# NEO56 - Render Pro

![Unduhan](https://img.shields.io/github/downloads/neo56coid-pixel/NEO56-Render-Pro/total)

Aplikasi Android untuk membuat **video musik panjang** (mix lagu 30–60
menit) dengan teknik **stream copy**: yang benar-benar di-encode hanya
cache visual 30 detik, sisanya disalin paket datanya. Hasilnya render
jauh lebih cepat daripada render biasa — di pengukuran kami, pekerjaan
yang biasanya ±122 menit selesai dalam ±10 menit.

**Versi terbaru: v1.5** —
[unduh APK langsung](https://github.com/neo56coid-pixel/NEO56-Render-Pro/releases/download/v1.5/NEO56-Render-Pro.apk)

![Mockup NEO56 - Render Pro](mockup-v13.png)

## Fitur

- **Wizard 4 langkah** Media → Efek → Audio → Render, menu di bawah
  (Beranda · Buat · Proyek · Tema)
- **Latar banyak gambar/video** — tambah banyak sekaligus, atur
  urutan, durasi tampil per latar (10/15/30 detik atau Ikut lagu),
  transisi Mix antar latar, urutan berurutan/acak; cache visual per
  satu putaran latar lalu di-loop stream copy
- **Mode Shorts 9:16** 720×1280 untuk Shorts/TikTok/Reels, di
  samping format YouTube 16:9
- **Logo channel / watermark** — 4 pilihan sudut, ukuran dan
  transparansi diatur, tampil sepanjang video termasuk intro
- **Potong lagu + fade total** — potong awal/akhir lagu 0–10 detik,
  fade in/out awal dan akhir video
- **6 template siap pakai** — Jazz Malam, Deep House, Campursari,
  Lo-fi Santai, FM Radio 80s, Tropical House, sekali ketuk pakai
- **Cek update dalam aplikasi**, **bahasa Indonesia/English**, dan
  **nama file hasil + folder tujuan** bisa diatur sendiri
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
- **Transisi Mix 1 detik** di sambungan intro, batas loop, dan
  restart latar video agar halus tanpa lompatan dan tanpa beku
- **Spektrum elegan** Bar Classic, Wave Line, Circle Spectrum,
  Dual Wave, Minimal Bars, Particle Wave (+ Tidak Ada), animasi
  smooth, posisi melayang di atas tepi bawah agar tidak tertutup
  progress bar YouTube dan UI Shorts, grid pratinjau animasi
  langsung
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
- Ukuran APK kecil (±258 KB), tanpa FFmpeg, Android 9+

Catatan jujur: overlay spektrum adalah animasi loop dekoratif,
bukan spektrum yang mengikuti lagu — itu konsekuensi teknik stream
copy yang membuatnya cepat. Durasi tampil latar "Ikut lagu"
mengikuti rata-rata durasi lagu dibatasi 10–30 detik, jadi
pergantian latar mendekati irama lagu, bukan persis di batas lagu.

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

# CLAUDE.md

## Proyek
Website statis "Mengenal Islam" (artikel, ebook, video kajian manhaj salaf) + bot WhatsApp yang menyimpan materi otomatis.
Pemilik berkomunikasi dalam Bahasa Indonesia dan bukan programmer: jelaskan dengan bahasa sederhana, tunjukkan pratinjau sebelum menyimpan ke GitHub.

## Struktur
- `index.html` — seluruh website (HTML/CSS/JS dalam satu file, tanpa build). Membaca `data/konten.json` via fetch.
- `data/konten.json` — daftar materi. Field: `id`, `jenis` (artikel|poster|video|murottal|ebook), `judul`, `oleh`, `tema`, `tanggal` (YYYY-MM-DD),
  `ringkasan`, lalu `isi`/`sumber` (artikel), `file` (ebook, path `ebook/…pdf` atau URL), `youtube` atau `berkas`+`sampul` (video/murottal, file di `video/`).
  Opsional: `gambar` (poster, file di `poster/`; artikel yang punya `gambar` juga tampil di tab Poster) dan `rujukan` (kitab sumber).
  `kalender: true` WAJIB ditambahkan (setelah `gambar`) pada setiap poster atau artikel yang gambarnya memuat kalender:
  kotak tanggal Masehi/Hijriah (mis. "Rabu, 30 Desember 2026 | 21 Rajab 1448 H"), ikon kalender, atau kalender bulanan.
  Lihat gambarnya setiap kali memasang poster kiriman pemilik; tanpa diminta, yang ada kalendernya masuk tab "Poster Kalender" (bukan tab Poster).
  `isi` mengenal `## judul`, `> kutipan`, dan `==stabilo==`; paragraf Arab otomatis kanan ke kiri.
  File ini juga ditulis oleh bot lewat GitHub API — jaga formatnya (array JSON, indentasi 2 spasi).
- `bot/worker.js` — Cloudflare Worker satu file tanpa dependensi (ditempel manual di dashboard Cloudflare, jadi jangan tambah import/npm).
- `bot/PANDUAN.md` — panduan penyiapan untuk pemilik; perbarui bila perilaku bot berubah.
- `logo/` — logo huruf M berkubah: `logo.svg` (latar terang), `logo-putih.svg` (latar gelap, dipakai di kepala situs), `ikon.svg`/`ikon-180.png` (tab browser dan HP).
- Statistik: GoatCounter (`KODE_STATISTIK` di `index.html`), tanpa cookie. Tombol baru yang perlu dihitung diberi `data-catat` + `data-id`. Tautan bagikan memakai `?dari=wa`.
- `kebijakan-privasi.html` — dibutuhkan Meta untuk app WhatsApp.

## Perintah
- Tes bot: `node bot/test.mjs` (WhatsApp & GitHub disimulasikan, tanpa jaringan).
- Pratinjau website: `python3 -m http.server` lalu buka http://localhost:8000 (fetch tidak jalan dari file://).

## Gaya
- Tampilan: hitam (`--utama`), emas, dan krem; tulisan Latin Poppins, tulisan Arab Amiri. Pemilik tidak mau header hijau.
- Teks antarmuka, pesan bot, dan nama variabel/fungsi dalam Bahasa Indonesia.
- Jangan mengarang isi materi agama (artikel, hadits, fatwa); pakai entri contoh yang jelas ditandai.
- Hosting: GitHub Pages dari branch `main`, root.

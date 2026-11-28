# Jholy PDF

Aplikasi gabung & atur halaman PDF (gabung, urutkan drag-and-drop, hapus
halaman, rotasi, ganti ukuran kertas), plus konversi **Word (.docx) ke PDF**
dan **Excel (.xlsx) ke PDF** — semuanya berjalan sepenuhnya di browser.
Tidak ada file yang diunggah ke server mana pun — semua diproses lokal
memakai `pdf.js` dan `pdf-lib` (gabung PDF), serta `mammoth.js` dan
`SheetJS` (konversi Word/Excel).

Fitur cetak-ke-PDF untuk tab Word/Excel hanya aktif saat file ini dibuka
langsung di browser (bukan saat dilihat di dalam tampilan claude.ai) —
jalankan sebagai file lokal atau lewat GitHub Pages di bawah.

## Pakai langsung (tanpa GitHub)

Klik dua kali `index.html`, akan terbuka di browser default Anda
(Chrome/Edge/Firefox). Butuh koneksi internet sekali untuk memuat dua
pustaka JavaScript dari CDN (pdf.js dan pdf-lib, total sekitar 1-2 MB);
setelah halaman terbuka, semua proses penggabungan berjalan lokal.

## Menaruh di GitHub + GitHub Pages (biar ada link online)

1. Buat repository baru di GitHub, misalnya `jholy-pdf`.
2. Unggah file `index.html` ini ke repository (lewat web GitHub: "Add file"
   > "Upload files", atau lewat `git push` kalau sudah biasa pakai Git).
3. Buka **Settings > Pages** di repository tersebut.
4. Pada **Source**, pilih branch `main` dan folder `/ (root)`, lalu **Save**.
5. Tunggu 1-2 menit, GitHub akan memberi link seperti:
   `https://<username-anda>.github.io/jholy-pdf/`
6. Buka link itu di browser mana saja — aplikasi jalan online, gratis,
   tanpa server tambahan.

## Struktur

Hanya satu file: `index.html`. Semua HTML, CSS dan JavaScript ada di
dalamnya; dua pustaka eksternal (`pdf.js` dan `pdf-lib`) dimuat dari CDN
cdnjs.cloudflare.com lewat tag `<script>` biasa.

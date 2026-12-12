# Zupazupazuu – Pearl Jewelery

Website toko perhiasan mutiara (satu halaman, tanpa framework). / Single-page pearl jewelry website, no build step.

## Fitur / Features
- Slide pertama satu layar penuh, mutiara berganti warna (putih, pink, hitam, emas, ungu)
- Latar video pantai Lombok (loop, tanpa suara)
- Dua bahasa: Indonesia & English (tombol ID / EN)
- Halaman Collection ("Coming soon") dan "Know your pearls"
- Tas belanja dengan harga USD + Rupiah (kurs di `RATE`)

## Struktur / Structure
```
index.html
assets/
  sea.mp4          video latar
  sea-poster.jpg   gambar cadangan video
  z-logo.png       logo Z
```

## Cara publikasi (GitHub Pages)
1. Buat repository baru di GitHub, mis. `zupazupazuu`.
2. Upload semua file ini (`index.html` dan folder `assets`).
3. Buka **Settings > Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu Save.
4. Situs aktif di `https://USERNAME.github.io/zupazupazuu/`.

## Mengubah isi / Editing
- Teks dua bahasa: objek `T` di dalam `<script>` pada `index.html`
- Produk dan harga (USD): array `items`; kurs Rupiah: `RATE`
- Untuk menampilkan produk lagi, ubah judul "Coming soon" (`coll`) dan hapus atribut `hidden` pada `<div id="cases">`

## Catatan lisensi
Video latar berasal dari stok footage (Uppbeat). Pastikan lisensinya mengizinkan pemakaian di website toko sebelum dipublikasikan.

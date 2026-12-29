# Zupazupazuu – Pearl Jewelery

Website toko perhiasan mutiara (satu halaman, tanpa framework). / Single-page pearl jewelry website, no build step.

## Fitur / Features
- Slide pertama satu layar penuh, mutiara berganti warna (putih, pink, hitam, emas, ungu)
- Latar video pantai Lombok (loop, tanpa suara)
- Dua bahasa: Indonesia & English (tombol ID / EN)
- Halaman Koleksi: daftar kode dari backend, foto opsional; "Segera hadir" selama belum ada produk
- Tas belanja dan checkout ke WhatsApp admin, harga Rupiah dengan perkiraan USD
- Halaman "Know your pearls"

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

## Menyambungkan ke backend
Isi `API_BASE_URL` di awal `<script>` pada `index.html` dengan URL Railway repo `pearls-backend`, tanpa garis miring di akhir.
Produk, stok, foto, banner, rekening, dan nomor WhatsApp admin diatur dari Toko Panel (`URL-backend/admin`), bukan dari file ini.

## Mengubah isi / Editing
- Teks dua bahasa: objek `T` di dalam `<script>` pada `index.html`

## Catatan lisensi
Video latar berasal dari stok footage (Uppbeat). Pastikan lisensinya mengizinkan pemakaian di website toko sebelum dipublikasikan.

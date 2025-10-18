# Katalog E-Commerce

## 🌐 Live Demo

**[Lihat Demo →](https://rakamin-ecommerce-vue2.netlify.app/)**

Aplikasi sudah di-deploy dan dapat diakses secara online melalui Netlify.

## Deskripsi Proyek

Proyek ini merupakan implementasi dari Final Task VIX Front End Core Initiative. Sebuah aplikasi web katalog e-commerce yang menampilkan produk-produk fashion dengan fitur pemilahan kategori pakaian pria dan wanita.

## Fitur Utama

1. **Navigasi Produk**

   - Tombol Sebelumnya dan Selanjutnya untuk menjelajahi produk
   - Indikator loading saat memuat produk
   - Opsi untuk melewati produk non-pakaian secara otomatis

2. **Tampilan Produk**

   - Desain kartu produk yang responsif
   - Tema berbeda untuk kategori pria dan wanita
   - Tampilan khusus untuk produk non-pakaian
   - Animasi transisi halus antar produk

3. **Informasi Produk**

   - Judul dan deskripsi produk
   - Kategori produk
   - Rating dengan indikator visual
   - Harga dalam format mata uang
   - Gambar produk dengan efek hover

4. **Fitur Responsif**
   - Tata letak adaptif untuk berbagai ukuran layar
   - Optimasi tampilan mobile
   - Loading state dengan animasi skeleton

## Teknologi yang Digunakan

- Vue.js 3 (versi ^3.2.13)
- Vanilla CSS (tanpa framework CSS)
- Fake Store API (https://fakestoreapi.com)

## Struktur Proyek

```
ecommerce/
├── src/
│   ├── components/
│   │   └── ProductCard.vue      # Komponen utama untuk tampilan produk
│   ├── assets/
│   │   └── style/
│   │       └── product-styles.css  # Stylesheet global
│   ├── App.vue                  # Komponen root aplikasi
│   └── main.js                  # Entry point aplikasi
```

## Komponen Utama

### App.vue

- Komponen root yang mengatur layout dasar aplikasi
- Mengelola header dan footer
- Mengatur struktur halaman keseluruhan

### ProductCard.vue

- Menangani logika fetching dan display produk
- Implementasi navigasi produk
- Pengaturan tampilan berdasarkan kategori
- Penanganan state loading dan error

### product-styles.css

- Mendefinisikan variabel warna global
- Mengatur tema untuk kategori berbeda
- Styling responsif

## Fitur Teknis

### State Management

- Penggunaan Vue data properties untuk state lokal
- Caching data produk untuk performa
- Computed properties untuk kalkulasi dinamis

### API Integration

- Fetch data dari Fake Store API
- Penanganan error dan loading state
- Sistem cache untuk optimasi performa

### Styling System

- Penggunaan CSS variables untuk konsistensi tema
- Gradien dan efek visual modern
- Animasi dan transisi halus
- Responsivitas penuh

## Panduan Penggunaan

### Instalasi

```bash
# Install dependencies
npm install

# Jalankan development server
npm run serve

# Build untuk production
npm run build

# Linting
npm run lint
```

### Cara Menggunakan

1. Buka aplikasi di browser (biasanya di http://localhost:8080/)
2. Gunakan tombol navigasi untuk menjelajahi produk:
   - "Produk Selanjutnya" untuk maju (1 → 20)
   - "Sebelumnya" untuk mundur (20 → 1)
3. Centang "Lewati non-pakaian" untuk melewati produk non-fashion
4. Lihat detail produk seperti:
   - Harga dan rating
   - Deskripsi produk
   - Kategori

## Pengembangan

Proyek ini dikembangkan sebagai bagian dari Virtual Internship Experience (VIX) Front End di Core Initiative. Tujuan utamanya adalah membuat katalog e-commerce yang interaktif dan responsif dengan mengimplementasikan best practices dalam pengembangan front-end.

## 🚀 Deployment

Aplikasi ini di-deploy menggunakan Netlify dengan continuous deployment dari repository GitHub.

- **Live URL**: [https://rakamin-ecommerce-vue2.netlify.app/](https://rakamin-ecommerce-vue2.netlify.app/)
- **Platform**: Netlify
- **Auto Deploy**: Setiap push ke branch `main` akan otomatis ter-deploy

## Penulis

- **Fajar Sodik**
  - GitHub: [@fajarsodik-ut](https://github.com/fajarsodik-ut)
  - Program: VIX Front End Core Initiative

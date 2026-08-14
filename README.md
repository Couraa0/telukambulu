# 🌐 Website Resmi Desa Telukambulu (Sistem Informasi Desa Digital)

Website Resmi Desa Telukambulu adalah platform digital (Sistem Informasi Desa) terintegrasi yang dirancang untuk mempermudah pelayanan publik, penyebaran berita/pengumuman resmi desa, promosi potensi desa (wisata & produk unggulan/UMKM), serta menyediakan wadah pengaduan masyarakat secara online dan transparan.

Proyek ini menggunakan arsitektur **decoupled** yang memisahkan **Frontend** (React + Vite + TypeScript) dan **Backend** (Node.js + Express + Supabase).

---

## 📌 Daftar Isi
- [✨ Fitur Utama](#-fitur-utama)
- [🛠️ Arsitektur & Teknologi](#%EF%B8%8F-arsitektur--teknologi)
- [📁 Struktur Proyek](#-struktur-proyek)
- [🚀 Langkah Instalasi & Penggunaan Lokal](#-langkah-instalasi--penggunaan-lokal)
  - [1. Setup Database Supabase](#1-setup-database-supabase)
  - [2. Konfigurasi & Jalankan Backend](#2-konfigurasi--jalankan-backend)
  - [3. Konfigurasi & Jalankan Frontend](#3-konfigurasi--jalankan-frontend)
- [🗄️ Skema Database](#%EF%B8%8F-skema-database)
- [☁️ Panduan Deployment (Vercel)](#%EF%B8%8F-panduan-deployment-vercel)
  - [Deploy Backend](#deploy-backend)
  - [Deploy Frontend](#deploy-frontend)

---

## ✨ Fitur Utama

### 👤 Layanan Publik (Frontend Visitor)
1. **Beranda / Landing Page**: Halaman utama yang menampilkan profil singkat desa, sambutan kepala desa, infografis statistik kependudukan, berita terbaru, peta wilayah, dan tautan layanan cepat.
2. **Profil Desa**: Menyajikan sejarah desa, visi & misi, struktur perangkat desa, dan data demografi interaktif.
3. **Portal Berita & Pengumuman**: Artikel berita desa terupdate dan pengumuman resmi dari instansi desa dengan penghitung jumlah pembaca (*views*).
4. **Potensi Desa (SDA & Wisata)**: Informasi lengkap seputar Sumber Daya Alam (SDA) dan destinasi wisata desa (lengkap dengan fasilitas, harga tiket, jam operasional, dan galeri).
5. **Katalog UMKM (Produk Unggulan)**: Wadah promosi produk-produk buatan warga desa untuk mendukung perekonomian lokal dilengkapi detail kontak penjual.
6. **Sistem Pengaduan Online**: Formulir pengaduan masyarakat mandiri dengan unggahan foto bukti, yang akan menghasilkan nomor tiket unik untuk melacak status penanganan secara *real-time*.
7. **Galeri Dokumentasi**: Album foto kegiatan dan pembangunan desa.

### 🔑 Panel Administrator (Backend & Dashboard)
1. **Otentikasi & Kelola Pengguna**: Login admin dengan sistem enkripsi kata sandi menggunakan `bcryptjs` dan manajemen akun perangkat desa (Super Admin vs Admin).
2. **Kelola Konten Desa**: Manajemen CRUD (Create, Read, Update, Delete) untuk berita, pengumuman, galeri, perangkat desa, wisata, SDA, dan produk UMKM.
3. **Manajemen Pengaduan**: Admin dapat memvalidasi pengaduan, memberikan catatan tanggapan, dan memperbarui status penanganan (Menunggu -> Diproses -> Selesai) yang tercatat dalam log *timeline*.
4. **Keamanan & Rate Limiting**: Dilengkapi dengan pengaman HTTP Header (`helmet`) dan pembatasan frekuensi percobaan login/kirim pengaduan (`express-rate-limit`) untuk menghindari serangan spam/brute force.

---

## 🛠️ Arsitektur & Teknologi

### Frontend
- **Framework Utama**: [React v19](https://react.dev/) dengan [Vite v8](https://vite.dev/) (cepat, responsif, & HMR).
- **Bahasa Pemrograman**: [TypeScript](https://www.typescriptlang.org/) (untuk *type safety*).
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) & [PostCSS](https://postcss.org/) untuk desain modern, adaptif, dan responsif di berbagai perangkat.
- **Routing**: [React Router DOM v7](https://reactrouter.com/) untuk navigasi antar halaman SPA (*Single Page Application*).
- **Ikonografi**: [Lucide React](https://lucide.dev/).

### Backend
- **Framework Web**: [Express.js v5](https://expressjs.com/) (Node.js).
- **Database Client**: [@supabase/supabase-js v2](https://supabase.com/docs/reference/javascript/introduction).
- **Penyimpanan File**: Supabase Storage (Bucket `'images'`) untuk menyimpan gambar unggahan (berita, produk, bukti pengaduan, dll).
- **Autentikasi & Keamanan**:
  - `bcryptjs` untuk enkripsi password.
  - `helmet` untuk proteksi keamanan HTTP Header.
  - `express-rate-limit` untuk pencegahan spam & brute force.
  - `cors` untuk mengontrol perizinan akses API lintas domain.
  - `multer` untuk pengolahan berkas/media yang diunggah.

---

## 📁 Struktur Proyek

```text
telukambulu/
├── backend/                  # Kode sumber Backend (API)
│   ├── data/                 # Berisi seed data & skema SQL
│   │   ├── db.json           # Data awal/seeding dalam format JSON
│   │   └── schema.sql        # Skema tabel & policy untuk database Supabase
│   ├── src/
│   │   ├── utils/
│   │   │   └── supabase.js   # Konfigurasi koneksi ke Supabase Client
│   │   ├── seed.js           # Script otomatis pengisian data awal & upload gambar
│   │   └── server.js         # Entrypoint utama web server Express & endpoints API
│   ├── .env.example          # Template konfigurasi environment backend
│   ├── package.json          # Library dependencies backend
│   └── vercel.json           # Konfigurasi hosting backend di Vercel
│
└── frontend/                 # Kode sumber Frontend (React SPA)
    ├── src/
    │   ├── assets/           # Media & gambar statis
    │   ├── components/       # Komponen UI global (Navbar, Footer, Sidebar, dll)
    │   ├── context/          # State management global (e.g. AuthContext)
    │   ├── data/             # Dummy data atau konfigurasi pendukung
    │   ├── hooks/            # Custom React hooks
    │   ├── layouts/          # Layout publik dan layout dashboard admin
    │   ├── pages/            # Halaman aplikasi
    │   │   ├── admin/        # Halaman dashboard kelola data admin
    │   │   └── public/       # Halaman informasi publik desa
    │   ├── services/         # Integrasi API (HTTP Fetch client)
    │   ├── utils/            # Helper functions
    │   ├── App.tsx           # Router switcher & entry komponen utama
    │   ├── index.css         # Styling global & konfigurasi Tailwind
    │   └── main.tsx          # Entrypoint React render DOM
    ├── .env.example          # Template konfigurasi environment frontend
    ├── package.json          # Library dependencies frontend
    ├── tailwind.config.js    # Konfigurasi Tailwind CSS
    ├── tsconfig.json         # Konfigurasi TypeScript compiler
    └── vercel.json           # Konfigurasi rewrite SPA untuk hosting di Vercel
```

---

## 🚀 Langkah Instalasi & Penggunaan Lokal

### 1. Setup Database Supabase
1. Buat proyek baru di [Supabase Dashboard](https://supabase.com/).
2. Buka tab **SQL Editor** pada dashboard Supabase Anda.
3. Salin isi file [backend/data/schema.sql](file:///c:/Users/Rakha/OneDrive/Documents/Telukambulu/backend/data/schema.sql) dan jalankan (*Run*) query tersebut. Ini akan secara otomatis:
   - Membuat semua tabel yang dibutuhkan (`users`, `profil`, `berita`, dll).
   - Menonaktifkan Row Level Security (RLS) demi kemudahan integrasi API publik.
   - Membuat bucket penyimpanan bernama `'images'` dengan akses publik.
4. Salin **Project URL** dan **API Key** (gunakan Service Role Key atau Anon Key) dari menu **Project Settings -> API** untuk digunakan di langkah selanjutnya.

### 2. Konfigurasi & Jalankan Backend
1. Masuk ke direktori `backend`:
   ```bash
   cd backend
   ```
2. Buat file `.env` dengan menyalin `.env.example`:
   ```bash
   cp .env.example .env
   ```
3. Buka file `.env` dan masukkan informasi Supabase Anda:
   ```env
   PORT=5000
   SUPABASE_URL=https://your-supabase-project.supabase.co
   SUPABASE_KEY=your-supabase-service-role-or-anon-key
   ```
4. Pasang modul dependencies:
   ```bash
   npm install
   ```
5. **(Opsional)** Isi database dengan data awal / seeding bawaan (juga akan mengunggah gambar-gambar ke Supabase Storage secara otomatis):
   ```bash
   npm run seed
   ```
6. Jalankan server lokal dalam mode development:
   ```bash
   npm run dev
   ```
   Server backend akan berjalan di `http://localhost:5000`.

### 3. Konfigurasi & Jalankan Frontend
1. Masuk ke direktori `frontend`:
   ```bash
   cd ../frontend
   ```
2. Buat file `.env` dengan menyalin `.env.example`:
   ```bash
   cp .env.example .env
   ```
3. Konfigurasikan URL backend Anda (secara default mengarah ke backend lokal):
   ```env
   VITE_API_URL=http://localhost:5000/api
   ```
4. Pasang dependencies:
   ```bash
   npm install
   ```
5. Jalankan aplikasi frontend di server lokal:
   ```bash
   npm run dev
   ```
   Aplikasi frontend dapat diakses melalui browser di `http://localhost:5173`.

---

## 🗄️ Skema Database

Berikut adalah struktur tabel utama database yang digunakan dalam aplikasi ini sesuai berkas [schema.sql](file:///c:/Users/Rakha/OneDrive/Documents/Telukambulu/backend/data/schema.sql):

| Nama Tabel | Deskripsi | Kunci Utama | Kolom Kunci / Kolom Penting |
| :--- | :--- | :--- | :--- |
| `users` | Akun administrator panel | `id` (int) | `username` (unique), `password` (hash), `role`, `aktif` |
| `profil` | Profil desa, sejarah, visi, kades | `id` (int) | `nama_kades`, `foto_kades`, `sejarah`, `visi`, `misi` (jsonb), `peta_wilayah` |
| `kontak` | Kontak resmi & info pelayanan | `id` (int) | `alamat`, `telepon`, `email`, `social_media` (jsonb) |
| `demografi` | Data kependudukan & dusun | `id` (int) | `total_penduduk`, `pekerjaan` (jsonb), `pendidikan` (jsonb), `dusun_list` (jsonb) |
| `statistik` | Cache jumlah data/konten | `id` (int) | `berita`, `pengumuman`, `umkm`, `wisata`, `pengaduan_masuk` |
| `perangkat` | Daftar aparatur desa | `id` (int) | `nama`, `jabatan`, `foto`, `aktif` |
| `pengumuman` | Pengumuman penting desa | `id` (int) | `judul`, `isi`, `views`, `penting` |
| `berita` | Berita & informasi desa | `id` (int) | `judul`, `ringkasan`, `isi`, `foto`, `status`, `views` |
| `sda` | Potensi sumber daya alam | `id` (int) | `nama`, `kategori`, `potensi`, `foto`, `manfaat` |
| `produk` | Produk unggulan warga / UMKM | `id` (int) | `nama`, `harga`, `penjual`, `kontak`, `foto`, `stok` |
| `wisata` | Objek wisata desa | `id` (int) | `nama`, `lokasi`, `harga_tiket`, `foto`, `galeri` (jsonb) |
| `pengaduan` | Pengaduan masyarakat online | `id` (int) | `tiket` (unique), `nik`, `kontak`, `status`, `foto`, `timeline` (jsonb) |
| `galeri` | Album foto dokumentasi | `id` (int) | `judul`, `foto`, `kategori`, `tanggal` |

---

## ☁️ Panduan Deployment (Vercel)

Kedua bagian proyek (Frontend dan Backend) telah dikonfigurasi untuk dapat di-deploy secara mudah di **Vercel**.

### Deploy Backend
1. Masuk ke [Vercel Dashboard](https://vercel.com/) dan buat proyek baru.
2. Hubungkan repositori Git Anda dan pilih direktori root proyek (`/`).
3. Pada halaman konfigurasi build:
   - Pilih **Framework Preset**: `Other`.
   - Ubah **Root Directory** menjadi `backend`.
4. Tambahkan **Environment Variables** berikut pada pengaturan proyek Vercel:
   - `SUPABASE_URL` = (URL Supabase Anda)
   - `SUPABASE_KEY` = (API Key Supabase Anda)
   - `NODE_ENV` = `production`
5. Klik **Deploy**. Setelah berhasil, catat URL API backend Anda (contoh: `https://desa-telukambulu-api.vercel.app`).

### Deploy Frontend
1. Buat proyek baru lagi di Vercel.
2. Hubungkan repositori Git yang sama dan pilih direktori root proyek (`/`).
3. Pada halaman konfigurasi build:
   - Pilih **Framework Preset**: `Vite`.
   - Ubah **Root Directory** menjadi `frontend`.
4. Tambahkan **Environment Variables** berikut pada pengaturan proyek Vercel:
   - `VITE_API_URL` = `https://desa-telukambulu-api.vercel.app/api` *(gunakan URL backend Anda yang sudah online)*
5. Klik **Deploy**. Selesai! Halaman web publik dan dashboard admin desa Telukambulu sekarang sudah online.

---

> [!TIP]
> Saat melakukan deployment di Vercel, pastikan pengaturan **CORS** pada backend mengizinkan domain frontend Anda. Konfigurasi CORS pada backend secara otomatis membaca domain domain utama yang ditambahkan pada env `FRONTEND_URL` (pisahkan dengan koma jika ada beberapa domain).

---
*Dibuat untuk mendukung digitalisasi Desa Telukambulu menuju Desa Digital Mandiri.*

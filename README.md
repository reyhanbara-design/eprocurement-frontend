# Sistem Informasi E-Procurement — PT Nusantara Jaya

Aplikasi web pengelolaan pengadaan barang dan jasa perusahaan berbasis **Procure-to-Pay (P2P)** secara *end-to-end*. Sistem ini mendigitalisasi alur pengajuan pembelian, persetujuan berjenjang, tender vendor, penerimaan barang, hingga verifikasi tagihan secara transparan dan terintegrasi.

---

## Fitur Utama

1. **Autentikasi & Manajemen Role**
   - Hak akses terpisah untuk *Staff/Requester*, *Manager/Approver*, *Procurement Officer*, dan *Vendor*.
2. **Data Master Terpusat**
   - Pengelolaan data Barang/Item (kode, satuan, harga estimasi), Data Departemen, dan Data Vendor.
3. **Purchase Requisition (PR) & Tiered Approval**
   - Pengajuan kebutuhan barang oleh departemen dengan persetujuan berjenjang otomatis berdasarkan nominal anggaran (*Approval Level 1* untuk nilai <= Rp 50.000.000 dan *Approval Level 2* untuk nilai > Rp 50.000.000).
4. **Request for Quotation (RFQ) & Vendor Bidding**
   - Pembuatan paket tender berdasarkan PR yang disetujui serta pengajuan penawaran harga (*Quotation*) oleh vendor.
5. **Purchase Order (PO) & Goods Receipt (GR)**
   - Penerbitan dokumen PO resmi kepada vendor pemenang dan pencatatan penerimaan barang di gudang.
6. **Invoice & 3-Way Matching**
   - Verifikasi otomatis kesesuaian data antara *Purchase Order (PO)*, *Goods Receipt (GR)*, dan *Invoice* sebelum proses pembayaran.

---

## Teknologi yang Digunakan

- **Backend:** PHP 8.2, Laravel 11
- **Frontend:** Blade Templates, Tailwind CSS, Alpine.js
- **Database:** MySQL
- **Tools & Environment:** Git, GitHub, Laragon, Composer

---

## Cara Instalasi & Menjalankan Aplikasi

1. **Clone repositori ini:**

       git clone https://github.com/bintang-utara-mulia/eprocurement-frontend.git
       cd eprocurement-frontend

2. **Install dependensi PHP & Frontend:**

       composer install
       npm install
       npm run build

3. **Konfigurasi file `.env`:**
   Salin file `.env.example` menjadi `.env`, lalu sesuaikan pengaturan database lokal Anda:

       cp .env.example .env
       php artisan key:generate

   Sesuaikan bagian koneksi database pada file `.env`:

       DB_CONNECTION=mysql
       DB_HOST=127.0.0.1
       DB_PORT=3306
       DB_DATABASE=eprocurement
       DB_USERNAME=root
       DB_PASSWORD=

4. **Import Database:**
   Buat database baru bernama `eprocurement` di MySQL/phpMyAdmin, lalu import file **`eprocurement.sql`** yang tersedia di folder utama proyek ini.

5. **Jalankan Server Lokal:**

       php artisan serve

   Buka browser dan akses `http://127.0.0.1:8000`.

---

## Screenshot Aplikasi

### 1. Dashboard Pengadaan
![Dashboard E-Procurement](docs/dashboard.png)

### 2. Data Master Item (Barang)
![Data Master Item](docs/master-items.png)

### 3. Data Master Departemen
![Data Master Departemen](docs/master-departemen.png)

### 4. Halaman Buat & Publikasi RFQ
![Buat dan Publikasi RFQ](docs/buat-rfq.png)

---

## Anggota Tim & Peran

| No | Nama Anggota | Peran / Kontribusi |
| :--- | :--- | :--- |
| 1 | **Refi** | Frontend Developer |
| 2 | **Bara** | UI Designer |
| 3 | **Indah** | Backend Developer |
| 4 | **Wildan** | Technical Writer |
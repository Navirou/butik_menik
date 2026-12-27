# Butik Menik Modeste

Sistem informasi dan manajemen operasional berbasis web untuk **Butik Menik Modeste** yang mendukung alur pemesanan, manajemen stok bahan baku, produksi, hingga quality control (QC) dengan pembagian 4 peran pengguna.

## Peran & Modul Utama

* **Owner (`modules/owner/`):** Dashboard ringkasan, kelola pengguna, pesanan, pembayaran, supplier, stok bahan, produksi, laporan, dan notifikasi.
* **Staff (`modules/staff/`):** Dashboard operasional, kelola pesanan, proses produksi, input hasil QC, cek stok, dan notifikasi.
* **Supplier (`modules/supplier/`):** Dashboard supplier, tanggapi permintaan bahan baku (`requests`), invoice, dan notifikasi.
* **Customer (`modules/customer/`):** Dashboard pelanggan, buat pesanan baru (`new-order`), pantau detail pesanan, pembayaran, edit profil, dan ganti password.

## Fitur Pendukung

* Autentikasi multi-role (`login`, `register`, `logout`, `forgot-password`).
* Endpoint API internal di folder `api/` untuk pembaruan notifikasi, progres produksi, input QC, dan pembaruan supplier.
* Skema database lengkap (`butik_menik(1).sql`) mencakup tabel `users`, `roles`, `products`, `product_categories`, `orders`, `payments`, `materials`, `material_requests`, `stock_ledger`, `production_stages`, `production_logs`, `qc_results`, `revisions`, `notifications`, dan `password_resets`.

## Tech Stack

* **Backend:** PHP Native (PDO)
* **Database:** MySQL / MariaDB
* **Server Lokal:** XAMPP / Laragon (Apache + MySQL)

## Cara Menjalankan secara Lokal

1. Clone repositori ke direktori web server lokal (mis. `htdocs` pada XAMPP atau `www` pada Laragon).
2. Buat database MySQL baru, lalu import file `butik_menik(1).sql`.
3. Sesuaikan konfigurasi database dan `APP_URL` di `config/db.php` serta `config/app.php`.
4. Buka di browser melalui `http://localhost/butik-menik`.

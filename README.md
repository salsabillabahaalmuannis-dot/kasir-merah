# KasirMerah — Aplikasi Kasir & POS (Laravel Fullstack)

Aplikasi kasir / Point of Sale (POS) fullstack berbasis **Laravel** dengan dukungan **SQLite** (siap pakai) dan **MySQL (XAMPP)**, dirancang dengan antarmuka **Top-Navbar Modern bertema Crimson Red** (`Plus Jakarta Sans` + `JetBrains Mono`, palet `#dc2626`, `#7f1d1d`, `#f4f5f7`).

---

## ✨ Fitur Utama

- **Autentikasi Kasir & Admin (`/login`, `/register`)**:
  - Tampilan kartu terpusat di atas latar gradien merah marun berpola titik, toggle password, proteksi rute via middleware `auth`.
  - Akun Demo Default:
    - **Admin / Owner**: Username `admin` | Password `admin123`
    - **Kasir**: Username `kasir` | Password `kasir123`
- **Mesin Kasir / POS Terminal (`/pos`)**:
  - Katalog produk responsif dengan filter pill kategori & pencarian cepat (bisa ketik/scan SKU lalu tekan `Enter` untuk masuk keranjang).
  - Keranjang sticky real-time: tombol `-/+` qty, hapus item, nama pelanggan opsional, **Diskon** (nominal Rp atau persen `%`), **toggle PPN 11%**.
  - Pilihan metode pembayaran: **Tunai**, **QRIS**, **Transfer**, **Kartu**.
  - Nominal cepat uang tunai (**Uang Pas**, `20rb`, `50rb`, `100rb`, `200rb`) + hitung **Kembalian** otomatis.
  - Perhitungan ulang harga, diskon, PPN, dan validasi stok dilakukan **100% di server** di dalam `DB::transaction`.
- **Riwayat Transaksi & Struk Thermal 80mm (`/transaksi`, `/transaksi/{id}`)**:
  - Filter berdasarkan kata kunci nota/pelanggan, tanggal, metode bayar, dan status.
  - Pratinjau **Struk Thermal 80mm** siap cetak (`@media print` bersih).
  - **Batalkan / Void Transaksi** yang otomatis **mengembalikan stok** produk.
- **Master Produk & Inventaris Stok (`/produk`)**:
  - CRUD lengkap produk dengan SKU otomatis (`KMR-xxx`), harga modal (HPP), harga jual, indikator margin & stok menipis (`<= 10`).
  - Modal **+Stok Cepat** untuk restok barang tanpa membuka form edit penuh.
- **Laporan Penjualan & Laba Kotor (`/laporan`)**:
  - Ringkasan omzet, estimasi laba kotor (`Harga Jual - HPP`), rata-rata nilai struk, grafik batang CSS omzet 7 hari terakhir, distribusi metode bayar, dan **Top 5 Produk Terlaris**.

---

## 🚀 Cara Menjalankan (Windows)

```cmd
cd "C:\Users\salsabilla baha\.gemini\antigravity\scratch\kasir-merah-laravel"
```

### Opsi A — Langsung Pakai SQLite (Default)
Database `database\database.sqlite` sudah ter-migrasi dan berisi data contoh lengkap:
```cmd
php artisan serve
```

### Opsi B — MySQL (XAMPP / phpMyAdmin)
1. Nyalakan **MySQL** di XAMPP Control Panel.
2. Buat database `db_kasir_merah`:
   ```cmd
   mysql -u root -e "CREATE DATABASE IF NOT EXISTS db_kasir_merah CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
   ```
3. Ubah konfigurasi di `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=db_kasir_merah
   DB_USERNAME=root
   DB_PASSWORD=
   ```
4. Jalankan migrasi & seeder (atau import `database\db_kasir_merah.sql` via phpMyAdmin):
   ```cmd
   php artisan migrate --seed
   php artisan serve
   ```

Buka browser di **`http://127.0.0.1:8000`**.

---

## 🧪 Pengujian Otomatis

```cmd
php artisan test
```

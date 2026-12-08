# TWOBASE — E-Commerce Fashion (Laravel 11)

**TWOBASE** adalah aplikasi web e-commerce fashion berbasis **Laravel 11** dengan dukungan keranjang belanja, checkout, ulasan produk, panel admin, upload bukti pembayaran, serta integrasi payment gateway **Midtrans Snap**.

---

## Tech Stack

- **Backend**: PHP `^8.2` (teruji pada PHP `8.3.33`), Laravel Framework `^11.0`
- **Database**: MySQL (`DB_DATABASE=tubes_cc`)
- **Payment Gateway**: `midtrans/midtrans-php` (`^2.6`)
- **Frontend**: Laravel Blade Templates, CSS statis (`public/css/app.css`), Google Fonts (`Inter`), Font Awesome `6.4.0`
- **Testing**: PHPUnit `^10.5`

---

## Struktur Direktori Utama

```text
twobase-project-main/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── AuthController.php       # Login, register, logout, profil user
│   │   │   ├── CartController.php       # Keranjang belanja & API cart count
│   │   │   ├── CategoryController.php   # Manajemen kategori (admin) & API kategori
│   │   │   ├── Controller.php           # Base controller
│   │   │   ├── HomeController.php       # Halaman utama & dashboard admin
│   │   │   ├── OrderController.php      # Checkout, riwayat pesanan, bukti bayar, manajemen order
│   │   │   ├── PaymentController.php    # Midtrans Snap token, callback & webhook notifikasi
│   │   │   ├── ProductController.php    # Katalog publik, detail produk, CRUD produk (admin)
│   │   │   └── ReviewController.php     # Ulasan produk & moderasi ulasan (admin)
│   │   └── Middleware/
│   │       └── AdminMiddleware.php      # Proteksi route khusus role admin
│   ├── Models/
│   │   ├── Cart.php
│   │   ├── Category.php
│   │   ├── Order.php
│   │   ├── OrderItem.php
│   │   ├── Product.php
│   │   ├── ProductImage.php
│   │   ├── Review.php
│   │   └── User.php
│   └── Providers/
│       └── AppServiceProvider.php
├── config/
│   ├── midtrans.php                     # Konfigurasi merchant/client/server key Midtrans
│   └── ...                              # Konfigurasi standar Laravel (app, auth, database, dll.)
├── database/
│   ├── migrations/                      # 17 file migrasi skema database
│   └── seeders/
│       └── DatabaseSeeder.php           # Seeder akun demo, 6 kategori, 12 produk
├── public/
│   ├── css/app.css                      # Stylesheet utama aplikasi
│   └── storage/                         # Link ke storage/app/public (gambar produk & bukti bayar)
├── resources/
│   └── views/
│       ├── admin/                       # Dashboard, categories, products, orders, reviews
│       ├── auth/                        # Login & register
│       ├── layouts/                     # Layout utama (app.blade.php & admin.blade.php)
│       ├── products/                    # Halaman daftar & detail produk
│       ├── user/                        # Profil & riwayat/detail pesanan user
│       ├── cart.blade.php
│       ├── checkout.blade.php
│       └── home.blade.php
├── routes/
│   └── web.php                          # Route web, admin, dan API AJAX
└── tests/
    ├── Feature/ExampleTest.php
    └── Unit/ExampleTest.php
```

---

## Ringkasan Fitur & Route (`routes/web.php`)

### 1. Publik & Katalog
- `GET /` — Halaman utama (`HomeController@index`)
- `GET /products` — Daftar produk dengan filter & pencarian (`ProductController@index`)
- `GET /products/{product}` — Detail produk & ulasan (`ProductController@show`)

### 2. Autentikasi & Profil
- `GET/POST /login`, `GET/POST /register` (guest only)
- `POST /logout`
- `GET/PUT /profile` — Lihat & perbarui profil pengguna

### 3. Keranjang, Checkout, Pesanan & Pembayaran
- `GET /cart`, `POST /cart/add`, `PUT /cart/{cart}`, `DELETE /cart/{cart}`, `DELETE /cart`
- `GET/POST /checkout`
- `GET /orders`, `GET /orders/{order}`
- `POST /orders/{order}/payment-proof` — Upload bukti pembayaran manual
- `POST /orders/{order}/cancel` — Pembatalan pesanan oleh user
- `POST /payment/{order}/snap-token` — Generate Midtrans Snap Token
- `POST /payment/{order}/update-status`, `GET /payment/success`, `GET /payment/pending`, `GET /payment/error`
- `POST /payment/notification` — Webhook Midtrans (tanpa middleware `web`/CSRF)
- `POST /products/{product}/reviews` — Kirim ulasan produk

### 4. Admin Panel (`/admin`, middleware `auth` + `admin`)
- `GET /admin/dashboard` — Dashboard admin
- `Resource /admin/categories` — CRUD kategori
- `/admin/products` — CRUD produk, set gambar utama, hapus gambar
- `/admin/orders` — Kelola status & pembatalan pesanan
- `/admin/reviews` — Moderasi (approve/hapus) ulasan

### 5. API AJAX (`/api`)
- `GET /api/cart/count`
- `GET /api/categories`
- `GET /api/products/featured`

---

## Skema Database (17 Migrasi)

Tabel inti aplikasi yang dibuat melalui `database/migrations/`:
- **Sistem Laravel**: `users` (`0001_01_01_000000`), `cache` (`0001_01_01_000001`), `jobs` (`0001_01_01_000002`)
- **E-Commerce**:
  - `categories` (`2024_12_11_000001_create_categories_table.php`)
  - `products` (`2024_12_11_000002_create_products_table.php`)
  - `product_images` (`2024_12_11_000003_create_product_images_table.php`)
  - `carts` (`2024_12_11_000004_create_carts_table.php`)
  - `orders` (`2024_12_11_000005_create_orders_table.php`) + penambahan kolom `payment_proof`, status `completed`, `snap_token`, dan info customer (`2025_12_11` – `2025_12_22`)
  - `order_items` (`2024_12_11_000006_create_order_items_table.php`) + `product_id` nullable (`2025_12_28_160846`)
  - `reviews` (`2024_12_11_000007_create_reviews_table.php`) + `order_item_id` & penghapusan unique constraint (`2025_12_12`)

---

## Panduan Menjalankan di Lokal

1. **Install dependensi PHP**
   ```powershell
   composer install
   ```
   *(Jika menggunakan PHP Laragon dan `php` belum ada di `PATH`, gunakan path lengkap PHP Laragon, misalnya `C:\laragon\bin\php\php-8.3.33-Win32-vs16-x64\php.exe`, dan pastikan ekstensi `zip` aktif.)*

2. **Konfigurasi `.env`**
   Pastikan database MySQL aktif dan konfigurasi di `.env` sesuai:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=tubes_cc
   DB_USERNAME=root
   DB_PASSWORD=root
   ```
   Untuk pengujian **Midtrans Sandbox**, tambahkan di `.env`:
   ```env
   MIDTRANS_MERCHANT_ID=
   MIDTRANS_CLIENT_KEY=
   MIDTRANS_SERVER_KEY=
   MIDTRANS_IS_PRODUCTION=false
   MIDTRANS_IS_3DS=true
   ```

3. **Generate Application Key**
   ```powershell
   php artisan key:generate
   ```

4. **Migrasi & Seeding Database**
   ```powershell
   php artisan migrate --seed
   ```

5. **Buat Storage Link**
   ```powershell
   php artisan storage:link
   ```
   *(Di Windows tanpa hak admin/Developer Mode, dapat menggunakan directory junction: `cmd /c mklink /J public\storage storage\app\public`.)*

6. **Jalankan Server Lokal**
   ```powershell
   php artisan serve
   ```
   Akses aplikasi melalui `http://127.0.0.1:8000`.

7. **Menjalankan Test**
   ```powershell
   php artisan test
   ```

---

## Akun Demo (Hasil Seeder)

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@twobase.com` | `password` |
| **User** | `user@twobase.com` | `password` |

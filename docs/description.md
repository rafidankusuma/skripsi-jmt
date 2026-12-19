# Deskripsi Proyek — Sistem Monitoring Persediaan Stok PT JMT

File ini adalah dokumentasi keseluruhan arsitektur, fitur, dan tech stack yang digunakan dalam proyek ini. Dokumen dibuat berdasarkan hasil pemindaian langsung terhadap struktur kode, migrasi database, model, controller, route, view, dan konfigurasi yang ada di repository.

---

## 1. Ringkasan Singkat

Proyek ini adalah aplikasi web **Sistem Monitoring Persediaan (Stok) Barang** untuk PT JMT, dibangun dengan **Laravel 12** (PHP 8.2+). Aplikasi ini digunakan untuk mengelola data produk dan varian, mencatat transaksi masuk/keluar/retur stok, melakukan stok opname, mencatat laporan kenaikan harga, serta mengekspor laporan transaksi ke format Excel.

Antarmuka menggunakan template admin **KaiAdmin** (ThemeKita/ThemeWagon) dengan Blade sebagai template engine, ditopang Tailwind CSS 4, Bootstrap 5, jQuery, dan Select2.

---

## 2. Tech Stack

### Backend (Server-side)
| Komponen | Versi / Detail | Keterangan |
|----------|----------------|------------|
| PHP | ^8.2 | Bahasa pemrograman utama |
| Laravel Framework | ^12.0 | Framework web (MVC) |
| Laravel UI | ^4.6 | Scaffolding authentication (login/register/password reset) |
| Laravel Tinker | ^2.10.1 | REPL / shell interaktif |
| maatwebsite/excel | ^3.1 | Export/import Excel (PhpSpreadsheet) |
| realrashid/sweet-alert | ^7.3 | SweetAlert2 notifikasi & konfirmasi |
| Carbon | bawaan Laravel | Manipulasi tanggal & waktu (locale Indonesia) |

### Database & Cache
| Komponen | Detail |
|----------|--------|
| Database default | MySQL (`.env` mengonfigurasi `DB_CONNECTION=mysql`, database `skripsi_monitoring_persediaan_pt_jmt`) |
| Database alternatif | SQLite tersedia di `config/database.php` |
| Session driver | database (`SESSION_DRIVER=database`) |
| Cache driver | database (`CACHE_STORE=database`) |
| Queue driver | database (`QUEUE_CONNECTION=database`) |
| Redis | dikonfigurasi (opsional, untuk cache/session/broadcast) |

### Frontend (Client-side)
| Komponen | Versi / Detail | Keterangan |
|----------|----------------|------------|
| Template Engine | Laravel Blade | View rendering |
| CSS Framework | Tailwind CSS ^4.0.0 (via Vite), Sass ^1.56.1 | Styling |
| UI Framework | Bootstrap ^5.2.3 | Komponen antarmuka |
| Admin Theme | KaiAdmin (ThemeKita / ThemeWagon) | Template admin, sidebar, navbar, kartu, dll. |
| JavaScript Bundler | Vite ^7.0.7 + laravel-vite-plugin ^2.0.0 | Build assets (`resources/sass/app.scss`, `resources/js/app.js`) |
| JS Library | jQuery 3.7.1, Popper.js ^2.11.6, Axios ^1.11.0 | DOM, tooltip, HTTP client |
| Select2 | ^4.1.0 (CDN) | Dropdown pencarian (chained/autocomplete varian dan transaksi) |
| Font Awesome | 5 (Solid/Regular/Brands) + Simple Line Icons | Ikon |
| Chart.js | via template admin | Grafik (template) |
| DataTables | via template admin | Tabel interaktif (template) |
| SweetAlert2 | via template + PHP helper | Notifikasi toast & konfirmasi hapus |

### DevOps & Tooling (Development)
| Komponen | Detail |
|----------|--------|
| Composer | Manajemen dependensi PHP |
| NPM / Vite | Manajemen dependensi frontend & build assets |
| Pest PHP | Framework testing (`^3.8` + pest-plugin-laravel) |
| Laravel Pint | Pemformatan kode PHP |
| Laravel Sail | Docker development environment |
| Laravel Pail | Log viewer (dev) |
| Collision | Error handling yang indah untuk CLI |
| Mockery / Faker | Testing mock & data dummy |

### Arsitektur
- **Pattern:** MVC (Model-View-Controller) bawaan Laravel
- **Routing:** Web routes di `routes/web.php`, routing dengan prefix dan grouping middleware
- **Auth Guard:** `web` (session-based), model `App\Models\User`
- **Middleware:** `auth` melindungi seluruh fitur utama (kecuali halaman login/auth)
---

## 3. Arsitektur Aplikasi

### 3.1 Alur Permintaan (Request Flow)
1. Browser mengirim HTTP request ke `routes/web.php`.
2. Route memetakan request ke **Controller** di `app/Http/Controllers`.
3. Controller memproses bisnis dengan bantuan **Model Eloquent** (`app/Models`) dan **Form Request** untuk validasi (`app/Http/Requests`).
4. Data dikembalikan ke **View Blade** (`resources/views`) atau sebagai **JSON response** (untuk endpoint AJAX/Select2).
5. View merender template menggunakan layout `kai.blade.php` (KaiAdmin) dengan komponen Blade (`x-sidebar`, `confirm-delete`, `filter-by-field`, dst.).
6. Asset (CSS/JS) dikompilasi oleh **Vite** dari `resources/sass/app.scss` dan `resources/js/app.js`.

### 3.2 Struktur Direktori Penting
```
app/
├── Http/
│   ├── Controllers/          # Controller logika bisnis
│   │   ├── Auth/             # Auth controllers (login, register, reset, verify)
│   │   ├── ExportLaporanTransaksiController.php
│   │   ├── HomeController.php
│   │   ├── KartuStokController.php
│   │   ├── KategoriProdukController.php
│   │   ├── LaporanKenaikanHargaController.php
│   │   ├── PeriodeStokOpnameController.php
│   │   ├── ProdukController.php
│   │   ├── StokBarangController.php
│   │   ├── TransaksiController.php
│   │   ├── TransaksiItemsController.php
│   │   ├── TransaksiKeluarController.php
│   │   ├── TransaksiMasukController.php
│   │   ├── TransaksiReturController.php
│   │   ├── TransaksiReturItemController.php
│   │   └── VarianProdukController.php
│   ├── Requests/             # Form Request validation
│   ├── Resources/            # API Resources (KartuStokResource)
│   └── ...
├── Models/                   # Eloquent models
├── Exports/                  # Excel export classes (Maatwebsite)
├── Providers/
├── View/Components/          # Blade components (Sidebar, ConfirmDelete, FilterByField, Form*, dll.)
└── ...
routes/
└── web.php                   # Web routes
resources/
├── views/                    # Blade views (auth, layouts, komponen, fitur)
├── js/                       # app.js, bootstrap.js (axios, bootstrap)
└── sass/                     # app.scss, _variables.scss
database/
├── migrations/               # Schema database
└── factories/                # UserFactory
config/                       # Konfigurasi Laravel (app, database, auth, excel, sweetalert, dll.)
public/template/              # Aset template KaiAdmin (CSS, JS, gambar, font)
```

---

## 4. Basis Data (Schema / Tabel)

Semua tabel dibuat melalui migration di `database/migrations`. Relasi utama ditangani oleh Eloquent ORM.

| Tabel | Kolom Utama | Keterangan |
|-------|-------------|------------|
| `users` | id, name, email, password, email_verified_at, remember_token | Pengguna sistem (auth) |
| `kategori_produks` | id, nama_kategori | Kategori produk |
| `produks` | id, kategori_produk_id (FK), nama_produk, deskripsi_produk | Data produk induk |
| `varian_produks` | id, produk_id (FK), nomor_sku, nama_varian, gambar_varian, harga_varian, stok_varian | Varian produk & stok per varian |
| `kartu_stoks` | id, nomor_transaksi, jenis_transaksi (in/out/adjustment/retur), nomor_sku, jumlah_masuk, jumlah_keluar, stok_akhir, petugas | Kartu stok (riwayat mutasi stok per SKU) |
| `transaksis` | id, nomor_transaksi, jenis_transaksi (pemasukan/pengeluaran), jumlah_barang, total_harga, keterangan, petugas, pengirim, penerima, kontak | Header transaksi masuk/keluar |
| `transaksi_items` | id, transaksi_id (FK), produk, nomor_sku, nomor_batch, varian, qty, harga, sub_total | Detail item transaksi |
| `laporan_kenaikan_hargas` | id, nomor_transaksi, nomor_batch, nomor_sku, harga_lama, harga_beli, kenaikan_harga, jumlah_barang, is_confirmed | Laporan kenaikan harga (saat beli lebih mahal dari harga jual) |
| `transaksi_returs` | id, nomor_retur, nomor_transaksi, jumlah_barang, jumlah_harga, petugas | Header transaksi retur |
| `transaksi_retur_items` | id, transaksi_retur_id (FK), produk, nomor_sku, nomor_batch, varian, qty, harga, sub_total, note | Detail item retur |
| `periode_stok_opnames` | id, tanggal_mulai, tanggal_selesai, jumlah_barang, jumlah_barang_sesuai, jumlah_barang_selisih, is_completed, is_active | Periode stok opname |
| `item_stok_opnames` | id, periode_stok_opname_id (FK), nomor_sku, jumlah_stok, jumlah_dilaporkan, status (sesuai/selisih/belum dilaporkan), keterangan, petugas | Item hasil stok opname |

### Relasi Antar Model
- `Produk` → `KategoriProduk` (belongsTo), `VarianProduk` (hasMany)
- `VarianProduk` → `Produk` (belongsTo)
- `Transaksi` → `TransaksiItems` (hasMany)
- `TransaksiItems` → `Transaksi` (belongsTo), `VarianProduk` (belongsBy nomor_sku)
- `LaporanKenaikanHarga` → `VarianProduk` (belongsBy nomor_sku)
- `TransaksiRetur` → `Transaksi` (belongsBy nomor_transaksi), `TransaksiReturItem` (hasMany)
- `PeriodeStokOpname` → `ItemStokOpname` (hasMany)
- `ItemStokOpname` → `PeriodeStokOpname` (belongsTo), `VarianProduk` (belongsBy nomor_sku)

---

## 5. Fitur Aplikasi

### 5.1 Autentikasi & Pengguna (Auth)
- Login, Register, Lupa Kata Sandi, Reset Kata Sandi, Verifikasi Email, Konfirmasi Kata Sandi (`Auth::routes()`)
- Guard `web` berbasis session, model `User`
- Halaman home/dashboard setelah login (`/home`)

### 5.2 Master Data (prefix: `master-data`)
1. **Kategori Produk** (`kategori-produk`)
   - CRUD lengkap (index, create/store, update, destroy)
   - Pencarian nama kategori, pagination, konfirmasi hapus (SweetAlert)
2. **Produk** (`produk`)
   - CRUD lengkap (index, create/store, show, update, destroy)
   - Detail produk menampilkan daftar varian miliknya
   - Hapus produk akan ikut menghapus varian terkait
   - Pencarian, pagination, relasi kategori
3. **Varian Produk** (`varian-produk`)
   - Hanya store, update, destroy (ditambahkan dari halaman detail produk)
   - Generate nomor SKU otomatis (`SKU` + 6 digit)
   - Upload gambar varian (disimpan di disk `public` folder `varian-produk`)
   - Deteksi kenaikan harga saat update varian → konfirmasi `laporan_kenaikan_hargas`
   - Adjustment stok otomatis ke `kartu_stoks` jika stok berubah
   - Endpoint JSON `get-all-varian` untuk Select2 (kembalikan id, text, harga, stok, nomor_sku)
4. **Stok Barang** (`stok-barang`)
   - Hanya index (lihat daftar stok per varian)
   - Filter berdasarkan kategori dan pencarian
   - Menampilkan nama produk + varian, kategori, stok, harga

### 5.3 Transaksi
1. **Transaksi Masuk** (`transaksi-masuk`, jenis `pemasukan`)
   - Index (dengan filter pengirim & rentang tanggal), Create, Store, Show
   - Generate nomor transaksi otomatis: prefix `PM` + tanggal (Ymd) + urutan 6 digit
   - Input item varian dengan qty, nomor batch, harga beli
   - Jika harga beli > harga jual varian → buat `laporan_kenaikan_hargas`
   - Stok varian bertambah (increment), catatan ke `kartu_stoks` (jenis `in`)
   - Response JSON untuk AJAX store
2. **Transaksi Keluar** (`transaksi-keluar`, jenis `pengeluaran`)
   - Index (filter penerima & rentang tanggal), Create, Store, Show
   - Generate nomor transaksi otomatis: prefix `PG` + tanggal (Ymd) + urutan 6 digit
   - Input item varian dengan qty; harga diambil dari `harga_varian`
   - Stok varian berkurang (decrement), catatan ke `kartu_stoks` (jenis `out`)
   - Endpoint JSON `get-transaksi-keluar` dan `get-transaksi-keluar-items` untuk referensi retur
3. **Transaksi Retur** (`transaksi-retur`)
   - Index, Create, Store, Show
   - Generate nomor retur otomatis: `RT` + 6 digit
   - Mengacu pada nomor transaksi masuk yang ada
   - Stok varian berkurang (retur masuk kembali diperlakukan sebagai pengurangan stok jual), catatan ke `kartu_stoks` (jenis `retur`)
   - Catatan catatan (note) per item retur

### 5.4 Stok Opname (`stok-opname.periode`)
- CRUD periode stok opname (tanggal mulai, tanggal selesai)
- Saat membuat periode baru, otomatis membuat `item_stok_opnames` untuk semua varian dengan stok awal
- Hanya satu periode yang boleh aktif pada satu waktu
- Status item: `sesuai`, `selisih`, `belum dilaporkan`
- Konfirmasi hapus periode (mencegah hapus periode aktif)

### 5.5 Kartu Stok (`kartu-stok/{nomor_sku}`)
- Lihat riwayat mutasi stok per nomor SKU (masuk/keluar/adjustment/retur)
- Dilayani sebagai resource JSON (`KartuStokResource`)

### 5.6 Laporan Kenaikan Harga (`laporan-kenaikan-harga`)
- Index menampilkan laporan yang belum dikonfirmasi (`is_confirmed = false`)
- Dilengkapi relasi varian dan produk
- Konfirmasi otomatis saat harga varian diupdate sama atau lebih tinggi dari harga beli

### 5.7 Export Laporan Transaksi (`export-laporan-transaksi`)
- Export ke Excel `.xlsx` melalui paket `maatwebsite/excel`
- Dua jenis export:
  - **Basic:** ringkasan per transaksi (tanggal, nomor, pengirim/penerima, kontak, petugas, jumlah barang, total harga, keterangan)
  - **Completed (Detail):** per item transaksi (produk, varian, qty, harga, sub total)
- Filter: jenis transaksi, pengirim/penerima, rentang tanggal, opsi completed
- Judul dan periode dicetak pada sheet Excel dengan formatting (bold, border, merge cell)

### 5.8 Komponen UI (Blade Components)
- `x-sidebar` — navigasi sidebar admin
- `confirm-delete` — konfirmasi penghapusan data
- `filter-by-field` / `filter-by-options` — filter pencarian
- `form-export-laporan` — form filter export laporan
- `kartu-stok` — tampilan kartu stok
- `meta-item`, `per-page-option`, `button-reset-filter` — elemen pembantu
- Produk: `FormProduk`, `FormVarian`, `CardVarian`
- Kategori: `FormKategoriProduk`
- Stok opname: `FormPeriodeStokOpname`

---

## 6. Konfigurasi Utama

| File | Isi Utama |
|------|-----------|
| `.env.example` | App name, debug, DB MySQL (`skripsi_monitoring_persediaan_pt_jmt`), session database, queue database, mail log, VITE_APP_NAME |
| `config/app.php` | Nama app, timezone UTC, locale en, cipher AES-256-CBC |
| `config/database.php` | Default sqlite (fallback), koneksi mysql/mariadb/pgsql/sqlsrv, redis |
| `config/auth.php` | Guard `web` (session), provider `users` (Eloquent `User` model) |
| `config/excel.php` | Chunk size 1000, CSV settings, PDF DOMPDF, cell cache memory |
| `config/sweetalert.php` | Tema SweetAlert2, timer 5000ms, posisi toast top-end, konfirmasi hapus |
| `vite.config.js` | Input `resources/sass/app.scss` dan `resources/js/app.js`, plugin Laravel + refresh |

---

## 7. Catatan Implementasi & Arsitektur

- **Controller cukup tebal (fat controller):** Logika bisnis transaksi (stok, kartu stok, laporan kenaikan harga) langsung ditulis di controller, tanpa layer service/repository terpisah.
- **Validasi:** Menggunakan Form Request (`storeProdukRequest`, `updateProdukRequest`, `storeVarianProdukRequest`, `storeTransaksiMasukRequest`, `storeTransaksiKeluarRequest`, `StorePeriodeStokOpnameRequest`, `ExportLaporanTransaksiRequest`, dst.)
- **AJAX / JSON:** Beberapa controller mengembalikan `response()->json()` untuk dipakai oleh Select2 dan form transaksi melalui JavaScript (`axios`).
- **Tanggal Indonesia:** Digunakan `Carbon::parse(...)->locale('id')->translatedFormat(...)` untuk menampilkan tanggal dalam bahasa Indonesia.
- **Template admin:** Semua halaman utama mewarisi layout `kai.blade.php` dari template KaiAdmin (ThemeKita/ThemeWagon) dengan sidebar, navbar, dan footer bawaan template.
- **Keamanan:** Semua route fitur utama dilindungi middleware `auth`; CSRF token disertakan di setiap halaman; logout melalui form POST.

---

## 8. Cara Menjalankan (Singkat)

1. Salin `.env.example` menjadi `.env` dan sesuaikan kredensial database.
2. `composer install`
3. `php artisan key:generate`
4. `php artisan migrate --force`
5. `npm install` dan `npm run build` (atau `npm run dev` untuk development)
6. `php artisan serve`

Untuk development sekaligus: `composer run dev` (menjalankan server, queue listener, dan Vite secara bersamaan melalui `concurrently`).

---

*Dokumen ini dihasilkan dari pemindaian langsung terhadap struktur kode repository pada tanggal 19 Desember 2026. Jika ada perubahan struktur kode atau fitur baru, dokumen ini disarankan untuk diperbarui seiring perkembangan proyek.*

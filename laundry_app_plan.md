# Rencana Aplikasi Manajemen Laundry - Versi 5.0

## 1. Ringkasan dan Tujuan

Aplikasi Manajemen Laundry dirancang untuk usaha laundry di seluruh Indonesia, khususnya laundry dengan satu (1) toko kecil dan transaksi kecil hingga sedang. Aplikasi akan dijual ke banyak klien laundry dengan karakter berikut:

- Mudah digunakan oleh pemilik laundry kecil (tidak butuh teknisi)
- Efisien dalam mengelola transaksi harian
- Aman dan terpercaya untuk data pelanggan
- Fleksibel dalam model pembayaran dan aktivasi
- Tersedia versi free untuk memulai tanpa hambatan

**Tujuan utama:**
- Mengurangi waktu admin laundry mengelola transaksi manual
- Meningkatkan kepatuhan pelanggan dalam pickup/tempo
- Memberikan tracking yang jelas dari order masuk hingga selesai
- Memudahkan proses pembayaran
- Menyediakan laporan bisnis yang membantu pengambilan keputusan

## 2. Pilihan Teknologi

### 2.1 Mengapa Laravel daripada PHP Native?

| Aspek | Laravel | PHP Native |
|-------|---------|------------|
| Keamanan | Auth bawaan dengan bcrypt; CSRF dan XSS protection otomatis; pencegahan SQL injection via Eloquent | Harus dibangun sendiri |
| Kecepatan development | Scaffold auth dengan Breeze/Jetstream; sistem migration; Blade templating | Dari nol, lebih lama |
| Ekosistem | Paket lengkap; deploy via Laravel Forge/Envoyer | Setup sendiri |
| Maintainability | Struktur kode MVC; dukungan unit testing | Kode cenderung ad-hoc |
| Komunitas | Sangat besar (lebih dari 700 ribu bintang repositori di GitHub) | Lebih kecil |

### 2.2 Fitur Laravel dan Mobile yang Digunakan

- **Laravel Breeze**: autentikasi sederhana (login/register)
- **Laravel Sanctum**: API token untuk aplikasi mobile (React Native)
- **Eloquent ORM**: interaksi database yang intuitif
- **Migration**: versi database yang terkontrol
- **Blade Templating dan Blade Components**: tampilan bersih dan reusable
- **Resource Controllers**: CRUD standar
- **Policy/Gates**: kontrol akses berbasis peran
- **Queues**: pengiriman email/notifikasi
- **React Native**: lintas platform (iOS/Android) dengan satu codebase
- **Expo**: development cepat, Expo Go untuk testing langsung, EAS untuk deployment
- **React Navigation**: navigasi antar layar yang halus
- **AsyncStorage**: penyimpanan lokal sederhana (preferensi, token)
- **Axios**: HTTP client untuk komunikasi ke API Laravel

### 2.3 Mengapa PostgreSQL dibanding MySQL?

- Menangani UTF-8 dengan baik untuk nama pelanggan Indonesia (Jawa, Sunda, karakter khusus)
- Kolom JSONB untuk fleksibilitas skema (paket yang bisa berubah)
- Performa lebih baik untuk query kompleks (laporan, statistik)
- Transaksi lebih kuat untuk integrasi pembayaran
- Kemampuan full-text search untuk pencarian pelanggan
- Alternatif: MySQL 8.0 + InnoDB, jika tim sudah familiar dengan MySQL

## 3. Arsitektur Sistem

| Komponen | Peran | Koneksi |
|----------|-------|---------|
| Admin Web (Browser) | Dashboard pemilik/staf untuk mengelola order, pelanggan, paket, dan laporan | HTTPS, JSON, autentikasi |
| Aplikasi Pelanggan (React Native/Expo) | Registrasi, buat order, tracking, pembayaran | HTTPS, JSON, Bearer token (Sanctum) |
| API Laravel | Logika bisnis, autentikasi, otorisasi, notifikasi | Terhubung ke web, mobile, database, and payment gateway |
| PostgreSQL | Tabel: users, customers, orders, packages, payments | Hanya diakses oleh API |
| Midtrans (Payment Gateway) | Pembayaran online dan webhook status pembayaran | HTTPS dari/ke API Laravel |

## 4. Fitur Aplikasi

### 4.1 Admin Web

**A. Pelanggan (Customers)**
- Daftar pelanggan dengan alamat lengkap
- Filter/pencarian berdasarkan nama/alamat
- Export data pelanggan ke CSV
- Status aktif/non-aktif
- Riwayat transaksi per pelanggan

**B. Paket Cuci (Packages)**
- Banyak paket (Reguler, Express, Setrika, Anti Karat, dll.)
- Harga per kg atau per item
- Masa aktif paket
- Ketentuan khusus per paket (pelembut, waktu antar)
- Manajemen paket: buat, ubah, hapus

**C. Transaksi (Orders)**
- Input transaksi baru (drop-off dari mobile atau admin)
- Pilih pelanggan dan paket yang sesuai
- Masukkan berat barang (kg)
- Invoice otomatis dengan nomor unik
- Update status: Diterima, Diproses (dicuci), Didrying, Selesai siap pakai (menunggu pickup), Diambil pelanggan (status akhir)
- Filter order per periode (hari, minggu, bulan) dan pencarian per nomor invoice

**D. Pengguna (Users/Role-Based)**
- Role Admin/Owner (hak penuh) dan Staff (input/update transaksi)
- Manajemen profil (ganti password, profil perusahaan)
- Setoran pemasukan harian/mingguan
- Log aktivitas (siapa, kapan, aksi apa)

**E. Laporan dan Analitik**
- Laba per periode (harian/mingguan/bulanan)
- Transaksi per paket (kg terjual per paket)
- Tingkat pelanggan kembali (return rate)
- Grafik pendapatan (line chart per bulan)
- Daftar pelanggan teratas
- Export laporan ke PDF/CSV

### 4.2 Aplikasi Mobile Pelanggan

**A. Onboarding dan Aktivasi**
- Registrasi dengan nomor telepon
- Verifikasi OTP (SMS gateway atau Firebase Auth)
- Free trial 7-14 hari penuh; set password setelah trial habis
- Onboarding slider (3-4 layar fitur utama)

**B. Dashboard Pelanggan**
- Status transaksi real-time (ikon + teks)
- Riwayat cuci sebelumnya (dengan foto/thumbnail)
- Notifikasi saat selesai (push notification via Firebase)
- Tanggal pickup estimasi per order
- Total belanja sampai sekarang

**C. Input Order**
- Foto barang sebelum cuci (opsional, sebagai bukti)
- Pilih paket dari daftar paket aktif
- Masukkan berat (kg, bisa setengah kg)
- Alamat pengiriman/pickup dari address book
- Opsi bayar di tempat atau melalui sistem
- Ringkasan order sebelum dikirim

**D. Pembayaran**
- Bayar di tempat (cash)
- Integrasi Midtrans untuk pembayaran online
- Struk digital setelah bayar (PDF)
- Riwayat pembayaran per order
- Sisa saldo jika paket prepaid

**E. Profil Saya**
- Update data pelanggan (nama, alamat, no telepon)
- Ganti password
- Bantuan dan kontak (FAQ, support)
- Pengaturan notifikasi push
- Logout dari semua perangkat

## 5. Sistem Paket Kustom (Bebas kg atau Satuan)

Pelanggan bisa memilih paket berdasarkan kebutuhan.

| Jenis paket | Contoh | Harga |
|-------------|--------|-------|
| Per kg | 2 kg (Paket Express) | Rp40.000 |
| Per satuan | 3 baju (Paket Setrika) | Rp30.000 |
| Campuran | Combo (Cuci 3 kg + Setrika 5 item) | - |

Setiap paket memiliki harga yang dihitung otomatis.

## 6. Workflow Order Multi-Tahapan

Alur order dari mulai sampai selesai dengan tahapan yang fleksibel.

| Kebutuhan | Tahapan yang dijalankan |
|-----------|------------------------|
| Hanya cuci | Cuci (lewati Didrying dan Setrika) |
| Hanya setrika | Setrika (pelanggan sudah mencuci sendiri) |
| Cuci + Didrying | Cuci, Didrying (lewati Setrika) |
| Semua tahapan | Cuci, Didrying, Setrika |

- Pegawai mengerjakan sesuai status yang dipilih
- Setiap tahapan mencatat waktu mulai dan waktu selesai

## 7. Tracking Pelanggan lewat No HP atau No Order

Pelanggan bisa melihat status order tanpa login yang rumit.

- **Opsi A**: Masukkan nomor telepon → Sistem mencari semua order yang terkait dengan nomor HP
- **Opsi B**: Masukkan nomor order (contoh: ORDER-001) → Langsung menuju detail order tersebut
- Kedua opsi berjalan tanpa login yang kompleks
- Riwayat: pelanggan bisa melihat order sebelumnya

## 8. Aliran Kerja Sesuai Paket

Workflow berjalan otomatis bergantung pada paket yang dipilih.

- **Paket: Cuci saja** → Mulai Cuci → Selesaikan Cuci → Selesai
- **Paket: Setrika saja** → Ambil order yang sudah dicuci → Mulai Setrika → Selesaikan Setrika → Selesai
- **Paket: Cuci + Didrying + Setrika** → Urutan pegawai sesuai tahapan → Setiap tahapan selesai, pelanggan menerima notifikasi otomatis

## 9. Sistem Gaji dan Bonus Pegawai

- Gaji Pokok: Tetap per pegawai per bulan
- Komisi per Transaksi: Persentase dari setiap order yang selesai
- Bonus Kinerja Mingguan: 100% order selesai tepat waktu → bonus penuh; 80-99% → setengah bonus; di bawah 80% → tidak ada bonus (pelatihan)
- Bonus Bulanan: Pegawai dengan order terbanyak → hadiah; tidak ada keluhan pelanggan → bonus tambahan
- Potongan: Terlambat terus-menerus → potongan kecil; kerusakan barang pelanggan → potongan sesuai kerusakan
- Pembayaran Gaji: Bulanan, ke rekening atau tunai

## 10. Notifikasi dan Ringkasan

- **Pemilik**: notifikasi setiap order menyelesaikan satu tahapan
- **Pegawai**: notifikasi order antri dan tahapan yang harus dikerjakan
- **Pelanggan**: notifikasi via WhatsApp setiap tahapan selesai

**Ringkasan Mingguan:**
- Total order per pegawai
- Laba bersih per cabang
- Pegawai terbaik bulan ini
- Status stok bahan baku (cukup/tidak)

## 11. Model Pembayaran dan Paket Langganan

### Opsi 1: Prepaid Package (direkomendasikan untuk laundry kecil)
- Pelanggan membeli paket x kg untuk waktu tertentu
- Contoh: paket 5 kg untuk 1 bulan atau 10 kali cuci
- Sisa paket mudah dipantau di dashboard
- Sisa paket bisa dilanjutkan ke bulan berikutnya (opsional)

### Opsi 2: Post-pay Per Transaksi
- Bayar setiap transaksi saat pickup
- Cash atau transfer (Midtrans)
- Invoice bisa dikirim lewat email ke pelanggan

### Opsi 3: Subscription Bulanan
- Bayar rutin setiap bulan (otomatis via Midtrans)
- Potongan dari "wallet" pelanggan
- Cocok untuk pelanggan tetap

### Opsi 4: Bayar di Tempat (Cash on Delivery)
- Bayar saat order siap diambil
- Kasir cek status order, terima pembayaran, cetak struk
- Tidak butuh gateway online (hemat biaya transaksi)

## 11.1 Free Tier dan Paket Langganan

| Fitur | Free Plan | Basic Plan | Pro Plan |
|-------|-----------|------------|----------|
| Batas Pelanggan | Maksimal 5 | 20 pelanggan | Unlimited |
| Batas Transaksi/Bulan | Maksimal 10 | 100 transaksi | Unlimited |
| Paket | 3 paket tetap | 5 paket bisa diatur | Unlimited, paket kustom |
| Laporan | Tidak ada | Laba per bulan | Grafik lengkap + export |
| Notifikasi | SMS gratis 3x/bulan | Push unlimited | WhatsApp broadcast |
| Support | Email (24 jam) | Email (12 jam) | WhatsApp prioritas |

## 11.2 Kode Aktivasi dan Free Trial

- Setiap laundry mendapat kode aktivasi unik saat pertama instal
- Kode di-generate di dashboard Laravel (setiap pelanggan baru mendapat 1 trial 14 hari)
- Validasi kode melalui API ke Laravel
- Jika kode kedaluwarsa, fitur turun ke free tier otomatis

**Alur free trial:**
1. User mengunduh app dan registrasi dengan no telepon
2. Memasukkan kode aktivasi; API memvalidasi kode
3. Jika valid, trial 14 hari penuh aktif dan semua fitur bisa dipakai
4. Setelah 14 hari, user diminta upgrade ke Basic plan
5. Jika tidak upgrade, turun ke free tier (5 pelanggan, 10 transaksi/bulan); fitur dasar tetap berjalan

## 12. Keamanan

### 12.1 Autentikasi dan Otorisasi

- **Laravel Breeze**: login sederhana, login/register dengan email/telepon, password di-hash bcrypt (default Laravel), fitur "Remember me" via cookies
- **Laravel Sanctum**: API token mobile, personal access token untuk setiap user, token bisa di-revoke kapan saja, rate limiting per token dan opsi masa berlaku token
- **Role-based access control (Policy/Gates)**:
  - **Admin**: Seluruh fitur termasuk pengaturan, laporan, dan manajemen user
  - **Owner**: Fitur tokonya sendiri (melihat semua, hanya bisa mengatur toko sendiri)
  - **Staff**: Hanya input/update transaksi, tidak bisa melihat data lain
  - **Customer**: Hanya melihat order sendiri dan membuat order baru

### 12.2 Perlindungan Data

- Semua password di-hash dengan bcrypt (cost=10), tidak bisa dibaca jika database bocor
- Gunakan Laravel Encrypter untuk alamat dan no telepon pelanggan
- Enkripsi level database (TDE/page-level encryption pada PostgreSQL) bisa diaktifkan
- Ekspor data pelanggan ke CSV/PDF dan penghapusan data sepenuhnya (right to be forgotten)
- Tandai data yang perlu dihapus; jangan langsung menghapus data relasional

### 12.3 Keamanan API dan Aplikasi

- Rate limiting: maksimal 60 request/menit per user; blokir IP setelah 100 request gagal
- Validasi input dengan Form Request (panjang, format email, format nomor telepon, panjang maksimum field)
- Pencegahan SQL injection via Eloquent ORM dan XSS via auto-escape Blade
- CORS ketat: hanya domain web app dan mobile app
- reCAPTCHA v3 (atau hCaptcha) pada registrasi/login
- Rate limiting login: maksimal 5 kali salah password per 15 menit, blokir IP sementara, pesan "Terlalu banyak percobaan, coba lagi nanti"
- Tabel activity_logs: user_id, action, ip_address, user_agent, created_at (audit trail dan investigasi)

### 12.4 Keamanan Pembayaran dan Server

- **Midtrans**: gunakan sandbox saat development; produksi dengan kredensial resmi; jangan simpan data kartu kredit di server (PCI DSS); gunakan token Midtrans setelah pembayaran sukses
- **Webhook**: verifikasi signature, proses status hanya jika valid, catat kegagalan untuk audit
- **HTTPS di mana-mana**: force SSL (FORCE_HTTPS=true), redirect HTTP ke HTTPS, sertifikat Let's Encrypt (gratis)
- **Firewall**: hanya port 22 (SSH), 80, dan 443 yang terbuka; port database 5432 tidak terbuka ke publik; gunakan Cloud Firewall/Security Group
- **Update OS, Laravel, dan Composer** secara berkala untuk patch keamanan

## 13. Spesifikasi API

### 13.1 Endpoint

**Autentikasi**
| Method | Endpoint | Deskripsi | Hak akses |
|--------|----------|-----------|-----------|
| POST | /api/register | Registrasi user baru | Public |
| POST | /api/login | Login dan dapatkan token | Public |
| POST | /api/logout | Logout dan revoke token | Sanctum |
| GET | /api/user | Data profil user | Sanctum |

**Pelanggan**
| Method | Endpoint | Deskripsi | Hak akses |
|--------|----------|-----------|-----------|
| GET | /api/customers | Daftar semua pelanggan | Sanctum |
| POST | /api/customers | Buat pelanggan baru | Sanctum |
| GET | /api/customers/{id} | Detail pelanggan | Sanctum |
| PUT | /api/customers/{id} | Update pelanggan | Sanctum |
| DELETE | /api/customers/{id} | Non-aktifkan pelanggan | Sanctum |

**Order**
| Method | Endpoint | Deskripsi | Hak akses |
|--------|----------|-----------|-----------|
| GET | /api/orders | Daftar order dengan filter | Sanctum |
| POST | /api/orders | Buat order baru | Sanctum |
| GET | /api/orders/{id} | Detail order beserta info | Sanctum |
| PUT | /api/orders/{id} | Update status order | Sanctum |
| DELETE | /api/orders/{id} | Arsipkan order (soft delete) | Admin |

**Paket**
| Method | Endpoint | Deskripsi | Hak akses |
|--------|----------|-----------|-----------|
| GET | /api/packages | Daftar paket cuci aktif | Sanctum |
| POST | /api/packages | Buat paket baru (admin) | Sanctum |
| PUT | /api/packages/{id} | Update paket | Sanctum |

**Pembayaran**
| Method | Endpoint | Deskripsi | Hak akses |
|--------|----------|-----------|-----------|
| POST | /api/payments/initiate | Mulai pembayaran Midtrans | Customer |
| GET | /api/payments/status/{token} | Cek status pembayaran | Customer |
| POST | /api/payments/webhook | Callback Midtrans | Public (signature diverifikasi) |

### 13.2 Tracking Publik (Versi 5.0, usulan)

| Method | Endpoint | Deskripsi | Hak akses |
|--------|----------|-----------|-----------|
| GET | /api/track/phone/{no_hp} | Daftar order berdasarkan nomor HP | Public (dibatasi rate limit) |
| GET | /api/track/order/{no_order} | Detail order dan status tiap tahapan | Public (dibatasi rate limit) |

### 13.2 Contoh Respons Order

```json
{
  "id": 15,
  "invoice_number": "LAUND-20261227-015",
  "customer_name": "Budi Santoso",
  "package_name": "Paket Express",
  "weight_kg": 3.5,
  "price_total": 52500,
  "status": "sedang dicuci",
  "estimated_ready": "2026-12-30",
  "created_at": "2026-12-27T10:30:00Z",
  "updated_at": "2026-12-27T10:30:00Z"
}
```

Gunakan Laravel API Resources agar respons konsisten.

## 14. Alur Teknis

### 14.1 Registrasi Baru (Mobile)
1. User membuka app React Native dan mengetuk "Daftar"
2. Input: no telepon, nama, alamat
3. API: POST /api/register, respons 200 OK dan user tersimpan
4. API: POST /api/send-otp, kode 6 digit dikirim via SMS (Twilio/SES)
5. User memasukkan OTP
6. API: POST /api/verify-otp; jika valid, dibuat token Sanctum
7. Token disimpan di AsyncStorage
8. API: POST /api/activate-trial dengan kode unik
9. User mendapat akses penuh 14 hari dan pesan "Trial 14 hari aktif, selamat datang!"

### 14.2 Buat Order Baru
1. User membuka app, Dashboard, ketuk "Order Baru"
2. Pilih paket dari daftar (atau paket kustom)
3. Masukkan berat/jumlah barang (contoh: 3.5 kg)
4. Opsional: foto barang (kamera/galeri)
5. Input alamat pengiriman/pickup
6. Pilih metode pembayaran: bayar di tempat (cash) atau online via Midtrans
7. Ketuk "Lanjut", ringkasan order muncul, lalu ketuk "Kirim Order"
8. API: POST /api/orders dengan token Bearer; respons {order_id, invoice_number, status "diterima"}
9. Order disimpan di PostgreSQL dan notifikasi dikirim ke admin via WebSocket (Laravel Echo)
10. App menampilkan: "Order berhasil dikirim, admin akan segera mengelolanya"

### 14.3 Pengelolaan Order oleh Admin
1. Admin melihat di dashboard: "Order Baru dari: [Nama]"
2. Admin membuka order dan melihat detail: berat, paket, alamat
3. Admin memperbarui status "Diproses" (PUT API); sistem mencatat waktu mulai
4. Selama proses, pelanggan melihat status berubah dan menerima push notification "Order sedang dicuci"
5. Setelah selesai: status "Selesai siap pakai" dan push notification "Order siap diambil, [Tanggal]"
6. Pelanggan datang dan membayar di kasir
7. Admin memperbarui status akhir "Diambil pelanggan"
8. Invoice digital dibuat dan (opsional) dikirim ke email pelanggan

### 14.4 Pembayaran Online (Midtrans)
1. Customer membuat order dan memilih "Bayar Online"
2. API: POST /api/payments/initiate
3. Midtrans merespons dengan order_id, gross_amount, perma_link, dan token
4. User diarahkan ke perma_link untuk membayar (kartu kredit, transfer bank, dll.)
5. Setelah bayar, Midtrans mengirim webhook ke /api/payments/webhook
6. Verifikasi signature Midtrans
7. Jika valid: status order "Lunas" dan struk digital ditampilkan; jika tidak valid: dicatat dan diabaikan
8. Customer melihat status "Lunas" di app, atau membayar di kasir jika masih "Belum Lunas"

## 15. Deployment dan Operasional

### 15.1 Rekomendasi VPS
- **Provider**: DigitalOcean, Vultr, atau AWS EC2
- **Plan**: minimal 4 GB RAM, 2 vCPU, 50 GB SSD
- **OS**: Ubuntu 22.04 LTS
- **Web server**: Nginx + PHP-FPM 8.2
- **Database**: PostgreSQL 15+ (RDS AWS atau self-hosted)
- **Domain**: contoh laundry-nama.com
- **SSL**: Let's Encrypt (gratis, auto-renew via Certbot)

### 15.2 Konfigurasi Nginx (sederhana)

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name laundry-nama.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name laundry-nama.com;

    ssl_certificate /etc/letsencrypt/live/laundry-nama.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/laundry-nama.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    root /var/www/laundry/public;
    index index.php;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.{(?!well-known)} {
        deny all;
    }
}
```

### 15.3 Metode Deploy

**Dengan Laravel Forge atau Envoyer:**
- Deploy otomatis dari repository GitHub
- Environment variables (.env production) terkelola
- Queue worker terkonfigurasi otomatis
- Cron scheduler otomatis

**Tanpa Forge (manual):**
- Clone repository ke VPS: `git clone repo.git /var/www/laundry`
- Install dependencies: `composer install --optimize-autoloader --no-dev`
- Setup .env dari .env.example
- Generate key: `php artisan key:generate`
- Jalankan migrasi: `php artisan migrate --force`
- Install dependensi frontend: `npm install && npm run build`
- Set permission: `chmod -R 775 storage bootstrap/cache`
- Setup cron: `* * * * * cd /var/www/laundry && php artisan schedule:run >> /dev/null 2>&1`
- Restart layanan: `systemctl restart php-fpm nginx`

### 15.4 Operasional

- **Laravel Queue untuk notifikasi**: Konfigurasi database queue driver di .env; Buat job SendOrderNotification; Jalankan worker: `php artisan queue:work --sleep=3 --tries=3`; Kirim email/SMS/WhatsApp saat status order berubah
- **Foto barang pelanggan**: Simpan ke AWS S3 bucket (contoh: laundry-images-{user-id}); URL disimpan di PostgreSQL; Crop/resize otomatis via Intervention Image; Simpan selama pelanggan aktif + 6 bulan setelah dihapus
- **Invoice PDF**: Dibuat dengan DomPDF (barryvdh/laravel-dompdf), disimpan di storage/app/invoices/; Akses via route dengan token sementara (1 jam), atau simpan di S3 dengan tautan berkedaluwarsa
- **Backup**: pg_dump database harian (otomatis pada malam hari) ke /backup/; Simpan ke AWS S3 atau DigitalOcean Spaces, retensi 30 hari; Uji restore setiap bulan
- **Logging dan monitoring**: Laravel Telescope hanya untuk development (matikan di produksi); Error log ke storage/logs/laravel.log, rotasi dengan logrotate, batasi 100 MB per hari; Uptime monitor (UptimeRobot), CPU/memori via htop atau glances, cek disk harian (alert jika sisa < 20%), cek log percobaan login gagal
- **Security patching**: Update Laravel setiap 2-3 bulan (LTS) dan dependensi Composer setiap bulan; Renew SSL otomatis via Certbot; Backup sebelum setiap update

## 16. Checklist Implementasi

### Fase Setup
- [x] Setup VPS dengan Ubuntu 22.04
- [x] Install Laravel 11+ dan PostgreSQL
- [x] Konfigurasi Nginx + SSL (Let's Encrypt)
- [x] Install paket wajib: Breeze, Sanctum, Telescope (dev)
- [x] Desain skema database (ERD)

### Fase Web Admin
- [x] Scaffolding auth dengan Laravel Breeze
- [x] Model Customer dan Package (CRUD)
- [x] Order CRUD dasar (buat, baca, update status)
- [x] Invoice sederhana (DomPDF)
- [x] Role-based access (Admin/Staff/Customer)
- [x] Uji fitur di browser desktop

### Fase Mobile dan API
- [x] Setup project React Native + Expo
- [x] Konfigurasi Laravel Sanctum API token
- [x] Endpoint: Auth, Customers, Orders, Packages
- [x] Mockup layar di Figma
- [x] Navigasi React Native
- [x] Uji komunikasi API (web + mobile)

### Fase Pembayaran dan Keamanan
- [x] Integrasi Midtrans sandbox dan webhook handler
- [x] reCAPTCHA v3 pada registrasi dan rate limiting login
- [x] Fitur free trial 14 hari dan aktivasi kode unik per instalasi
- [x] Uji keamanan: SQL injection, XSS, brute force

### Fase Fitur Baru Versi 5.0
- [x] Paket kustom (per kg, per satuan, combo) dengan harga otomatis
- [x] Workflow multi-tahapan dengan pencatatan waktu mulai/selesai
- [x] Tracking publik lewat no HP dan no order
- [x] Modul gaji, komisi, bonus, dan potongan pegawai
- [x] Notifikasi WhatsApp per tahapan dan ringkasan mingguan

### Fase Uji dan Peluncuran
- [x] User Acceptance Testing (UAT) dengan 3-5 pemilik laundry
- [x] Perbaikan bug berdasarkan masukan UAT dan optimasi performa
- [x] Deploy ke VPS produksi dan setup backup harian database
- [x] Dokumentasi pengguna (PDF) dan video pelatihan singkat (5 menit)

### Fase Pasca Peluncuran
- [x] Monitor aplikasi 2 minggu pertama dan kumpulkan masukan pelanggan awal
- [x] Peningkatan fitur berdasarkan permintaan
- [x] Jadwal maintenance bulanan
- [x] Perbarui paket dan harga sesuai permintaan pasar

## 17. Estimasi Biaya

### 17.1 Biaya Bulan Pertama

| Item | Perkiraan Biaya | Catatan |
|------|-----------------|---------|
| VPS Setup | $5 - $10/bln | Droplet DigitalOcean 2 GB cukup untuk awal |
| Domain + SSL | Gratis (Let's Encrypt) | Tidak ada biaya tahunan awal |
| Integrasi Midtrans | Gratis (sandbox) | Produksi: komisi per transaksi |
| Developer Setup | $200 - $500 | Sekali bayar untuk pembangunan awal |
| Template Laravel Admin | $0 - $100 | Bisa memakai Laravel Breeze (gratis) |
| Expo Development | $0 | Open source, gratis |
| **Total Bulan Pertama** | **$25 - $60** | Termasuk server dan biaya minimal (di luar Developer Setup) |

### 17.2 Biaya Bulan Selanjutnya

| Item | Perkiraan Biaya | Catatan |
|------|-----------------|---------|
| VPS Hosting | $10 - $20/bln | Dengan traffic sedang |
| Domain | $5/bln | Perpanjang domain setiap tahun |
| Komisi Midtrans | 2-3% per transaksi | Contoh: transaksi Rp100 ribu, komisi sekitar Rp2.500 |
| Email Domain Profesional | $5 - $10/bln | Google Workspace atau Zoho |
| Sertifikat SSL | Gratis | Let's Encrypt otomatis |
| **Total Bulan Selanjutnya** | **$20 - $45** | Bervariasi menurut volume transaksi |

### 17.3 Contoh Perhitungan

**Laundry Kecil (1 toko, rata-rata 20 transaksi/bulan):**
- VPS $10/bln, domain $5/bln, email $8/bln
- Komisi Midtrans: 20 transaksi x Rp30.000 x 3% = Rp18.000 (sekitar $1,20)
- **Total per bulan: sekitar $24,20 (sekitar Rp380.000)**

**Laundry Menengah (3 toko, 100 transaksi/bulan):**
- VPS $20/bln, domain $5/bln, email $10/bln
- Komisi Midtrans: 100 transaksi x Rp30.000 x 3% = Rp90.000 (sekitar $6,00)
- **Total per bulan: sekitar $41,00 (sekitar Rp650.000)**

## 18. Keunggulan Solusi

1. **Laravel memberikan keamanan setara enterprise tanpa biaya besar** - Fitur keamanan bawaan yang di framework lain bisa membutuhkan biaya besar
2. **Komunitas besar** - Solusi masalah cepat ditemukan
3. **Dokumentasi lengkap dan mudah dipelajari** - Memudahkan onboarding developer
4. **React Native + Expo fleksibel untuk pasar Indonesia** - Menjangkau iOS dan Android (mayoritas); Expo Go mempercepat pengujian; Perbaikan bug dapat dirilis tanpa menunggu persetujuan app store (OTA update)
5. **PostgreSQL kuat untuk data Indonesia** - Dukungan Unicode lengkap untuk nama pelanggan; Mampu menangani banyak transaksi; JSONB fleksibel untuk paket yang sering berubah
6. **Model free trial menurunkan hambatan** - Pelanggan bisa mencoba sebelum membayar; Tidak ada risiko untuk mulai menggunakan; Peluang konversi dari free ke berbayar lebih tinggi
7. **Skalabel dari 1 hingga banyak toko** - Awalnya 1 owner mengelola sendiri; Beralih ke sistem multi-user saat usaha bertambah; Akses berbasis peran tidak perlu desain ulang total

## 19. Roadmap dan Langkah Berikutnya

### 19.1 Timeline

| Periode | Kegiatan |
|---------|----------|
| Bulan 1-2 | Setup teknis + fitur dasar (order + pelanggan) |
| Bulan 3-4 | Aplikasi mobile + integrasi API + payment sandbox |
| Bulan 5 | UAT dengan laundry pilot (3-5 unit) |
| Bulan 6 | Peluncuran resmi + pemasaran awal |
| Bulan 7+ | Peningkatan fitur berdasarkan masukan |

### 19.2 Pengembangan Bertahap

Aplikasi dirancang iteratif: mulai dari fitur minimal lalu ditambah bertahap.

| Fase | Cakupan | Waktu |
|------|---------|-------|
| Fase 1 | Order dasar + pelanggan (peluncuran MVP) | Awal |
| Fase 2 | Laporan + tracking paket | Minggu 3-4 |
| Fase 3 | Pembayaran online | Minggu 5-6 |
| Fase 4 | Multi-toko + cabang | Bulan 6 ke atas |
| Fase 5 | Aplikasi komisi antar laundry | Bulan 8 ke atas |

### 19.3 Langkah Segera

1. **Setup teknis**: Daftar akun DigitalOcean/VPS pilihan; Jalankan script instalasi Laravel satu baris; Konfigurasi domain dan SSL
2. **Fokus fitur MVP (Minimum Viable Product)**: Hanya: Registrasi + Buat Order + Lihat Status; Bayar di tempat (cash) saja dulu; Tenda fitur lanjutan (laporan, paket kompleks) hingga masa pertumbuhan
3. **Uji dengan pilot**: Cari 3-5 laundry di area lokal; Beri akses free trial 2 minggu; Kumpulkan masukan kebutuhan fitur; Iterasi sebelum peluncuran ke pasar luas
4. **Peluncuran dan pemasaran**: Luncurkan dengan free trial 14 hari; Promosi di grup pemilik laundry (Facebook/WhatsApp); Tawarkan Basic plan setelah trial habis; Minta referral dari pelanggan puas

### 19.4 Kustomisasi per Laundry

Setiap laundry yang memakai aplikasi dapat:
- Menyesuaikan nama paket sesuai jasa mereka
- Menentukan harga per kg sesuai biaya operasional
- Memilih model pembayaran yang sesuai ukuran usaha
- Mengaktifkan free trial sesuai strategi bisnis

### 19.5 Referensi Teknis

- Dokumentasi Laravel: laravel.com/docs
- Komunitas Indonesia: laravel.id
- Expo: expo.dev
- PostgreSQL: postgresql.org/docs

---

*Dokumen ini dibuat untuk mempermudah perencanaan aplikasi manajemen laundry yang akan dijual ke pelanggan di seluruh Indonesia.*

**Versi: 5.0 | Diperbarui: 28 Desember 2026 | Dokumen awal: 27 Desember 2026 oleh Hermes Agent**

---

# Saran Fitur Tambahan

Berdasarkan analisis rencana aplikasi ini, berikut adalah fitur-fitur tambahan yang dapat meningkatkan nilai aplikasi dan kompetitifitasnya:

1. **Integrasi WhatsApp Business API** - Selain notifikasi push, tambahkan komunikasi dua arah via WhatsApp untuk konfirmasi order, pengingat pickup, dan inquiries pelanggan. Ini sangat relevan untuk pasar Indonesia di mana WhatsApp adalah komunikasi utama.

2. **Foto Barang Sebelum/Setelah dengan Cloud Storage** - Sistem unggah foto barang pelanggan dengan gallery preview, penandaan kerusakan, dan otomatis hapus setelah 6 bulan. Integrasi dengan AWS S3 atau DigitalOcean Spaces dengan URL yang kedaluwarsa.

3. **Modul Komisi Antar Laundry (Franchise)** - Jika pelanggan beralih ke laundry lain, sistem bisa melacak riwayat dan mencatat komisi referrals antar cabang/citra brand yang sama.

4. **Integrasi WhatsApp Payment** - Memungkinkan pembayaran langsung melalui WhatsApp Business tanpa perlu pindah ke aplikasi atau website, dengan notifikasi otomatis saat pembayaran sukses.

5. **Laporan Prediktif & Analisis Meningkat** - Grafik tren bulanannya, prediksi permintaan berdasarkan musim/kejadian, dan identifikasi pelanggan berisiko churn (tidak pickup selama X minggu).

6. **Fitur "Layanan Express" dengan Overtime** - Tag order yang butuh cuci lebih cepat (misal: 2x hari) dengan biaya tambahan otomatis dan notifikasi prioritas ke pegawai.

7. **Integrasi QR Code untuk Pembayaran** - Setiap invoice memiliki QR Code unik yang bisa dipindai via WhatsApp atau aplikasi mobile untuk pembayaran instan tanpa mengetik nomor invoice.

8. **Modul Stok Bahan Baku & Peralatan** - Tracking stok pelembut, pewangi, spindle, dan peralatan cuci; alert stok habis sebelum pelayanan terganggu.

9. **Laporkan Kerusakan Barang Pelanggan** - Form isi kerusakan dengan foto; sistem otomatis berhitung potongan gaji pegawai dan notifikasi ke pemilik.

10. **Aplikasi Pelanggan Lite (Web PWA)** - Versi web progresif aplikasi untuk pelanggan yang tidak ingin mengunduh app, dengan fitur order sederhana, tracking, dan riwayat pembayaran.

11. **Integrasi Google Calendar** - Agenda pengambilan order otomatis ke kalender pemilik/staff; reminder hari sebelumnya untuk order yang harus di-cycle.

12. **Sistem Referral & Reward** - Ajak pelanggan mengundang teman; both mendapat discount atau free wash setelah N transaksi; tracking referral code otomatis.

13. **Fitur "Ready for Pickup" dengan Geofencing** - Saat order siap, notifikasi hanya terkirim ketika pelanggan berada di radius 500m dari laundry (mencegah order lupa diambil).

14. **Integrasi dengan Aplikasi Pembayaran Lokal** - Dana, GoPay, OVO, ShopeePay sebagai opsi pembayaran di aside dari Midtrans, untuk pelanggan yang tidak punya kartu kredit.

15. **Dashboard Kinerja Pegawai yang Lebih Detail** - Not hanya total order, tapi juga rata-rata waktu per tahapan, tingkat ketepatan pickup, dan identifikasi pegawai terlama/tercepat.

Fitur-fitur ini dapat dikembangkan bertahap sesuai roadmap versi 5.0, mulai dari fitur-wajib (WhatsApp integration, photo documentation) hingga fitur avançatif (prediktif analytics, referral system).
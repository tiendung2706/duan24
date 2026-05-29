 # Panduan Deployment Laravel ke cPanel
 
## Struktur Folder di cPanel (Root di public_html/nama_project/public/)
 
Upload seluruh folder proyek ke cPanel dengan struktur:
 
 ```
 /home/username/
└── ecommerce_project2/      <- Upload seluruh folder proyek
    ├── .htaccess             <- REDIRECT KE PUBLIC (sudah dibuat)
    ├── app/
    ├── bootstrap/
    ├── config/
    ├── database/
    ├── public/               <- DOCUMENT ROOT
    │   ├── build/
    │   ├── css/
    │   ├── images/
    │   ├── js/
    │   ├── storage -> ../storage/app/public
    │   ├── .htaccess
    │   └── index.php
    ├── resources/
    ├── routes/
    ├── storage/
    ├── vendor/
    ├── .env
    └── artisan
```

## Konfigurasi Domain di cPanel

Di cPanel > Domains atau Subdomains, set Document Root ke:
```
public_html/ecommerce_project2/public
```

ATAU jika tidak bisa ubah document root, file `.htaccess` di root proyek akan otomatis redirect ke folder `public/`.

## Langkah-langkah Deployment

### 1. Persiapan Lokal (Sebelum Upload)

```bash
# Build assets untuk production
npm run build

# Hapus file development
del public\hot (Windows)

# Install dependencies production only
composer install --optimize-autoloader --no-dev
```

### 2. Upload ke cPanel

**Via File Manager:**
1. Zip seluruh folder `ecommerce_project2`
2. Upload ke `public_html/`
3. Extract

**Via FTP:**
1. Upload seluruh folder ke `public_html/ecommerce_project2/`

### 3. Konfigurasi Database

1. Buat database baru di cPanel > MySQL Databases
2. Buat user database dan assign ke database dengan ALL PRIVILEGES
3. Edit `.env` di folder proyek:

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://your-domain.com

DB_HOST=localhost
DB_DATABASE=cpaneluser_dbname
DB_USERNAME=cpaneluser_dbuser
DB_PASSWORD=your_password
```

### 4. Set Permission

Via File Manager atau SSH:

```bash
chmod -R 755 ecommerce_project2/
chmod -R 775 ecommerce_project2/storage/
chmod -R 775 ecommerce_project2/bootstrap/cache/
```

### 5. Jalankan Deployment Script

Akses via browser:
```
https://your-domain.com/deploy.php?key=munirjayaabadi2024deploy
```

Untuk migrasi database:
```
https://your-domain.com/deploy.php?key=munirjayaabadi2024deploy&migrate=yes
```

### 6. Buat Storage Link (Jika belum ada)

Via SSH:
```bash
cd /home/username/public_html/ecommerce_project2
php artisan storage:link
```

Atau script deploy.php sudah otomatis menjalankan ini.

## Troubleshooting

### Error 500 Internal Server Error
- Periksa permission folder storage dan bootstrap/cache (harus 775)
- Periksa error log di `storage/logs/laravel.log`
- Pastikan APP_DEBUG=false di production

### Gambar/Assets Tidak Muncul
- Pastikan storage link sudah dibuat
- Periksa APP_URL di .env harus sesuai domain

### CSS/JS Tidak Load
- Pastikan folder `public/build/` sudah ter-upload
- Hapus file `public/hot` jika ada

### Session/Cache Error
- Akses deploy.php untuk clear cache
- Atau hapus manual file di `storage/framework/cache/`

## File yang HARUS DIHAPUS Setelah Deployment

- `public/deploy.php`
- `public/clear_cache.php`

## Checklist Production

- [ ] APP_DEBUG=false
- [ ] APP_ENV=production
- [ ] APP_URL sesuai domain
- [ ] Hapus file deploy.php
- [ ] Storage permission 775
- [ ] Midtrans production keys (jika sudah live)
*** End of File
     ├── .htaccess
     ├── index.php          <- PERLU DIMODIFIKASI!
     ├── favicon.ico
     └── ...
 ```
 
 ## Langkah-langkah Deployment
 
 ### 1. Persiapan Lokal (Sebelum Upload)
 
 ```bash
 # Build assets untuk production
 npm run build
 
 # Hapus file development
 del public\hot (Windows) atau rm public/hot (Linux/Mac)
 
 # Optimize untuk production
 composer install --optimize-autoloader --no-dev
 ```
 
 ### 2. Upload ke cPanel
 
 **Opsi A: Upload via File Manager**
 1. Zip seluruh folder proyek
 2. Upload ke cPanel dan extract
 3. Pindahkan file sesuai struktur di atas
 
 **Opsi B: Upload via FTP**
 1. Connect ke FTP server
 2. Upload semua file kecuali `public/` ke `laravel_app/`
 3. Upload isi `public/` ke `public_html/`
 
 ### 3. Modifikasi index.php di public_html
 
 Edit file `public_html/index.php` menjadi:
 
 ```php
 <?php
 
 use Illuminate\Http\Request;
 
 define('LARAVEL_START', microtime(true));
 
 // Path ke folder Laravel (sesuaikan dengan struktur Anda)
 $laravelPath = dirname(__DIR__) . '/laravel_app';
 
 // Determine if the application is in maintenance mode...
 if (file_exists($maintenance = $laravelPath.'/storage/framework/maintenance.php')) {
     require $maintenance;
 }
 
 // Register the Composer autoloader...
 require $laravelPath.'/vendor/autoload.php';
 
 // Bootstrap Laravel and handle the request...
 (require_once $laravelPath.'/bootstrap/app.php')
     ->handleRequest(Request::capture());
 ```
 
 ### 4. Konfigurasi Database
 
 1. Buat database baru di cPanel > MySQL Databases
 2. Buat user database dan assign ke database
 3. Update `.env` di `laravel_app/`:
 
 ```env
 DB_HOST=localhost
 DB_DATABASE=cpaneluser_dbname
 DB_USERNAME=cpaneluser_dbuser
 DB_PASSWORD=your_password
 ```
 
 ### 5. Set Permission
 
 Via SSH atau File Manager, set permission:
 
 ```bash
 chmod -R 755 laravel_app/
 chmod -R 775 laravel_app/storage/
 chmod -R 775 laravel_app/bootstrap/cache/
 ```
 
 ### 6. Buat Storage Link
 
 Via SSH:
 ```bash
 cd /home/username/laravel_app
 php artisan storage:link
 ```
 
 Atau manual: buat symbolic link dari `public_html/storage` ke `laravel_app/storage/app/public`
 
 ### 7. Jalankan Migrasi & Optimasi
 
 Via SSH:
 ```bash
 cd /home/username/laravel_app
 php artisan migrate --force
 php artisan config:cache
 php artisan route:cache
 php artisan view:cache
 php artisan optimize
 ```
 
 Atau gunakan file `public_html/deploy.php` (hapus setelah selesai!)
 
 ### 8. Konfigurasi .htaccess (Sudah ada)
 
 File `.htaccess` sudah dikonfigurasi dengan benar untuk:
 - URL rewriting
 - GZIP compression
 - Browser caching
 - Security headers
 
 ## Troubleshooting
 
 ### Error 500 Internal Server Error
 - Periksa permission folder storage dan bootstrap/cache
 - Periksa error log di `laravel_app/storage/logs/laravel.log`
 - Pastikan APP_DEBUG=false di production
 
 ### Gambar/Assets Tidak Muncul
 - Pastikan storage link sudah dibuat
 - Periksa path di .env (APP_URL harus sesuai domain)
 
 ### Session/Cache Error
 - Jalankan `php artisan config:clear`
 - Hapus semua file di `storage/framework/cache/`
 
 ## File yang HARUS DIHAPUS Setelah Deployment
 
 - `public_html/deploy.php` (jika ada)
 - `public_html/clear_cache.php`
 - `public_html/hot`
 
 ## Checklist Keamanan Production
 
 - [ ] APP_DEBUG=false
 - [ ] APP_ENV=production
 - [ ] Hapus file debug/deploy
 - [ ] Update Midtrans ke production keys
 - [ ] Backup database secara berkala

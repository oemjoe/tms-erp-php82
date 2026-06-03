# ERP TMS

ERP TMS adalah aplikasi internal berbasis Laravel untuk operasional transportasi, procurement, maintenance unit, invoicing, approval, dan administrasi master data.

Project ini sudah disiapkan untuk:
- pengembangan lokal dengan Docker
- staging deployment dengan Docker dan reverse proxy
- manajemen akses berbasis role dan permission

## Cakupan Modul

Modul utama yang terlihat dari route aplikasi:
- Auth dan dashboard
- User, role, permission, dan approval flow
- Master data service, lokasi, unit, brand, model, client/vendor, contract, unit rate, dan MRO item
- Operasional P2H, mechanical inspection, maintenance, maintenance item, daily report, dan unit expired
- Procurement purchase requisition, purchase requisition general, request quotation, purchase order, dan purchase order payment
- Finance dan dokumen proforma invoice, invoice receipt, export PDF, export Excel, QR code, serta audit trail
- Approval dan summary breakdown

## Teknologi

- PHP `8.2`
- Laravel `12`
- MariaDB
- Nginx + PHP-FPM di container aplikasi
- Vite
- Tailwind CSS 4
- Axios

Paket backend penting:
- `spatie/laravel-permission`
- `owen-it/laravel-auditing`
- `maatwebsite/excel`
- `barryvdh/laravel-dompdf`
- `simplesoftwareio/simple-qrcode`
- `yajra/laravel-datatables`

## Struktur Penting

- `routes/web.php` untuk route utama modul
- `docker-compose.tms-erp.yaml` untuk local Docker
- `docker-compose.server155-staging.yml` untuk staging Docker
- `docker/nginx.conf` untuk konfigurasi web server container
- `Dockerfile` untuk build image aplikasi

## Menjalankan Lokal Dengan Docker

Prasyarat:
- Docker Desktop aktif
- file `.env` sudah tersedia dan disesuaikan

Langkah umum:

```powershell
docker compose -f docker-compose.tms-erp.yaml up -d --build
```

Hal yang biasanya perlu dipastikan:
- `APP_URL` mengarah ke host lokal yang dipakai
- koneksi database di `.env` sesuai dengan port MariaDB lokal
- data awal bisa diisi dari dump database jika dibutuhkan

Jika aplikasi belum memiliki data, Anda bisa import dump database secara manual ke MariaDB lokal yang berjalan di container.

## Quick Start Lokal

Langkah ringkas yang biasa dipakai di mesin development:

```powershell
docker compose -f docker-compose.tms-erp.yaml up -d --build
```

Setelah container aktif, cek tiga hal ini:
- aplikasi bisa dibuka dari URL lokal yang dipakai tim
- database lokal bisa diakses dari GUI database
- `.env` sudah mengarah ke port aplikasi dan database yang benar

Jika memakai dump database, lakukan import setelah MariaDB container aktif.

## Konfigurasi Docker Lokal

Komposisi lokal saat ini:
- app dibuild dari `Dockerfile`
- image lokal bernama `tms-erp-app:local-php82`
- web container memakai `docker/nginx.conf`
- MariaDB menggunakan image `mariadb:11.8.6`

File compose memakai env var agar port bisa diatur tanpa mengubah file:
- `APP_FORWARD_PORT`
- `MARIADB_FORWARD_PORT`

## Staging

Compose staging tersedia di `docker-compose.server155-staging.yml`.

Tujuan file ini:
- menjalankan app staging dan MariaDB di server Docker
- memisahkan volume aplikasi dan database
- memudahkan deploy ulang tanpa mengubah source utama aplikasi

Catatan penting:
- kredensial staging tidak disimpan di README
- file catatan internal lokal sebaiknya dipisahkan dari repo

## Deploy Staging Ringkas

Alur staging yang dipakai repo ini:
- build atau siapkan image app PHP 8.2
- jalankan compose staging
- import dump database ke MariaDB staging
- arahkan reverse proxy domain ke container app
- verifikasi login page, koneksi database, dan permission user

Prinsip yang dipakai:
- kredensial sensitif tetap di file lokal atau env server
- database staging tidak dibuka publik tanpa pembatasan akses
- konfigurasi staging dipisahkan dari compose lokal

## Akses Dan Security

- Jangan commit file `.env`
- Jangan commit dump database produksi atau staging
- Jangan commit catatan kredensial internal
- Gunakan `.gitignore` untuk menahan file sensitif dan artefak deploy lokal

## Pengembangan

Perintah yang umum dipakai:

```powershell
composer install
php artisan key:generate
php artisan migrate --force
npm install
npm run build
```

Untuk development non-Docker, project juga menyediakan script:

```powershell
composer run dev
```

## Testing

```powershell
php artisan test
```

## Catatan Repo

README ini menggantikan README bawaan Laravel agar lebih sesuai dengan konteks project ERP TMS. Jika ada modul baru atau perubahan alur deploy, perbarui README ini bersamaan dengan perubahan kode agar repo tetap mudah dipahami developer lain.

## Remote Git

Konvensi remote yang saat ini dipakai:
- `origin` untuk repo aktif yang dipakai push
- `upstream` untuk repo sumber sebelumnya jika masih perlu referensi sinkronisasi

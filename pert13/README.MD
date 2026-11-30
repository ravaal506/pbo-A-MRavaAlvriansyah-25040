# Laporan Praktikum Pemrograman Berbasis Objek
## Pertemuan 13: Membangun REST API dengan Laravel

**Identitas Mahasiswa**

- Nama: Muchamad Rava Alvriansyah
- NPM: 4525210040
- Kelas: A
- Mata Kuliah: Pemrograman Berbasis Objek (PBO)
- Dosen Pengampu: Adi Wahyu Pribadi, S.Si., M.Kom
- Tanggal Praktikum: Kamis, 26 November 2026

---

## A. Tujuan Praktikum

Praktikum ini bertujuan membangun REST API sederhana untuk sistem perpustakaan menggunakan framework Laravel. API mengelola tiga entitas, yaitu **buku**, **anggota**, dan **peminjaman buku**, dengan operasi CRUD (Create, Read, Update, Delete) pada masing-masing entitas.

## B. Persiapan Lingkungan

Perangkat lunak yang diperlukan:

- PHP versi 8.2 atau lebih baru
- Composer
- Node.js beserta NPM
- Database MySQL atau SQLite
- API client (Thunder Client / Postman / Insomnia)

## C. Langkah Instalasi Project

1. Buka terminal, lalu pindah ke direktori project:
   ```bash
   cd example--app
   ```
2. Unduh seluruh library PHP yang dibutuhkan:
   ```bash
   composer install
   ```
3. Buat file konfigurasi `.env` dari templatenya:
   ```bash
   cp .env.example .env
   ```
4. Buat application key:
   ```bash
   php artisan key:generate
   ```
5. Sesuaikan pengaturan database di `.env` (`DB_CONNECTION`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`). Jika memakai MySQL, buat database kosong terlebih dahulu.
6. Bentuk struktur tabel dan isi data awal:
   ```bash
   php artisan migrate --seed
   ```
7. Opsional, pasang dependensi frontend:
   ```bash
   npm install
   ```

## D. Cara Menjalankan Aplikasi

1. Nyalakan server lokal Laravel:
   ```bash
   php artisan serve
   ```
2. Server berjalan di `http://127.0.0.1:8000`, sehingga seluruh endpoint API diawali dengan:
   ```
   http://127.0.0.1:8000/api
   ```
3. Kirim request ke endpoint melalui API client yang dipilih.
4. Opsional, jalankan unit test bawaan:
   ```bash
   php artisan test
   ```

## E. Rancangan Routing API

Seluruh route didefinisikan pada berkas `routes/api.php`.

| Entitas | HTTP Method | URI | Method Controller |
| :--- | :--- | :--- | :--- |
| Buku | GET | `/api/buku/get` | `BukuController@index` |
| Buku | POST | `/api/buku/create` | `BukuController@store` |
| Buku | PATCH | `/api/buku/update/{id}` | `BukuController@update` |
| Buku | DELETE | `/api/buku/delete/{id}` | `BukuController@destroy` |
| Anggota | GET | `/api/anggota/get` | `AnggotaController@index` |
| Anggota | POST | `/api/anggota/create` | `AnggotaController@store` |
| Anggota | PATCH | `/api/anggota/update/{id}` | `AnggotaController@update` |
| Anggota | DELETE | `/api/anggota/delete/{id}` | `AnggotaController@destroy` |
| Peminjaman | GET | `/api/pinjam-buku/get` | `PeminjamanBukuController@index` |
| Peminjaman | POST | `/api/pinjam-buku/create` | `PeminjamanBukuController@store` |
| Peminjaman | PATCH | `/api/pinjam-buku/update/{id}` | `PeminjamanBukuController@update` |
| Peminjaman | DELETE | `/api/pinjam-buku/delete/{id}` | `PeminjamanBukuController@destroy` |

Tampilan berkas route:

![Isi file api.php](../img/after/pert13/api.php.png)

## F. Contoh Request Body

Request POST dan PATCH dikirim dengan header `Content-Type: application/json` dan `Accept: application/json`. Request GET dan DELETE tidak memerlukan body.

### F.1 Buku

**POST `/api/buku/create`**
```json
{
  "judul": "Pemrograman Web dengan Laravel",
  "penulis": "Budi Santoso",
  "penerbit": "Informatika",
  "tahun_terbit": 2023,
  "stok": 10
}
```

**PATCH `/api/buku/update/{id}`** (cukup kirim field yang diubah)
```json
{
  "stok": 8
}
```

### F.2 Anggota

**POST `/api/anggota/create`**
```json
{
  "nama": "Siti Aminah",
  "email": "siti@example.com",
  "no_telepon": "081234567890",
  "alamat": "Jl. Merdeka No. 10, Bekasi"
}
```

**PATCH `/api/anggota/update/{id}`**
```json
{
  "no_telepon": "089876543210"
}
```

### F.3 Peminjaman Buku

**POST `/api/pinjam-buku/create`**
```json
{
  "anggota_id": 1,
  "buku_id": 1,
  "tanggal_pinjam": "2026-11-26",
  "tanggal_kembali": "2026-12-03",
  "status": "dipinjam"
}
```

**PATCH `/api/pinjam-buku/update/{id}`**
```json
{
  "status": "dikembalikan"
}
```

## G. Hasil Pengujian Endpoint

### G.1 Entitas Buku

- **Menampilkan data buku** (`GET /api/buku/get`)

  ![GET Buku](../img/after/pert13/getbuku.png)

- **Menambah buku baru** (`POST /api/buku/create`)

  ![POST Buku](../img/after/pert13/postbuku.png)

- **Mengubah data buku** (`PATCH /api/buku/update/{id}`)

  ![PATCH Buku](../img/after/pert13/patchbuku.png)

- **Menghapus buku** (`DELETE /api/buku/delete/{id}`)

  ![DELETE Buku](../img/after/pert13/deletebuku.png)

### G.2 Entitas Anggota

- **Menampilkan data anggota** (`GET /api/anggota/get`)

  ![GET Anggota](../img/after/pert13/getanggota.png)

- **Menambah anggota baru** (`POST /api/anggota/create`)

  ![POST Anggota](../img/after/pert13/postanggota.png)

- **Mengubah data anggota** (`PATCH /api/anggota/update/{id}`)

  ![PATCH Anggota](../img/after/pert13/patchanggota.png)

- **Menghapus anggota** (`DELETE /api/anggota/delete/{id}`)

  ![DELETE Anggota](../img/after/pert13/deleteanggota.png)

### G.3 Entitas Peminjaman Buku

- **Menampilkan data peminjaman** (`GET /api/pinjam-buku/get`)

  ![GET Pinjam Buku](../img/after/pert13/getpinjambuku.png)

- **Mencatat peminjaman baru** (`POST /api/pinjam-buku/create`)

  ![POST Pinjam Buku](../img/after/pert13/postpinjambuku.png)

- **Mengubah data peminjaman** (`PATCH /api/pinjam-buku/update/{id}`)

  ![PATCH Pinjam Buku](../img/after/pert13/patchpinjambuku.png)

- **Menghapus data peminjaman** (`DELETE /api/pinjam-buku/delete/{id}`)

  ![DELETE Pinjam Buku](../img/after/pert13/deletepinjambuku.png)

## H. Kendala dan Kesimpulan

### Kendala yang Dihadapi

1. **Request PATCH/POST tidak terbaca atau muncul redirect.** Hal ini terjadi karena header `Accept: application/json` belum diatur di API client, sehingga Laravel mengembalikan halaman HTML, bukan JSON. Masalah teratasi setelah header ditambahkan.
2. **Error koneksi database saat `php artisan migrate`.** Penyebabnya adalah konfigurasi `DB_*` pada `.env` belum sesuai atau database belum dibuat. Setelah konfigurasi diperbaiki, migrasi berjalan normal.
3. **Error foreign key pada data peminjaman.** Request gagal ketika `anggota_id` atau `buku_id` merujuk ke data yang belum ada. Solusinya adalah memastikan data buku dan anggota sudah terisi (melalui seeder atau POST) sebelum membuat peminjaman.

### Kesimpulan

Dalam praktikum ini REST API perpustakaan berhasil dibangun dengan Laravel. API mencakup tiga entitas (buku, anggota, peminjaman) dengan operasi CRUD lengkap. Routing di `routes/api.php`, controller, migrasi, dan seeder membuat struktur aplikasi rapi dan mudah dikembangkan. Hasil pengujian di API client menunjukkan seluruh endpoint berjalan sesuai yang diharapkan.

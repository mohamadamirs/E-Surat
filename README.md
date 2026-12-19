<div align="center">

# 📨 E-Surat SMK Karya Bhakti Brebes

### Sistem Manajemen Surat Masuk, Surat Keluar & Disposisi Digital dengan Validasi Kepala Sekolah

[![Laravel](https://img.shields.io/badge/Laravel-12.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net)
[![MySQL](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com)
[![Bootstrap](https://img.shields.io/badge/AdminLTE%20%2B%20Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white)](https://adminlte.io)
[![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)]()

<p>
  <a href="#daftar-isi">Daftar Isi</a> •
  <a href="#tentang">Tentang</a> •
  <a href="#fitur">Fitur</a> •
  <a href="#peran">Peran</a> •
  <a href="#alur">Alur Kerja</a> •
  <a href="#screenshot">Screenshot</a> •
  <a href="#instalasi">Instalasi</a>
</p>

</div>

---

<a id="daftar-isi"></a>
## 🗂️ Daftar Isi

- [📌 Tentang Proyek](#tentang)
- [✨ Fitur Utama](#fitur)
- [👥 Peran & Hak Akses](#peran)
- [🔄 Alur Kerja Disposisi & Validasi](#alur)
- [🗄️ Struktur Data](#data)
- [🔔 Notifikasi WhatsApp (Opsional)](#whatsapp)
- [🛠️ Teknologi](#teknologi)
- [🖼️ Screenshot Aplikasi](#screenshot)
- [🚀 Instalasi & Menjalankan](#instalasi)
- [🔑 Akun Demo (Seeder)](#akun)
- [💡 Catatan & Troubleshooting](#catatan)

---

<a id="tentang"></a>
## 📌 Tentang Proyek

**E-Surat** adalah aplikasi arsip dan tata kelola surat digital untuk **SMK Karya Bhakti Brebes**. Aplikasi ini mendigitalisasi alur administrasi persuratan: **Sekretaris** mencatat surat masuk dan surat keluar, membuat **disposisi** surat masuk kepada **Kepala Sekolah**, lalu **Kepala** memvalidasi disposisi tersebut (setuju, tolak, atau revisi). Setiap perubahan status dapat dikirimkan sebagai **notifikasi WhatsApp otomatis** ke pihak terkait.

> [!TIP]
> Form tambah/edit surat dan edit profil dimuat dalam **modal interaktif (AJAX)** tanpa berpindah halaman, sehingga pengelolaan arsip terasa cepat dan ringkas.

> [!NOTE]
> Data yang tampil pada screenshot adalah **data dummy lokal** untuk pratinjau/portofolio. Seeder bawaan repositori hanya membuat 3 akun demo (Admin, Sekretaris, Kepala).

---

<a id="fitur"></a>
## ✨ Fitur Utama

| Fitur | Deskripsi | Pengguna |
|---|---|---|
| 🔐 **Autentikasi & Role** | Login dengan 3 peran (`admin`, `sekretaris`, `kepala`) dan middleware `CheckRole` | Semua |
| 📊 **Dashboard Statistik** | Ringkasan jumlah surat masuk/keluar, disposisi menunggu/divalidasi, pengguna, dan aktivitas terakhir | Semua |
| 📥 **CRUD Surat Masuk** | Tambah, lihat detail, edit, hapus surat masuk + unggah dokumen (PDF/DOC/DOCX maks. 5MB) via modal AJAX | Sekretaris & Admin |
| ➡️ **Disposisi Surat** | Sekretaris meneruskan surat masuk ke Kepala dengan catatan disposisi | Sekretaris |
| ✅ **Validasi Kepala** | Kepala menyetujui, menolak, atau meminta revisi disposisi dengan catatan revisi | Kepala |
| 🕘 **Riwayat Validasi** | Daftar disposisi yang sudah divalidasi + hapus massal data riwayat | Kepala |
| 📤 **CRUD Surat Keluar** | Tambah, edit, hapus surat keluar + unggah dokumen via modal AJAX | Sekretaris & Admin |
| 📂 **Lihat Surat Keluar** | Kepala dapat melihat daftar dan detail surat keluar | Kepala |
| 👥 **Manajemen Pengguna** | Admin mengelola akun pengguna (nama, email, role, nomor HP, jenis kelamin) | Admin |
| 👤 **Profil Interaktif** | Halaman profil dengan modal ubah informasi & ubah password, serta unggah foto profil | Semua |
| 🔔 **Notifikasi WhatsApp** | Notifikasi otomatis ke Kepala saat disposisi baru & ke Sekretaris saat status validasi berubah | Opsional (butuh API key) |

---

<a id="peran"></a>
## 👥 Peran & Hak Akses

<details open>
<summary><b>👑 Admin</b> — Manajemen pengguna & pemantauan sistem</summary>

<br>

- Melihat **dashboard** berisi total pengguna, total surat masuk, total surat keluar, rincian jumlah per peran, dan daftar pengguna terbaru.
- Mengelola **pengguna**: tambah, edit, hapus (tidak dapat menghapus akun sendiri).
- Dapat mengakses area **Sekretaris** karena route sekretaris menggunakan middleware `role:sekretaris,admin`.
- Mengelola **profil** sendiri (informasi & password).

</details>

<details>
<summary><b>🗂️ Sekretaris</b> — Pengelola arsip surat & pembuat disposisi</summary>

<br>

- Melihat **dashboard** statistik surat masuk, surat keluar, disposisi menunggu, disposisi tervalidasi, serta tabel surat/disposisi terbaru.
- **Surat Masuk**:
  - Tambah surat masuk (nomor surat, tanggal diterima, pengirim, perihal, dokumen).
  - Lihat detail surat masuk beserta status disposisinya.
  - Edit dan hapus surat masuk (dokumen lama otomatis dihapus dari storage).
  - Form tambah/edit dimuat dalam **modal AJAX**.
- **Disposisi**:
  - Membuat disposisi surat masuk ke Kepala Sekolah dengan catatan.
  - Mengirim **notifikasi WhatsApp** ke nomor HP Kepala (jika dikonfigurasi).
- **Surat Keluar**:
  - CRUD surat keluar (nomor surat, tanggal surat, tujuan, perihal, dokumen) melalui modal AJAX.
- Mengelola **profil** sendiri.

</details>

<details>
<summary><b>🎖️ Kepala Sekolah</b> — Validator disposisi & pemantau surat</summary>

<br>

- Melihat **dashboard** ringkasan disposisi: menunggu, disetujui, ditolak, revisi, disposisi mendesak, dan aktivitas validasi terakhir.
- **Validasi**:
  - Melihat daftar disposisi berstatus `Menunggu` yang ditujukan kepadanya.
  - Melihat detail surat masuk & disposisi.
  - **Setujui** → status `Disetujui` + `tanggal_validasi`.
  - **Tolak** → status `Ditolak` + `tanggal_validasi`.
  - **Revisi** → status `Revisi` + `catatan_revisi` (minimal 10 karakter) + `tanggal_validasi`.
  - Setiap aksi mengirim notifikasi WhatsApp ke Sekretaris (jika dikonfigurasi).
- **Riwayat**: melihat semua disposisi yang sudah divalidasi (`Disetujui`, `Ditolak`, `Revisi`) dan **menghapus massal** riwayat yang dipilih.
- Melihat daftar dan detail **surat keluar**.
- Mengelola **profil** sendiri.

</details>

**Status disposisi:**

| Status | Arti |
|---|---|
| 🟡 `Menunggu` | Disposisi baru dibuat Sekretaris, belum divalidasi Kepala |
| 🟢 `Disetujui` | Kepala menyetujui disposisi |
| 🔴 `Ditolak` | Kepala menolak disposisi |
| 🟠 `Revisi` | Kepala meminta revisi disertai catatan revisi |

---

<a id="alur"></a>
## 🔄 Alur Kerja Disposisi & Validasi

```mermaid
flowchart TD
    A["Sekretaris mencatat Surat Masuk + unggah dokumen"] --> B["Sekretaris membuat Disposisi ke Kepala + catatan"]
    B --> C["Status awal: Menunggu"]
    C --> D["Notifikasi WhatsApp ke Kepala (opsional)"]
    D --> E{"Kepala memvalidasi"}
    E -->|Setujui| F["Status: Disetujui + tanggal validasi"]
    E -->|Tolak| G["Status: Ditolak + tanggal validasi"]
    E -->|Revisi| H["Status: Revisi + catatan revisi"]
    F --> I["Notifikasi WhatsApp ke Sekretaris (opsional)"]
    G --> I
    H --> I
    F --> J["Tercatat di Riwayat Validasi"]
    G --> J
    H --> J
    K["Sekretaris mengelola Surat Keluar"] --> L["Kepala dapat melihat daftar & detail Surat Keluar"]
```

**Aturan penting:**
- Hanya Kepala yang ditugaskan pada disposisi (`id_kepala`) yang boleh memvalidasi atau melihat detail surat tersebut (selain role yang diizinkan).
- Dokumen surat disimpan di `storage/app/public/dokumen/...` dan diakses melalui symlink `public/storage`.
- Aksi `approve`, `reject`, dan `revise` akan mencatat `tanggal_validasi = now()`.
- Notifikasi WhatsApp dibungkus `try/catch` — jika API key belum diatur, aplikasi tetap berjalan normal dan error hanya dicatat di log.

---

<a id="data"></a>
## 🗄️ Struktur Data

```mermaid
erDiagram
    USERS ||--o{ SURAT_MASUK : "mengelola"
    USERS ||--o{ SURAT_KELUAR : "mengelola"
    USERS ||--o{ DISPOSISI : "membuat (sekretaris)"
    USERS ||--o{ DISPOSISI : "memvalidasi (kepala)"
    SURAT_MASUK ||--o{ DISPOSISI : "memiliki"
```

| Model | Fungsi |
|---|---|
| `User` | Akun pengguna: `name`, `email`, `password`, `role` (`admin`/`kepala`/`sekretaris`), `nomer_hp`, `jenis_kelamin`, `profile_photo_path` |
| `SuratMasuk` | Data surat masuk: nomor surat, tanggal diterima, pengirim, perihal, file dokumen, pengelola |
| `SuratKeluar` | Data surat keluar: nomor surat, tanggal surat, tujuan, perihal, file dokumen, pengelola |
| `Disposisi` | Tindak lanjut surat masuk: catatan, sekretaris, kepala, status validasi, tanggal validasi, catatan revisi |

**Status enum disposisi:** `Menunggu`, `Disetujui`, `Ditolak`, `Revisi`.

---

<a id="whatsapp"></a>
## 🔔 Notifikasi WhatsApp (Opsional)

Notifikasi WhatsApp memakai `App\Services\Whatsapp` dengan konfigurasi di `config/whatsapp.php`:

```env
WA_API_KEY=isi_api_key_gateway_anda
WA_SENDER_NUMBER=628xxxxxxxxxx
WA_API_URL=https://organisasiabk.my.id
```

- **Saat Sekretaris membuat disposisi** → pesan dikirim ke nomor HP Kepala yang dipilih.
- **Saat Kepala approve/reject/revisi** → pesan dikirim ke nomor HP Sekretaris pembuat disposisi.
- Jika variabel `.env` belum diisi, aplikasi **tetap berfungsi penuh** tanpa mengirim notifikasi.

---

<a id="teknologi"></a>
## 🛠️ Teknologi

| Komponen | Keterangan |
|---|---|
| **Framework** | Laravel 12 (PHP 8.2+) |
| **Autentikasi** | Laravel Breeze (custom login redirect berdasarkan role) |
| **Frontend** | Blade + AdminLTE 3 + Bootstrap + jQuery + DataTables + SweetAlert2 |
| **Modal AJAX** | Form surat masuk/keluar & profil dimuat sebagai partial HTML via AJAX |
| **Database** | MySQL / MariaDB (default DB: `e_surat`) |
| **Cache & Session** | Database (`cache`, `cache_locks`, `sessions`) — migration cache table sudah disertakan |
| **Storage** | Laravel Filesystem disk `public` (`storage:link`) untuk dokumen surat & foto profil |
| **Notifikasi** | WhatsApp Gateway (opsional) |

---

<a id="screenshot"></a>
## 🖼️ Screenshot Aplikasi

<details open>
<summary><b>Klik untuk membuka / menutup galeri screenshot</b></summary>

<br>

| Beranda Publik | Dashboard Admin |
|:---:|:---:|
| ![Beranda](docs/screenshots/01-beranda.jpg) | ![Dashboard Admin](docs/screenshots/02-admin-dashboard.jpg) |

| Kelola Surat Masuk (Sekretaris) | Modal Tambah Surat Masuk |
|:---:|:---:|
| ![Surat Masuk](docs/screenshots/03-sekretaris-surat-masuk.jpg) | ![Modal Tambah](docs/screenshots/04-sekretaris-modal-tambah.jpg) |

| Detail Surat Masuk & Disposisi | Kelola Surat Keluar |
|:---:|:---:|
| ![Detail Surat Masuk](docs/screenshots/05-sekretaris-surat-masuk-detail.jpg) | ![Surat Keluar](docs/screenshots/06-sekretaris-surat-keluar.jpg) |

| Validasi Disposisi (Kepala) | Detail Validasi Surat |
|:---:|:---:|
| ![Validasi](docs/screenshots/07-kepala-validasi.jpg) | ![Detail Validasi](docs/screenshots/08-kepala-validasi-detail.jpg) |

</details>

---

<a id="instalasi"></a>
## 🚀 Instalasi & Menjalankan

**Prasyarat:** PHP >= 8.2 (disarankan 8.4), Composer, MySQL/MariaDB, web server (atau `php artisan serve`).

```bash
# 1. Clone repositori
git clone https://github.com/mohamadamirs/E-Surat.git
cd E-Surat

# 2. Install dependency PHP
composer install

# 3. Salin konfigurasi environment & generate key
cp .env.example .env
php artisan key:generate

# 4. Buat database (contoh via CLI)
mysql -u root -e "CREATE DATABASE e_surat;"

# 5. Sesuaikan kredensial di .env
#    DB_DATABASE=e_surat
#    DB_USERNAME=...
#    DB_PASSWORD=...

# 6. Jalankan migrasi + seeder akun demo
php artisan migrate --seed

# 7. Buat symlink storage publik
php artisan storage:link

# 8. Jalankan aplikasi
php artisan serve
```

Aplikasi dapat diakses di `http://127.0.0.1:8000`.

> [!IMPORTANT]
> `.env.example` sudah menggunakan `SESSION_DRIVER=database` dan `CACHE_STORE=database`. Migration tabel `cache` dan `cache_locks` sudah tersedia di repositori sehingga login tidak akan gagal karena tabel cache tidak ditemukan.

> [!TIP]
> Ingin mencoba notifikasi WhatsApp? Tambahkan `WA_API_KEY`, `WA_SENDER_NUMBER`, dan `WA_API_URL` pada `.env` setelah login berhasil.

---

<a id="akun"></a>
## 🔑 Akun Demo (Seeder)

| Peran | Nama | Email | Password |
|---|---|---|---|
| 👑 Admin | Admin | `admin@gmail.com` | `290827-admin` |
| 🗂️ Sekretaris | Hana | `hana@gmail.com` | `290827-sekretaris` |
| 🎖️ Kepala | Amir | `amir@gmail.com` | `290827-kepala` |

> [!NOTE]
> Seeder bawaan hanya membuat akun di atas. Data surat, disposisi, dan dokumen pada screenshot adalah data dummy lokal yang tidak disertakan di repositori.

---

<a id="catatan"></a>
## 💡 Catatan & Troubleshooting

<details>
<summary><b>Klik untuk melihat tips troubleshooting</b></summary>

<br>

- **Login error 500 / tabel cache tidak ditemukan** → jalankan `php artisan migrate` (migration `create_cache_table` sudah tersedia) dan pastikan `CACHE_STORE=database` di `.env`. Alternatif cepat: ubah `CACHE_STORE=file`.
- **Dokumen surat / foto profil tidak tampil** → jalankan `php artisan storage:link`, cek permission `storage/` dan `bootstrap/cache/`.
- **Form modal tidak muncul** → pastikan aset JavaScript di `public/adminlte` termuat dan tidak ada error di console browser.
- **Notifikasi WhatsApp tidak terkirim** → periksa `WA_API_KEY`, `WA_SENDER_NUMBER`, `WA_API_URL` di `.env` dan cek `storage/logs/laravel.log`.
- **Role tidak bisa akses halaman** → pastikan `role` di tabel `users` sesuai (`admin`, `sekretaris`, `kepala`).
- **Tampilan kurang rapi** → pastikan folder `public/adminlte` lengkap dan browser dapat memuat Font Awesome/aset lokal.

</details>

---

<div align="center">

Dibuat dengan ❤️ menggunakan **Laravel 12**

[⬆️ Kembali ke Daftar Isi](#daftar-isi)

</div>

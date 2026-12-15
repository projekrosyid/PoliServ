# Installation Program

**Windows**
```bash
git clone <URL_REPOSITORY>
cd <PoliServ>
py -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
py run.py
```

**Linux**
```bash
git clone <URL_REPOSITORY>
cd <PoliServ>
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 run.py
```

# Running Testing

**Windows & Linux**
```bash
pytest
```

# Sistem Informasi Manajemen Bengkel Berbasis Multi-User

---

## 1. JUDUL PROJECT

**"Bengkelin: Sistem Informasi Manajemen Bengkel dengan Multi-User Management dan Monitoring Transaksi Servis"**

---

## 2. LATAR BELAKANG

Perkembangan teknologi informasi mendorong berbagai bidang usaha untuk mulai menggunakan sistem digital dalam mengelola kegiatan operasionalnya, termasuk usaha bengkel kendaraan bermotor. Dalam kegiatan operasional bengkel, proses pencatatan data pelanggan, kendaraan, layanan servis, mekanik, sparepart, hingga transaksi pembayaran masih sering dilakukan secara manual.

Pengelolaan secara manual dapat menimbulkan berbagai permasalahan, seperti kesulitan mencari riwayat servis pelanggan, kesalahan pencatatan transaksi, ketidaksesuaian stok sparepart, serta kurangnya pemantauan terhadap proses pengerjaan kendaraan.

Selain itu, pembagian tugas antara admin, kasir, dan mekanik membutuhkan sistem pengelolaan hak akses yang jelas agar setiap pengguna dapat menjalankan tugas sesuai tanggung jawabnya.

Oleh karena itu, diperlukan sebuah sistem informasi manajemen bengkel berbasis Python yang dapat mengintegrasikan seluruh proses operasional bengkel, mulai dari pengelolaan pelanggan hingga transaksi pembayaran dan pembuatan laporan.

---

## 3. RUMUSAN MASALAH

Berdasarkan latar belakang tersebut, rumusan masalah dalam project ini adalah:

1. Bagaimana membangun sistem untuk mengelola data pelanggan dan kendaraan secara terstruktur?
2. Bagaimana menerapkan sistem multi-user dengan hak akses Admin, Kasir, dan Mekanik?
3. Bagaimana mengelola proses servis kendaraan mulai dari pendaftaran hingga penyelesaian?
4. Bagaimana mengelola persediaan sparepart agar stok dapat dipantau dengan mudah?
5. Bagaimana mengintegrasikan proses transaksi dan pembayaran dengan biaya jasa serta sparepart?
6. Bagaimana menghasilkan laporan operasional dan pendapatan bengkel berdasarkan periode tertentu?

---

## 4. TUJUAN PROJECT

1. Membangun sistem informasi manajemen bengkel yang terintegrasi.
2. Mempermudah pengelolaan data pelanggan dan kendaraan.
3. Mengimplementasikan sistem hak akses berdasarkan peran pengguna.
4. Mempermudah pencatatan dan pemantauan proses servis kendaraan.
5. Mengelola persediaan sparepart secara terstruktur.
6. Mengintegrasikan proses servis dengan transaksi pembayaran.
7. Menyediakan laporan operasional dan pendapatan bengkel.

---

## 5. SOLUSI YANG DIUSULKAN

### A. Sistem Berbasis Python dengan Arsitektur Modular

**Teknologi Stack:**

- **Backend:** Python 3.x dan Flask
- **Database:** PostgreSQL
- **ORM:** Flask-SQLAlchemy
- **Database Migration:** Flask-Migrate
- **Frontend:** HTML, CSS, JavaScript, Bootstrap
- **Authentication:** Flask-Login
- **Password Security:** Werkzeug Password Hashing
- **Data Processing:** Pandas
- **Testing:** Pytest

### B. Fitur-Fitur Utama

#### 1. Dashboard

Dashboard digunakan untuk menampilkan ringkasan informasi operasional bengkel.

**Informasi yang Ditampilkan:**

- Total pelanggan terdaftar.
- Total kendaraan terdaftar.
- Jumlah servis hari ini.
- Jumlah servis yang sedang dikerjakan.
- Jumlah servis yang telah selesai.
- Total pendapatan bengkel.

#### 2. Login dan Manajemen Pengguna

**Role-Based Access Control:**

**Admin**
- Mengelola akun pengguna.
- Mengatur hak akses pengguna.
- Mengelola seluruh data bengkel.
- Melihat seluruh laporan.
- Memantau transaksi dan aktivitas bengkel.

**Kasir**
- Mengelola data pelanggan dan kendaraan.
- Membuat pesanan servis.
- Mengelola transaksi pembayaran.
- Mencetak nota pembayaran.
- Melihat riwayat transaksi.

**Mekanik**
- Melihat daftar tugas servis.
- Melihat detail kendaraan yang dikerjakan.
- Melihat keluhan pelanggan.
- Memperbarui status pengerjaan servis.
- Melihat riwayat pekerjaan servis.

**Fitur Authentication:**
- Login menggunakan username dan password.
- Logout dari sistem.
- Password hashing.
- Pengaturan hak akses berdasarkan role.
- Mengubah password akun.

#### 3. Manajemen Data Pelanggan

**Fitur:**
- Menambahkan pelanggan.
- Mengedit data pelanggan.
- Menghapus data pelanggan.
- Melihat detail pelanggan.
- Mencari pelanggan.
- Melihat riwayat servis pelanggan.

**Data Pelanggan:**
- ID pelanggan.
- Nama lengkap.
- Nomor telepon.
- Alamat.
- Email.

#### 4. Manajemen Data Kendaraan

**Fitur:**
- Menambahkan kendaraan pelanggan.
- Mengedit data kendaraan.
- Menghapus kendaraan.
- Mencari kendaraan berdasarkan nomor polisi.
- Melihat detail kendaraan.
- Melihat riwayat servis kendaraan.

**Data Kendaraan:**
- ID kendaraan.
- ID pelanggan.
- Nomor polisi.
- Merk dan tipe kendaraan.
- Tahun kendaraan.
- Warna kendaraan.
- Nomor rangka.
- Nomor mesin.

#### 5. Manajemen Data Mekanik

**Fitur:**
- Menambahkan data mekanik.
- Mengedit data mekanik.
- Menghapus data mekanik.
- Melihat daftar mekanik.
- Melihat tugas servis mekanik.
- Memantau pekerjaan mekanik.

**Data Mekanik:**
- ID mekanik.
- Nama mekanik.
- Nomor telepon.
- Alamat.
- Status mekanik.

#### 6. Manajemen Layanan Servis

**Fitur:**
- Menambahkan jenis layanan.
- Mengedit informasi layanan.
- Menghapus layanan.
- Menentukan harga layanan.
- Melihat daftar layanan yang tersedia.

**Contoh Layanan:**
- Ganti oli.
- Servis ringan.
- Servis besar.
- Tune up.
- Perbaikan rem.

#### 7. Manajemen Servis

**Fitur:**
- Membuat pesanan servis.
- Memilih pelanggan.
- Memilih kendaraan.
- Mencatat keluhan kendaraan.
- Memilih jenis layanan.
- Menentukan mekanik.
- Memperbarui status pengerjaan.
- Melihat detail servis.
- Melihat riwayat servis.

**Status Servis:**
- Menunggu.
- Sedang Dikerjakan.
- Selesai.
- Sudah Diambil.
- Dibatalkan.

#### 8. Manajemen Sparepart

**Fitur:**
- Menambahkan data sparepart.
- Mengedit data sparepart.
- Menghapus data sparepart.
- Mengelola jumlah stok.
- Menentukan harga sparepart.
- Mencatat sparepart yang digunakan.
- Memberikan informasi stok menipis.

**Data Sparepart:**
- ID sparepart.
- Nama sparepart.
- Kategori.
- Harga.
- Jumlah stok.
- Stok minimum.

#### 9. Manajemen Transaksi dan Pembayaran

**Fitur:**
- Menghitung biaya jasa servis.
- Menghitung biaya sparepart.
- Menghitung total pembayaran.
- Mencatat pembayaran pelanggan.
- Mencetak nota pembayaran.
- Melihat riwayat transaksi.

**Metode Pembayaran:**
- Tunai.
- Transfer (pencatatan manual).

**Komponen Transaksi:**
- ID transaksi.
- ID servis.
- Total biaya jasa.
- Total biaya sparepart.
- Total pembayaran.
- Metode pembayaran.
- Tanggal pembayaran.
- Status pembayaran.

#### 10. Manajemen Laporan

**Jenis Laporan:**
- Laporan pendapatan.
- Laporan transaksi.
- Laporan servis.
- Laporan stok sparepart.
- Laporan berdasarkan periode tanggal.

**Fitur Tambahan:**
- Filter laporan berdasarkan tanggal.
- Menampilkan ringkasan laporan.
- Export laporan ke CSV/Excel.
- Melihat riwayat transaksi.

### C. Struktur Database

Sistem menggunakan PostgreSQL sebagai database utama.

**Tabel yang Digunakan:**

| No. | Nama Tabel | Fungsi |
|---|---|---|
| 1 | users | Menyimpan akun dan role pengguna |
| 2 | pelanggan | Menyimpan data pelanggan |
| 3 | kendaraan | Menyimpan data kendaraan |
| 4 | mekanik | Menyimpan data mekanik |
| 5 | layanan_servis | Menyimpan jenis layanan servis |
| 6 | kategori_sparepart | Menyimpan kategori sparepart |
| 7 | supplier | Menyimpan data supplier |
| 8 | sparepart | Menyimpan data persediaan sparepart |
| 9 | servis | Menyimpan transaksi dan proses servis |
| 10 | detail_servis | Menyimpan detail layanan servis |
| 11 | penggunaan_sparepart | Mencatat sparepart yang digunakan |
| 12 | transaksi | Menyimpan data pembayaran |
| 13 | detail_transaksi | Menyimpan rincian biaya transaksi |

### D. User Interface

Sistem menggunakan antarmuka berbasis web dengan dashboard yang menyesuaikan hak akses masing-masing pengguna.

**Admin Dashboard**
```text
=== BENGKELIN - ADMIN ===

1. Dashboard
2. Manajemen Pengguna
3. Data Pelanggan
4. Data Kendaraan
5. Data Mekanik
6. Layanan Servis
7. Manajemen Servis
8. Manajemen Sparepart
9. Transaksi
10. Laporan
11. Logout
```

**Kasir Dashboard**
```text
=== BENGKELIN - KASIR ===

1. Dashboard
2. Data Pelanggan
3. Data Kendaraan
4. Pesanan Servis
5. Transaksi Pembayaran
6. Cetak Nota
7. Riwayat Transaksi
8. Logout
```

**Mekanik Dashboard**
```text
=== BENGKELIN - MEKANIK ===

1. Dashboard
2. Daftar Tugas Servis
3. Detail Pengerjaan
4. Update Status Servis
5. Riwayat Pekerjaan
6. Logout
```

### E. Workflow System

**Alur Kerja Servis Kendaraan:**

1. Kasir login ke sistem.
2. Kasir memilih atau mendaftarkan pelanggan.
3. Kasir memilih kendaraan yang akan diservis.
4. Kasir mencatat keluhan kendaraan.
5. Kasir memilih layanan servis.
6. Admin atau kasir menentukan mekanik yang bertugas.
7. Mekanik menerima tugas servis.
8. Mekanik melakukan pengerjaan dan memperbarui status servis.
9. Mekanik menyelesaikan pengerjaan kendaraan.
10. Kasir menghitung biaya jasa dan sparepart.
11. Pelanggan melakukan pembayaran.
12. Sistem menyimpan transaksi dan memperbarui stok sparepart.
13. Kasir mencetak nota pembayaran.
14. Admin dapat melihat laporan operasional dan pendapatan bengkel.

---

## 6. MANFAAT PROJECT

### Manfaat Akademis

1. Mengimplementasikan konsep Object-Oriented Programming.
2. Menerapkan konsep database relational menggunakan PostgreSQL.
3. Mempraktikkan pengembangan aplikasi berbasis web menggunakan Flask.
4. Menerapkan sistem autentikasi dan otorisasi pengguna.
5. Memahami implementasi CRUD dan relasi antar tabel.
6. Menerapkan pengujian sistem menggunakan Pytest.

### Manfaat Praktis

1. Mempermudah pengelolaan data pelanggan dan kendaraan.
2. Mempercepat proses administrasi servis.
3. Mempermudah pembagian tugas mekanik.
4. Mengurangi kesalahan pencatatan transaksi.
5. Mempermudah pemantauan stok sparepart.
6. Menyediakan laporan pendapatan dan operasional bengkel.
7. Meningkatkan efisiensi kegiatan operasional bengkel.

---

## 7. TIMELINE PENGEMBANGAN

**Week 1-2:** Perancangan database dan struktur aplikasi.

**Week 3-4:** Implementasi login, manajemen pengguna, dan dashboard.

**Week 5-6:** Implementasi manajemen pelanggan, kendaraan, dan mekanik.

**Week 7-8:** Implementasi layanan servis dan manajemen pesanan servis.

**Week 9-10:** Implementasi manajemen sparepart dan transaksi pembayaran.

**Week 11:** Implementasi laporan operasional dan pendapatan.

**Week 12:** Testing, debugging, dan dokumentasi project.

---

## 8. KRITERIA KEBERHASILAN

1. Sistem dapat mengelola minimal 3 role pengguna (Admin, Kasir, dan Mekanik).
2. Pengguna dapat login dan logout sesuai hak akses.
3. Sistem dapat melakukan CRUD data pelanggan dan kendaraan.
4. Sistem dapat mengelola data mekanik dan layanan servis.
5. Sistem dapat mencatat dan memantau proses pengerjaan servis.
6. Sistem dapat mengelola stok sparepart.
7. Sistem dapat menghitung biaya servis dan transaksi pembayaran.
8. Sistem dapat mencetak nota pembayaran.
9. Sistem dapat menghasilkan laporan pendapatan, transaksi, servis, dan stok.
10. Sistem menggunakan PostgreSQL sebagai database utama.
11. Sistem dapat menjalankan pengujian untuk memastikan fitur berjalan dengan baik.
12. Sistem memiliki tampilan yang mudah digunakan.

---

## 9. PENGEMBANGAN LANJUTAN (Future Enhancement)

1. Integrasi pembayaran digital melalui payment gateway.
2. Pengiriman notifikasi status servis melalui WhatsApp.
3. Sistem booking servis secara online.
4. Pengingat jadwal servis berkala pelanggan.
5. Dashboard statistik pendapatan secara real-time.
6. Integrasi barcode untuk sparepart.
7. Sistem manajemen supplier yang lebih lengkap.
8. Backup database secara otomatis.
9. Pengembangan aplikasi mobile untuk pelanggan.

---

## 10. KESIMPULAN

Project **Bengkelin** merupakan sistem informasi manajemen bengkel yang dirancang untuk membantu mengelola kegiatan operasional bengkel secara terintegrasi. Sistem ini mencakup pengelolaan data pelanggan, kendaraan, mekanik, layanan servis, sparepart, transaksi pembayaran, hingga pembuatan laporan.

Dengan menerapkan sistem multi-user yang terdiri dari Admin, Kasir, dan Mekanik, setiap pengguna dapat menjalankan tugas sesuai tanggung jawab dan hak akses masing-masing.

Penggunaan Python Flask dan PostgreSQL memungkinkan sistem dikembangkan dengan struktur yang modular dan pengelolaan data yang terorganisir. Diharapkan sistem ini dapat meningkatkan efisiensi administrasi, mempermudah pemantauan pengerjaan servis, serta membantu pengelola bengkel dalam mengambil keputusan berdasarkan data.

---

**Disusun oleh:**

- Anggota 1
- Anggota 2
- Anggota 3
- Anggota 4
- Anggota 5
- Anggota 6

**Program Studi:** Informatika

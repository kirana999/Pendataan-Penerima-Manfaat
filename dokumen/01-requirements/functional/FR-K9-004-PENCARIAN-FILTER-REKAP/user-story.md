# User Story: FR-K9-004 — Pencarian, Pemfilteran & Rekapitulasi Pendataan

## 0. Informasi Dokumen

| Atribut | Keterangan |
|---|---|
| ID FR | FR-K9-004 *(kode sementara, menunggu kesepakatan penomoran cluster)* |
| Nama Fitur | Pencarian, Pemfilteran (Masking NIK/No. KK) & Rekapitulasi Agregat |
| Proyek | BMT Connect — Subsistem Pendataan Penerima Manfaat (Baitulmal Tazkia / BMTZ) |
| Prioritas | Must |
| Versi Dokumen | 1.0 |
| Tanggal | 5 Desember 2026 |
| Status | Draft |
| Penyusun | [Nama Anggota] |
| Reviewer | [Nama Reviewer] |
| Acuan SRS | SRS-REQ-05 (SRS Subsistem Pendataan Penerima Manfaat v2.0, 26 November 2026); NFR-PRV-01, NFR-PRF-01, NFR-USB-01 |
| Acuan FR asal | FR-PM-04 v2.0 |
| Dokumen terkait | `bpmn.xml`, `field-validation.md`, `ui-mockup/`, `02-testing/functional/K09-pendataan-penerima-manfaat/FR-K9-004-PENCARIAN-FILTER-REKAP/test-scenario.md` |

## 1. Deskripsi Singkat

Admin Pendataan dapat mencari dan menyaring daftar pemohon bantuan (Perorangan/KK maupun Lembaga) berdasarkan Nama, Nomor Registrasi, atau NIK (4 digit terakhir / 16 digit), serta kategori bantuan, status, dan rentang tanggal pengajuan. NIK dan No. KK pada daftar selalu ditampilkan tersamar. Halaman Rekap Pendataan menampilkan jumlah agregat per kategori, jenis pemohon, status, dan periode tanpa data pribadi dan tanpa nominal bantuan.

## 2. Aktor

| Aktor | Peran |
|---|---|
| Admin Pendataan | Satu-satunya pengguna internal (SRS bagian 2.3, AS-02). Mencari, menyaring, melihat rekap, dan membuka detail pemohon. |
| Sistem BMT Connect | Menjalankan pencarian dan filter, melakukan masking, menghitung agregat, dan mencatat VIEW_DETAIL ke log audit. |

## 3. User Stories

### US-04-01 — Mencari pemohon dengan kata kunci
**Sebagai** Admin Pendataan, **saya ingin** mencari pemohon berdasarkan Nama, Nomor Registrasi, atau NIK **agar** dapat menemukan data yang dibutuhkan dengan cepat.

Kriteria penerimaan:
1. Kotak cari menerima Nama (cocok sebagian, tidak membedakan huruf besar/kecil), Nomor Registrasi, 4 digit terakhir NIK, atau NIK 16 digit penuh *(ASM-04-01, ASM-04-02)*.
2. Hanya pemohon yang cocok yang tampil pada tabel.
3. Jika tidak ada yang cocok, tampil keadaan kosong "Data tidak ditemukan." tanpa galat *(BR-04-07)*.
4. Pencarian berdasarkan No. KK tidak didukung *(BR-04-02, ASM-04-09)*.

### US-04-02 — Menyaring daftar pemohon
**Sebagai** Admin Pendataan, **saya ingin** menyaring daftar berdasarkan Kategori Bantuan, Status, dan Rentang Tanggal **agar** dapat memfokuskan daftar pada kelompok pemohon tertentu.

Kriteria penerimaan:
1. Filter Kategori Bantuan, Status (Diajukan, DitandaiGanda, SiapVerifikasi, DalamVerifikasi, Layak, TidakLayak — sesuai SRS bagian 3.4), dan Rentang Tanggal bersifat opsional.
2. Beberapa filter dan kata kunci yang diisi bersamaan diterapkan sekaligus (logika AND) *(BR-04-03)*.
3. Rentang tanggal dihitung berdasarkan tanggal pengajuan *(BR-04-05, ASM-04-05)*.
4. Daftar dipaginasi 20 baris per halaman dan diurutkan dari pengajuan terbaru *(BR-04-08, ASM-04-07)*.

### US-04-03 — Validasi rentang tanggal
**Sebagai** Admin Pendataan, **saya ingin** sistem menolak rentang tanggal yang terbalik **agar** hasil filter tidak menyesatkan.

Kriteria penerimaan:
1. Jika tanggal akhir sebelum tanggal awal, tampil pesan "Tanggal akhir tidak boleh sebelum tanggal awal." dan pencarian tidak diproses *(BR-04-04)*.
2. Tanggal akhir sama dengan tanggal awal diterima (hasil satu hari).
3. Validasi yang sama berlaku pada halaman Rekap Pendataan.

### US-04-04 — NIK dan No. KK tersamar pada daftar
**Sebagai** Admin Pendataan, **saya ingin** NIK dan No. KK tersamar pada daftar **agar** privasi pemohon terlindungi sesuai UU PDP.

Kriteria penerimaan:
1. Pada tabel daftar, NIK dan No. KK hanya menampilkan 4 digit awal, sisanya tersamar (contoh `3201************`) *(BR-04-06, ASM-04-11)*.
2. Pencarian tetap dilakukan terhadap NIK utuh di basis data meskipun tampilan tersamar.
3. Nilai asli tidak ditemukan pada respons daftar maupun sumber halaman.

### US-04-05 — Melihat rekapitulasi pendataan
**Sebagai** Admin Pendataan, **saya ingin** melihat rekap jumlah pemohon per kategori, jenis pemohon, status, dan periode **agar** dapat memantau kemajuan pendataan.

Kriteria penerimaan:
1. Rekap menampilkan jumlah Perorangan/KK, Lembaga, serta jumlah per status (Diajukan, DitandaiGanda, SiapVerifikasi, DalamVerifikasi, Layak, TidakLayak) untuk tiap kategori bantuan *(BR-04-09)*.
2. Rekap tidak memuat nama, NIK, No. KK, maupun nominal bantuan.
3. Angka rekap sama dengan jumlah hasil daftar pemohon untuk kriteria dan periode yang sama *(BR-04-10)*.
4. Periode dapat dipilih; bila kosong, rekap mencakup seluruh data *(ASM-04-14)*.

### US-04-06 — Membuka detail dari daftar (tercatat audit)
**Sebagai** Admin Pendataan, **saya ingin** membuka detail pemohon dari daftar **agar** dapat melihat data lengkapnya, dan **sebagai** pemilik sistem, **saya ingin** pembukaan detail tercatat **agar** akses data sensitif dapat diaudit.

Kriteria penerimaan:
1. Setiap pembukaan detail pemohon dari daftar mencatat aksi `VIEW_DETAIL` pada log audit *(BR-04-12)*.
2. Pencarian, filter, dan rekap sendiri bersifat baca saja dan tidak mengubah data *(BR-04-11)*.

### US-04-07 — Penanganan kegagalan dan kinerja
**Sebagai** Admin Pendataan, **saya ingin** sistem tetap responsif dan menampilkan pesan yang jelas bila terjadi gangguan **agar** tidak salah membaca data.

Kriteria penerimaan:
1. Pencarian dan rekap selesai dalam 2 detik pada 50.000 rekaman *(BR-04-14, NFR-PRF-01)*.
2. Bila pemuatan gagal, tampil pesan "Data tidak dapat dimuat. Silakan coba lagi." tanpa data parsial dan aplikasi tidak crash *(BR-04-13)*.
3. Filter dan tabel dapat digunakan dengan nyaman pada layar seluler *(NFR-USB-01)*.

## 4. Di Luar Cakupan (Out of Scope)

- Ekspor rekap ke Excel/PDF dan penyimpanan filter favorit (lihat Pertimbangan Masa Depan pada `field-validation.md`).
- Pencarian berdasarkan No. KK.
- Pengubahan data pemohon dari halaman daftar (ditangani FR pendataan terpisah).
- Hasil verifikasi dan penentuan Layak/Tidak Layak (dilakukan Kelompok 10; fitur ini hanya menampilkan statusnya).
- Penerbitan API rekap publik (SRS-REQ-07, termasuk k-anonymity).

## 5. Asumsi

| ID | Asumsi | Dasar | Konfirmasi oleh | Status |
|---|---|---|---|---|
| ASM-04-01 | Pencarian NIK menerima 4 digit terakhir atau NIK 16 digit penuh. | SRS-REQ-05 menyebut "4 digit terakhir NIK"; FR-PM-04 asal menyebut NIK penuh. Keduanya diakomodasi. | Reviewer / Pak Endy | Belum dikonfirmasi |
| ASM-04-02 | Kata kunci dicocokkan ke Nama (sebagian), Nomor Registrasi (sebagian), 4 digit terakhir NIK, dan NIK penuh dengan logika OR. | Menyederhanakan antarmuka (satu kotak cari). | Reviewer | Belum dikonfirmasi |
| ASM-04-05 | Tanggal acuan filter dan rekap adalah tanggal pengajuan. | FR-PM-04 asal, bagian Asumsi. | Reviewer | Belum dikonfirmasi |
| ASM-04-07 | Paginasi 20 baris per halaman, urut tanggal pengajuan terbaru. | Isu Terbuka FR-PM-04; nilai umum. | Reviewer | Belum dikonfirmasi |
| ASM-04-08 | Rekap pada UI tidak memakai k-anonymity. | SRS-REQ-07 menerapkannya hanya pada API publik; rekap UI hanya untuk pengguna internal. | Reviewer | Belum dikonfirmasi |
| ASM-04-09 | Pencarian No. KK tidak didukung. | SRS-REQ-05 hanya menyebut Nama, NIK 4 digit terakhir, dan Nomor Registrasi. | Reviewer | Belum dikonfirmasi |
| ASM-04-11 | Masking menampilkan 4 digit awal dan menyamarkan sisanya dengan `*`, berlaku untuk NIK dan No. KK. | FR-PM-04 asal (contoh `3201************`). | Reviewer | Belum dikonfirmasi |
| ASM-04-14 | Rekap tanpa periode mencakup seluruh data. | Perilaku default yang paling sederhana. | Reviewer | Belum dikonfirmasi |

Daftar asumsi lengkap (termasuk teks pesan dan format) ada di `field-validation.md` bagian 7.

## 6. Ketergantungan

| Ketergantungan | Keterangan |
|---|---|
| FR pendataan pemohon (FR-PM-01 asal) | Sumber data pemohon yang dicari dan direkap. |
| FR-K9-005 (RBAC & Pengelolaan Akun) | Validasi sesi dan otorisasi server untuk semua halaman dan endpoint. |
| FR-UMUM-01 | Autentikasi pengguna. |
| FR sinkronisasi Kel. 10 (FR-PM-07 asal) | Status Layak/Tidak Layak dan kolom status sinkronisasi pada daftar. |
| FR log audit (FR-PM-06 asal) | Pencatatan VIEW_DETAIL. |

## 7. Matriks Keterlacakan (Traceability)

| User Story | SRS | Aturan Bisnis | Proses BPMN | Test Case |
|---|---|---|---|---|
| US-04-01 | SRS-REQ-05 | BR-04-01, 02, 07 | Process_04_Daftar (A_T1–A_T6) | TC-K9-004-001 s.d. 004, 016, 017, 019 |
| US-04-02 | SRS-REQ-05 | BR-04-03, 05, 08 | Process_04_Daftar (A_T1–A_T7) | TC-K9-004-005, 006, 012, 014 |
| US-04-03 | SRS-REQ-05 | BR-04-04 | A_G1, B_G1 | TC-K9-004-009, 010, 015, 018 |
| US-04-04 | NFR-PRV-01 | BR-04-06 | A_T7 | TC-K9-004-024 |
| US-04-05 | SRS-REQ-05 | BR-04-09, 10 | Process_04_Rekap | TC-K9-004-007, 024, 025, 026 |
| US-04-06 | SRS-REQ-05, NFR-AUD-01 | BR-04-11, 12 | A_T8, A_T9 | TC-K9-004-027 |
| US-04-07 | NFR-PRF-01, NFR-USB-01 | BR-04-13, 14 | A_G2, B_G2 | TC-K9-004-020, 021, 028 |

## 8. Riwayat Perubahan

| Versi | Tanggal | Penyusun | Perubahan |
|---|---|---|---|
| 1.0 | 5 Desember 2026 | [Nama Anggota] | Dokumen awal, disusun dari FR-PM-04 v2.0 dan diselaraskan dengan SRS v2.0 (aktor tunggal Admin Pendataan, pencarian NIK 4 digit terakhir, rekap 4 dimensi). |

## 9. Persetujuan (Sign-off)

| Peran | Nama | Tanggal | Tanda Tangan / Persetujuan |
|---|---|---|---|
| Penyusun | [Nama Anggota] | | |
| Reviewer | [Nama Reviewer] | | |
| Penyetuju | [Pak Endy / Dosen] | | |

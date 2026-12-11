# FIELD VALIDATION — FR-PM-01
## Pendataan Pemohon, Susunan Keluarga (1 KK) & Kondisi Ekonomi

**Proyek:** BMT Connect — Subsistem Pendataan Penerima Manfaat (Baitulmal Tazkia / BMTZ)  
**ID Functional Requirement:** FR-PM-01  
**Referensi:** SRS-REQ-02 / BRS-01, Mockup UI-03, Test Scenario TS-PM-01  
**Prioritas:** Must  
**Versi Dokumen:** 1.0

---

## 1. Tujuan

Dokumen ini merinci aturan validasi field pada Formulir Pemohon Baru (UI-03), berdasarkan Functional Requirement FR-PM-01. Validasi mencakup data pemohon, susunan anggota keluarga dalam satu KK, kondisi ekonomi, serta proses penyimpanan.

## 2. Aturan Validasi Field

### 2.1 Jenis Pemohon

| Field | Tipe Input | Ketentuan Validasi |
|---|---|---|
| Jenis Pemohon | Radio / Select | Wajib dipilih: Perorangan/Keluarga atau Lembaga. |
| Kategori Bantuan | Select | Wajib dipilih. |

### 2.2 Data Pemohon Perorangan/Keluarga

| Field | Tipe Input | Ketentuan Validasi | Pesan Validasi |
|---|---|---|---|
| Nama Lengkap | Text Input | Wajib diisi. | Nama lengkap wajib diisi. |
| NIK | Text Input (angka) | Wajib diisi dan harus terdiri dari tepat 16 digit angka. | NIK harus terdiri dari 16 digit angka. |
| Nomor KK | Text Input (angka) | Wajib diisi dan harus terdiri dari tepat 16 digit angka. | Nomor KK wajib diisi 16 digit. |
| Alamat Domisili | Text Area | Wajib diisi. | Alamat domisili wajib diisi. |

### 2.3 Data Pemohon Lembaga

| Field | Tipe Input | Ketentuan Validasi | Pesan Validasi |
|---|---|---|---|
| Nama Lembaga | Text Input | Wajib diisi. | Nama lembaga wajib diisi. |
| Nama Penanggung Jawab | Text Input | Wajib diisi. | Nama penanggung jawab wajib diisi. |
| Nomor Kontak | Text Input | Wajib diisi. | Nomor kontak wajib diisi. |
| NIK | Text Input | Tidak wajib untuk pemohon Lembaga. | — |
| Susunan Anggota Keluarga | Tabel Dinamis | Tidak wajib untuk pemohon Lembaga. | — |

### 2.4 Susunan Anggota Keluarga (1 KK)

| Field | Tipe Input | Ketentuan Validasi |
|---|---|---|
| Nama | Text Input | Ketentuan wajib isi tidak dirinci dalam FR-PM-01. |
| NIK | Text Input (angka) | Jika diisi, harus terdiri dari 16 digit angka. |
| Hubungan Keluarga | Tabel Dinamis / pilihan | Daftar nilai belum dirinci dalam FR-PM-01. |
| Usia | Input | Aturan rentang usia belum ditetapkan dalam FR-PM-01. |
| Status Aktivitas/Pekerjaan | Input | Daftar nilai/format belum dirinci dalam FR-PM-01. |
| Kondisi Kesehatan/Disabilitas | Input | Daftar nilai/format belum dirinci dalam FR-PM-01. |

**Ketentuan tambahan:**
- Susunan anggota keluarga disediakan dalam bentuk tabel dinamis.
- Petugas dapat menambah dan menghapus baris anggota keluarga.
- Batas maksimum jumlah anggota keluarga belum ditetapkan.
- Ketentuan mandatory untuk field anggota selain NIK belum dirinci.

### 2.5 Kondisi Ekonomi

| Field | Tipe Input | Ketentuan Validasi |
|---|---|---|
| Pekerjaan Utama | Form Input | Format mengikuti ketentuan kolom. Detail format dan status wajib isi belum dirinci dalam FR-PM-01. |
| Estimasi Penghasilan Bulanan | Form Input | Format mengikuti ketentuan kolom. Detail format dan status wajib isi belum dirinci dalam FR-PM-01. |
| Jumlah Tanggungan | Form Input | Format mengikuti ketentuan kolom. Detail format dan status wajib isi belum dirinci dalam FR-PM-01. |
| Status Tempat Tinggal | Form Input / Select | Format mengikuti ketentuan kolom. Daftar nilai belum dirinci dalam FR-PM-01. |
| Tujuan Bantuan | Form Input | Format mengikuti ketentuan kolom. Detail format dan status wajib isi belum dirinci dalam FR-PM-01. |

## 3. Validasi Nomor Registrasi

| Komponen | Ketentuan |
|---|---|
| Nomor Registrasi | Dibuat secara otomatis oleh sistem. |
| Format | `BMT-PM-YYYYMM-XXXX` |
| Keunikan | Nomor registrasi harus unik dan tidak boleh duplikat. |
| Aturan urutan `XXXX` | Mekanisme reset bulanan dan batas maksimum urutan belum ditetapkan dalam FR-PM-01. |

## 4. Validasi Saat Penyimpanan

Validasi dijalankan ketika Petugas menekan tombol **Simpan & Cek Duplikasi**.

| Kondisi | Respons Sistem |
|---|---|
| Jenis Pemohon belum dipilih | Sistem menampilkan pesan wajib pilih pada field terkait. |
| Kategori Bantuan belum dipilih | Sistem menampilkan pesan wajib pilih pada field terkait. |
| Field wajib pada pemohon Perorangan/Keluarga kosong | Sistem menampilkan pesan wajib isi pada field terkait. |
| NIK tidak terdiri dari 16 digit angka | Sistem menampilkan pesan: **“NIK harus terdiri dari 16 digit angka.”** |
| Nomor KK kosong atau tidak terdiri dari 16 digit | Sistem menampilkan pesan: **“Nomor KK wajib diisi 16 digit.”** |
| Field wajib pada pemohon Lembaga kosong | Sistem menampilkan pesan wajib isi di bawah field terkait. |
| NIK anggota keluarga tidak terdiri dari 16 digit angka | Validasi gagal pada baris anggota keluarga terkait. |
| Pemohon Lembaga tidak mengisi NIK dan susunan anggota keluarga | Kondisi tersebut tidak menggagalkan validasi karena kedua data tersebut tidak wajib untuk pemohon Lembaga. |
| Seluruh validasi format wajib berhasil | Sistem membuat nomor registrasi, kemudian menjalankan pemeriksaan data ganda melalui FR-PM-02. |

## 5. Ketentuan Tampilan Pesan Validasi

1. Pesan kesalahan ditampilkan langsung di bawah field yang bermasalah (inline validation).
2. Pesan validasi disesuaikan dengan field yang mengalami kesalahan.
3. Jika validasi gagal, Petugas dapat memperbaiki field yang ditandai.
4. Data dilanjutkan ke proses pemeriksaan duplikasi setelah validasi format wajib berhasil.

## 6. Ketentuan Setelah Validasi Berhasil

Setelah validasi berhasil dan proses penyimpanan dijalankan:

1. Sistem menghasilkan nomor registrasi unik dengan format `BMT-PM-YYYYMM-XXXX`.
2. Sistem menjalankan pemeriksaan data ganda melalui FR-PM-02.
3. Data pemohon disimpan dengan status awal **Draft/Diajukan**.
4. Sistem mencatat aktivitas **CREATE** melalui log audit FR-PM-06.

## 7. Referensi Pengujian

| ID Test Case | Validasi yang Dicakup |
|---|---|
| TS-PM01-001 | Penyimpanan pemohon Perorangan/Keluarga valid beserta anggota KK. |
| TS-PM01-002 | Penyimpanan pemohon Lembaga tanpa NIK dan susunan keluarga. |
| TS-PM01-003 | Penambahan dan penghapusan baris anggota keluarga. |
| TS-PM01-004 | NIK mengandung huruf. |
| TS-PM01-005 | Nomor KK kosong. |
| TS-PM01-006 | NIK anggota keluarga tidak valid. |
| TS-PM01-007 | Nama Penanggung Jawab Lembaga kosong. |
| TS-PM01-008 | Pengujian NIK 15, 16, dan 17 digit. |
| TS-PM01-009 | Pengujian Nomor KK 15, 16, dan 17 digit. |
| TS-PM01-010 | Penanganan gangguan basis data saat penyimpanan. |
| TS-PM01-011 | Pemeriksaan kesesuaian data pada basis data dan log audit. |
| TS-PM01-012 | Pemeriksaan keunikan nomor registrasi. |

## 8. Catatan

Dokumen ini hanya memuat aturan yang tercantum atau dapat diturunkan langsung dari FR-PM-01 dan TS-PM-01. Detail yang belum ditentukan—seperti daftar pilihan, batas usia, batas jumlah anggota keluarga, format nomor kontak, serta detail format field kondisi ekonomi—tidak ditambahkan sebagai aturan baru.

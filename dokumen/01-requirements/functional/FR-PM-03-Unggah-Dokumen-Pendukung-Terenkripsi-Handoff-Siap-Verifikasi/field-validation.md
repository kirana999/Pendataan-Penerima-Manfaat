# Spesifikasi Field Validation: FR-PM-03

**Judul Fitur:** Unggah Dokumen Pendukung Terenkripsi & Handoff Siap Verifikasi

**Antarmuka Terkait:** UI-05 (*Detail Pemohon & Dokumen Pendukung Digital*)

**Referensi Dokumen:** FR-PM-03 (v2.0) | SRS-REQ-04 / BRS-03 | Skenario Uji TS-PM-03

**Peran Pengguna:** Admin Pendataan, Staf Operasional

## 1. Tujuan & Prinsip Validasi Sistem

Dokumen ini mendefinisikan aturan validasi medan (*field validation*), batasan data, dan perilaku antarmuka pada **UI-05** untuk memastikan:

1. **Integritas Data & Berkas:** Hanya dokumen dengan format, ukuran, dan metadata yang sah yang diterima dan disimpan oleh sistem ke dalam *object storage* privat terenkripsi (**AES-256**).

2. **Keamanan & Privasi:** Akses pratinjau dokumen terkendali melalui *pre-signed URL* sementara (5 menit) dan tercatat pada log audit (`VIEW_DOC`).

3. **Kelengkapan Handoff:** Transisi status pemohon menjadi `SiapVerifikasi` hanya dapat dilakukan apabila seluruh prasyarat data dan dokumen wajib telah terpenuhi secara utuh.

## 2. Matriks Spesifikasi Field Validation (Komponen Input UI-05)

### 2.1. Field: Jenis Dokumen

* **Label Antarmuka:** Jenis Dokumen

* **Komponen Kontrol UI:** Select (Dropdown)

* **Tipe Data:** Teks / Daftar Pilihan (*Enum*)

* **Sifat:** **Wajib (Mandatory)**

| Parameter Validasi | Aturan Validasi Sistem | Kondisi Valid (Diterima) | Kondisi Tidak Valid (Ditolak) | Respons / Pesan Kesalahan Sistem | 
| ----- | ----- | ----- | ----- | ----- | 
| **Kelengkapan (Required)** | Pengguna wajib memilih salah satu opsi dari daftar yang tersedia sebelum proses unggah dijalankan. | Salah satu opsi dari daftar pilihan terpilih. | Kolom dibiarkan kosong / belum dipilih (`null` atau kosong). | Sistem menolak proses unggah dan menampilkan pesan: *"Jenis dokumen wajib dipilih."* | 
| **Kesesuaian Nilai (Domain)** | Nilai yang dipilih harus sesuai dengan kategori dokumen yang didefinisikan sistem. | `KTP`, `KK`, `SKTM`, `Proposal`, `Lainnya` | Nilai di luar daftar opsi yang ditetapkan sistem. | Sistem menolak input dan menampilkan pesan: *"Jenis dokumen tidak valid."* | 

### 2.2. Field: Keterangan

* **Label Antarmuka:** Keterangan

* **Komponen Kontrol UI:** Text Input

* **Tipe Data:** Teks (*String*)

* **Sifat:** **Wajib Kondisional (Conditionally Mandatory)** — Wajib diisi apabila **Jenis Dokumen** bernilai `"Lainnya"`; opsional untuk jenis dokumen lainnya.

| Parameter Validasi | Aturan Validasi Sistem | Kondisi Valid (Diterima) | Kondisi Tidak Valid (Ditolak) | Respons / Pesan Kesalahan Sistem | 
| ----- | ----- | ----- | ----- | ----- | 
| **Wajib Kondisional** | Apabila `Jenis Dokumen = "Lainnya"`, kolom ini wajib diisi dengan teks bermakna (bukan sekadar spasi kosong). | `Jenis Dokumen = "Lainnya"` dan teks keterangan terisi (setelah spasi di awal/akhir diabaikan). | `Jenis Dokumen = "Lainnya"` dan kolom kosong atau hanya berisi karakter spasi (`"   "`). | Sistem menolak proses unggah dan menampilkan pesan: *"Keterangan wajib diisi untuk jenis dokumen Lainnya."* | 
| **Panjang Karakter** | Apabila kolom diisi, panjang teks harus berada dalam rentang batas karakter yang wajar untuk deskripsi dokumen. | Minimal `3` karakter dan maksimal `255` karakter. | Panjang teks `1–2` karakter atau melebihi `255` karakter. | Sistem menolak input dan menampilkan pesan: *"Keterangan harus terdiri dari 3 hingga 255 karakter."* | 
| **Keamanan Karakter** | Sistem menyaring karakter kontrol berbahaya untuk mencegah gangguan pemrosesan teks. | Huruf, angka, spasi, dan tanda baca standar (`. , - / ( )`). | Karakter kontrol tidak sah atau tag skrip berbahaya. | Sistem menolak input dan menampilkan pesan: *"Keterangan mengandung karakter yang tidak diizinkan."* | 

### 2.3. Field: Berkas

* **Label Antarmuka:** Berkas

* **Komponen Kontrol UI:** File Upload

* **Tipe Data:** Berkas Digital (*Binary File*)

* **Sifat:** **Wajib (Mandatory)**

| Parameter Validasi | Aturan Validasi Sistem | Kondisi Valid (Diterima) | Kondisi Tidak Valid (Ditolak) | Respons / Pesan Kesalahan Sistem | 
| ----- | ----- | ----- | ----- | ----- | 
| **Kelengkapan (Required)** | Pengguna wajib melampirkan sebuah berkas sebelum menekan tombol unggah. | Terdapat 1 berkas yang dipilih pada komponen *File Upload*. | Tidak ada berkas yang dipilih/dilampirkan. | Sistem menolak proses unggah dan menampilkan pesan: *"Berkas dokumen wajib dipilih untuk diunggah."* | 
| **Format Berkas (Tipe & Struktur)** | Sistem hanya menerima berkas dengan format dokumen/gambar standar yang ditentukan, serta memverifikasi keaslian struktur berkas (bukan sekadar nama ekstensi). | Format **PDF** (`.pdf`), **JPG/JPEG** (`.jpg`, `.jpeg`), atau **PNG** (`.png`) dengan struktur isi yang sah. | Format di luar ketentuan (misal: `.docx`, `.xlsx`, `.zip`, `.exe`, `.gif`) atau berkas yang ekstensinya dimanipulasi. | Sistem menolak berkas dan menampilkan pesan eksplisit: *"Format berkas tidak didukung. Hanya menerima format PDF, JPG, atau PNG."* | 
| **Ukuran Minimum (Zero-Byte)** | Sistem menolak berkas kosong atau rusak (*corrupt*) yang tidak memiliki isi data. | Ukuran berkas lebih besar dari `0 byte` (minimal `1 byte`). | Ukuran berkas tepat `0 byte`. | Sistem menolak berkas dan menampilkan pesan eksplisit: *"Berkas kosong (0 byte) tidak dapat diunggah. Silakan pilih berkas yang valid."* | 
| **Ukuran Maksimum (Inklusif 5 MB)** | Batas maksimal ukuran per berkas adalah **5 MB** ($5.242.880\text{ bytes}$), bersifat **inklusif** (tepat 5 MB diterima). | Ukuran berkas $\le 5\text{ MB}$ (tepat `5 MB` diterima). | Ukuran berkas $> 5\text{ MB}$ (melebihi `5 MB` walau selisih 1 byte). | Sistem menolak berkas dan menampilkan pesan eksplisit: *"Ukuran berkas melebihi batas maksimal 5 MB."* | 
| **Validitas Nama Berkas** | Nama berkas tidak boleh melebihi batas panjang sistem atau mengandung karakter navigasi direktori. | Nama berkas standar dengan panjang $\le 255$ karakter. | Nama berkas mengandung karakter direktori (`../`, `\`) atau panjang $> 255$ karakter. | Sistem menolak berkas dan menampilkan pesan: *"Nama berkas tidak valid."* | 

## 3. Matriks Validasi Aksi & Status Sistem (UI-05)

Selain validasi pada komponen input form, sistem menerapkan aturan validasi pada interaksi pratinjau dokumen dan mekanisme *handoff* status pemohon.

### 3.1. Komponen: Pratinjau Dokumen

* **Komponen Kontrol UI:** Link / Viewer (*Pratinjau*) pada setiap baris dokumen yang telah tersimpan.

| Parameter Validasi | Aturan Validasi Sistem | Kondisi Sukses | Kondisi Gagal / Pengecualian | Respons Sistem | 
| ----- | ----- | ----- | ----- | ----- | 
| **Privasi Tautan** | Sistem dilarang menyediakan tautan publik permanen untuk mengakses dokumen di *object storage*. | Dokumen hanya dapat dibuka melalui *pre-signed URL* sementara yang dibuat saat tombol pratinjau diklik. | Upaya mengakses dokumen langsung tanpa *pre-signed URL* yang sah. | Akses ditolak oleh penyimpanan privat terenkripsi. | 
| **Masa Berlaku Tautan (TTL)** | *Pre-signed URL* memiliki batas waktu aktif (*Time-To-Live*) tepat **5 menit** (`300 detik`) sejak tautan dibuat. | Dokumen diakses dalam rentang waktu $\le 5\text{ menit}$. | Dokumen diakses setelah melewati waktu `5 menit`. | Tautan otomatis kedaluwarsa (*expired*) dan menampilkan pemberitahuan bahwa sesi pratinjau telah habis. | 
| **Pencatatan Log Audit (Fail-Closed)** | Setiap permintaan pratinjau wajib tercatat sebagai aktivitas `VIEW_DOC` pada log audit (mengacu FR-PM-06) sebelum dokumen ditampilkan. | Log `VIEW_DOC` berhasil dicatat, kemudian dokumen ditampilkan di *viewer*. | Sistem gagal mencatat log audit `VIEW_DOC`. | Sistem membatalkan pembuatan tautan dan menolak menampilkan dokumen (*prinsip fail-closed*). | 

### 3.2. Komponen: Tombol *"Tandai Siap Verifikasi (Kel. 10)"*

* **Komponen Kontrol UI:** Button (`Tandai Siap Verifikasi (Kel. 10)`)

* **Peran yang Diizinkan:** Admin Pendataan, Staf Operasional

#### A. Syarat Kelengkapan (Pre-Condition Aktivasi Tombol)

Sistem secara otomatis mengevaluasi kelengkapan data pemohon setiap kali halaman **UI-05** dimuat atau setelah dokumen baru berhasil diunggah. Tombol hanya berada dalam keadaan **Aktif (Enabled)** apabila **seluruh** kriteria berikut terpenuhi:

1. **Biodata Pemohon Lengkap:** Seluruh data wajib pada profil pemohon telah terisi (mengacu FR-PM-01).

2. **Susunan Keluarga Lengkap:** Data susunan anggota keluarga (KK) telah diisi sesuai ketentuan (mengacu FR-PM-01).

3. **Dokumen Wajib Minimal Lengkap:**

   * Minimal terdapat **1 berkas** dengan jenis `KTP`.

   * Minimal terdapat **1 berkas** dengan jenis `KK`.

   * **Untuk Pemohon Perorangan:** Minimal terdapat **1 berkas** dengan jenis `SKTM`.

   * **Untuk Pemohon Lembaga:** Minimal terdapat **1 berkas** dengan jenis `Proposal` (sebagai pengganti SKTM).

#### B. Matriks Validasi Status & Transisi Handoff

| Kondisi Sistem | Status Tombol di UI-05 | Perilaku & Aturan Transisi Status | 
| ----- | ----- | ----- | 
| **Prasyarat Belum Lengkap** | **Nonaktif (Disabled)** | Tombol tidak dapat diklik oleh petugas. Sistem menahan perubahan status pemohon hingga seluruh biodata, susunan keluarga, dan dokumen wajib terpenuhi. | 
| **Seluruh Prasyarat Lengkap** | **Aktif (Enabled)** | Tombol dapat diklik oleh petugas. Ketika diklik, sistem mengubah status pemohon menjadi `SiapVerifikasi` dan membuka akses penarikan paket data beserta *signed URL* dokumen untuk Kelompok 10 (mengacu FR-PM-07). | 
| **Status Sudah `SiapVerifikasi`** | **Nonaktif / Terkunci** | Sistem mencegah penandaan ulang (*duplicate handoff*) apabila status pemohon sudah berada pada tahap `SiapVerifikasi` atau tahap proses selanjutnya. | 

## 4. Tabel Nilai Batas Pengujian (Boundary Value Analysis)

Tabel ini menjadi acuan baku untuk penyusunan skenario uji (**TS-PM-03**) guna memastikan ketepatan validasi pada titik-titik batas:

| Objek Validasi | Batas Bawah Tidak Valid | Batas Bawah Valid | Batas Atas Valid | Batas Atas Tidak Valid | 
| ----- | ----- | ----- | ----- | ----- | 
| **Ukuran Berkas** | `0 byte` (berkas kosong) | `1 byte` | `5 MB` ($5.242.880\text{ bytes}$) | $> 5\text{ MB}$ ($5.242.881\text{ bytes}$) | 
| **Panjang Keterangan (`Lainnya`)** | `0` karakter / hanya spasi / `2` karakter | `3` karakter | `255` karakter | `256` karakter | 
| **Masa Berlaku Pre-Signed URL** | N/A | `0 detik` (saat dibuat) | `5 menit` (`300 detik`) | `5 menit 1 detik` (`301 detik`) | 
| **Jumlah Unggahan per Jenis Dokumen** | `0` berkas (khusus dokumen wajib) | `1` berkas | Tidak dibatasi (boleh $> 1$ berkas per jenis) | N/A | 

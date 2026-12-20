# User Story Final: FR-PM-03
**Judul Fitur:** Unggah Dokumen Pendukung Terenkripsi & Handoff Siap Verifikasi  
**Proyek:** BMT Connect — Subsistem Pendataan Penerima Manfaat (Baitulmal Tazkia / BMTZ)  
**Referensi Dokumen:** FR-PM-03 (v2.0) | SRS-REQ-04 / BRS-03 | Mockup UI-05 | Skenario Uji TS-PM-03  
**Prioritas:** Must Have  

---

## Ringkasan Fitur
Fitur ini memungkinkan petugas pendataan (Admin Pendataan & Staf Operasional) untuk mengunggah dokumen pendukung milik pemohon ke dalam penyimpanan privat terenkripsi, melakukan pratinjau aman secara sementara, serta menandai berkas pemohon sebagai **Siap Verifikasi** untuk diserahkan (handoff) ke sistem **Kelompok 10** apabila seluruh persyaratan data dan dokumen telah terpenuhi.

---

## Daftar User Story & Acceptance Criteria

### US-PM-03.1: Unggah Dokumen Pendukung dengan Validasi Ketat
* **Sebagai:** Petugas (Admin Pendataan / Staf Operasional)
* **Saya ingin:** Mengunggah dokumen pendukung pemohon dengan validasi format, ukuran, dan kelengkapan metadata secara otomatis
* **Agar:** Hanya berkas yang valid, tidak rusak (*corrupt*), dan sesuai ketentuan yang tersimpan di dalam sistem untuk diproses lebih lanjut.

#### Acceptance Criteria (Kriteria Penerimaan):
1. **Pemilihan Jenis Dokumen:**
   * **Given** petugas berada di halaman *Detail Pemohon & Dokumen Pendukung Digital (UI-05)*,
   * **When** petugas memilih jenis dokumen dari dropdown (`KTP`, `KK`, `SKTM`, `Proposal`, `Lainnya`),
   * **Then** sistem mewajibkan pilihan tersebut terisi sebelum proses unggah dapat dilakukan.
2. **Validasi Kondisi Khusus ("Lainnya"):**
   * **Given** petugas memilih jenis dokumen `Lainnya`,
   * **When** petugas mencoba mengunggah berkas tanpa mengisi kolom *Keterangan*,
   * **Then** sistem menolak proses unggah dan menampilkan pesan kesalahan eksplisit bahwa kolom keterangan wajib diisi.
3. **Validasi Format Berkas:**
   * **Given** petugas memilih berkas untuk diunggah,
   * **When** format berkas bukan `.pdf`, `.jpg`, atau `.png`,
   * **Then** sistem menolak berkas dan menampilkan pesan galat eksplisit bahwa format tidak didukung.
4. **Validasi Ukuran Berkas:**
   * **Given** petugas memilih berkas dengan format yang sesuai,
   * **When** ukuran berkas adalah `0 byte` (berkas kosong) atau melebihi batas maksimal `5 MB` (inklusif, tepat 5 MB diterima),
   * **Then** sistem menolak berkas dan menampilkan pesan galat eksplisit terkait ukuran berkas tidak valid/kosong.
5. **Penyimpanan Terenkripsi & Multi-Unggah:**
   * **Given** berkas lolos seluruh validasi di atas,
   * **When** petugas menekan tombol unggah,
   * **Then** sistem menyimpan berkas ke dalam *object storage* privat dengan enkripsi **AES-256**, dan menampilkan dokumen tersebut pada daftar dokumen pemohon (mendukung unggah lebih dari satu berkas untuk jenis dokumen yang sama, misal: beberapa berkas untuk kategori `Lainnya`).

---

### US-PM-03.2: Pratinjau Dokumen Aman & Audit Trail Privasi
* **Sebagai:** Petugas & Pemilik Data (Pemohon)
* **Saya ingin:** Dokumen yang tersimpan hanya dapat diakses melalui tautan sementara (*pre-signed URL*) dan setiap aksesnya tercatat secara otomatis
* **Agar:** Petugas dapat memeriksa keabsahan berkas secara langsung tanpa mengorbankan keamanan dan privasi data sensitif pemilik data.

#### Acceptance Criteria (Kriteria Penerimaan):
1. **Akses Privat Tanpa URL Publik:**
   * **Given** dokumen telah tersimpan di *object storage*,
   * **When** sistem menyajikan daftar dokumen pada antarmuka,
   * **Then** dokumen tidak memiliki tautan publik permanen yang dapat diakses secara bebas dari luar sistem.
2. **Pembuatan Pre-Signed URL (5 Menit):**
   * **Given** petugas mengklik tombol/tautan *Pratinjau* pada salah satu dokumen di UI-05,
   * **When** sistem memproses permintaan pratinjau,
   * **Then** sistem menghasilkan *pre-signed URL* yang hanya berlaku selama **5 menit** untuk menampilkan berkas.
3. **Kedaluwarsa Tautan:**
   * **Given** *pre-signed URL* telah dibuat,
   * **When** waktu telah melewati batas **5 menit**,
   * **Then** tautan tersebut otomatis kedaluwarsa (*expired*) dan tidak dapat digunakan lagi untuk mengakses dokumen.
4. **Pencatatan Log Audit (`VIEW_DOC`):**
   * **Given** petugas berhasil membuka pratinjau dokumen melalui *pre-signed URL*,
   * **When** dokumen diakses,
   * **Then** sistem wajib mencatat aktivitas `VIEW_DOC` ke dalam log audit (terintegrasi dengan mekanisme *fail-closed* pada FR-PM-06).

---

### US-PM-03.3: Penandaan Status "Siap Verifikasi" (Handoff ke Kelompok 10)
* **Sebagai:** Petugas (Admin Pendataan / Staf Operasional)
* **Saya ingin:** Menandai status pemohon menjadi `SiapVerifikasi` hanya ketika seluruh biodata, susunan keluarga, dan dokumen wajib telah lengkap
* **Agar:** Tim verifikator pada Kelompok 10 hanya menerima paket data pemohon yang sudah utuh dan siap diperiksa.

#### Acceptance Criteria (Kriteria Penerimaan):
1. **Kondisi Tombol Nonaktif (Data Belum Lengkap):**
   * **Given** petugas berada di halaman UI-05,
   * **When** biodata pemohon (FR-PM-01), susunan keluarga (FR-PM-01), atau dokumen wajib minimal (`KTP`, `KK`, serta `SKTM` untuk perorangan / `Proposal` untuk lembaga) belum lengkap,
   * **Then** tombol **"Tandai Siap Verifikasi (Kel. 10)"** berada dalam status nonaktif (*disabled*) dan tidak dapat diklik.
2. **Kondisi Tombol Aktif (Data Lengkap):**
   * **Given** seluruh biodata, susunan keluarga, dan dokumen wajib minimal telah terpenuhi,
   * **When** halaman UI-05 dimuat atau diperbarui setelah unggah dokumen terakhir,
   * **Then** tombol **"Tandai Siap Verifikasi (Kel. 10)"** otomatis berubah menjadi aktif (*enabled*).
3. **Perubahan Status & Kesiapan API Handoff:**
   * **Given** tombol **"Tandai Siap Verifikasi (Kel. 10)"** dalam kondisi aktif,
   * **When** petugas mengklik tombol tersebut,
   * **Then** sistem mengubah status pemohon menjadi `SiapVerifikasi` dan data pemohon beserta *signed URL* dokumen siap ditarik oleh Kelompok 10 melalui API (sesuai FR-PM-07).

---

## Catatan Teknis & Ketergantungan Sistem
* **Ketergantungan:**
  * **FR-PM-01:** Ketersediaan data biodata pemohon dan susunan anggota keluarga.
  * **FR-PM-06:** Integrasi log audit (`VIEW_DOC`) dan penerapan prinsip keamanan *fail-closed* (jika gagal mencatat log, akses dokumen dibatalkan).
  * **FR-PM-07:** Penyediaan *signed URL* pada *payload* `GET` untuk integrasi ke Kelompok 10.
* **Asumsi Bisnis yang Diterapkan:**
  * Batas ukuran berkas `5 MB` bersifat inklusif (berkas berukuran tepat `5.00 MB` diterima).
  * Pemohon kategori **Lembaga** menggunakan dokumen `Proposal` sebagai pengganti `SKTM`.
  * Satu kategori dokumen dapat menampung lebih dari satu berkas.
* **Hal yang Perlu Dikonfirmasi (Open Issues untuk Sprint Berikutnya):**
  * Aturan penghapusan atau penggantian dokumen setelah berkas terunggah, terutama setelah status berubah menjadi `SiapVerifikasi`.
  * Rincian dokumen wajib spesifik tambahan untuk pemohon kategori **Lembaga** (selain KTP penanggung jawab, KK, dan Proposal).
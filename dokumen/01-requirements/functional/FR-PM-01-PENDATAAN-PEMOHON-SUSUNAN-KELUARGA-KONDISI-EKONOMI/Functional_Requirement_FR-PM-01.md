# FUNCTIONAL REQUIREMENT
## FR-PM-01

**Functional Requirement & Test Scenario: FR-PM-01 — Pendataan Pemohon, Susunan Keluarga (1 KK) & Kondisi Ekonomi**

- **Proyek:** BMT Connect — Subsistem Pendataan Penerima Manfaat (Baitulmal Tazkia / BMTZ)
- **Versi FR:** 2.0 (mengacu FR Subsistem Pendataan Penerima Manfaat v2.0, 26 November 2026)
- **Referensi:** SRS-REQ-02 / BRS-01 · Mockup UI-03 · Skenario uji TS-PM-01
- **Prioritas:** Must

---

# BAGIAN A — FUNCTIONAL REQUIREMENT

## 1. Pendahuluan

Dokumen ini merinci FR-PM-01, yaitu pencatatan profil calon penerima manfaat (Perorangan/Kepala Keluarga atau Lembaga), susunan anggota dalam 1 KK, dan indikator sosial-ekonomi awal.

## 2. Deskripsi Fungsional

Sistem mencatat profil lengkap pemohon, rincian anggota keluarga dalam 1 Kartu Keluarga, dan kondisi ekonomi awal dengan nomor registrasi unik otomatis berformat `BMT-PM-YYYYMM-XXXX`. Saat disimpan, sistem memvalidasi format wajib lalu menjalankan pemeriksaan data ganda (FR-PM-02).

## 3. User Stories

- Sebagai Petugas Pendataan, saya ingin mencatat biodata pemohon beserta anggota 1 KK agar kondisi rumah tangga tergambar utuh.
- Sebagai Petugas, saya ingin mendaftarkan pemohon Lembaga tanpa NIK dan susunan keluarga agar sesuai jenis pemohon.
- Sebagai Petugas, saya ingin pesan validasi tampil langsung di bawah kolom bermasalah agar mudah diperbaiki.

## 4. Tampilan Antarmuka Pengguna (UI)

### UI 4.1: Formulir Pemohon Baru (UI-03)

- **Fungsionalitas Utama:** Input data pemohon, susunan anggota 1 KK, dan indikator ekonomi awal.
- **Peran Pengguna:** Admin Pendataan, Staf Operasional (Petugas).
- **Fitur Kunci/Catatan:** Tab "Pemohon Baru"; validasi kolom inline.

| Seksi | Field / Komponen | Tipe / Control | Aturan Validasi |
|---|---|---|---|
| Jenis Pemohon | Jenis Pemohon (Perorangan/Keluarga atau Lembaga) | Radio/Select | Wajib dipilih |
| Jenis Pemohon | Kategori Bantuan | Select | Wajib dipilih |
| Data Perorangan | Nama Lengkap | Text Input | Wajib diisi |
| Data Perorangan | NIK | Text Input (angka) | Wajib; 16 digit angka |
| Data Perorangan | Nomor KK | Text Input (angka) | Wajib; 16 digit angka |
| Data Perorangan | Alamat Domisili | Text Area | Wajib diisi |
| Data Lembaga | Nama Lembaga, Nama Penanggung Jawab, Nomor Kontak | Text Input | Wajib diisi; NIK dan susunan keluarga tidak wajib |
| Susunan Anggota 1 KK | Nama, NIK (16 digit), Hubungan Keluarga, Usia, Status | Tabel dinamis | NIK anggota 16 digit angka |
| Susunan Anggota 1 KK | Aktivitas/Pekerjaan, Kondisi Kesehatan/Disabilitas | Tabel dinamis | — |
| Kondisi Ekonomi | Pekerjaan Utama, Estimasi Penghasilan Bulanan, Jumlah Tanggungan, Status Tempat Tinggal, Tujuan Bantuan | Form | Sesuai format kolom |
| Aksi | Tombol "Simpan & Cek Duplikasi" | Button | Validasi format wajib lalu jalankan FR-PM-02 |

## 5. Aturan Bisnis / Validasi

| Elemen Data / Input | Deskripsi Aturan Bisnis / Validasi | Pesan Kesalahan / Respons | Pelaku |
|---|---|---|---|
| Nomor registrasi | Dibuat otomatis, unik, format `BMT-PM-YYYYMM-XXXX`. | N/A | Sistem |
| NIK | Harus 16 digit angka. | "NIK harus terdiri dari 16 digit angka." | Petugas |
| Nomor KK | Wajib diisi 16 digit; satu rumah tangga diidentifikasi dengan Nomor KK. | "Nomor KK wajib diisi 16 digit." | Petugas |
| Pemohon Lembaga | NIK dan susunan keluarga tidak wajib; Nama Lembaga, Nama Penanggung Jawab, Nomor Kontak wajib. | Pesan wajib diisi di bawah kolom terkait | Petugas |
| Pesan validasi | Ditampilkan langsung di bawah kolom bermasalah. | Sesuai kolom | Sistem |
| Simpan | Setelah validasi lolos, jalankan pemeriksaan data ganda (FR-PM-02); status awal Draft/Diajukan. | N/A | Sistem |

## 6. Persyaratan Non-Fungsional (NFRs)

- **Keamanan:** Data NIK/KK adalah data pribadi (UU PDP); akses dan perubahan dicatat pada log audit (FR-PM-06).
- **Usability:** Formulir responsif; pesan galat inline.
- **Integritas data:** Nomor registrasi unik tanpa duplikasi.

## 7. Ketergantungan

- **FR-PM-02:** pemeriksaan data ganda saat simpan.
- **FR-PM-03:** unggah dokumen dan handoff SiapVerifikasi.
- **FR-PM-06:** pencatatan aksi CREATE/UPDATE.
- **FR-UMUM-01:** autentikasi pengguna.

## 8. Asumsi

- Satu pemohon Perorangan mewakili satu rumah tangga (1 KK).
- Pemohon yang baru disimpan berstatus Draft/Diajukan hingga dokumen wajib lengkap.

## 9. Isu Terbuka

- Format urutan XXXX: apakah di-reset tiap bulan dan berapa batas maksimumnya?
- Daftar nilai tetap untuk Kategori Bantuan, Hubungan Keluarga, dan Status Tempat Tinggal belum dirinci.
- Batas jumlah anggota keluarga dan validasi usia belum ditetapkan.
- Apakah pemohon dapat disimpan sebagai draf tanpa menjalankan cek duplikasi?

## 10. Pertimbangan Masa Depan

- Validasi NIK/KK terhadap layanan kependudukan.
- Impor data massal pemohon.

## 11. Alur / Flowchart

```mermaid
flowchart TD
    A([Petugas buka tab Pemohon Baru]) --> B{Jenis pemohon}
    B -- Perorangan atau Keluarga --> C[Isi Nama, NIK, No KK, Alamat]
    C --> D[Isi Susunan Anggota 1 KK]
    D --> E[Isi Kondisi Ekonomi dan Tujuan Bantuan]
    B -- Lembaga --> F[Isi Nama Lembaga, Penanggung Jawab, Kontak]
    F --> E
    E --> G{Klik Simpan dan Cek Duplikasi}
    G -- Tidak --> E
    G -- Ya --> H{Validasi format wajib}
    H -- Tidak valid --> I[Tampilkan pesan error di bawah kolom]
    I --> E
    H -- Valid --> J[Generate Nomor Registrasi BMT-PM-YYYYMM-XXXX]
    J --> K[Jalankan Pemeriksaan Data Ganda FR-PM-02]
    K --> L[Simpan data, status Draft atau Diajukan]
    L --> M[Catat log audit CREATE]
    M --> N([Selesai])
```

---

*BMT Connect | Functional Requirement FR-PM-01*

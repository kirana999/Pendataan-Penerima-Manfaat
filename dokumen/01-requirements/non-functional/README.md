# Spesifikasi Non-Functional Requirements (NFR) — Subsistem Pendataan Penerima Manfaat (Kelompok 9)

> **Kode Subsistem:** K09-pendataan-penerima-manfaat  
> **Lingkup:** Subsistem Pendataan Penerima Manfaat (Kelompok 9)  
> **Versi Dokumen:** 1.0  
> **Sumber Acuan:** Functional Requirement `FR-UMUM-02` serta `FR-PM-01` s.d. `FR-PM-07` (v2.0)

---

## 1. Tujuan Dokumen

Dokumen induk ini merangkum seluruh spesifikasi *Non-Functional Requirements* (NFR) untuk **Subsistem Pendataan Penerima Manfaat (Kelompok 9)**. Setiap kategori disusun ke dalam subdirektori terpisah dan dipecah per topik/butir untuk memudahkan penelusuran (*traceability*), tinjauan arsitektur, serta penyusunan kasus uji.

Dalam setiap berkas butir NFR, spesifikasi dipisahkan secara tegas menjadi tiga bagian:
1. **Kebutuhan Tercatat di FR:** Spesifikasi eksplisit yang sudah ditetapkan pada Bagian A dokumen FR.
2. **Aturan Bisnis & Nilai Batas Kontekstual:** Parameter teknis, aturan validasi, dan batasan operasi yang mengikat implementasi (termasuk konfirmasi batas dari konteks skenario uji).
3. **Isu Terbuka / Menunggu Penetapan:** Parameter yang belum dikunci angkanya atau masih menunggu keputusan pemangku kepentingan.

---

## 2. Daftar Kategori NFR

| Kode Kategori | Direktori | Fokus Utama | Jumlah Butir |
|---|---|---|---|
| NFR-PPM-K09-001 | `NFR-PPM-K09-001-KEAMANAN/` | Enkripsi dokumen, masking PII (UU PDP), Zero PII & k-anonymity, autentikasi API, dan RBAC server-side | 5 |
| NFR-PPM-K09-002 | `NFR-PPM-K09-002-PERFORMA/` | Waktu respons antarmuka, unggah berkas, pemindaian duplikasi, audit sinkron, dan REST API | 3 |
| NFR-PPM-K09-003 | `NFR-PPM-K09-003-KEGUNAAN/` | Responsivitas desktop/seluler, validasi inline, keadaan kosong, dan pesan galat aman | 3 |
| NFR-PPM-K09-004 | `NFR-PPM-K09-004-AKURASI-DAN-INTEGRITAS/` | Format unik nomor registrasi, ambang kemiripan data ganda, status *read-only* Kel. 10, dan blokir nominal | 3 |
| NFR-PPM-K09-005 | `NFR-PPM-K09-005-KEANDALAN-DAN-KETERSEDIAAN/` | Perilaku *fail-closed* dokumen sensitif, transaksi atomik penyimpanan, dan mode *fail-safe* | 2 |
| NFR-PPM-K09-006 | `NFR-PPM-K09-006-AUDITABILITAS-DAN-INTEROPERABILITAS/` | Jejak audit *immutable* WIB dan standar kontrak JSON REST API `/api/v1` | 2 |

---

## 3. Matriks Ketertelusuran (Traceability Matrix) ke Functional Requirement

| ID Butir NFR | Judul Butir NFR | FR-UMUM-02 | FR-PM-01 | FR-PM-02 | FR-PM-03 | FR-PM-04 | FR-PM-05 | FR-PM-06 | FR-PM-07 |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `NFR-PPM-K09-001-01` | Enkripsi Object Storage & Pre-Signed URL | - | - | - | ✓ | - | - | ✓ | ✓ |
| `NFR-PPM-K09-001-02` | Masking PII & Minimisasi Data (UU PDP) | ✓ | ✓ | ✓ | - | ✓ | - | - | - |
| `NFR-PPM-K09-001-03` | Zero PII & k-Anonymity Rekap Publik | - | - | - | - | ✓ | - | - | ✓ |
| `NFR-PPM-K09-001-04` | Autentikasi & Scope REST API | - | - | - | - | - | - | - | ✓ |
| `NFR-PPM-K09-001-05` | Otorisasi RBAC Server-Side & Manajemen Akun | ✓ | - | - | - | - | ✓ | ✓ | - |
| `NFR-PPM-K09-002-01` | Waktu Respons Beranda & Pencarian Data Besar | ✓ | - | - | - | ✓ | - | - | - |
| `NFR-PPM-K09-002-02` | Performa Unggah Berkas & Pemindaian Duplikasi | - | ✓ | ✓ | ✓ | - | - | - | - |
| `NFR-PPM-K09-002-03` | Performa Penulisan Log Audit & REST API | - | - | - | - | - | - | ✓ | ✓ |
| `NFR-PPM-K09-003-01` | Responsivitas Antarmuka & Navigasi Peran | ✓ | ✓ | - | - | ✓ | ✓ | - | - |
| `NFR-PPM-K09-003-02` | Validasi Inline & Penanganan Keadaan Kosong | ✓ | ✓ | ✓ | ✓ | ✓ | - | - | - |
| `NFR-PPM-K09-003-03` | Kejelasan Pesan Galat & Perlindungan Informasi | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `NFR-PPM-K09-004-01` | Keunikan Nomor Registrasi & Validasi Entitas | - | ✓ | - | ✓ | - | - | - | - |
| `NFR-PPM-K09-004-02` | Akurasi Deteksi Data Ganda & Alasan DitandaiGanda | - | ✓ | ✓ | - | - | - | ✓ | ✓ |
| `NFR-PPM-K09-004-03` | Integritas Siklus Status Read-Only & Pemisahan Nominal | ✓ | - | - | ✓ | ✓ | - | - | ✓ |
| `NFR-PPM-K09-005-01` | Perilaku Fail-Closed Akses Dokumen Sensitif | - | - | - | ✓ | - | - | ✓ | - |
| `NFR-PPM-K09-005-02` | Atomisitas Transaksi & Fail-Safe Gangguan Layanan | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | - | ✓ |
| `NFR-PPM-K09-006-01` | Jejak Audit Append-Only Immutable (UU PDP) | - | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `NFR-PPM-K09-006-02` | Standar Kontrak REST API JSON & Versi Endpoint | - | - | ✓ | ✓ | ✓ | - | ✓ | ✓ |
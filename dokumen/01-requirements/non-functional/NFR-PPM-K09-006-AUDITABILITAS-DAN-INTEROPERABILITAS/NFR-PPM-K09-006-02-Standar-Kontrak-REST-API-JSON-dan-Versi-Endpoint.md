# NFR-PPM-K09-006-02: Standar Kontrak REST API Berbasis JSON dan Versi Endpoint

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-006-02 |
| **Kategori** | Auditabilitas & Interoperabilitas Lintas Subsistem (NFR-PPM-K09-006) |
| **Prioritas** | Kritis (Must) |
| **Sumber FR** | `FR-PM-02` (Bab 5, 7), `FR-PM-03` (Bab 7), `FR-PM-04` (Bab 7), `FR-PM-06` (Bab 5), `FR-PM-07` (Bab 2, 4, 5, 6, 8) |

---

## 1. Kebutuhan Tercatat di FR

- **Format Pertukaran Data Standar (JSON):** Seluruh permintaan berbadan (*request body*), respons sukses, maupun respons galat pada layanan integrasi lintas subsistem wajib menggunakan format pertukaran data **JSON** yang konsisten (`FR-PM-07` Bab 6, 8).
- **Versioning URI Endpoint:** Seluruh antarmuka pemrograman aplikasi lintas subsistem wajib mengadopsi prefiks versi eksplisit **`/api/v1`** untuk menjaga kompatibilitas kontrak antar-subsistem (`FR-PM-07` Bab 4, 6).
- **Keterpaduan Struktur Payload:**
  - `GET /api/v1/beneficiaries/ready-for-verification` hanya mengembalikan daftar pemohon berstatus `SiapVerifikasi`, memuat biodata pemohon, susunan anggota 1 KK, indikator kondisi ekonomi, penanda serta alasan duplikasi (`FR-PM-02`), dan *pre-signed URL* dokumen yang sah (`FR-PM-03`).
  - `PATCH /api/v1/beneficiaries/{reg_no}/verification-status` menerima pembaruan status (`DalamVerifikasi`, `Layak`, `TidakLayak`) beserta catatan verifikator dari Kelompok 10 dan menyinkronkannya ke basis data Kelompok 9.
  - `GET /api/v1/beneficiaries/public-recap` menyediakan statistik agregat per kategori bantuan dan periode untuk Portal Transparansi Publik (Kelompok 12) sesuai kebijakan Zero PII dan *k-anonymity* ≥ 3.

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Ketertelusuran Lintas Subsistem:** Setiap panggilan endpoint integrasi yang berhasil divalidasi wajib menghasilkan rekaman `API_SYNC` yang memuat identitas klien API pemanggil (`FR-PM-07` Bab 5).

## 3. Isu Terbuka / Menunggu Penetapan

- Standar struktur skema payload galat JSON untuk kode respons **400**, **404**, dan **422** belum dibakukan (`FR-PM-07` Bab 9).
- Kebijakan *rate limiting* dan paginasi *cursor* pada endpoint `ready-for-verification` belum ditetapkan dalam kontrak v1 (`FR-PM-07` Bab 9, 10).
# NFR-PPM-K09-004-03: Integritas Siklus Status Read-Only dan Pemisahan Data Nominal

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-004-03 |
| **Kategori** | Akurasi & Integritas Data (NFR-PPM-K09-004) |
| **Prioritas** | Kritis (Must) |
| **Sumber FR** | `FR-UMUM-02` (Bab 4, 5, 8), `FR-PM-03` (Bab 4, 5), `FR-PM-04` (Bab 4, 5), `FR-PM-07` (Bab 4, 5) |

---

## 1. Kebutuhan Tercatat di FR

- **Integritas Status Siklus Hidup Tunggal:** Setiap calon penerima manfaat selalu berada pada tepat satu status siklus hidup yang sah (`Draft`/`Diajukan`, `DitandaiGanda`, `SiapVerifikasi`, `DalamVerifikasi`, `Layak`, `TidakLayak`).
- **Gerbang Kelengkapan Handoff (`SiapVerifikasi`):** Transisi status menjadi `SiapVerifikasi` hanya boleh dilakukan apabila biodata pemohon, susunan keluarga (untuk Perorangan/Keluarga), dan seluruh dokumen pendukung wajib telah lengkap (`FR-PM-03` Bab 5).
- **Sifat *Read-Only* Status Sinkronisasi Kelompok 10:** Status hasil verifikasi yang diterima dari Subsistem Verifikasi Kelayakan (Kelompok 10) melalui `PATCH /api/v1/beneficiaries/{reg_no}/verification-status` — yakni `DalamVerifikasi`, `Layak`, dan `TidakLayak` — wajib ditampilkan secara **read-only** pada seluruh antarmuka Kelompok 9 dan tidak boleh dapat diubah secara manual oleh pengguna internal Kelompok 9 (`FR-UMUM-02` Bab 5).
- **Pemisahan Batas Ruang Lingkup (Blokir Nominal Penyaluran):** Antarmuka Beranda (`FR-UMUM-02`) dan halaman Rekapitulasi Pendataan (`FR-PM-04`) dilarang menampilkan kolom, kartu, maupun angka nominal penyaluran dana (yang merupakan domain subsistem penyaluran).

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Daftar Nilai Status PATCH Valid:** Endpoint `PATCH /api/v1/beneficiaries/{reg_no}/verification-status` hanya menerima tiga nilai status (`DalamVerifikasi`, `Layak`, `TidakLayak`) beserta catatan verifikator; nilai status di luar daftar tersebut (seperti `"Ditolak"` atau `"SiapVerifikasi"`) wajib ditolak dengan galat validasi (`FR-PM-07` Bab 5).

## 3. Isu Terbuka / Menunggu Penetapan

- Aturan transisi status (*state machine*) pada endpoint `PATCH` — apakah pembaruan status dari Kelompok 10 hanya diizinkan apabila status pemohon saat ini berada pada `SiapVerifikasi` atau `DalamVerifikasi` — masih menunggu penetapan (`FR-PM-07` Bab 9).
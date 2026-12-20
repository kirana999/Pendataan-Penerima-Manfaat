# NFR-PPM-K09-002-03: Performa Penulisan Log Audit Sinkron dan Layanan REST API

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-002-03 |
| **Kategori** | Kinerja & Efisiensi Waktu Respons (NFR-PPM-K09-002) |
| **Prioritas** | Tinggi (Should / Must Operasional) |
| **Sumber FR** | `FR-PM-06` (Bab 6, 8), `FR-PM-07` (Bab 6, 10) |

---

## 1. Kebutuhan Tercatat di FR

- **Overhead Penulisan Log Audit:** Karena pencatatan log audit dijalankan secara sinkron (terutama sebelum pemberian *pre-signed URL* dokumen sensitif), penulisan entri log **tidak boleh memperlambat akses pengguna maupun layanan secara signifikan** (`FR-PM-06` Bab 6).
- **Waktu Respons REST API Lintas Subsistem:** Seluruh endpoint REST API (`/api/v1/beneficiaries/ready-for-verification`, `/{reg_no}/verification-status`, dan `/public-recap`) wajib merespons dalam **waktu yang wajar** (`FR-PM-07` Bab 6).

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Konkurensi Pencatatan Log:** Penulisan entri audit dari beberapa pengguna web dan klien API secara bersamaan harus dapat ditangani oleh tabel log tanpa kehilangan entri maupun penguncian berkepanjangan (*lock contention*).

## 3. Isu Terbuka / Menunggu Penetapan

- **Target Latensi Log Audit & API:** Batas maksimal waktu respons (dalam milidetik/detik) untuk operasi log audit dan setiap endpoint REST API belum ditetapkan di SRS (`FR-PM-06` Bab 6, `FR-PM-07` Bab 6).
- **Paginasi Cursor & Webhook:** Paginasi *cursor* pada daftar besar `ready-for-verification` serta mekanisme *webhook* notifikasi otomatis ke Kelompok 10 masih berstatus pertimbangan masa depan (`FR-PM-07` Bab 10).
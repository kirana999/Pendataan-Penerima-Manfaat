# NFR-PPM-K09-005-01: Perilaku Fail-Closed pada Akses Dokumen Sensitif

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-005-01 |
| **Kategori** | Keandalan & Toleransi Kesalahan (NFR-PPM-K09-005) |
| **Prioritas** | Kritis (Must) |
| **Sumber FR** | `FR-PM-03` (Bab 7), `FR-PM-06` (Bab 2, 3, 5, 6, 8, 11) |

---

## 1. Kebutuhan Tercatat di FR

- **Kewajiban Fail-Closed:** Sistem wajib menerapkan mekanisme **fail-closed** pada setiap permintaan pratinjau dokumen pendukung sensitif. Apabila proses penulisan entri log audit `VIEW_DOC` mengalami kegagalan, sistem wajib **segera membatalkan proses pembukaan dokumen**, tidak menghasilkan maupun mengirimkan *pre-signed URL* kepada peminta, dan menampilkan pesan kesalahan bahwa akses dokumen dibatalkan (`FR-PM-06` Bab 2, 5, 6).
- **Eksekusi Sinkron Sebelum Akses:** Pencatatan entri audit `VIEW_DOC` wajib dieksekusi dan terkonfirmasi tersimpan secara sinkron **sebelum** tautan *pre-signed URL* diberikan kepada pengguna (`FR-PM-06` Bab 8, 11).

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Nol Akses Tanpa Jejak Audit:** Tidak boleh ada kondisi pengecualian (*fallback*) yang mengizinkan pengguna melihat dokumen pendukung apabila subsistem atau tabel log audit tidak tersedia.

## 3. Isu Terbuka / Menunggu Penetapan

- Perluasan cakupan kebijakan *fail-closed* ke aksi pembacaan detail biodata (`VIEW_DETAIL`) — apakah juga membatalkan tampilan detail saat penulisan log gagal atau hanya diberlakukan ketat pada dokumen sensitif (`VIEW_DOC`) — masih menunggu keputusan (`FR-PM-06` Bab 9).
- Redaksi baku pesan kesalahan yang ditampilkan kepada pengguna ketika akses dibatalkan akibat kegagalan log audit belum ditetapkan (`FR-PM-06` Bab 5).
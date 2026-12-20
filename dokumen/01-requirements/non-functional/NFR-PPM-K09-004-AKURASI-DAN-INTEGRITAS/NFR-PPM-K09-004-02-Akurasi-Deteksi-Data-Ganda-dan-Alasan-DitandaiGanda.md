# NFR-PPM-K09-004-02: Akurasi Deteksi Data Ganda dan Integritas Alasan DitandaiGanda

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-004-02 |
| **Kategori** | Akurasi & Integritas Data (NFR-PPM-K09-004) |
| **Prioritas** | Kritis (Must) |
| **Sumber FR** | `FR-PM-01` (Bab 5), `FR-PM-02` (Bab 2, 4, 5, 6, 8), `FR-PM-06` (Bab 5), `FR-PM-07` (Bab 4, 7) |

---

## 1. Kebutuhan Tercatat di FR

- **Cakupan Pemindaian Lintas Tabel:** Sebelum data pengajuan baru disimpan ke basis data, sistem wajib memindai kecocokan terhadap **tabel pemohon utama** dan **tabel susunan anggota keluarga** secara menyeluruh (`FR-PM-02` Bab 2, 5).
- **Kriteria & Ambang Akurasi Deteksi:** Potensi data ganda wajib terpicu secara akurat apabila memenuhi salah satu kondisi berikut:
  1. Kesamaan **eksak** (16 digit identik) pada `NIK` pemohon atau `NIK` anggota keluarga;
  2. Kesamaan **eksak** (16 digit identik) pada `Nomor KK`; atau
  3. Skor kemiripan teks gabungan **`Nama + Alamat` ≥ 80%** (`FR-PM-02` Bab 5, 6).
- **Wajib Alasan pada Status `DitandaiGanda`:** Apabila potensi duplikasi terdeteksi, sistem menampilkan modal peringatan dan melarang penyimpanan tanpa keputusan petugas. Jika petugas memilih *"Lanjutkan sebagai DitandaiGanda"*, kolom **Alasan** wajib terisi, disimpan ke dalam riwayat audit (`FR-PM-06`), dan disertakan dalam payload integrasi ke Kelompok 10 (`FR-PM-07`).

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Batas Ambang Kemiripan:** Nilai kemiripan `< 80%` (misalnya `79%`) tidak dianggap sebagai kecocokan duplikat, sedangkan nilai tepat `80%` atau lebih (`≥ 80%`) wajib memicu peringatan duplikasi.
- **Pencocokan Eksak Digit:** Perbedaan 1 digit pada NIK maupun Nomor KK tidak dianggap sebagai kecocokan eksak.
- **Sifat Peringatan:** Mekanisme deteksi bersifat *flagging* (memberi penanda `DitandaiGanda`) dan tidak memblokir penyimpanan secara permanen apabila petugas menyertakan alasan yang sah.

## 3. Isu Terbuka / Menunggu Penetapan

- Algoritme spesifik perhitungan kemiripan string (misalnya *Levenshtein Distance* atau *Jaro-Winkler*) serta aturan normalisasi teks (huruf kapital, spasi, tanda baca, singkatan alamat) belum ditetapkan (`FR-PM-02` Bab 9).
- Panjang karakter minimal untuk isian kolom `Alasan` saat melanjutkan sebagai `DitandaiGanda` belum ditetapkan (`FR-PM-02` Bab 9).
- Cakupan status historis yang ikut dipindai (apakah pemohon lama yang sudah berstatus `Layak` atau `TidakLayak` tetap diikutsertakan dalam deteksi duplikasi) belum ditetapkan (`FR-PM-02` Bab 9).
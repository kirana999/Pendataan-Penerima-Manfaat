# NFR-PPM-K09-002-02: Performa Unggah Berkas Terenkripsi dan Pemindaian Data Ganda

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-002-02 |
| **Kategori** | Kinerja & Efisiensi Waktu Respons (NFR-PPM-K09-002) |
| **Prioritas** | Tinggi (Should / Must Operasional) |
| **Sumber FR** | `FR-PM-01` (Bab 5), `FR-PM-02` (Bab 2, 5, 6), `FR-PM-03` (Bab 5, 6) |

---

## 1. Kebutuhan Tercatat di FR

- **Waktu Unggah Dokumen:** Proses validasi format/ukuran, enkripsi AES-256, dan penyimpanan dokumen pendukung berukuran hingga **5 MB** ke *object storage* privat wajib selesai dalam **waktu yang wajar** (`FR-PM-03` Bab 6).
- **Pemindaian Duplikasi Saat Simpan:** Proses pemindaian kesamaan eksak NIK dan Nomor KK serta perhitungan skor kemiripan gabungan `Nama + Alamat` terhadap tabel pemohon utama maupun tabel susunan anggota keluarga saat petugas menekan *"Simpan & Cek Duplikasi"* **tidak boleh menghambat alur penyimpanan secara signifikan** (`FR-PM-02` Bab 6).

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Batas Ukuran Berkas:** Ukuran maksimum setiap berkas tunggal yang diproses oleh alur unggah adalah **5 MB** (inklusif tepat 5 MB; berkas > 5 MB langsung ditolak sebelum transfer ke *object storage*).
- **Urutan Validasi:** Validasi format wajib pada formulir pemohon dijalankan terlebih dahulu sebelum memicu kueri pemindaian duplikasi agar beban pemindaian hanya dijalankan untuk input yang valid secara sintaksis.

## 3. Isu Terbuka / Menunggu Penetapan

- **Target Waktu Unggah 5 MB:** Batas waktu maksimal proses unggah berkas ukuran batas atas (5 MB) dalam satuan detik belum ditetapkan di SRS (`FR-PM-03` Bab 6).
- **Target Latensi Pemindaian Duplikasi:** Batas waktu maksimal eksekusi pencocokan duplikasi lintas dua tabel (`pemohon` dan `anggota_keluarga`) belum ditetapkan di SRS (`FR-PM-02` Bab 6).
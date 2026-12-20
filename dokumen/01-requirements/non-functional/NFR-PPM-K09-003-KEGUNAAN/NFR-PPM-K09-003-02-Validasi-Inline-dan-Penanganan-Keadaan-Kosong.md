# NFR-PPM-K09-003-02: Validasi Inline pada Formulir dan Penanganan Keadaan Kosong (Empty State)

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-003-02 |
| **Kategori** | Kemudahan Penggunaan & Pengalaman Pengguna (NFR-PPM-K09-003) |
| **Prioritas** | Tinggi (Must) |
| **Sumber FR** | `FR-UMUM-02` (Bab 5), `FR-PM-01` (Bab 3, 4, 5, 6), `FR-PM-02` (Bab 4, 5), `FR-PM-03` (Bab 4, 5), `FR-PM-04` (Bab 4, 5) |

---

## 1. Kebutuhan Tercatat di FR

- **Pesan Validasi Inline:** Setiap kegagalan validasi masukan pada formulir wajib ditampilkan secara langsung (**inline**) tepat di bawah kolom yang bermasalah agar petugas dapat segera mengidentifikasi dan memperbaikinya (`FR-PM-01` Bab 3, 5, 6).
- **Kontrol Status Kelengkapan Dokumen:** Tombol aksi *"Tandai Siap Verifikasi (Kel. 10)"* memberikan umpan balik visual dalam keadaan **nonaktif (*disabled*)** selama biodata, susunan keluarga, atau dokumen wajib belum lengkap (`FR-PM-03` Bab 4, 5).
- **Penanganan Keadaan Kosong (*Empty State*):** Ketika basis data belum memiliki rekaman pemohon (pada Beranda) atau kueri pencarian/filter tidak menghasilkan kecocokan (pada Daftar Pemohon), sistem wajib menampilkan keadaan kosong yang rapi (nilai `0` pada kartu metrik dan pemberitahuan hasil kosong pada tabel) tanpa memicu galat sistem (`FR-UMUM-02`, `FR-PM-04` Bab 5).

## 2. Aturan Bisnis & Nilai Batas Kontekstual

Redaksi pesan validasi baku yang sudah ditetapkan pada Bagian A FR:
- **Validasi NIK (`FR-PM-01`):** `"NIK harus terdiri dari 16 digit angka."`
- **Validasi Nomor KK (`FR-PM-01`):** `"Nomor KK wajib diisi 16 digit."`
- **Validasi Rentang Tanggal (`FR-PM-04`):** `"Tanggal akhir tidak boleh sebelum tanggal awal."` (tanggal akhir yang sama dengan tanggal awal diterima sebagai rentang valid 1 hari).
- **Validasi Dokumen Lainnya (`FR-PM-03`):** Pesan wajib diisi kolom keterangan apabila jenis dokumen `"Lainnya"` dipilih.

## 3. Isu Terbuka / Menunggu Penetapan

- Redaksi baku untuk pesan validasi kolom wajib isi pada alasan melanjutkan pengajuan `DitandaiGanda` (`FR-PM-02` Bab 5) serta pesan penolakan akses dokumen saat *fail-closed* (`FR-PM-06` Bab 5) belum ditetapkan teks pastinya.
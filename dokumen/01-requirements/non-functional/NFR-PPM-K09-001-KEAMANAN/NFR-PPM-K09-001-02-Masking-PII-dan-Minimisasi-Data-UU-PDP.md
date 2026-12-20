# NFR-PPM-K09-001-02: Penyamaran (Masking) PII dan Minimisasi Data (UU PDP)

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-001-02 |
| **Kategori** | Keamanan, Privasi & Kepatuhan (NFR-PPM-K09-001) |
| **Prioritas** | Kritis (Must) |
| **Sumber FR** | `FR-UMUM-02` (Bab 4, 5, 6), `FR-PM-01` (Bab 6), `FR-PM-02` (Bab 6), `FR-PM-04` (Bab 4, 5, 6) |

---

## 1. Kebutuhan Tercatat di FR

- **Kepatuhan Klasifikasi Data Pribadi:** Nomor Induk Kependudukan (NIK) dan Nomor Kartu Keluarga (KK) diklasifikasikan sebagai data pribadi yang dilindungi sesuai prinsip minimisasi data **UU No. 27 Tahun 2022 (UU PDP)**.
- **Masking pada Tampilan Daftar dan Beranda:** Pada tabel *Pengajuan Terbaru* di Beranda (`FR-UMUM-02`) dan tabel *Daftar Calon Penerima Manfaat* (`FR-PM-04`), sistem wajib menampilkan NIK dalam format tersamar dan tidak pernah menampilkan 16 digit utuh secara terbuka pada tampilan daftar.
- **Perlindungan Data Kecocokan Duplikasi:** Data hasil kecocokan deteksi data ganda (nomor registrasi lama, persentase kemiripan, status terakhir, serta alasan melanjutkan) hanya boleh diakses dan ditampilkan kepada peran pengguna internal yang berwenang (`FR-PM-02` Bab 6).

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Pola Masking Standar:** Dari 16 digit NIK, sistem menampilkan **4 digit awal** dan menyamarkan **12 digit berikutnya** dengan karakter bintang (contoh: `3201************`), sementara basis data tetap menyimpan 16 digit penuh untuk keperluan pencocokan eksak dan pencarian.
- **Pencarian pada Data Tersamar:** Pencarian berdasarkan kata kunci NIK pada halaman Daftar Pemohon dijalankan terhadap nilai NIK penuh di basis data, namun hasil yang dirender pada kolom tabel tetap dalam format tersamar.

## 3. Isu Terbuka / Menunggu Penetapan

- Cakupan input pencarian NIK (apakah mendukung pencocokan parsial atau hanya 16 digit penuh) serta izin pencarian menggunakan Nomor KK pada antarmuka daftar masih menunggu penetapan (`FR-PM-04` Bab 9).
- Rincian perbedaan visibilitas atribut data sensitif antara peran `Admin Pendataan` dan `Staf Operasional` pada beranda dan daftar belum dirinci secara eksplisit (`FR-UMUM-02` Bab 9, `FR-PM-05` Bab 9).
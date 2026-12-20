# NFR-PPM-K09-002-01: Waktu Respons Pemuatan Beranda serta Pencarian & Rekap pada Data Besar

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-002-01 |
| **Kategori** | Kinerja & Efisiensi Waktu Respons (NFR-PPM-K09-002) |
| **Prioritas** | Tinggi (Should / Must Operasional) |
| **Sumber FR** | `FR-UMUM-02` (Bab 5, 6), `FR-PM-04` (Bab 5, 6) |

---

## 1. Kebutuhan Tercatat di FR

- **Pemuatan Beranda Pasca-Login:** Setelah pengguna berhasil melewati autentikasi login, beranda yang memuat enam kartu metrik siklus status (`Diajukan`, `DitandaiGanda`, `SiapVerifikasi`, `DalamVerifikasi`, `Layak`, `TidakLayak`) dan daftar *Pengajuan Terbaru* wajib dimuat dalam **waktu yang wajar** (`FR-UMUM-02` Bab 6).
- **Responsivitas Pencarian, Filter & Rekapitulasi:** Operasi pencarian berdasarkan Nama, Nomor Registrasi, atau NIK, pemfilteran gabungan (Kategori Bantuan, Status, Rentang Tanggal), serta perhitungan agregat pada halaman *Rekapitulasi Pendataan* wajib tetap **responsif saat volume data pemohon membesar** (`FR-PM-04` Bab 6).

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Efisiensi Agregasi:** Perhitungan kartu metrik beranda dan tabel rekapitulasi dilakukan berbasis agregasi basis data (*count* per kategori dan status) tanpa memuat seluruh baris data mentah ke sisi klien.
- **Pengindeksan Pencarian:** Kolom kunci pencarian (`no_registrasi`, `nik`, `nama`, `kategori_bantuan`, `status`, dan `tanggal_pengajuan`) perlu dioptimalkan agar kombinasi filter tetap berjalan lancar.

## 3. Isu Terbuka / Menunggu Penetapan

- **Target Numerik Waktu Muat:** Angka batas waktu muat maksimum beranda (misalnya dalam detik) belum ditetapkan di SRS (`FR-UMUM-02` Bab 6).
- **Target Latensi Pencarian & Rekap:** Batas waktu respons pencarian/rekap serta proyeksi jumlah rekaman data besar yang menjadi acuan pengujian beban belum ditetapkan di SRS (`FR-PM-04` Bab 6).
- **Batas Baris & Paginasi:** Jumlah maksimum baris pada tabel *Pengajuan Terbaru* di beranda (`FR-UMUM-02` Bab 9) serta mekanisme paginasi dan jumlah baris per halaman pada *Daftar Calon Penerima Manfaat* (`FR-PM-04` Bab 9) belum ditetapkan.
- **Mekanisme Pembaruan Beranda:** Apakah beranda diperbarui secara otomatis (*auto-refresh*) atau hanya saat halaman dimuat ulang belum ditetapkan (`FR-UMUM-02` Bab 9).
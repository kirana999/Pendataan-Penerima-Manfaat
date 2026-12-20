# NFR-PPM-K09-003-03: Kejelasan Pesan Galat dan Perlindungan Kebocoran Informasi

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-003-03 |
| **Kategori** | Kemudahan Penggunaan & Pengalaman Pengguna (NFR-PPM-K09-003) |
| **Prioritas** | Tinggi (Must) |
| **Sumber FR** | `FR-UMUM-02` (Bab 11), `FR-PM-01` (Bab 5), `FR-PM-02` (Bab 5, 9), `FR-PM-03` (Bab 5), `FR-PM-04` (Bab 5), `FR-PM-05` (Bab 5), `FR-PM-06` (Bab 5), `FR-PM-07` (Bab 5, 8, 9) |

---

## 1. Kebutuhan Tercatat di FR

- **Pesan Galat Eksplisit untuk Kesalahan Pengguna:** Sistem wajib memberikan pesan kesalahan yang jelas dan spesifik ketika terjadi pelanggaran aturan input (format berkas tidak didukung, ukuran berkas melebihi 5 MB atau 0 byte, rentang tanggal tidak valid, atau kolom wajib kosong).
- **Pencegahan Kebocoran Informasi Teknis & Data Parsial:** Saat terjadi kegagalan sistem, basis data, maupun penyimpanan berkas (pada pemuatan Beranda, pencarian/rekap, pemindaian duplikasi, atau panggilan REST API), sistem wajib menampilkan pesan galat yang terstruktur tanpa mengalami *crash*, tanpa menampilkan jejak tumpukan kesalahan (*stack trace*) internal, dan tanpa mengekspos data parsial maupun data sensitif.
- **Pesan Autentikasi Netral:** Penolakan masuk akibat akun berstatus `Nonaktif` menggunakan pesan umum (`"Nama pengguna atau kata sandi salah."`) agar tidak mengungkap informasi validitas nama pengguna kepada pihak yang tidak berwenang (`FR-PM-05` Bab 5).

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Keseragaman Galat REST API:** Seluruh respons kesalahan pada endpoint `/api/v1` harus dikembalikan dalam format struktur **JSON** yang konsisten beserta kode status HTTP yang sesuai (`401 Unauthorized`, `403 Forbidden`, serta kode galat validasi/tidak ditemukan sesuai kontrak API).

## 3. Isu Terbuka / Menunggu Penetapan

- Skema atribut baku payload galat JSON untuk kode status **HTTP 400**, **HTTP 404**, dan **HTTP 422** pada antarmuka REST API lintas subsistem belum ditetapkan secara rinci (`FR-PM-07` Bab 5, Bab 9).
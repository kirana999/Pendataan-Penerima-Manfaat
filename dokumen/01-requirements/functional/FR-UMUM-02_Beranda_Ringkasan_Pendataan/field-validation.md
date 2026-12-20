# Field Validation — FR-UMUM-02: Beranda Ringkasan Pendataan & Sinkronisasi

> **Proyek:** BMT Connect — Subsistem Pendataan Penerima Manfaat (Baitulmal Tazkia / BMTZ)
> **Referensi:** FR v2.0 · Mockup UI-02 · SRS-REQ-01 / BRS-04

## 1. Validasi Komponen pada Antarmuka (UI-02)

| No | Seksi | Field / Komponen | Tipe / Control | Aturan Validasi |
|---|---|---|---|---|
| 1 | Ringkasan | Kartu metrik per status (Diajukan, DitandaiGanda, SiapVerifikasi, DalamVerifikasi, Layak, TidakLayak) | Card | Jumlah sesuai data dan hak akses peran; status tanpa data tampil 0 |
| 2 | Pengajuan Terbaru | No. Registrasi | Table column | Ditampilkan per baris pengajuan |
| 3 | Pengajuan Terbaru | Nama Pemohon | Table column | Ditampilkan per baris pengajuan |
| 4 | Pengajuan Terbaru | NIK tersamar | Table column | Selalu tersamar; hanya 4 digit awal terlihat (contoh 3201************) |
| 5 | Pengajuan Terbaru | Kategori Bantuan | Table column | Ditampilkan per baris pengajuan |
| 6 | Pengajuan Terbaru | Status | Badge | Ditampilkan sebagai badge; DalamVerifikasi, Layak, TidakLayak bersifat read-only |
| 7 | Pengajuan Terbaru | Tanggal Pengajuan | Table column | Urutan terbaru di atas |

## 2. Aturan Bisnis

| No | Elemen | Aturan | Respons | Pelaku |
|---|---|---|---|---|
| 1 | Kartu metrik | Dimuat setelah login berhasil; jumlah per status dihitung dari data pemohon | N/A | Sistem |
| 2 | Tabel Pengajuan Terbaru | Menampilkan nomor registrasi, nama, NIK tersamar, kategori, badge status, tanggal pengajuan | N/A | Sistem |
| 3 | Hak akses | Kartu dan daftar disaring otomatis sesuai peran pengguna | N/A | Sistem |
| 4 | Nominal penyaluran | Tidak ada kolom/kartu nominal penyaluran dana (milik Proyek 9) | N/A | Sistem |
| 5 | Status sinkronisasi | DalamVerifikasi, Layak, TidakLayak tampil read-only dari REST API Kelompok 10 | N/A | Sistem |
| 6 | Gagal memuat | Tampilkan pesan galat tanpa membuka data; tidak ada data parsial | Pesan galat | Sistem |

## 3. Nilai Batas

| Input | Batas Nilai |
|---|---|
| Jumlah pemohon per status | 0 (tampil 0, bukan kosong/error) dan jumlah besar |
| Jumlah baris Pengajuan Terbaru | 0 data dan melebihi batas tampil (batas belum ditetapkan) |
| NIK tersamar | 16 digit, hanya 4 digit awal terlihat |

## 4. Belum Ditetapkan (Isu Terbuka FR)

- Jumlah baris maksimum tabel Pengajuan Terbaru.
- Perbedaan data yang terlihat antara Admin Pendataan dan Staf Operasional.
- Auto-refresh beranda atau hanya saat dimuat ulang.
- Target waktu muat beranda.

## 5. Catatan Kesesuaian dengan Mockup UI-02

- Mockup menampilkan 4 kartu (Diajukan, DitandaiGanda, SiapVerifikasi, dan "Hasil Kel. 10" gabungan Layak dan TidakLayak), sedangkan FR menyebut 6 kartu terpisah; DalamVerifikasi belum punya kartu sendiri.
- Kolom mockup berjudul "NIK / No. KK (Masked)" dan baris lembaga menampilkan "-"; FR hanya menyebut "NIK tersamar".
- Menu samping "Penyaluran & Donatur" tampak aktif pada mockup Beranda, padahal halaman aktifnya Beranda.

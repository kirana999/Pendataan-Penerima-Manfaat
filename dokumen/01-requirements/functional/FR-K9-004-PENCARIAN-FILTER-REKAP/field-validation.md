# Field Validation: FR-K9-004 — Pencarian, Pemfilteran & Rekapitulasi Pendataan

## 0. Informasi Dokumen

| Atribut | Keterangan |
|---|---|
| ID FR | FR-K9-004 *(kode sementara)* |
| Nama Fitur | Pencarian, Pemfilteran (Masking NIK/No. KK) & Rekapitulasi Agregat |
| Versi Dokumen | 1.0 |
| Tanggal | 5 Desember 2026 |
| Status | Draft |
| Penyusun / Reviewer | [Nama Anggota] / [Nama Reviewer] |
| Acuan | SRS-REQ-05, NFR-PRV-01, NFR-PRF-01, NFR-USB-01; FR-PM-04 v2.0 |
| Layar (mockup) | Daftar Calon Penerima Manfaat; Rekapitulasi Pendataan *(mockup Figma menyusul di `ui-mockup/`)* |

Fitur ini bersifat baca saja. Seluruh field input bersifat **opsional**. Validasi dilakukan di sisi klien (kenyamanan) **dan** diulang di sisi server (otoritatif, mengikuti NFR-USB-01 dan prinsip FR-K9-005).

## 1. Field Input — Layar Daftar Pemohon

| ID | Field | Label di UI | Tipe / Control | Wajib | Aturan Validasi | Contoh Valid | Pesan Kesalahan |
|---|---|---|---|---|---|---|---|
| FLD-04-01 | `kata_kunci` | Cari (Nama, No. Registrasi, NIK) | Text input | Tidak | Maks. 100 karakter; spasi awal/akhir dipangkas; dicocokkan ke Nama (sebagian, tidak peka huruf besar/kecil), Nomor Registrasi (sebagian), 4 digit terakhir NIK, atau NIK 16 digit (BR-04-01). Karakter khusus diperlakukan sebagai teks biasa. | `Ahmad`; `BMT-PM-202611-0001`; `3456`; `3201123456783456` | "Kata kunci maksimal 100 karakter." |
| FLD-04-02 | `kategori_bantuan` | Kategori Bantuan | Select | Tidak | Nilai harus salah satu dari master kategori resmi BMTZ (Pendidikan, Kesehatan, Ekonomi, Sosial, Dakwah — ASM-04-10); default "Semua". | Pendidikan | "Kategori bantuan tidak valid." |
| FLD-04-03 | `status` | Status | Select | Tidak | Salah satu dari: Diajukan, DitandaiGanda, SiapVerifikasi, DalamVerifikasi, Layak, TidakLayak; default "Semua". | SiapVerifikasi | "Status tidak valid." |
| FLD-04-04 | `periode_awal` | Tanggal Awal | Date picker | Tidak | Format tanggal valid (DD/MM/YYYY di UI; ISO 8601 di API); acuan = tanggal pengajuan (BR-04-05). | 01/11/2026 | "Format tanggal tidak valid." |
| FLD-04-05 | `periode_akhir` | Tanggal Akhir | Date picker | Tidak | Format tanggal valid; **tidak boleh lebih awal dari `periode_awal`** bila keduanya terisi; sama dengan tanggal awal diperbolehkan (BR-04-04). | 30/11/2026 | "Tanggal akhir tidak boleh sebelum tanggal awal." |
| FLD-04-06 | `halaman` | Navigasi halaman | Pagination | Tidak | Bilangan bulat ≥ 1; 20 baris per halaman; di luar rentang → halaman terakhir yang valid (BR-04-08). | 1 | — |

Aturan kombinasi:
- Jika hanya salah satu tanggal terisi, batas lainnya terbuka (ASM-04-06).
- Kata kunci dan semua filter yang terisi diterapkan bersamaan dengan logika AND (BR-04-03).
- Tombol "Atur Ulang" mengosongkan seluruh field dan menampilkan daftar tanpa filter.

## 2. Field Output — Tabel Daftar Pemohon

| Kolom | Sumber Data | Format Tampilan | Aturan |
|---|---|---|---|
| No. Registrasi | `registration_number` | `BMT-PM-YYYYMM-XXXX` | Ditampilkan utuh. |
| Nama Pemohon / Lembaga | `name` | Teks | Ditampilkan utuh. |
| Jenis Pemohon | `applicant_type` | Perorangan/KK atau Lembaga | — |
| NIK | `nik` | 4 digit awal + 12 karakter `*`, contoh `3201************` | **Selalu tersamar** (BR-04-06). Untuk Lembaga tanpa NIK ditampilkan `-`. |
| No. KK | `kk_number` | 4 digit awal + 12 karakter `*` | **Selalu tersamar** (BR-04-06). |
| Kategori Bantuan | `kategori_bantuan` | Teks | — |
| Status | `status` | Diajukan / DitandaiGanda / SiapVerifikasi / DalamVerifikasi / Layak / TidakLayak | Layak dan TidakLayak hanya hasil sinkronisasi Kel. 10 (baca saja). |
| Status Sinkronisasi Kel. 10 | stempel waktu sinkronisasi | Tanggal-waktu sinkronisasi terakhir atau `-` | Hanya informasi. |
| Tanggal Pengajuan | `submitted_at` | DD/MM/YYYY | Dasar filter periode. |
| Aksi | — | Tombol "Lihat Detail" | Pembukaan detail dicatat `VIEW_DETAIL` pada log audit (BR-04-12). |

Elemen lain: penghitung total hasil, navigasi halaman (20 baris/halaman, urut tanggal pengajuan terbaru — BR-04-08), keadaan kosong, dan indikator memuat.

## 3. Field Input & Output — Layar Rekapitulasi Pendataan

| ID | Field | Label di UI | Tipe | Wajib | Aturan |
|---|---|---|---|---|---|
| FLD-04-04 | `periode_awal` | Tanggal Awal | Date picker | Tidak | Sama dengan bagian 1. |
| FLD-04-05 | `periode_akhir` | Tanggal Akhir | Date picker | Tidak | Sama dengan bagian 1, termasuk pesan "Tanggal akhir tidak boleh sebelum tanggal awal." Bila keduanya kosong, rekap mencakup seluruh data (ASM-04-14). |

Output rekap (agregat saja, BR-04-09):

| Dimensi | Nilai | Keterangan |
|---|---|---|
| Baris | Kategori bantuan (Pendidikan, Kesehatan, Ekonomi, Sosial, Dakwah) + baris Total | Satu baris per kategori. |
| Kolom — Jenis pemohon | Perorangan/KK, Lembaga | Jumlah pemohon. |
| Kolom — Status | Diajukan, DitandaiGanda, SiapVerifikasi, DalamVerifikasi, Layak, TidakLayak | Jumlah pemohon per status. |
| Periode | Berdasarkan tanggal pengajuan | Sesuai FLD-04-04 dan FLD-04-05. |

Larangan pada layar rekap: **tidak ada** nama, NIK, No. KK, alamat, maupun nominal bantuan, termasuk pada tooltip, respons API, dan sumber halaman (BR-04-09).

## 4. Aturan Bisnis

| ID | Aturan | Pesan / Respons | Pelaku |
|---|---|---|---|
| BR-04-01 | Kata kunci dicocokkan ke Nama (sebagian), Nomor Registrasi (sebagian), 4 digit terakhir NIK, atau NIK 16 digit penuh. Pencocokan NIK dilakukan pada NIK utuh di basis data. | — | Sistem |
| BR-04-02 | Pencarian berdasarkan No. KK tidak didukung. Kata kunci yang berupa nomor KK tidak mengembalikan hasil berdasarkan KK. | Keadaan kosong bila tidak cocok | Sistem |
| BR-04-03 | Kata kunci dan semua filter yang terisi diterapkan sekaligus (AND). | — | Sistem |
| BR-04-04 | Tanggal akhir tidak boleh lebih awal dari tanggal awal; sama diperbolehkan. Berlaku di daftar dan rekap. Permintaan tidak diproses bila melanggar. | "Tanggal akhir tidak boleh sebelum tanggal awal." | Sistem |
| BR-04-05 | Filter periode dan rekap memakai tanggal pengajuan sebagai acuan. | — | Sistem |
| BR-04-06 | NIK dan No. KK pada tabel daftar selalu tersamar (4 digit awal terlihat). Masking dilakukan di sisi server sehingga nilai asli tidak pernah dikirim ke peramban pada layar daftar. | — | Sistem |
| BR-04-07 | Jika tidak ada hasil, tampil keadaan kosong tanpa galat. | "Data tidak ditemukan." | Sistem |
| BR-04-08 | Daftar dipaginasi 20 baris per halaman, urut tanggal pengajuan terbaru. | — | Sistem |
| BR-04-09 | Rekap hanya memuat agregat jumlah per kategori, jenis pemohon, status, dan periode; tanpa PII dan tanpa nominal. | — | Sistem |
| BR-04-10 | Angka rekap harus sama dengan jumlah baris hasil daftar pemohon pada kriteria dan periode yang sama. | — | Sistem |
| BR-04-11 | Pencarian, filter, dan rekap bersifat baca saja dan tidak mengubah data. | — | Sistem |
| BR-04-12 | Setiap pembukaan detail pemohon dari daftar dicatat sebagai `VIEW_DETAIL` pada log audit (SRS-REQ-06). | — | Sistem |
| BR-04-13 | Bila pemuatan gagal, tampil pesan galat; tidak menampilkan data parsial; aplikasi tidak crash. | "Data tidak dapat dimuat. Silakan coba lagi." | Sistem |
| BR-04-14 | Pencarian dan rekap selesai ≤ 2 detik pada 50.000 rekaman (NFR-PRF-01). | — | Sistem |
| BR-04-15 | Hanya pengguna dengan sesi sah yang dapat mengakses; permintaan tanpa sesi sah → HTTP 401 (aturan lengkap di FR-K9-005). | HTTP 401 | Sistem |

## 5. Pesan Sistem

| Kondisi | Pesan | Lokasi tampil |
|---|---|---|
| Tanggal akhir < tanggal awal | Tanggal akhir tidak boleh sebelum tanggal awal. | Di bawah field Tanggal Akhir |
| Format tanggal salah | Format tanggal tidak valid. | Di bawah field tanggal terkait |
| Kata kunci terlalu panjang | Kata kunci maksimal 100 karakter. | Di bawah kotak cari |
| Tidak ada hasil | Data tidak ditemukan. | Area tabel (keadaan kosong) |
| Gagal memuat data | Data tidak dapat dimuat. Silakan coba lagi. | Banner di atas tabel/rekap |

## 6. Pertimbangan Masa Depan

- Ekspor rekap ke Excel/PDF (agregat tanpa PII).
- Penyimpanan filter favorit.
- Pengurutan kolom oleh pengguna dan jumlah baris per halaman yang dapat diatur.

## 7. Daftar Asumsi

| ID | Asumsi | Dasar | Konfirmasi oleh | Status |
|---|---|---|---|---|
| ASM-04-01 | Pencarian NIK menerima 4 digit terakhir atau 16 digit penuh. | SRS-REQ-05 vs FR-PM-04 asal | Reviewer / Pak Endy | Belum dikonfirmasi |
| ASM-04-02 | Kata kunci dicocokkan ke Nama, No. Registrasi, 4 digit terakhir NIK, dan NIK penuh dengan logika OR. | Penyederhanaan UI | Reviewer | Belum dikonfirmasi |
| ASM-04-03 | Kata kunci maksimal 100 karakter dan dipangkas dari spasi tepi. | Praktik umum | Reviewer | Belum dikonfirmasi |
| ASM-04-04 | Teks pesan keadaan kosong dan galat pemuatan ("Data tidak ditemukan."; "Data tidak dapat dimuat. Silakan coba lagi.") ditetapkan di sini karena SRS tidak menentukannya. | SRS hanya menetapkan pesan validasi periode | Reviewer | Belum dikonfirmasi |
| ASM-04-05 | Tanggal acuan = tanggal pengajuan. | FR-PM-04 asal | Reviewer | Belum dikonfirmasi |
| ASM-04-06 | Jika hanya satu tanggal terisi, batas lainnya terbuka. | Perilaku wajar untuk filter opsional | Reviewer | Belum dikonfirmasi |
| ASM-04-07 | Paginasi 20 baris/halaman, urut tanggal pengajuan terbaru. | Isu Terbuka FR-PM-04 | Reviewer | Belum dikonfirmasi |
| ASM-04-08 | Rekap di UI tidak memakai k-anonymity. | SRS-REQ-07 hanya untuk API publik | Reviewer | Belum dikonfirmasi |
| ASM-04-09 | Pencarian No. KK tidak didukung. | SRS-REQ-05 | Reviewer | Belum dikonfirmasi |
| ASM-04-10 | Daftar kategori mengikuti master resmi BMTZ; SRS menulis "Sosial/Kemanusiaan" dan "Dakwah/Kelembagaan" (AS-03) tetapi "Sosial" dan "Dakwah" (bagian 3.3), sehingga label final menunggu master data. | Ketidakkonsistenan penulisan di SRS | Reviewer / BMTZ | Belum dikonfirmasi |
| ASM-04-11 | Masking = 4 digit awal terlihat, sisanya `*`; berlaku untuk NIK dan No. KK. | FR-PM-04 asal | Reviewer | Belum dikonfirmasi |
| ASM-04-12 | Target kinerja ≤ 2 detik pada 50.000 rekaman diterapkan juga pada rekap. | NFR-PRF-01 (menyebut pencarian) | Tim desain Angkatan 24 | Belum dikonfirmasi |
| ASM-04-13 | Aktor tunggal Admin Pendataan; "Petugas" dan "Manajemen" pada FR-PM-04 asal dipersatukan. | SRS bagian 2.3, AS-02 | Reviewer | Belum dikonfirmasi |
| ASM-04-14 | Rekap tanpa periode mencakup seluruh data. | Default paling sederhana | Reviewer | Belum dikonfirmasi |

## 8. Matriks Keterlacakan

| Field / Aturan | User Story | SRS / NFR | Elemen BPMN | Test Case |
|---|---|---|---|---|
| FLD-04-01, BR-04-01, 02 | US-04-01 | SRS-REQ-05 | A_T1, A_T4 | TC-K9-004-001 s.d. 004, 013, 017, 019 |
| FLD-04-02, 03, BR-04-03 | US-04-02 | SRS-REQ-05 | A_T1, A_T4 | TC-K9-004-005, 006, 014 |
| FLD-04-04, 05, BR-04-04 | US-04-03 | SRS-REQ-05 | A_G1, B_G1 | TC-K9-004-009, 010, 015, 018 |
| BR-04-06 | US-04-04 | NFR-PRV-01 | A_T7 | TC-K9-004-024 |
| BR-04-07 | US-04-01 | SRS-REQ-05 | A_G3, A_T6 | TC-K9-004-011, 016 |
| BR-04-08 | US-04-02 | — | A_T7 | TC-K9-004-012 |
| BR-04-09, 10 | US-04-05 | SRS-REQ-05 | B_T4, B_T6 | TC-K9-004-007, 025, 026 |
| BR-04-11 | US-04-06 | — | Seluruh proses | TC-K9-004-023 |
| BR-04-12 | US-04-06 | SRS-REQ-06 | A_T9 | TC-K9-004-027 |
| BR-04-13 | US-04-07 | — | A_G2, B_G2 | TC-K9-004-021 |
| BR-04-14 | US-04-07 | NFR-PRF-01 | — | TC-K9-004-028 |
| BR-04-15 | — | SRS-REQ-01 | (FR-K9-005) | TC-K9-004-020 |

## 9. Riwayat Perubahan

| Versi | Tanggal | Penyusun | Perubahan |
|---|---|---|---|
| 1.0 | 5 Desember 2026 | [Nama Anggota] | Dokumen awal dari FR-PM-04 v2.0 dan SRS v2.0. |

## 10. Persetujuan (Sign-off)

| Peran | Nama | Tanggal | Tanda Tangan / Persetujuan |
|---|---|---|---|
| Penyusun | [Nama Anggota] | | |
| Reviewer | [Nama Reviewer] | | |
| Penyetuju | [Pak Endy / Dosen] | | |

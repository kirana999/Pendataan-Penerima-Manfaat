# Field Validation: FR-K9-005 — Pembatasan Akses Berbasis Peran (RBAC) & Pengelolaan Akun

## 0. Informasi Dokumen

| Atribut | Keterangan |
|---|---|
| ID FR | FR-K9-005 *(kode sementara)* |
| Nama Fitur | Pembatasan Akses Berbasis Peran (RBAC) & Pengelolaan Akun |
| Versi Dokumen | 1.0 |
| Tanggal | 5 Desember 2026 |
| Status | Draft |
| Penyusun / Reviewer | [Nama Anggota] / [Nama Reviewer] |
| Acuan | SRS-REQ-01, DC-01, DC-03, NFR-SEC-01, NFR-AUD-01, NFR-USB-01; FR-PM-05 v2.0 |
| Layar (mockup) | Pengelolaan Akun & Peran (daftar akun, form akun, dialog reset kata sandi, dialog konfirmasi nonaktif); Layar Akses Ditolak (403) *(mockup Figma menyusul di `ui-mockup/`)* |

Seluruh validasi dilakukan di sisi klien (kenyamanan) **dan diulang di sisi server** (otoritatif, BR-05-01). Pesan galat spesifik ditampilkan tepat di bawah kolom bermasalah (NFR-USB-01).

## 1. Field Input — Form Akun (Buat Akun)

| ID | Field | Label di UI | Tipe / Control | Wajib | Aturan Validasi | Contoh Valid | Pesan Kesalahan |
|---|---|---|---|---|---|---|---|
| FLD-05-01 | `username` | Nama Pengguna | Text input | Ya | 4–50 karakter; hanya huruf, angka, titik, garis bawah, dan strip (tanpa spasi); dinormalisasi ke huruf kecil; unik tanpa membedakan huruf besar/kecil (BR-05-08, ASM-05-03) | `admin.pendataan` | Kosong: "Nama pengguna wajib diisi."; format/panjang: "Nama pengguna 4–50 karakter dan hanya boleh berisi huruf, angka, titik, garis bawah, atau strip."; duplikat: "Nama pengguna sudah digunakan." |
| FLD-05-02 | `full_name` | Nama Lengkap | Text input | Ya | 1–100 karakter; spasi tepi dipangkas | Siti Aminah | "Nama lengkap wajib diisi." / "Nama lengkap maksimal 100 karakter." |
| FLD-05-03 | `role` | Peran | Select (satu opsi) | Ya | Hanya nilai `ADMIN_PENDATAAN` (label "Admin Pendataan") yang valid; terpilih otomatis dan tidak dapat diubah pada versi ini (BR-05-06, ASM-05-01, ASM-05-02) | Admin Pendataan | "Peran tidak valid." |
| FLD-05-04 | `initial_password` | Kata Sandi Awal | Password input | Ya | 8–72 karakter; tidak ditampilkan kembali; disimpan sebagai hash bcrypt/Argon2 (BR-05-09, NFR-SEC-01, ASM-05-04) | `Rahasia2026!` | Kosong: "Kata sandi wajib diisi."; pendek: "Kata sandi minimal 8 karakter."; panjang: "Kata sandi maksimal 72 karakter." |

Nilai awal otomatis: `is_active` = Aktif.

## 2. Field Input — Reset Kata Sandi

| ID | Field | Label di UI | Tipe / Control | Wajib | Aturan Validasi | Pesan Kesalahan |
|---|---|---|---|---|---|---|
| FLD-05-05 | `new_password` | Kata Sandi Baru | Password input | Ya | Sama dengan FLD-05-04 (8–72 karakter, disimpan sebagai hash). Sesi aktif akun sasaran dicabut setelah reset (BR-05-15, ASM-05-05, ASM-05-06). | Sama dengan FLD-05-04 |

## 3. Field Input — Aktifkan / Nonaktifkan Akun

| ID | Field | Label di UI | Tipe / Control | Wajib | Aturan Validasi | Pesan Kesalahan |
|---|---|---|---|---|---|---|
| FLD-05-06 | `is_active` | Status Akun | Tombol / toggle dengan dialog konfirmasi | Ya | Nilai Aktif atau Nonaktif. Menonaktifkan: bukan akun sendiri (BR-05-12) dan bukan akun aktif terakhir (BR-05-13). Akun tidak dapat dihapus (BR-05-14). | Akun sendiri: "Anda tidak dapat menonaktifkan akun Anda sendiri."; terakhir: "Akun aktif terakhir tidak dapat dinonaktifkan." |

Dialog konfirmasi nonaktif: "Nonaktifkan akun {nama pengguna}? Pengguna tidak dapat masuk dan sesi aktifnya akan diakhiri." Tombol: **Nonaktifkan** / **Batal**.

## 4. Field Output — Tabel Daftar Akun

| Kolom | Sumber Data | Format Tampilan | Aturan |
|---|---|---|---|
| Nama Pengguna | `username` | Teks | — |
| Nama Lengkap | `full_name` | Teks | — |
| Peran | `role` | "Admin Pendataan" | Tombol "Ubah Peran" nonaktif dengan keterangan "Hanya tersedia satu peran." (ASM-05-02). |
| Status | `is_active` | Aktif / Nonaktif | — |
| Login Terakhir | `last_login_at` | DD/MM/YYYY HH:mm atau `-` | — |
| Aksi | — | Reset Kata Sandi, Aktifkan/Nonaktifkan | Hanya terlihat oleh Admin Pendataan (BR-05-07). |

Kata sandi dan `password_hash` **tidak pernah** ditampilkan atau dikirim ke peramban.

## 5. Layar Akses Ditolak (HTTP 403)

| Elemen | Aturan |
|---|---|
| Judul | "Akses Ditolak" |
| Keterangan | "Anda tidak memiliki hak untuk mengakses halaman ini." *(ASM-05-12)* |
| Tautan | "Kembali ke Beranda" |
| Pemicu | Respons HTTP 403 dari server (BR-05-04). Respons 401 tidak menampilkan layar ini, melainkan mengarahkan ke Login dengan pesan "Sesi Anda telah berakhir. Silakan masuk kembali." |

## 6. Aturan Bisnis

| ID | Aturan | Respons / Pesan | Pelaku |
|---|---|---|---|
| BR-05-01 | Seluruh pemeriksaan hak akses dijalankan di server (middleware), bukan hanya di antarmuka; berlaku sama untuk permintaan dari UI maupun langsung ke API (DC-03). | — | Sistem |
| BR-05-02 | Permintaan ke halaman/endpoint internal tanpa token sesi sah ditolak. | HTTP 401 Unauthorized; arahkan ke Login | Sistem |
| BR-05-03 | Token sesi berlaku maksimal 8 jam (DC-01); token kedaluwarsa diperlakukan sebagai tidak sah. | HTTP 401; "Sesi Anda telah berakhir. Silakan masuk kembali." | Sistem |
| BR-05-04 | Pihak dengan token sah tetapi tidak berhak atas aksi/menu/endpoint ditolak. | HTTP 403 Forbidden + layar "Akses Ditolak" | Sistem |
| BR-05-05 | Jika middleware gagal membaca peran/scope atau status akun, akses ditolak (fail-safe); tidak ada akses default (ASM-05-13). | HTTP 403 | Sistem |
| BR-05-06 | Setiap akun memiliki tepat satu peran; saat ini hanya Admin Pendataan (ASM-05-01). | "Peran tidak valid." untuk nilai lain | Sistem |
| BR-05-07 | Hanya Admin Pendataan yang dapat membuat akun, mereset kata sandi, dan mengaktifkan/menonaktifkan akun. | HTTP 401/403 bagi pihak lain | Admin / Sistem |
| BR-05-08 | Nama pengguna unik (tanpa membedakan huruf besar/kecil). | "Nama pengguna sudah digunakan." | Sistem |
| BR-05-09 | Kata sandi minimal 8 karakter dan disimpan sebagai hash satu arah (bcrypt/Argon2), tidak pernah sebagai teks biasa (NFR-SEC-01). | "Kata sandi minimal 8 karakter." | Sistem |
| BR-05-10 | Akun Nonaktif ditolak saat login dengan pesan umum yang identik dengan kata sandi salah atau nama pengguna tidak ada. | "Nama pengguna atau kata sandi salah." | Sistem |
| BR-05-11 | Penonaktifan mencabut seluruh sesi aktif akun tersebut; permintaan berikutnya mendapat HTTP 401 (ASM-05-06). | HTTP 401 | Sistem |
| BR-05-12 | Admin tidak boleh menonaktifkan akunnya sendiri (ASM-05-07). | "Anda tidak dapat menonaktifkan akun Anda sendiri." | Sistem |
| BR-05-13 | Akun aktif terakhir tidak boleh dinonaktifkan; pemeriksaan dan perubahan dilakukan dalam satu transaksi atomik agar penonaktifan bersamaan tidak menyisakan nol akun aktif (ASM-05-07). | "Akun aktif terakhir tidak dapat dinonaktifkan." | Sistem |
| BR-05-14 | Akun tidak dapat dihapus melalui antarmuka, hanya dinonaktifkan, demi keterlacakan audit (ASM-05-08). | — | Sistem |
| BR-05-15 | Reset kata sandi mencabut sesi aktif akun sasaran (ASM-05-06). | — | Sistem |
| BR-05-16 | Pembuatan akun, reset kata sandi, dan perubahan status dicatat pada log audit (aktor, akun sasaran, aksi, IP, waktu) (ASM-05-09). | — | Sistem |
| BR-05-17 | Log audit bersifat append-only (NFR-AUD-01) dan hanya dapat dilihat oleh Admin Pendataan (ASM-05-10). | — | Sistem |
| BR-05-18 | Token klien API dibatasi pada scope-nya; pemakaian di luar scope atau pada endpoint internal ditolak (SRS-REQ-07). | HTTP 403 (401 bila token tidak sah) | Sistem |
| BR-05-19 | Akun Admin pertama dibuat melalui seeding saat penyiapan sistem (di luar antarmuka) (ASM-05-11). | — | Tim teknis |
| BR-05-20 | Menu dan tombol hanya menampilkan fitur yang berhak diakses pengguna; ini kemudahan UI, bukan pengganti BR-05-01. | — | Sistem |

## 7. Daftar Asumsi

| ID | Asumsi | Dasar | Konfirmasi oleh | Status |
|---|---|---|---|---|
| ASM-05-01 | Hanya satu peran: Admin Pendataan. "Staf Operasional" (FR-PM-05 v2.0) ditunda ke masa depan. Peran disimpan sebagai atribut akun agar dapat diperluas. | SRS 2.3, AS-02; keputusan tim | Reviewer / BMTZ | Belum dikonfirmasi |
| ASM-05-02 | Aksi "Ubah Peran" tampil nonaktif; API menolak peran selain Admin Pendataan. | Konsekuensi ASM-05-01 | Reviewer | Belum dikonfirmasi |
| ASM-05-03 | Format nama pengguna: 4–50 karakter, huruf/angka/titik/garis bawah/strip, tidak peka huruf besar/kecil. | SRS tidak merinci; praktik umum | Reviewer | Belum dikonfirmasi |
| ASM-05-04 | Kata sandi 8–72 karakter tanpa aturan kompleksitas tambahan; batas 72 mengikuti keterbatasan bcrypt. | SRS hanya menetapkan minimal 8 | Reviewer / Angkatan 24 | Belum dikonfirmasi |
| ASM-05-05 | Reset kata sandi dilakukan Admin dengan memasukkan kata sandi baru dan menyampaikannya ke pengguna; tidak ada reset via email; kewajiban ganti kata sandi saat login pertama ditunda. | SRS tidak mencantumkan email pada `users` | Reviewer | Belum dikonfirmasi |
| ASM-05-06 | Penonaktifan dan reset kata sandi mencabut sesi aktif akun segera. | Isu Terbuka FR-PM-05 | Reviewer / Angkatan 24 | Belum dikonfirmasi |
| ASM-05-07 | Tidak boleh menonaktifkan akun sendiri; akun aktif terakhir dilindungi dengan pengecekan atomik. | Isu Terbuka FR-PM-05 | Reviewer | Belum dikonfirmasi |
| ASM-05-08 | Akun tidak dapat dihapus, hanya dinonaktifkan. | Keterlacakan audit | Reviewer | Belum dikonfirmasi |
| ASM-05-09 | Pencatatan audit perubahan akun memerlukan penanda akun sasaran dan jenis aksi baru pada `access_audit_logs` (saat ini hanya `target_beneficiary_id` dan CREATE/VIEW_DETAIL/VIEW_DOC/UPDATE/API_SYNC). | SRS bagian 6 dan SRS-REQ-06 | Tim desain database Angkatan 24 | Perlu keputusan |
| ASM-05-10 | Log audit hanya dilihat oleh Admin Pendataan. | SRS 2.3 | Reviewer | Belum dikonfirmasi |
| ASM-05-11 | Akun Admin pertama dibuat lewat seeding. | Tidak ada pelaku untuk membuat akun pertama | Tim DevOps Angkatan 24 | Belum dikonfirmasi |
| ASM-05-12 | Teks pesan yang tidak ditetapkan SRS (kecuali pesan login) ditetapkan dalam dokumen ini. | SRS hanya menetapkan pesan login | Reviewer | Belum dikonfirmasi |
| ASM-05-13 | Kegagalan pembacaan peran menghasilkan HTTP 403 (fail-safe). | Prinsip fail-safe | Angkatan 24 (API) | Belum dikonfirmasi |
| ASM-05-14 | Penerbitan dan pencabutan token klien API di luar cakupan fitur ini. | SRS-REQ-07 | Angkatan 24 | Belum dikonfirmasi |
| ASM-05-15 | Tabel `users` memerlukan kolom peran (saat ini tidak ada pada SRS). | SRS bagian 6 | Tim desain database Angkatan 24 | Perlu keputusan |

## 8. Pertimbangan Masa Depan

- Peran tambahan: Staf Operasional, Auditor read-only, Manajemen (dengan matriks hak akses baru).
- Peninjauan akses berkala dan notifikasi perubahan peran.
- Pembatasan percobaan login (rate limiting), kewajiban ganti kata sandi saat login pertama, dan reset kata sandi mandiri.
- Autentikasi dua faktor untuk Admin.

## 9. Matriks Keterlacakan

| Field / Aturan | User Story | SRS / NFR | Elemen BPMN | Test Case |
|---|---|---|---|---|
| FLD-05-01..04, BR-05-06, 08, 09 | US-05-01 | SRS-REQ-01, NFR-SEC-01 | D_T1, D_G1, D_T4 | TC-K9-005-001, 002, 007, 008, 011, 022, 023 |
| FLD-05-05, BR-05-15 | US-05-02 | SRS-REQ-01 | D_T4 | TC-K9-005-003 |
| FLD-05-06, BR-05-11..14 | US-05-03 | SRS-REQ-01 | D_G2, D_G4, D_T8 | TC-K9-005-004, 005, 012, 014, 015 |
| Tabel akun (bagian 4), BR-05-07, 20 | US-05-04 | SRS-REQ-01 | D_S1 | TC-K9-005-006, 018, 020 |
| BR-05-01..05 | US-05-05 | DC-01, DC-03 | C_G1, C_G2, C_G3 | TC-K9-005-009, 010, 016, 017, 018 |
| BR-05-18 | US-05-06 | SRS-REQ-07, DC-03 | C_G3 | TC-K9-005-013 |
| BR-05-10 | US-05-07 | SRS-REQ-01 | E_G1, E_T2 | TC-K9-005-012, 021, 024 |
| BR-05-16, 17 | US-05-08 | NFR-AUD-01, SRS-REQ-06 | D_T6 | TC-K9-005-019 |
| BR-05-19 | — | — | — | (prasyarat uji) |

## 10. Riwayat Perubahan

| Versi | Tanggal | Penyusun | Perubahan |
|---|---|---|---|
| 1.0 | 5 Desember 2026 | [Nama Anggota] | Dokumen awal dari FR-PM-05 v2.0 dan SRS v2.0 (peran tunggal Admin Pendataan, dapat diperluas). |

## 11. Persetujuan (Sign-off)

| Peran | Nama | Tanggal | Tanda Tangan / Persetujuan |
|---|---|---|---|
| Penyusun | [Nama Anggota] | | |
| Reviewer | [Nama Reviewer] | | |
| Penyetuju | [Pak Endy / Dosen] | | |

# User Story: FR-K9-005 — Pembatasan Akses Berbasis Peran (RBAC) & Pengelolaan Akun

## 0. Informasi Dokumen

| Atribut | Keterangan |
|---|---|
| ID FR | FR-K9-005 *(kode sementara, menunggu kesepakatan penomoran cluster)* |
| Nama Fitur | Pembatasan Akses Berbasis Peran (RBAC) & Pengelolaan Akun |
| Proyek | BMT Connect — Subsistem Pendataan Penerima Manfaat (Baitulmal Tazkia / BMTZ) |
| Prioritas | Must |
| Versi Dokumen | 1.0 |
| Tanggal | 5 Desember 2026 |
| Status | Draft |
| Penyusun | [Nama Anggota] |
| Reviewer | [Nama Reviewer] |
| Acuan SRS | SRS-REQ-01 (SRS Subsistem Pendataan Penerima Manfaat v2.0, 26 November 2026); DC-01, DC-03; NFR-SEC-01, NFR-AUD-01, NFR-USB-01; SRS-REQ-06 dan SRS-REQ-07 (rujukan) |
| Acuan FR asal | FR-PM-05 v2.0 |
| Dokumen terkait | `bpmn.xml`, `field-validation.md`, `ui-mockup/`, `02-testing/functional/K09-pendataan-penerima-manfaat/FR-K9-005-RBAC-PENGELOLAAN-AKUN/test-scenario.md` |

> **Keputusan desain (selaras SRS):** SRS hanya mengenal satu peran internal, yaitu **Admin Pendataan** (bagian 2.3, AS-02). Peran "Staf Operasional" pada FR-PM-05 v2.0 **tidak diadopsi** pada versi ini dan dipindahkan ke Pertimbangan Masa Depan. Peran tetap disimpan sebagai atribut akun dan otorisasi dirancang agar dapat diperluas tanpa perubahan arsitektur (ASM-05-01).

## 1. Deskripsi Singkat

Seluruh pemeriksaan hak akses (menu, aksi, endpoint API, dan dokumen sensitif) dijalankan terpusat di sisi server (middleware backend), bukan hanya di antarmuka. Permintaan tanpa token sesi yang sah ditolak dengan HTTP 401; permintaan oleh pihak yang tidak berhak ditolak dengan HTTP 403 dan layar "Akses Ditolak". Hanya Admin Pendataan yang dapat mengelola akun: membuat akun, mereset kata sandi, serta mengaktifkan/menonaktifkan akun. Akun nonaktif ditolak masuk.

## 2. Aktor

| Aktor | Peran |
|---|---|
| Admin Pendataan | Pengguna internal tunggal; satu-satunya yang dapat mengelola akun. |
| Klien API Kelompok 10 | Sistem eksternal ber-token dengan scope `verification:read` / `verification:write` (hanya dirujuk). |
| Klien API Portal Transparansi (Kel. 12) | Sistem eksternal ber-token dengan scope `transparency:aggregate_read` (hanya dirujuk). |
| Sistem BMT Connect | Middleware yang memvalidasi token, peran/scope, dan status akun. |

## 3. User Stories

### US-05-01 — Membuat akun
**Sebagai** Admin Pendataan, **saya ingin** membuat akun pengguna baru **agar** anggota tim yang berwenang dapat mengakses sistem.

Kriteria penerimaan:
1. Form berisi Nama Pengguna, Nama Lengkap, Peran, dan Kata Sandi awal; seluruhnya wajib *(FLD-05-01 s.d. 05-04)*.
2. Nama pengguna harus unik; duplikat ditolak dengan pesan "Nama pengguna sudah digunakan." *(BR-05-08)*.
3. Kata sandi minimal 8 karakter dan disimpan sebagai hash satu arah, tidak pernah sebagai teks biasa *(BR-05-09)*.
4. Akun baru berstatus Aktif dan berperan Admin Pendataan *(BR-05-06)*.
5. Pembuatan akun tercatat pada log audit *(BR-05-16)*.

### US-05-02 — Mereset kata sandi
**Sebagai** Admin Pendataan, **saya ingin** mereset kata sandi sebuah akun **agar** pengguna yang lupa kata sandi dapat masuk kembali.

Kriteria penerimaan:
1. Admin memasukkan kata sandi baru (minimal 8 karakter); kata sandi lama langsung tidak berlaku *(ASM-05-05)*.
2. Kata sandi baru disimpan sebagai hash *(BR-05-09)*.
3. Sesi aktif akun tersebut dicabut *(BR-05-15, ASM-05-06)*.
4. Reset tercatat pada log audit *(BR-05-16)*.

### US-05-03 — Menonaktifkan dan mengaktifkan akun
**Sebagai** Admin Pendataan, **saya ingin** menonaktifkan atau mengaktifkan kembali akun **agar** akses dapat dikendalikan tanpa menghapus riwayat.

Kriteria penerimaan:
1. Admin dapat mengubah status akun antara Aktif dan Nonaktif dengan dialog konfirmasi.
2. Akun tidak dapat dihapus, hanya dinonaktifkan *(BR-05-14, ASM-05-08)*.
3. Admin tidak dapat menonaktifkan akunnya sendiri *(BR-05-12)*.
4. Akun aktif terakhir tidak dapat dinonaktifkan, dicek secara atomik di server *(BR-05-13)*.
5. Penonaktifan mencabut sesi aktif akun tersebut sehingga permintaan berikutnya mendapat HTTP 401 *(BR-05-11)*.
6. Perubahan status tercatat pada log audit *(BR-05-16)*.

### US-05-04 — Melihat daftar akun dan peran
**Sebagai** Admin Pendataan, **saya ingin** melihat daftar akun beserta peran dan statusnya **agar** dapat memantau siapa yang memiliki akses.

Kriteria penerimaan:
1. Tabel menampilkan Nama Pengguna, Nama Lengkap, Peran, Status, dan Login Terakhir.
2. Kata sandi dan hash tidak pernah ditampilkan.
3. Aksi "Ubah Peran" ditampilkan nonaktif dengan keterangan "Hanya tersedia satu peran." sampai peran tambahan tersedia *(ASM-05-02)*; permintaan API dengan peran selain Admin Pendataan ditolak dengan "Peran tidak valid.".
4. Halaman dan menu Pengelolaan Akun hanya terlihat dan dapat diakses oleh Admin Pendataan *(BR-05-07, BR-05-20)*.

### US-05-05 — Otorisasi terpusat di server
**Sebagai** pemilik sistem, **saya ingin** otorisasi dicek di server **agar** tidak dapat diakali lewat manipulasi antarmuka.

Kriteria penerimaan:
1. Permintaan ke halaman atau endpoint internal tanpa token sesi sah atau dengan token kedaluwarsa (lebih dari 8 jam) ditolak HTTP 401 dan pengguna diarahkan ke Login *(BR-05-02, BR-05-03)*.
2. Permintaan oleh pihak yang tidak berhak ditolak HTTP 403 dan layar "Akses Ditolak" dengan tautan kembali ke Beranda *(BR-05-04)*.
3. Bila middleware gagal membaca peran atau status akun, akses ditolak (fail-safe) dan tidak ada akses default diberikan *(BR-05-05)*.
4. Pemeriksaan identik dijalankan baik permintaan berasal dari UI maupun dikirim langsung ke API *(BR-05-01)*.

### US-05-06 — Pemisahan akses klien API dari pengguna internal
**Sebagai** pemilik sistem, **saya ingin** token klien API dibatasi pada scope-nya **agar** sistem eksternal tidak dapat mengakses fitur internal, dan sebaliknya.

Kriteria penerimaan:
1. Token klien Kelompok 10 hanya berlaku untuk endpoint verifikasi; token Portal Transparansi hanya untuk endpoint rekap publik *(BR-05-18, SRS-REQ-07)*.
2. Token klien API yang dipakai pada endpoint internal (mis. Pengelolaan Akun) atau pada endpoint di luar scope-nya ditolak HTTP 403.
3. Penerbitan dan pencabutan token klien API berada di luar cakupan fitur ini *(ASM-05-14)*.

### US-05-07 — Akun nonaktif ditolak masuk
**Sebagai** Admin Pendataan, **saya ingin** akun nonaktif tidak dapat masuk **agar** mantan pengguna tidak memiliki akses.

Kriteria penerimaan:
1. Login akun nonaktif, walau kredensial benar, ditolak dengan pesan umum "Nama pengguna atau kata sandi salah." *(BR-05-10, FR-UMUM-01)*.
2. Tidak ada token sesi baru yang diterbitkan.
3. Pesan tidak membedakan penyebab penolakan (akun nonaktif, kata sandi salah, atau nama pengguna tidak ada).

### US-05-08 — Auditabilitas perubahan akun
**Sebagai** pemilik sistem, **saya ingin** setiap perubahan akun tercatat **agar** penyalahgunaan dapat ditelusuri.

Kriteria penerimaan:
1. Pembuatan akun, reset kata sandi, dan perubahan status mencatat aktor, akun sasaran, jenis aksi, alamat IP, dan stempel waktu *(BR-05-16, ASM-05-09)*.
2. Log audit bersifat append-only dan hanya dapat dilihat oleh Admin Pendataan *(BR-05-17, ASM-05-10)*.

## 4. Matriks Hak Akses (Usulan)

Pemisahan hak akses per fitur. Kolom Admin Pendataan adalah satu-satunya peran pengguna internal (ASM-05-01); kolom klien API dirujuk dari SRS-REQ-07.

| Fitur / Endpoint | Admin Pendataan | Klien API Kel. 10 | Klien API Kel. 12 | Tanpa autentikasi |
|---|:---:|:---:|:---:|:---:|
| Halaman Login | ✔ | — | — | ✔ |
| Beranda Ringkasan Pendataan | ✔ | ✘ | ✘ | ✘ |
| Input / ubah data pemohon (CREATE/UPDATE) | ✔ | ✘ | ✘ | ✘ |
| Detail pemohon & dokumen sensitif (VIEW_DETAIL / VIEW_DOC) | ✔ | ✘ | ✘ | ✘ |
| Tandai Siap Verifikasi | ✔ | ✘ | ✘ | ✘ |
| Daftar Pemohon & Rekap Pendataan | ✔ | ✘ | ✘ | ✘ |
| Lihat Log Audit (baca saja) | ✔ | ✘ | ✘ | ✘ |
| Pengelolaan Akun (buat, reset sandi, aktif/nonaktif) | ✔ | ✘ | ✘ | ✘ |
| IF-01 GET daftar SiapVerifikasi (`verification:read`) | ✘ | ✔ | ✘ | ✘ |
| IF-02 PATCH status verifikasi (`verification:write`) | ✘ | ✔ | ✘ | ✘ |
| IF-03 GET rekap publik (`transparency:aggregate_read`) | ✘ | ✘ | ✔ | ✘ |

✔ = diizinkan; ✘ = ditolak (401 bila tanpa token sah, 403 bila token sah tetapi tidak berhak).

## 5. Di Luar Cakupan (Out of Scope)

- Layar login dan proses autentikasi itu sendiri (FR-UMUM-01); fitur ini hanya mengandalkan hasilnya.
- Penerbitan, rotasi, dan pencabutan token klien API.
- Peran tambahan (Staf Operasional, Auditor read-only, Manajemen), peninjauan akses berkala, dan notifikasi perubahan peran.
- Pembatasan percobaan login (rate limiting) dan kewajiban ganti kata sandi saat login pertama.

## 6. Asumsi

| ID | Asumsi | Dasar | Konfirmasi oleh | Status |
|---|---|---|---|---|
| ASM-05-01 | Hanya satu peran: Admin Pendataan; "Staf Operasional" ditunda. Peran tetap disimpan sebagai atribut akun agar dapat diperluas. | SRS 2.3, AS-02; keputusan tim | Reviewer / BMTZ | Belum dikonfirmasi |
| ASM-05-02 | Aksi "Ubah Peran" tampil nonaktif; API menolak nilai peran selain Admin Pendataan. | Konsekuensi ASM-05-01 | Reviewer | Belum dikonfirmasi |
| ASM-05-06 | Penonaktifan dan reset kata sandi mencabut sesi aktif seketika. | Isu Terbuka FR-PM-05 (pilihan paling aman) | Reviewer / Angkatan 24 | Belum dikonfirmasi |
| ASM-05-07 | Admin tidak boleh menonaktifkan akunnya sendiri; akun aktif terakhir dilindungi dengan pengecekan atomik. | Isu Terbuka FR-PM-05 | Reviewer | Belum dikonfirmasi |
| ASM-05-09 | Pencatatan audit perubahan akun membutuhkan kolom/penanda target akun pada `access_audit_logs` (saat ini hanya `target_beneficiary_id`) dan jenis aksi baru. | SRS bagian 6 (struktur tabel) | Tim desain database Angkatan 24 | Perlu keputusan |
| ASM-05-10 | Log audit hanya dilihat oleh Admin Pendataan. | SRS 2.3 ("pantau log audit") | Reviewer | Belum dikonfirmasi |
| ASM-05-15 | Tabel `users` perlu kolom peran (saat ini: user_id, username, password_hash, full_name, is_active, last_login_at). | SRS bagian 6 | Tim desain database Angkatan 24 | Perlu keputusan |

Daftar asumsi lengkap ada di `field-validation.md` bagian 7.

## 7. Ketergantungan

| Ketergantungan | Keterangan |
|---|---|
| FR-UMUM-01 | Autentikasi, penerbitan token, dan penolakan akun nonaktif saat login. |
| FR log audit (FR-PM-06 asal) | Penyimpanan jejak perubahan akun. |
| Semua FR lain | Memakai pemeriksaan otorisasi dari FR ini (termasuk FR-K9-004). |
| FR integrasi API (SRS-REQ-07) | Scope token klien API. |

## 8. Matriks Keterlacakan

| User Story | SRS | Aturan Bisnis | Proses BPMN | Test Case |
|---|---|---|---|---|
| US-05-01 | SRS-REQ-01 | BR-05-06, 07, 08, 09, 16 | Process_05_Akun | TC-K9-005-001, 002, 007, 008, 019, 022, 023 |
| US-05-02 | SRS-REQ-01, NFR-SEC-01 | BR-05-09, 15, 16 | Process_05_Akun | TC-K9-005-003, 019 |
| US-05-03 | SRS-REQ-01 | BR-05-11, 12, 13, 14, 16 | Process_05_Akun (D_G4) | TC-K9-005-004, 005, 012, 014, 015 |
| US-05-04 | SRS-REQ-01 | BR-05-06, 07, 20 | Process_05_Akun | TC-K9-005-006, 011, 020 |
| US-05-05 | SRS-REQ-01, DC-01, DC-03 | BR-05-01 s.d. 05 | Process_05_Otorisasi | TC-K9-005-009, 010, 016, 017, 018 |
| US-05-06 | SRS-REQ-07, DC-03 | BR-05-18 | Process_05_Otorisasi | TC-K9-005-013 |
| US-05-07 | SRS-REQ-01 | BR-05-10, 11 | Process_05_Login | TC-K9-005-012, 021, 024 |
| US-05-08 | NFR-AUD-01, SRS-REQ-06 | BR-05-16, 17 | D_T6 | TC-K9-005-019 |

## 9. Riwayat Perubahan

| Versi | Tanggal | Penyusun | Perubahan |
|---|---|---|---|
| 1.0 | 5 Desember 2026 | [Nama Anggota] | Dokumen awal dari FR-PM-05 v2.0; diselaraskan ke SRS v2.0 (peran tunggal Admin Pendataan, dapat diperluas); ditambah matriks hak akses, perlindungan akun sendiri/terakhir, dan pemisahan scope klien API. |

## 10. Persetujuan (Sign-off)

| Peran | Nama | Tanggal | Tanda Tangan / Persetujuan |
|---|---|---|---|
| Penyusun | [Nama Anggota] | | |
| Reviewer | [Nama Reviewer] | | |
| Penyetuju | [Pak Endy / Dosen] | | |

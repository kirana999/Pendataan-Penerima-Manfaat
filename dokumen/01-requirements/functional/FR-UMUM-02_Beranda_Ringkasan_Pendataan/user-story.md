# User Story — FR-UMUM-02: Beranda Ringkasan Pendataan & Sinkronisasi

> **Proyek:** BMT Connect — Subsistem Pendataan Penerima Manfaat (Baitulmal Tazkia / BMTZ)
> **Prioritas:** Must · **Referensi:** FR v2.0 · UI-02 · TS-UMUM02

## US-UMUM02-01 — Ringkasan beban kerja per status

**Sebagai** Petugas Pendataan, **saya ingin** melihat jumlah pemohon per status **agar** tahu beban kerja yang tertunda.

Kriteria penerimaan:
- Kartu jumlah tampil untuk setiap status dan sesuai data (TS-UMUM02-001, -009).
- Tanpa data pemohon, semua kartu menampilkan 0 dan tabel menampilkan keadaan kosong tanpa galat (TS-UMUM02-006).
- Kartu dan daftar disaring sesuai hak akses peran (TS-UMUM02-003).
- Beranda tidak menampilkan nominal penyaluran dana (TS-UMUM02-004).

## US-UMUM02-02 — Pengajuan terbaru dengan NIK tersamar

**Sebagai** Petugas, **saya ingin** melihat pengajuan terbaru dengan NIK tersamar **agar** cepat membuka data tanpa membuka identitas lengkap.

Kriteria penerimaan:
- Tabel menampilkan No. Registrasi, Nama, NIK tersamar, Kategori, Badge Status, dan Tanggal (TS-UMUM02-002).
- NIK tampil tersamar (contoh 3201************), tidak pernah 16 digit penuh (TS-UMUM02-007).
- Baris diurutkan dari tanggal terbaru (cross check basis data).
- Bila gagal memuat, tampil pesan galat yang jelas tanpa data parsial (TS-UMUM02-008).

## US-UMUM02-03 — Status sinkronisasi read-only

**Sebagai** Admin, **saya ingin** melihat status hasil sinkronisasi dari Kelompok 10 secara read-only **agar** tahu perkembangan verifikasi.

Kriteria penerimaan:
- Status DalamVerifikasi, Layak, TidakLayak tidak dapat diubah dari antarmuka Kel. 9 (TS-UMUM02-005).
- Setelah PATCH status dari Kel. 10, jumlah kartu dan badge pemohon berubah sesuai setelah beranda dimuat ulang (TS-UMUM02-010).

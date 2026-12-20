# NFR-PPM-K09-005-02: Atomisitas Transaksi dan Perilaku Fail-Safe saat Gangguan Layanan

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-005-02 |
| **Kategori** | Keandalan & Toleransi Kesalahan (NFR-PPM-K09-005) |
| **Prioritas** | Tinggi (Must) |
| **Sumber FR** | `FR-UMUM-02` (Bab 11), `FR-PM-01` (Bab 5), `FR-PM-02` (Bab 9, 11), `FR-PM-03` (Bab 5), `FR-PM-05` (Bab 5), `FR-PM-07` (Bab 5) |

---

## 1. Kebutuhan Tercatat di FR

- **Pencegahan Data Parsial dan Rekaman Yatim (*Orphan Records*):**
  - Saat terjadi gangguan basis data selama penyimpanan pemohon baru (`FR-PM-01`), transaksi wajib dibatalkan sepenuhnya (*rollback*) sehingga tidak ada data pemohon atau anggota keluarga parsial yang tersimpan dan tidak ada nomor registrasi yang terpakai sia-sia.
  - Saat pengguna memilih *"Batalkan Pengajuan (Duplikat)"* pada modal data ganda (`FR-PM-02`), tidak boleh ada data pemohon baru yang tersisa di basis data.
  - Saat terjadi kegagalan penyimpanan berkas ke *object storage* (`FR-PM-03`), sistem tidak boleh meninggalkan catatan metadata dokumen yatim di basis data.
- **Mode *Fail-Safe* pada Otorisasi Middleware:** Apabila *middleware* otorisasi server gagal membaca atribut peran akun akibat gangguan internal, sistem wajib bersikap *fail-safe* dengan menolak permintaan (tidak pernah memberikan hak akses *default* ke fitur terlindungi).

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Ketahanan Layanan Baca:** Saat basis data mengalami gangguan pada operasi baca (Beranda, pencarian/rekap, atau `GET /ready-for-verification`), aplikasi harus menangani kegagalan secara terkendali dengan pesan galat tanpa menghentikan proses aplikasi (*crash*).

## 3. Isu Terbuka / Menunggu Penetapan

- Perilaku resmi sistem apabila layanan pemindaian data ganda (`FR-PM-02`) gagal akibat gangguan basis data saat tombol simpan ditekan — usulan yang tercatat di FR adalah **memblokir penyimpanan dan menampilkan pesan galat** agar tidak ada data masuk tanpa melewati pemeriksaan duplikasi, namun masih menunggu konfirmasi akhir (`FR-PM-02` Bab 9).
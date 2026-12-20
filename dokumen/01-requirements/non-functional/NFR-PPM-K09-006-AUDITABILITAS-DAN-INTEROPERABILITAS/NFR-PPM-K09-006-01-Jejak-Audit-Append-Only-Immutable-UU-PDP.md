# NFR-PPM-K09-006-01: Jejak Audit Append-Only dan Immutable (Kepatuhan UU PDP)

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-006-01 |
| **Kategori** | Auditabilitas & Interoperabilitas Lintas Subsistem (NFR-PPM-K09-006) |
| **Prioritas** | Kritis (Must) |
| **Sumber FR** | `FR-PM-01` (Bab 6), `FR-PM-02` (Bab 5, 6), `FR-PM-03` (Bab 5, 6), `FR-PM-04` (Bab 7), `FR-PM-05` (Bab 6), `FR-PM-06` (Bab 2, 4, 5, 6, 8), `FR-PM-07` (Bab 5, 6) |

---

## 1. Kebutuhan Tercatat di FR

- **Sifat *Append-Only* dan *Immutable*:** Seluruh catatan log audit akses dan perubahan data pribadi wajib bersifat **append-only** dan **immutable** (tidak dapat diubah maupun dihapus oleh peran pengguna mana pun maupun akun aplikasi di tingkat basis data) guna memenuhi akuntabilitas UU PDP (`NFR-S3`, `FR-PM-06` Bab 2, 5, 6).
- **Pembatasan Antarmuka dan Basis Data:** Antarmuka *Log Audit Akses Data Pribadi* (`UI-08`) bersifat *read-only* sepenuhnya tanpa tombol/kontrol ubah atau hapus, serta hak akses SQL `UPDATE` dan `DELETE` pada tabel log audit wajib diblokir bagi akun aplikasi (`FR-PM-06` Bab 4, 5, 7).
- **Atribut Wajib Rekaman Log:** Setiap entri log audit wajib merekam seluruh atribut berikut secara lengkap:
  1. **Timestamp** dalam zona waktu **WIB (UTC+7)**;
  2. **Identitas Aktor** (pengguna internal) atau **Identitas Klien API** (untuk pertukaran lintas subsistem);
  3. **Nomor Registrasi** pemohon (`BMT-PM-YYYYMM-XXXX`);
  4. **Jenis Aksi** dari himpunan nilai baku: `CREATE`, `VIEW_DETAIL`, `VIEW_DOC`, `UPDATE`, atau `API_SYNC`;
  5. **Alamat IP** sumber permintaan (`FR-PM-06` Bab 5).

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Pemetaan Pemicu Aksi:**
  - `CREATE`: penyimpanan data pemohon baru (`FR-PM-01`), termasuk penyimpanan dengan status `DitandaiGanda` beserta alasannya (`FR-PM-02`).
  - `VIEW_DETAIL`: pembukaan halaman rincian biodata pemohon (`FR-PM-04`, `FR-PM-06`).
  - `VIEW_DOC`: permintaan pratinjau dokumen pendukung sensitif (`FR-PM-03`, `FR-PM-06`).
  - `UPDATE`: pembaruan data pemohon (`FR-PM-01`, `FR-PM-06`).
  - `API_SYNC`: setiap transaksi pertukaran data melalui endpoint integrasi REST API (`FR-PM-07`).

## 3. Isu Terbuka / Menunggu Penetapan

- **Hak Akses Penampil Log:** Penetapan peran spesifik yang diizinkan mengakses antarmuka *Log Audit Akses Data Pribadi* belum ditetapkan (`FR-PM-05` Bab 9, `FR-PM-06` Bab 4, 9).
- **Masa Retensi Log:** Durasi penyimpanan wajib (*retention period*) untuk arsip log audit belum ditetapkan (`FR-PM-06` Bab 9).
- **Perluasan Jenis Aksi Audit:** Pencatatan peristiwa autentikasi (`login`/`logout`) dan operasi pengelolaan akun/peran (`FR-PM-05` Bab 6, 9) sebagai entri log audit tersendiri masih menunggu konfirmasi (`FR-PM-06` Bab 9).
- **Fitur Filter & Ekspor Log:** Kebutuhan pencarian/penyaringan dan ekspor laporan pada antarmuka log audit belum dispesifikasikan (`FR-PM-06` Bab 9).
- **Mekanisme Tamper-Evident:** Penandatanganan *hash* berantai antar-entri log dicatat sebagai pertimbangan pengembangan masa depan (`FR-PM-06` Bab 10).
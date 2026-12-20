# NFR-PPM-K09-001-01: Enkripsi Object Storage Privat dan Pratinjau Pre-Signed URL

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-001-01 |
| **Kategori** | Keamanan, Privasi & Kepatuhan (NFR-PPM-K09-001) |
| **Prioritas** | Kritis (Must) |
| **Sumber FR** | `FR-PM-03` (Bab 2, 4, 5, 6), `FR-PM-06` (Bab 5), `FR-PM-07` (Bab 4, 6) |

---

## 1. Kebutuhan Tercatat di FR

- **Enkripsi Penyimpanan (*Encryption at Rest*):** Seluruh dokumen pendukung digital pemohon (KTP, Kartu Keluarga, SKTM, Proposal, dan dokumen Lainnya) wajib disimpan pada *object storage* privat terenkripsi menggunakan algoritma **AES-256**.
- **Pelarangan URL Publik Permanen:** Berkas dokumen pendukung tidak boleh pernah dapat diakses melalui tautan/URL publik permanen maupun akses langsung ke *bucket* tanpa tanda tangan otorisasi.
- **Mekanisme Pratinjau Sementara:** Pratinjau dokumen di antarmuka pengguna maupun pengiriman tautan dokumen ke Subsistem Verifikasi Kelayakan (Kelompok 10) melalui `GET /api/v1/beneficiaries/ready-for-verification` hanya boleh menggunakan **pre-signed URL berumur pendek tepat 5 menit**.
- **Keterikatan dengan Jejak Audit:** Pembuatan dan pemberian *pre-signed URL* untuk pratinjau dokumen wajib disertai pencatatan aksi `VIEW_DOC` pada log audit sebelum akses diberikan.

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Batas Umur Tautan:** Tautan *pre-signed URL* berlaku selama **5 menit** sejak diterbitkan; permintaan akses pada detik setelah menit ke-5 (misalnya menit 05:01) wajib ditolak sebagai kedaluwarsa oleh *object storage*.
- **Isolasi Bucket:** Konfigurasi *bucket* penyimpanan harus menolak seluruh permintaan HTTP tanpa parameter tanda tangan kriptografis yang sah.

## 3. Isu Terbuka / Menunggu Penetapan

- Mekanisme dan kebijakan penggantian atau penghapusan fisik berkas pada *object storage* setelah berkas terunggah atau setelah status pemohon menjadi `SiapVerifikasi` belum ditetapkan (`FR-PM-03` Bab 9).
- Pemindaian antivirus otomatis terhadap berkas unggahan dicatat sebagai pertimbangan pengembangan masa depan (`FR-PM-03` Bab 10).
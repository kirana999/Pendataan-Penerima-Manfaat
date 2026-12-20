# Kategori NFR-PPM-K09-001: Keamanan, Privasi & Kepatuhan (UU PDP)

> **Kode Kategori:** NFR-PPM-K09-001  
> **Subsistem:** Subsistem Pendataan Penerima Manfaat (Kelompok 9)  
> **Referensi Utama:** UU No. 27 Tahun 2022 (UU PDP), SRS-REQ-01, SRS-REQ-04 s.d. SRS-REQ-07, NFR-S2, NFR-S3

---

## Ringkasan Kategori

Kategori ini menetapkan pengendalian kerahasiaan data pribadi calon penerima manfaat, penyimpanan dokumen sensitif, anonimisasi data publik, serta mekanisme autentikasi dan otorisasi baik untuk pengguna antarmuka web maupun klien integrasi REST API lintas subsistem.

## Daftar Butir NFR

| ID Butir | Nama Berkas | Topik | FR Terkait |
|---|---|---|---|
| `NFR-PPM-K09-001-01` | `NFR-PPM-K09-001-01-Enkripsi-Object-Storage-dan-PreSigned-URL.md` | Enkripsi AES-256 pada *object storage* privat dan akses pratinjau lewat *pre-signed URL* 5 menit | `FR-PM-03`, `FR-PM-06`, `FR-PM-07` |
| `NFR-PPM-K09-001-02` | `NFR-PPM-K09-001-02-Masking-PII-dan-Minimisasi-Data-UU-PDP.md` | Penyamaran NIK & No. KK pada tampilan daftar/beranda dan perlindungan akses hasil duplikasi | `FR-UMUM-02`, `FR-PM-01`, `FR-PM-02`, `FR-PM-04` |
| `NFR-PPM-K09-001-03` | `NFR-PPM-K09-001-03-Zero-PII-dan-K-Anonymity-Rekap-Publik.md` | Penghapusan PII pada rekapitulasi serta penerapan *k-anonymity* ≥ 3 pada API publik | `FR-PM-04`, `FR-PM-07` |
| `NFR-PPM-K09-001-04` | `NFR-PPM-K09-001-04-Autentikasi-dan-Scope-REST-API.md` | Autentikasi Bearer Token / OAuth2 Client Credentials dan pembatasan *scope* ketat per endpoint | `FR-PM-07` |
| `NFR-PPM-K09-001-05` | `NFR-PPM-K09-001-05-Otorisasi-RBAC-Server-Side-dan-Manajemen-Akun.md` | Validasi RBAC terpusat di sisi server (HTTP 403), penyimpanan *hash* sandi, dan isolasi akun nonaktif | `FR-UMUM-02`, `FR-PM-05`, `FR-PM-06` |
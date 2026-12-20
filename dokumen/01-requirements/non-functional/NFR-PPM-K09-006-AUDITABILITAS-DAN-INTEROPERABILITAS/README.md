# Kategori NFR-PPM-K09-006: Auditabilitas & Interoperabilitas Lintas Subsistem

> **Kode Kategori:** NFR-PPM-K09-006  
> **Subsistem:** Subsistem Pendataan Penerima Manfaat (Kelompok 9)  
> **Referensi Utama:** `FR-PM-01` s.d. `FR-PM-07`, SRS-REQ-06, SRS-REQ-07, NFR-S3

---

## Ringkasan Kategori

Kategori ini mengatur standar pencatatan jejak audit kepatuhan UU PDP yang tidak dapat diubah, serta standar pertukaran data REST API lintas subsistem dengan Subsistem Verifikasi Kelayakan (Kelompok 10) dan Portal Transparansi Publik (Kelompok 12).

## Daftar Butir NFR

| ID Butir | Nama Berkas | Topik | FR Terkait |
|---|---|---|---|
| `NFR-PPM-K09-006-01` | `NFR-PPM-K09-006-01-Jejak-Audit-Append-Only-Immutable-UU-PDP.md` | Struktur atribut jejak audit, zona waktu WIB, dan sifat *append-only / immutable* | `FR-PM-01` s.d. `FR-PM-07` |
| `NFR-PPM-K09-006-02` | `NFR-PPM-K09-006-02-Standar-Kontrak-REST-API-JSON-dan-Versi-Endpoint.md` | Konsistensi format JSON, versi URI `/api/v1`, dan integrasi lintas subsistem | `FR-PM-02`, `FR-PM-03`, `FR-PM-04`, `FR-PM-06`, `FR-PM-07` |
# Kategori NFR-PPM-K09-004: Akurasi & Integritas Data (Data Accuracy & Integrity)

> **Kode Kategori:** NFR-PPM-K09-004  
> **Subsistem:** Subsistem Pendataan Penerima Manfaat (Kelompok 9)  
> **Referensi Utama:** `FR-UMUM-02`, `FR-PM-01`, `FR-PM-02`, `FR-PM-03`, `FR-PM-04`, `FR-PM-07`

---

## Ringkasan Kategori

Kategori ini menjamin ketepatan format identitas pendaftaran, pemisahan aturan validasi antarjenis pemohon, ketepatan ambang deteksi duplikasi rumah tangga, serta konsistensi status siklus hidup penerima manfaat dan batasan ruang lingkup data antar-subsistem.

## Daftar Butir NFR

| ID Butir | Nama Berkas | Topik | FR Terkait |
|---|---|---|---|
| `NFR-PPM-K09-004-01` | `NFR-PPM-K09-004-01-Keunikan-Nomor-Registrasi-dan-Validasi-Entitas.md` | Keunikan format `BMT-PM-YYYYMM-XXXX`, validasi NIK/KK 16 digit, serta pemisahan pemohon Perorangan vs Lembaga | `FR-PM-01`, `FR-PM-03` |
| `NFR-PPM-K09-004-02` | `NFR-PPM-K09-004-02-Akurasi-Deteksi-Data-Ganda-dan-Alasan-DitandaiGanda.md` | Akurasi pencocokan eksak NIK/KK, ambang kemiripan `Nama + Alamat` ≥ 80%, dan kewajiban alasan `DitandaiGanda` | `FR-PM-01`, `FR-PM-02`, `FR-PM-06`, `FR-PM-07` |
| `NFR-PPM-K09-004-03` | `NFR-PPM-K09-004-03-Integritas-Siklus-Status-ReadOnly-dan-Pemisahan-Nominal.md` | Status hasil verifikasi Kel. 10 bersifat *read-only*, syarat kelengkapan *handoff*, dan pemblokiran nominal dana | `FR-UMUM-02`, `FR-PM-03`, `FR-PM-04`, `FR-PM-07` |
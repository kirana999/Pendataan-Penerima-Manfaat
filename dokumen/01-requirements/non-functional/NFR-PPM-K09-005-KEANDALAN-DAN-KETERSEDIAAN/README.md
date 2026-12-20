# Kategori NFR-PPM-K09-005: Keandalan & Toleransi Kesalahan (Reliability & Fault Tolerance)

> **Kode Kategori:** NFR-PPM-K09-005  
> **Subsistem:** Subsistem Pendataan Penerima Manfaat (Kelompok 9)  
> **Referensi Utama:** `FR-UMUM-02`, `FR-PM-01` s.d. `FR-PM-07`

---

## Ringkasan Kategori

Kategori ini memastikan sistem mempertahankan integritas keamanan dan konsistensi data saat terjadi kegagalan komponen (basis data, penyimpanan objek, atau layanan pencatatan audit), termasuk kewajiban membatalkan akses sensitif (*fail-closed*) dan mencegah tersimpannya rekaman setengah jadi (*orphan/partial records*).

## Daftar Butir NFR

| ID Butir | Nama Berkas | Topik | FR Terkait |
|---|---|---|---|
| `NFR-PPM-K09-005-01` | `NFR-PPM-K09-005-01-Perilaku-Fail-Closed-Akses-Dokumen-Sensitif.md` | Pembatalan otomatis pratinjau dokumen sensitif (*fail-closed*) saat penulisan log audit gagal | `FR-PM-03`, `FR-PM-06` |
| `NFR-PPM-K09-005-02` | `NFR-PPM-K09-005-02-Atomisitas-Transaksi-dan-Fail-Safe-Gangguan-Layanan.md` | Transaksi atomik penyimpanan data/berkas dan mode *fail-safe* saat gangguan basis data/middleware | `FR-UMUM-02`, `FR-PM-01` s.d. `FR-PM-05`, `FR-PM-07` |
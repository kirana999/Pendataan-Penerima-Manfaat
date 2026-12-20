# Kategori NFR-PPM-K09-002: Kinerja & Efisiensi Waktu Respons (Performa)

> **Kode Kategori:** NFR-PPM-K09-002  
> **Subsistem:** Subsistem Pendataan Penerima Manfaat (Kelompok 9)  
> **Referensi Utama:** `FR-UMUM-02`, `FR-PM-02`, `FR-PM-03`, `FR-PM-04`, `FR-PM-06`, `FR-PM-07`

---

## Ringkasan Kategori

Kategori ini mendefinisikan ekspektasi kinerja dan waktu respons sistem pada operasi kritis pendataan, meliputi pemuatan ringkasan beranda, pencarian dan agregasi rekapitulasi pada volume data besar, unggah berkas hingga 5 MB, pemindaian duplikasi saat simpan, pencatatan log audit sinkron, serta layanan REST API lintas subsistem.

> **Catatan Keterlacakan SRS/FR:** Pada seluruh dokumen FR v2.0, persyaratan kinerja dinyatakan dalam bentuk kualitatif (*"waktu respons wajar" / "tidak menghambat secara signifikan"*) dengan catatan eksplisit bahwa **target angka metrik (detik/milidetik/konkurensi) belum ditetapkan di SRS**. Pemisahan antara kebutuhan kualitatif dan target numerik yang masih terbuka dipertahankan secara ketat pada setiap berkas di bawah ini.

## Daftar Butir NFR

| ID Butir | Nama Berkas | Topik | FR Terkait |
|---|---|---|---|
| `NFR-PPM-K09-002-01` | `NFR-PPM-K09-002-01-Waktu-Respons-Beranda-dan-Pencarian-Data-Besar.md` | Waktu muat beranda pasca-login serta respons pencarian, filter, dan rekap agregat pada data besar | `FR-UMUM-02`, `FR-PM-04` |
| `NFR-PPM-K09-002-02` | `NFR-PPM-K09-002-02-Performa-Unggah-Berkas-dan-Pemindaian-Duplikasi.md` | Efisiensi unggah dokumen terenkripsi ≤ 5 MB dan pemindaian data ganda saat penyimpanan | `FR-PM-01`, `FR-PM-02`, `FR-PM-03` |
| `NFR-PPM-K09-002-03` | `NFR-PPM-K09-002-03-Performa-Penulisan-Log-Audit-dan-REST-API.md` | Latensi pencatatan log audit sinkron serta waktu respons endpoint REST API lintas subsistem | `FR-PM-06`, `FR-PM-07` |
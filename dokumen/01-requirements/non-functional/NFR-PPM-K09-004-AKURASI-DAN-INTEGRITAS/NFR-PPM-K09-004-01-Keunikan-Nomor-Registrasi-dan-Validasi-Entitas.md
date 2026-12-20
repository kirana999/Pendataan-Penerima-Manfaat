# NFR-PPM-K09-004-01: Keunikan Nomor Registrasi dan Integritas Validasi Entitas Pemohon

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-004-01 |
| **Kategori** | Akurasi & Integritas Data (NFR-PPM-K09-004) |
| **Prioritas** | Kritis (Must) |
| **Sumber FR** | `FR-PM-01` (Bab 2, 4, 5, 6, 8), `FR-PM-03` (Bab 5, 8) |

---

## 1. Kebutuhan Tercatat di FR

- **Keunikan Nomor Registrasi Otomatis:** Setiap pengajuan pemohon baru yang berhasil disimpan wajib memperoleh nomor registrasi unik yang dihasilkan otomatis oleh sistem tanpa duplikasi dalam format baku **`BMT-PM-YYYYMM-XXXX`** (`FR-PM-01` Bab 5, 6).
- **Validasi Identitas Kependudukan (Perorangan/Keluarga):** Untuk kategori pemohon `Perorangan/Keluarga`, kolom `NIK` pemohon utama, `Nomor KK` (sebagai pengidentifikasi satu rumah tangga), serta `NIK` setiap anggota keluarga dalam tabel dinamis 1 KK wajib tervalidasi tepat **16 digit angka numerik** (menolak panjang < 16 atau > 16 digit maupun karakter non-angka).
- **Pemisahan Aturan Validasi Lembaga:** Untuk kategori pemohon `Lembaga`, sistem wajib mewajibkan pengisian `Nama Lembaga`, `Nama Penanggung Jawab`, dan `Nomor Kontak`, serta membebaskan kewajiban pengisian `NIK` dan susunan anggota keluarga.

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Kardinalitas Rumah Tangga:** Satu pengajuan `Perorangan/Keluarga` merepresentasikan satu rumah tangga dalam satu Kartu Keluarga (`1 KK`).
- **Validasi Berkas Dokumen:** Setiap unggahan dokumen harus memiliki format `PDF`, `JPG`, atau `PNG` dengan ukuran bersih `> 0 byte` dan `≤ 5 MB` (berkas kosong 0 byte wajib ditolak).

## 3. Isu Terbuka / Menunggu Penetapan

- Perilaku penomoran urut `XXXX` pada `BMT-PM-YYYYMM-XXXX` (apakah di-reset menjadi `0001` setiap pergantian bulan `YYYYMM` dan batas kapasitas maksimumnya) belum ditetapkan (`FR-PM-01` Bab 9).
- Daftar nilai master (*enum*/referensi tetap) untuk `Kategori Bantuan`, `Hubungan Keluarga`, dan `Status Tempat Tinggal`, serta batas maksimum jumlah anggota keluarga dan validasi rentang usia belum ditetapkan (`FR-PM-01` Bab 9).
- Ketentuan mengenai apakah pemohon dapat disimpan sebagai draf sementara tanpa menjalankan pemeriksaan data ganda masih menunggu keputusan (`FR-PM-01` Bab 9).
- Kepastian rincian dokumen wajib untuk pemohon `Lembaga` serta apakah pemohon wajib mengunggah `SKTM` dan `Proposal` sekaligus atau cukup salah satunya (`SKTM/Proposal`) belum ditetapkan (`FR-PM-03` Bab 9).
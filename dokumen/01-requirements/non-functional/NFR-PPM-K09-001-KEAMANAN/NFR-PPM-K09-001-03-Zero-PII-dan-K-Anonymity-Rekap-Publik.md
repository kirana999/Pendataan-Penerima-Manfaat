# NFR-PPM-K09-001-03: Kebijakan Zero PII dan Aturan k-Anonymity pada Rekapitulasi Publik

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-001-03 |
| **Kategori** | Keamanan, Privasi & Kepatuhan (NFR-PPM-K09-001) |
| **Prioritas** | Kritis (Must) |
| **Sumber FR** | `FR-PM-04` (Bab 4, 5, 6), `FR-PM-07` (Bab 2, 4, 5, 6) |

---

## 1. Kebutuhan Tercatat di FR

- **Zero PII pada Rekapitulasi Internal & Publik:** Baik halaman *Rekapitulasi Pendataan* internal (`FR-PM-04`) maupun endpoint publik `GET /api/v1/beneficiaries/public-recap` (`FR-PM-07`) wajib menerapkan prinsip **Zero PII** — tidak boleh memuat nama pemohon, NIK, Nomor KK, alamat domisili, maupun atribut identitas individu lainnya.
- **Aturan *k-Anonymity* ≥ 3 pada Endpoint Publik:** Endpoint `GET /api/v1/beneficiaries/public-recap` yang dikonsumsi Portal Transparansi Publik (Kelompok 12) wajib menerapkan ambang privasi kelompok **k-anonymity ≥ 3** per kategori bantuan dan periode. Kelompok agregasi dengan jumlah pemohon **kurang dari 3 (< 3)** wajib disamarkan atau tidak ditampilkan.

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Batas Ambang *k-Anonymity*:** Kelompok agregasi dengan **2 pemohon** wajib disamarkan/disembunyikan, sedangkan kelompok dengan **≥ 3 pemohon** diizinkan untuk ditampilkan pada payload publik.
- **Lingkup Data Agregat:** Data yang dikeluarkan hanya berupa hitungan jumlah (*count*) per kategori bantuan dan status siklus hidup (`Perorangan/KK`, `Lembaga`, `SiapVerifikasi`, `Layak`, `TidakLayak`) pada periode terkait.

## 3. Isu Terbuka / Menunggu Penetapan

- Mekanisme teknis penanganan kelompok kecil (`< 3`) pada `public-recap` — apakah baris kategori disembunyikan sepenuhnya atau digabungkan ke kategori umum/lainnya — belum ditetapkan (`FR-PM-07` Bab 9).
- Penerapan aturan *k-anonymity ≥ 3* yang sama pada tampilan UI *Rekapitulasi Pendataan* internal (`FR-PM-04`) masih menunggu konfirmasi (`FR-PM-04` Bab 9).
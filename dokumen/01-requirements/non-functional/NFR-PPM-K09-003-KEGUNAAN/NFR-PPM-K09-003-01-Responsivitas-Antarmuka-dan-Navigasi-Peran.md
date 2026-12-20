# NFR-PPM-K09-003-01: Responsivitas Antarmuka Lintas Perangkat dan Navigasi Sesuai Peran

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-003-01 |
| **Kategori** | Kemudahan Penggunaan & Pengalaman Pengguna (NFR-PPM-K09-003) |
| **Prioritas** | Tinggi (Must) |
| **Sumber FR** | `FR-UMUM-02` (Bab 6), `FR-PM-01` (Bab 4, 6), `FR-PM-04` (Bab 6), `FR-PM-05` (Bab 4, 6) |

---

## 1. Kebutuhan Tercatat di FR

- **Responsivitas Desktop dan Seluler:** Seluruh tampilan antarmuka web — termasuk Beranda ringkasan pendataan (`FR-UMUM-02`), Formulir Pemohon Baru dengan tabel dinamis anggota keluarga (`FR-PM-01`), serta kontrol pencarian, filter, dan tabel Daftar Pemohon (`FR-PM-04`) — wajib dapat digunakan secara responsif pada layar perangkat **desktop maupun seluler (*mobile responsive*)**.
- **Penyajian Menu Sesuai Hak Akses Peran:** Menu navigasi antarmuka hanya menampilkan fitur dan halaman yang menjadi hak akses peran pengguna yang sedang masuk (`FR-PM-05` Bab 6). Menu khusus administrasi (seperti *Pengelolaan Akun dan Peran*) tidak ditampilkan pada sesi `Staf Operasional`.

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Konsistensi Konteks Lingkungan:** Antarmuka wajib beroperasi normal pada peramban web modern di lingkungan sistem operasi desktop (misalnya Windows 10) maupun peramban seluler (misalnya Android).
- **Layar Akses Ditolak:** Apabila pengguna mencoba mengakses rute URL secara langsung di luar hak akses perannya, antarmuka menyediakan layar *"Akses Ditolak"* lengkap dengan tautan navigasi kembali ke Beranda (`FR-PM-05` Bab 4).

## 3. Isu Terbuka / Menunggu Penetapan

- Standar ukuran layar minimum (*breakpoint* piksel spesifik) tidak dirinci secara eksplisit di dalam dokumen FR.
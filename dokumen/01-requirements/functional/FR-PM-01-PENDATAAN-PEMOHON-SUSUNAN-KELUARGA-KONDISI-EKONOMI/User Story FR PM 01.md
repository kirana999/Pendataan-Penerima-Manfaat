# User Stories — FR-PM-01
## Pendataan Pemohon, Susunan Keluarga (1 KK) & Kondisi Ekonomi

**Proyek:** BMT Connect — Subsistem Pendataan Penerima Manfaat (Baitulmal Tazkia / BMTZ)  
**Referensi:** FR-PM-01 versi 2.0 · UI-03 · TS-PM-01  
**Prioritas:** Must  
**Peran pengguna:** Admin Pendataan / Staf Operasional (Petugas)

---

## US-01 — Mencatat pemohon perorangan/keluarga beserta anggota KK

**User story**

Sebagai **Petugas Pendataan**, saya ingin mencatat biodata pemohon beserta anggota dalam 1 KK dan kondisi ekonomi awal, agar kondisi rumah tangga calon penerima manfaat tergambar utuh.

### Acceptance Criteria

1. Petugas dapat memilih jenis pemohon **Perorangan/Keluarga**.
2. Sistem menyediakan input Nama Lengkap, NIK, Nomor KK, dan Alamat Domisili.
3. Nama Lengkap dan Alamat Domisili wajib diisi.
4. NIK pemohon wajib berupa tepat 16 digit angka. Jika tidak valid, sistem menampilkan pesan: **“NIK harus terdiri dari 16 digit angka.”**
5. Nomor KK wajib berupa tepat 16 digit angka. Jika kosong/tidak valid, sistem menampilkan pesan: **“Nomor KK wajib diisi 16 digit.”**
6. Petugas dapat mencatat susunan anggota 1 KK dengan data Nama, NIK, Hubungan Keluarga, Usia, Status Aktivitas/Pekerjaan, serta Kondisi Kesehatan/Disabilitas.
7. NIK setiap anggota keluarga harus tepat 16 digit angka.
8. Petugas dapat mengisi kondisi ekonomi awal yang meliputi Pekerjaan Utama, Estimasi Penghasilan Bulanan, Jumlah Tanggungan, Status Tempat Tinggal, dan Tujuan Bantuan.
9. Saat petugas memilih **Simpan & Cek Duplikasi**, sistem memvalidasi kolom wajib dan format data.
10. Jika validasi lolos, sistem membuat nomor registrasi unik dengan format **BMT-PM-YYYYMM-XXXX**, menjalankan pemeriksaan data ganda melalui **FR-PM-02**, lalu menyimpan data dengan status awal **Draft/Diajukan**.
11. Setelah data tersimpan, sistem mencatat log audit aksi **CREATE**.

### Skenario penerimaan yang dirujuk

- TS-PM01-001 — Simpan pemohon Perorangan valid dengan anggota KK.
- TS-PM01-003 — Tambah dan hapus baris anggota keluarga.
- TS-PM01-004 — NIK berisi huruf.
- TS-PM01-005 — Nomor KK kosong.
- TS-PM01-006 — NIK anggota keluarga tidak valid.
- TS-PM01-008 — NIK tepat 15, 16, dan 17 digit.
- TS-PM01-009 — Nomor KK tepat 15, 16, dan 17 digit.
- TS-PM01-011 — Data tersimpan sesuai di basis data.
- TS-PM01-012 — Nomor registrasi unik.

---

## US-02 — Mendaftarkan pemohon lembaga

**User story**

Sebagai **Petugas**, saya ingin mendaftarkan pemohon berjenis **Lembaga** tanpa harus mengisi NIK dan susunan keluarga, agar proses pendaftaran sesuai dengan karakteristik pemohon lembaga.

### Acceptance Criteria

1. Petugas dapat memilih jenis pemohon **Lembaga**.
2. Sistem menyediakan input Nama Lembaga, Nama Penanggung Jawab, dan Nomor Kontak.
3. Nama Lembaga, Nama Penanggung Jawab, dan Nomor Kontak wajib diisi.
4. NIK dan susunan keluarga tidak diwajibkan untuk pemohon Lembaga.
5. Jika Nama Penanggung Jawab atau kolom wajib lainnya kosong, sistem menampilkan pesan wajib diisi pada kolom terkait dan data tidak disimpan.
6. Jika validasi lolos, proses penyimpanan mengikuti mekanisme nomor registrasi, pemeriksaan data ganda FR-PM-02, dan status awal Draft/Diajukan sebagaimana ketentuan FR-PM-01.

### Skenario penerimaan yang dirujuk

- TS-PM01-002 — Simpan pemohon Lembaga tanpa NIK/susunan keluarga.
- TS-PM01-007 — Lembaga tanpa Penanggung Jawab.

---

## US-03 — Menampilkan pesan validasi secara langsung pada kolom bermasalah

**User story**

Sebagai **Petugas**, saya ingin pesan validasi tampil langsung di bawah kolom yang bermasalah, agar saya dapat mengetahui dan memperbaiki kesalahan input dengan mudah.

### Acceptance Criteria

1. Sistem memvalidasi format dan kolom wajib ketika petugas menjalankan aksi simpan.
2. Jika NIK bukan 16 digit angka, sistem menampilkan pesan validasi di bawah kolom NIK.
3. Jika Nomor KK kosong atau tidak memenuhi ketentuan 16 digit, sistem menampilkan pesan validasi di bawah kolom Nomor KK.
4. Jika NIK anggota keluarga tidak valid, validasi ditampilkan pada baris anggota keluarga terkait.
5. Jika data wajib pemohon Lembaga tidak diisi, sistem menampilkan pesan wajib diisi pada kolom terkait.
6. Data tidak disimpan apabila validasi wajib belum lolos.
7. Setelah memperbaiki input, petugas dapat menjalankan kembali aksi **Simpan & Cek Duplikasi**.

### Skenario penerimaan yang dirujuk

- TS-PM01-004 — NIK berisi huruf.
- TS-PM01-005 — Nomor KK kosong.
- TS-PM01-006 — NIK anggota keluarga tidak valid.
- TS-PM01-007 — Lembaga tanpa Penanggung Jawab.
- TS-PM01-008 — NIK tepat 15, 16, dan 17 digit.
- TS-PM01-009 — Nomor KK tepat 15, 16, dan 17 digit.

---

## Aturan dan catatan lintas user story

- Nomor registrasi dibuat otomatis, unik, dan mengikuti format **BMT-PM-YYYYMM-XXXX**.
- Pemeriksaan data ganda dilakukan melalui **FR-PM-02** setelah validasi format wajib lolos.
- Status awal data adalah **Draft/Diajukan**.
- Data NIK/KK merupakan data pribadi; akses dan perubahan dicatat dalam log audit sesuai ketergantungan **FR-PM-06**.
- Pengguna harus sudah login dengan peran Admin Pendataan atau Staf Operasional.

## Hal yang belum ditetapkan dalam sumber

1. Apakah urutan `XXXX` di-reset setiap bulan dan berapa batas maksimumnya.
2. Daftar nilai tetap untuk Kategori Bantuan, Hubungan Keluarga, dan Status Tempat Tinggal.
3. Batas maksimum jumlah anggota keluarga dan aturan validasi usia.
4. Apakah pemohon dapat disimpan sebagai draf tanpa menjalankan pemeriksaan data ganda.

> Catatan: Acceptance criteria di atas disusun dari Functional Requirement dan test case yang tersedia. Hal-hal yang belum ditetapkan pada dokumen sumber dicatat sebagai isu terbuka dan tidak diasumsikan sebagai aturan baru.

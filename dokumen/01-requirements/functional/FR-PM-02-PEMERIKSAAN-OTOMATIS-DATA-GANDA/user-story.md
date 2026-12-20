# User Story Final: Pemeriksaan Otomatis Data Ganda (FR-PM-02)

**Referensi Dokumen:** FR-PM-02 — Pemeriksaan Otomatis Data Ganda (*Duplicate Detection*)  
**Modul:** Manajemen Data Pemohon  
**Aktor Terkait:** Petugas (Admin Pendataan & Staf Operasional), Auditor / Admin  

---

## Ringkasan Fitur
Sebelum sistem menyimpan data pengajuan pemohon baru, sistem akan melakukan pemindaian otomatis untuk mendeteksi potensi duplikasi data pada **tabel pemohon utama** dan **tabel susunan anggota keluarga**. Deteksi didasarkan pada kesamaan eksak **NIK**, **Nomor KK**, atau tingkat kemiripan gabungan **Nama + Alamat $\ge 80\%$**. Jika terdeteksi duplikasi, sistem akan memunculkan peringatan (*flagging*) agar petugas dapat mengambil keputusan yang tepat tanpa memblokir kasus khusus secara permanen.

---

## Daftar User Story

### US-PM-02.1: Peringatan Otomatis Deteksi Data Ganda
* **Sebagai:** Petugas (Admin Pendataan / Staf Operasional)
* **Saya ingin:** Mendapatkan peringatan otomatis dari sistem apabila data pemohon yang akan disimpan memiliki kecocokan dengan data yang sudah ada di dalam sistem
* **Sehingga:** Saya dapat mencegah terjadinya pendaftaran berulang dan penyaluran bantuan ganda untuk satu rumah tangga yang sama.

#### Kriteria Penerimaan (*Acceptance Criteria*):
1. **Pemicu Pemindaian:** Pemindaian berjalan secara otomatis saat petugas menekan tombol **"Simpan & Cek Duplikasi"** (terintegrasi dengan FR-PM-01).
2. **Cakupan & Parameter Deteksi:** Sistem membandingkan input baru dengan data di **tabel pemohon utama** dan **tabel anggota keluarga** berdasarkan:
   * Kecocokan eksak (100%) pada **NIK**, **ATAU**
   * Kecocokan eksak (100%) pada **Nomor KK**, **ATAU**
   * Tingkat kemiripan gabungan **Nama + Alamat $\ge 80\%$**.
3. **Alur Normal (Tidak Ditemukan Duplikat):** Jika tidak ada kecocokan yang memenuhi kriteria di atas, sistem langsung menyimpan data pemohon baru tanpa menampilkan peringatan.
4. **Alur Alternatif (Ditemukan Potensi Duplikat):** Jika ditemukan satu atau lebih kecocokan, sistem menahan proses penyimpanan dan menampilkan **Modal "Potensi Data Ganda Terdeteksi" (UI-04)** yang memuat informasi *read-only* untuk setiap data yang cocok:
   * Nomor registrasi lama
   * Persentase kemiripan
   * Status terakhir pengajuan
5. **Membatalkan Pengajuan:** Pada modal peringatan, petugas dapat memilih tombol **"Batalkan Pengajuan (Duplikat)"** yang akan menghentikan proses penyimpanan data baru dan mencatat aktivitas pembatalan tersebut ke dalam log audit.

---

### US-PM-02.2: Melanjutkan Pengajuan Duplikat dengan Alasan Sah
* **Sebagai:** Petugas (Admin Pendataan / Staf Operasional)
* **Saya ingin:** Tetap dapat melanjutkan proses penyimpanan pengajuan yang terdeteksi mirip/ganda dengan menyertakan alasan yang sah
* **Sehingga:** Kasus-kasus khusus atau pengecualian di lapangan (misalnya pembaruan data atau pemecahan KK yang valid) tidak terblokir secara permanen oleh sistem.

#### Kriteria Penerimaan (*Acceptance Criteria*):
1. **Opsi Lanjutkan:** Pada **Modal "Potensi Data Ganda Terdeteksi" (UI-04)**, tersedia kolom *Text Area* untuk **Alasan** dan tombol **"Lanjutkan sebagai DitandaiGanda"**.
2. **Validasi Wajib Isi Alasan:** Jika petugas menekan tombol **"Lanjutkan sebagai DitandaiGanda"** dalam keadaan kolom alasan kosong, sistem wajib menolak tindakan tersebut dan menampilkan pesan validasi bahwa alasan wajib diisi.
3. **Penyimpanan Status Khusus:** Jika alasan telah diisi dan petugas menekan tombol lanjutkan, sistem menyimpan data pemohon baru dengan status **`DitandaiGanda`**.
4. **Kelanjutan Alur Proses:** Pemohon yang berstatus `DitandaiGanda` tetap dapat diproses lebih lanjut ke tahap `SiapVerifikasi` apabila seluruh dokumen persyaratan telah lengkap.

---

### US-PM-02.3: Pencatatan Log Audit & Integrasi Data Duplikasi
* **Sebagai:** Auditor / Admin
* **Saya ingin:** Seluruh keputusan petugas (baik pembatalan maupun kelanjutan pengajuan) beserta alasan pengajuan ulang tercatat rapi di riwayat audit dan terkirim ke sistem terkait
* **Sehingga:** Setiap keputusan pengecualian dapat ditelusuri, diaudit, dan dipertanggungjawabkan transparansinya.

#### Kriteria Penerimaan (*Acceptance Criteria*):
1. **Pencatatan Riwayat Audit:** Sistem secara otomatis menyimpan catatan waktu, identitas petugas, keputusan yang diambil (Dibatalkan / Dilanjutkan sebagai `DitandaiGanda`), data kecocokan, dan teks alasan ke dalam **Log Audit** (terintegrasi dengan FR-PM-06).
2. **Keamanan Akses:** Informasi detail kecocokan data dan riwayat alasan hanya dapat diakses oleh peran pengguna yang berwenang.
3. **Integrasi API Eksternal:** Penanda status duplikasi (`DitandaiGanda`) beserta alasan yang diinputkan petugas wajib disertakan dalam *payload* API GET yang dikirimkan ke sistem **Kelompok 10** (terintegrasi dengan FR-PM-07).

---

## Catatan Teknis & Isu Terbuka (*Open Issues*)
Sebelum masuk ke tahap pengembangan (*sprint*), tim produk dan teknis perlu menyepakati beberapa poin berikut sesuai bagian Isu Terbuka pada FR:
* **Algoritme Kemiripan:** Penetapan metode perhitungan kemiripan teks (misal: *Levenshtein Distance* atau *Jaro-Winkler*) serta aturan normalisasi teks (huruf kapital, spasi, tanda baca) untuk menghasilkan skor $0\text{--}100\%$.
* **Validasi Teks Alasan:** Penetapan batas panjang karakter minimal pada kolom alasan dan redaksi baku untuk pesan galat saat alasan kosong.
* **Penanganan Kegagalan Sistem (*Fallback*):** Konfirmasi perilaku sistem jika terjadi gangguan basis data saat pemindaian (rekomendasi: blokir penyimpanan sementara dan tampilkan pesan galat).
* **Batasan Status Data Lama:** Konfirmasi apakah data lama yang sudah berstatus akhir (`Layak` atau `TidakLayak`) tetap diikutsertakan dalam aturan peringatan duplikasi.
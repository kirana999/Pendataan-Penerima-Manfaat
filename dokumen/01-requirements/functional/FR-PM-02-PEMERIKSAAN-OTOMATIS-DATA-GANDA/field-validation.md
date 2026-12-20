# Spesifikasi Field Validation & Aturan Sistem: FR-PM-02

**Referensi Dokumen:** FR-PM-02 — Pemeriksaan Otomatis Data Ganda (*Duplicate Detection*)

**Antarmuka Terkait:** UI-04 — Modal Peringatan Data Ganda ("Potensi Data Ganda Terdeteksi")

**Peran Pengguna:** Admin Pendataan, Staf Operasional, Auditor/Admin

**Ketergantungan:** FR-PM-01, FR-PM-06, FR-PM-07

## 1. Ringkasan Aturan Global & Batasan Sistem

* **Cakupan Pemindaian Sistem:** Setiap proses penyimpanan pengajuan baru memindai secara menyeluruh terhadap **tabel pemohon utama** dan **tabel susunan anggota keluarga**.

* **Kriteria Deteksi Duplikasi:** Sistem mendeteksi potensi data ganda jika memenuhi salah satu dari kondisi berikut:

  1. Kesamaan eksak ($100\%$) pada **NIK**, **ATAU**

  2. Kesamaan eksak ($100\%$) pada **Nomor KK**, **ATAU**

  3. Tingkat kemiripan gabungan **Nama + Alamat** $\ge 80\%$ (dalam rentang skala penilaian $0\%$ hingga $100\%$).

* **Sifat Pemblokiran Sistem:** Deteksi duplikasi bersifat peringatan (*flagging*), bukan pemblokiran permanen. Sistem tetap mengizinkan penyimpanan dengan status khusus apabila terdapat alasan sah yang diinputkan oleh petugas.

* **Format & Batasan Input Alasan:**

  * **Tipe Karakter:** Alfanumerik, spasi, dan tanda baca standar (*free text*).

  * **Normalisasi Spasi:** Spasi berlebih di awal dan akhir teks (*leading/trailing whitespace*) otomatis dipangkas oleh sistem sebelum validasi panjang karakter dilakukan. Input yang hanya berisi spasi dianggap kosong.

  * **Batas Panjang Karakter:** Minimal $10$ karakter (*baseline* final untuk mencegah input tidak bermakna seperti tanda baca tunggal) dan maksimal $500$ karakter.

* **Kondisi *Default* Antarmuka (UI-04):**

  * Modal **UI-04** berada dalam kondisi tersembunyi secara *default* dan hanya muncul secara otomatis apabila proses **"Simpan & Cek Duplikasi"** menemukan minimal $1$ kecocokan data.

  * Saat modal **UI-04** pertama kali muncul, kolom *Text Area* **Alasan** berada dalam keadaan kosong (`null`/kosong).

## 2. Tabel Spesifikasi Field Validation per Komponen

Spesifikasi berikut mencakup seluruh komponen data dan kontrol antarmuka yang terlibat dalam pemrosesan **FR-PM-02** dan **UI-04**:

| Nama Field / Komponen | Tipe Kontrol UI | Status | Aturan Validasi Eksak & Perilaku Sistem | Kode Galat | Pesan Kesalahan / Respons Sistem |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Data Pemicu (NIK, Nomor KK, Nama + Alamat)** | Input Formulir Pengajuan (dari FR-PM-01) | Wajib (*System Evaluated*) | Sistem membandingkan nilai NIK (eksak), Nomor KK (eksak), dan gabungan Nama + Alamat (kemiripan $\ge 80\%$) terhadap seluruh baris pada tabel pemohon utama dan tabel susunan anggota keluarga. | `ERR_PM02_001` | Menampilkan Modal **UI-04 ("Potensi Data Ganda Terdeteksi")** dan menahan proses penyimpanan reguler. |
| **Nomor Registrasi Lama** | Informasi *Read-Only* (di dalam UI-04) | Wajib Tampil (Jika Cocok) | Menampilkan nomor registrasi dari setiap data lama yang terdeteksi cocok. Tidak dapat diubah oleh pengguna. | N/A | N/A (Informasi tampil pada daftar kecocokan). |
| **Persentase Kemiripan** | Informasi *Read-Only* (di dalam UI-04) | Wajib Tampil (Jika Cocok) | Menampilkan nilai persentase kecocokan dalam format angka $0\% - 100\%$ (bernilai $100\%$ jika kecocokan terjadi pada NIK/Nomor KK eksak, atau $\ge 80\%$ untuk kemiripan Nama + Alamat). Tidak dapat diubah oleh pengguna. | N/A | N/A (Informasi tampil pada daftar kecocokan). |
| **Status Terakhir** | Informasi *Read-Only* (di dalam UI-04) | Wajib Tampil (Jika Cocok) | Menampilkan status pengajuan terakhir dari data lama yang terdeteksi (termasuk status seperti `Layak`, `TidakLayak`, `SiapVerifikasi`, atau `DitandaiGanda`). Tidak dapat diubah oleh pengguna. | N/A | N/A (Informasi tampil pada daftar kecocokan). |
| **Alasan** | *Text Area* (di dalam UI-04) | Wajib (Kondisional saat menekan tombol Lanjutkan) | **1.** Wajib diisi apabila pengguna memilih tindakan **"Lanjutkan sebagai DitandaiGanda"**.<br>**2.** Input tidak boleh kosong atau hanya berisi karakter spasi/baris baru.<br>**3.** Panjang karakter setelah pemangkasan spasi awal/akhir minimal $10$ karakter dan maksimal $500$ karakter.<br>**4.** Nilai alasan wajib diteruskan ke riwayat audit (FR-PM-06) dan data integrasi (FR-PM-07). | `ERR_PM02_002`<br><br>`ERR_PM02_003`<br><br>`ERR_PM02_004` | • Jika kosong: *"Alasan wajib diisi untuk melanjutkan pengajuan yang terdeteksi ganda."*<br>• Jika $< 10$ karakter: *"Alasan terlalu singkat. Harap masukkan penjelasan minimal 10 karakter."*<br>• Jika $> 500$ karakter: *"Alasan melebihi batas maksimal 500 karakter."* |
| **Ketersediaan Layanan Pemindaian** | Proses Sistem Internal | Wajib | Sistem harus berhasil mengakses tabel pemohon utama dan tabel anggota keluarga untuk menyelesaikan evaluasi duplikasi sebelum menyimpan data. | `ERR_PM02_005` | *"Pemeriksaan data ganda gagal dilakukan karena gangguan sistem. Proses penyimpanan dibatalkan sementara, silakan coba kembali."* |

## 3. Validasi State, Aksi & Kondisi Tombol

### A. Aturan Tombol & Kontrol Antarmuka (UI-04)

1. **Tombol `"Simpan & Cek Duplikasi"` (Pemicu pada FR-PM-01):**

   * **Kondisi Aktif:** Aktif setelah validasi dasar formulir pengajuan (FR-PM-01) terpenuhi.

   * **Perilaku Saat Diklik:** Mengunci sementara tombol (status *loading*) selama pemindaian berlangsung untuk mencegah klik ganda (*double submission*), lalu mengevaluasi kriteria duplikasi.

2. **Tombol `"Batalkan Pengajuan (Duplikat)"` (di dalam UI-04):**

   * **Kondisi Aktif:** Selalu **Aktif (*Enabled*)** begitu Modal **UI-04** ditampilkan, tanpa memerlukan pengisian pada *Text Area* **Alasan**.

   * **Perilaku Saat Diklik:** Menghentikan proses penyimpanan data pemohon baru, mencatat log audit pembatalan beserta identitas petugas dan waktu kejadian (FR-PM-06), lalu menutup Modal **UI-04**.

3. **Tombol `"Lanjutkan sebagai DitandaiGanda"` (di dalam UI-04):**

   * **Kondisi Aktif:** Dapat diklik kapan saja saat Modal **UI-04** terbuka untuk memicu validasi input *Text Area* **Alasan** (atau dapat dikonfigurasi tetap aktif agar pesan galat `ERR_PM02_002` tampil secara eksplisit saat diklik dalam kondisi kosong).

   * **Perilaku Saat Diklik:**

     * Jika validasi *Text Area* **Alasan** **Gagal**: Sistem menahan proses, mempertahankan Modal **UI-04** tetap terbuka, menyoroti kolom **Alasan**, dan menampilkan pesan kesalahan yang sesuai (`ERR_PM02_002`, `ERR_PM02_003`, atau `ERR_PM02_004`).

     * Jika validasi *Text Area* **Alasan** **Berhasil**: Sistem menyimpan data pemohon baru dengan status **`DitandaiGanda`**, mencatat alasan dan keputusan ke riwayat audit (FR-PM-06), menyertakan penanda duplikasi dan alasan pada pertukaran data ke Kelompok 10 (FR-PM-07), lalu menutup Modal **UI-04**.

### B. Transisi Status Data (*State Transition*)

* **Tanpa Kecocokan (Kemiripan $< 80\%$ & NIK/KK Unik):** Data tersimpan dengan status reguler sesuai alur standar **FR-PM-01**.

* **Terdeteksi Kecocokan $\rightarrow$ Petugas Memilih Batalkan:** Data baru **tidak disimpan** ke dalam tabel pemohon; hanya riwayat pembatalan yang tercatat pada log audit.

* **Terdeteksi Kecocokan $\rightarrow$ Petugas Memilih Lanjutkan (Alasan Valid):** Data baru tersimpan dengan status **`DitandaiGanda`**. Data dengan status ini tetap memenuhi syarat untuk bertransisi ke status **`SiapVerifikasi`** apabila kelengkapan dokumen persyaratan telah terpenuhi.

### C. Keamanan Akses & Mekanisme *Fail-Closed*

* **Kontrol Akses Peran (*Role-Based Visibility*):**

  * Hanya peran **Admin Pendataan** dan **Staf Operasional** yang dapat berinteraksi dengan Modal **UI-04** serta mengeksekusi tindakan pembatalan maupun kelanjutan pengajuan.

  * Informasi detail kecocokan data lama dan riwayat alasan di log audit hanya dapat diakses oleh peran yang berwenang (**Admin Pendataan**, **Staf Operasional**, dan **Auditor/Admin** sesuai lingkup tugasnya).

* **Mekanisme *Fail-Closed* (Penanganan Gangguan Sistem):**

  * Apabila sistem gagal melakukan pemindaian ke tabel pemohon utama atau tabel susunan anggota keluarga akibat gangguan basis data/sistem internal, sistem menerapkan prinsip ***Fail-Closed***: proses penyimpanan data baru **wajib diblokir sementara** dengan kode galat `ERR_PM02_005`. Sistem dilarang meloloskan penyimpanan data tanpa melewati pemeriksaan duplikasi.

## 4. Matriks Boundary Value Analysis (BVA) & Edge Cases

Tabel berikut digunakan sebagai acuan skenario pengujian batas nilai dan kondisi ekstrem untuk memverifikasi ketepatan perilaku sistem pada **FR-PM-02**:

| ID Skenario | Kategori Uji | Parameter / Input Pengujian | Kondisi Batas (*Boundary / Edge Case*) | Hasil & Perilaku Sistem yang Diharapkan |
| :--- | :--- | :--- | :--- | :--- |
| **BVA-01** | Batas Bawah Kemiripan (*Just Below Threshold*) | Gabungan Nama + Alamat memiliki kemiripan **$79.99\%$** (NIK & No. KK berbeda) | Tepat di bawah ambang batas $80\%$ | Sistem menganggap **tidak duplikat**. Modal **UI-04** tidak muncul; data langsung disimpan sesuai alur FR-PM-01. |
| **BVA-02** | Batas Tepat Kemiripan (*Exact Threshold*) | Gabungan Nama + Alamat memiliki kemiripan **$80.00\%$** (NIK & No. KK berbeda) | Tepat pada ambang batas $80\%$ | Sistem mendeteksi **potensi data ganda**. Penyimpanan ditahan dan Modal **UI-04** muncul menampilkan persentase $80\%$. |
| **BVA-03** | Batas Atas Kemiripan (*Maximum Similarity*) | Gabungan Nama + Alamat memiliki kemiripan **$100.00\%$** | Nilai maksimum skala kemiripan | Sistem mendeteksi **potensi data ganda**. Modal **UI-04** muncul menampilkan persentase $100\%$. |
| **BVA-04** | Kecocokan Lintas Tabel | NIK pemohon baru sama persis dengan NIK salah satu **anggota keluarga** di pengajuan lama | NIK cocok pada tabel anggota keluarga (bukan pemohon utama) | Sistem mendeteksi **potensi data ganda**. Modal **UI-04** muncul menampilkan nomor registrasi pengajuan keluarga tersebut. |
| **BVA-05** | Kecocokan Ganda (*Multiple Matches*) | Nomor KK baru cocok dengan **$3$ pengajuan lama** sekaligus | Lebih dari $1$ kecocokan ditemukan | Modal **UI-04** menampilkan seluruh daftar ke-$3$ kecocokan (masing-masing lengkap dengan No. Registrasi Lama, Persentase, dan Status Terakhir). |
| **BVA-06** | Input Alasan Kosong / Whitespace | Kolom **Alasan** dikosongkan (`""`) atau hanya diisi spasi/enter (`"     "`) lalu klik Lanjutkan | Input kosong / karakter tidak valid | Sistem menolak penyimpanan, Modal **UI-04** tetap terbuka, dan muncul pesan kesalahan `ERR_PM02_002`. |
| **BVA-07** | Batas Bawah Panjang Alasan (*Invalid*) | Kolom **Alasan** diisi **$9$ karakter** (misal: `"Pindah KK"`) lalu klik Lanjutkan | $1$ karakter di bawah batas minimal ($10 - 1$) | Sistem menolak penyimpanan, Modal **UI-04** tetap terbuka, dan muncul pesan kesalahan `ERR_PM02_003`. |
| **BVA-08** | Batas Bawah Panjang Alasan (*Valid*) | Kolom **Alasan** diisi tepat **$10$ karakter** (misal: `"Pecah KK 1"`) lalu klik Lanjutkan | Tepat pada batas minimal ($10$ karakter) | Sistem menerima input, menyimpan data dengan status **`DitandaiGanda`**, dan mencatat alasan ke audit log. |
| **BVA-09** | Batas Atas Panjang Alasan (*Valid*) | Kolom **Alasan** diisi tepat **$500$ karakter** lalu klik Lanjutkan | Tepat pada batas maksimal ($500$ karakter) | Sistem menerima input, menyimpan data dengan status **`DitandaiGanda`**, dan mencatat seluruh $500$ karakter ke audit log. |
| **BVA-10** | Batas Atas Panjang Alasan (*Invalid*) | Kolom **Alasan** diisi **$501$ karakter** lalu klik Lanjutkan | $1$ karakter di atas batas maksimal ($500 + 1$) | Sistem menolak input/penyimpanan dan menampilkan pesan kesalahan `ERR_PM02_004` (atau membatasi input maksimal $500$ karakter). |
| **BVA-11** | Pembatalan dengan Alasan Terisi | Petugas mengisi **Alasan**, namun menekan tombol **"Batalkan Pengajuan (Duplikat)"** | Perubahan keputusan petugas sebelum simpan | Sistem membatalkan penyimpanan data pemohon baru, mengabaikan teks alasan kelanjutan, dan mencatat log pembatalan. |
| **BVA-12** | Status Data Lama Sudah Final | Pemohon baru cocok dengan data lama yang berstatus **`Layak`** atau **`TidakLayak`** | Kecocokan dengan rekam jejak berstatus akhir | Sistem tetap memunculkan Modal **UI-04** dan menampilkan status terakhir (`Layak` / `TidakLayak`) agar petugas dapat mengevaluasi kelayakannya. |
| **BVA-13** | Kegagalan Pemindaian Sistem | Terjadi gangguan akses basis data saat tombol **"Simpan & Cek Duplikasi"** ditekan | Kegagalan proses internal (*System Failure*) | Sistem menerapkan *fail-closed*: memblokir penyimpanan data baru dan menampilkan pesan galat `ERR_PM02_005`. |
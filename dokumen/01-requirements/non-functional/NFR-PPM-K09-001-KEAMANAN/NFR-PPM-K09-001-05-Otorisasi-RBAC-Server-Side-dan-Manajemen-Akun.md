# NFR-PPM-K09-001-05: Otorisasi Berbasis Peran (RBAC) Server-Side dan Keamanan Manajemen Akun

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-001-05 |
| **Kategori** | Keamanan, Privasi & Kepatuhan (NFR-PPM-K09-001) |
| **Prioritas** | Kritis (Must) |
| **Sumber FR** | `FR-UMUM-02` (Bab 5), `FR-PM-05` (Bab 2, 4, 5, 6, 8, 11), `FR-PM-06` (Bab 4, 9) |

---

## 1. Kebutuhan Tercatat di FR

- **Validasi Terpusat di Sisi Server (Backend Middleware):** Seluruh pengecekan hak akses berdasarkan peran (`Admin Pendataan` dan `Staf Operasional`) wajib ditegakkan di lapisan *middleware* server/API (`NFR-S2`), bukan hanya melalui penyembunyian elemen antarmuka pengguna.
- **Penolakan Akses Tidak Sah:** Permintaan ke halaman atau endpoint API yang berada di luar hak akses peran pengguna wajib ditolak dengan respons **HTTP 403 Forbidden** dan menampilkan layar **"Akses Ditolak"** pada antarmuka web.
- **Isolasi Fitur Pengelolaan Akun:** Operasi pembuatan akun baru, pengubahan peran, pengaturan ulang (*reset*) kata sandi, serta pengaktifan/penonaktifan akun hanya dapat dieksekusi oleh peran **Admin Pendataan**.
- **Penolakan Akun Nonaktif:** Akun berstatus `Nonaktif` wajib ditolak secara otomatis saat mencoba melakukan autentikasi login, dengan mengembalikan pesan kesalahan umum yang tidak membocorkan status eksistensi akun (`"Nama pengguna atau kata sandi salah."`).

## 2. Aturan Bisnis & Nilai Batas Kontekstual

- **Kardinalitas Peran:** Setiap akun pengguna memiliki tepat satu peran aktif (`Admin Pendataan` atau `Staf Operasional`) dengan nama pengguna (*username*) yang bersifat unik.
- **Penyimpanan Kredensial:** Hasil pengaturan ulang kata sandi wajib disimpan dalam bentuk *cryptographic hash* di basis data, tidak pernah dalam bentuk teks polos (*plaintext*).

## 3. Isu Terbuka / Menunggu Penetapan

- Matriks hak akses terperinci per fitur/modul antara `Staf Operasional` dan `Admin Pendataan` di luar modul pengelolaan akun belum dirinci (`FR-PM-05` Bab 9).
- Perilaku pencabutan sesi aktif apabila akun pengguna dinonaktifkan oleh Admin saat pengguna tersebut masih masuk (*logged-in*) belum ditetapkan (`FR-PM-05` Bab 9).
- Aturan perlindungan terhadap penonaktifan akun Admin sendiri atau akun `Admin Pendataan` aktif terakhir (usulan: ditolak dengan pesan peringatan) menunggu konfirmasi (`FR-PM-05` Bab 9).
- Penetapan peran yang berhak melihat halaman *Log Audit Akses Data Pribadi* (`FR-PM-05` Bab 9, `FR-PM-06` Bab 9) dan apakah perubahan akun dicatat sebagai aksi log audit tersendiri belum ditetapkan.
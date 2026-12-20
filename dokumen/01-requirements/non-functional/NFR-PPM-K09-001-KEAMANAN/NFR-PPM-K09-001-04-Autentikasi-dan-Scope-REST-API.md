# NFR-PPM-K09-001-04: Autentikasi dan Pembatasan Scope REST API Lintas Subsistem

| Atribut | Keterangan |
|---|---|
| **ID NFR** | NFR-PPM-K09-001-04 |
| **Kategori** | Keamanan, Privasi & Kepatuhan (NFR-PPM-K09-001) |
| **Prioritas** | Kritis (Must) |
| **Sumber FR** | `FR-PM-07` (Bab 2, 4, 5, 6, 11) |

---

## 1. Kebutuhan Tercatat di FR

- **Autentikasi Wajib di Setiap Request:** Seluruh endpoint REST API lintas subsistem wajib dilindungi menggunakan skema **Bearer Token / OAuth2 Client Credentials**. Permintaan tanpa token, dengan token tidak valid, atau dengan token yang telah kedaluwarsa wajib ditolak dengan respons **HTTP 401 Unauthorized**.
- **Pembatasan *Scope* Minimum (*Least Privilege*):** Setiap endpoint API wajib memvalidasi kecocokan *scope* klien terhadap operasi yang dipanggil. Permintaan dengan token sah tetapi *scope* tidak sesuai wajib ditolak dengan respons **HTTP 403 Forbidden**.

## 2. Aturan Bisnis & Nilai Batas Kontekstual

Pemetaan otorisasi klien dan *scope* yang mengikat pada kontrak `/api/v1`:

| Endpoint & Metode | Klien Berwenang | Scope Wajib | Penolakan Scope Lain |
|---|---|---|---|
| `GET /api/v1/beneficiaries/ready-for-verification` | Subsistem Verifikasi Kelayakan (Kelompok 10) | `verification:read` | HTTP 403 Forbidden |
| `PATCH /api/v1/beneficiaries/{reg_no}/verification-status` | Subsistem Verifikasi Kelayakan (Kelompok 10) | `verification:write` | HTTP 403 Forbidden |
| `GET /api/v1/beneficiaries/public-recap` | Portal Transparansi Publik (Kelompok 12) | `public:aggregate` | HTTP 403 Forbidden |

- **Isolasi Antar-Scope:** Token milik klien dengan *scope* `public:aggregate` tidak dapat memanggil endpoint Kelompok 10, dan token dengan *scope* `verification:read` tidak dapat melakukan operasi `PATCH` (`verification:write`).

## 3. Isu Terbuka / Menunggu Penetapan

- Durasi masa berlaku (*time-to-live* / TTL) Bearer Token serta prosedur rotasi dan pencabutan kredensial klien API (Kelompok 10 dan Kelompok 12) belum ditetapkan (`FR-PM-07` Bab 9).
- Kebijakan *rate limiting* (pembatasan frekuensi permintaan per klien/menit) pada gateway atau server API belum ditetapkan (`FR-PM-07` Bab 9).
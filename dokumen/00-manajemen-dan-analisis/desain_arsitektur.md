# Arsitektur Sistem — Subsistem Pendataan Penerima Manfaat

**Lembaga:** Baitulmaal Tazkia (BMTZ)  
**Modul & Ruang Lingkup:** Proyek 8 — Subsistem Pendataan Penerima Manfaat (Sub-menu Penyaluran & Donatur)  
**Status Dokumen:** Versi 2.1 (3 Desember 2026) — Penetapan Technology Stack Utama & Diagram Arsitektur  
**Pendekatan Arsitektur:** Modular Monolith (Aplikasi Spring Boot terpadu dengan *server-side rendering* Thymeleaf di `source-code/`)  
**Technology Stack Utama:** Java Spring Boot, HTML5, CSS3, JavaScript, Thymeleaf, PostgreSQL 17, Apache Maven, Docker & Docker Compose  
**Tim Penyusun:** Kelompok 9  
**Referensi Kebutuhan:** BRS v1.0, SRS v2.0, dan FR v2.0 (`FR-UMUM-01` s.d. `FR-PM-07`; `NFR-S1` s.d. `NFR-S3`)

---

## 1. Tujuan Arsitektur

Dokumen ini menjelaskan rancangan teknis **Subsistem Pendataan Penerima Manfaat** milik Baitulmaal Tazkia (BMTZ), yang meliputi:

- Struktur aplikasi terpadu berbasis **Java Spring Boot** dan **Thymeleaf** dalam satu proyek Maven.
- Aliran data dari registrasi pemohon (Perorangan/1 KK dan Lembaga), deteksi duplikasi otomatis, hingga penyerahan (*handoff*) ke Subsistem Verifikasi Kelayakan (Kelompok 10).
- Pembagian modul domain fungsional (`FR-UMUM-01` hingga `FR-PM-07`) beserta struktur paket kode Java.
- Integrasi REST API lintas subsistem (Kelompok 10 dan Portal Transparansi Publik Kelompok 12).
- Pengelolaan basis data **PostgreSQL 17**, penyimpanan dokumen terenkripsi, dan konsistensi transaksi.
- Keamanan akses (Spring Security RBAC), penyamaran data (*masking*), dan pencatatan jejak audit kepatuhan UU PDP.
- Strategi pengujian otomatis dan pengemasan lingkungan menggunakan **Docker & Docker Compose**.

---

## 2. Prinsip Arsitektur

1. **Modular monolith terlebih dahulu.** Backend dan rendering tampilan berjalan dalam satu aplikasi Java Spring Boot di direktori `source-code/` dengan batas paket modul domain yang jelas antar-fitur, tanpa kompleksitas *microservice* terpisah.
2. **Backend sebagai pusat otoritas.** Template Thymeleaf maupun klien API eksternal hanya berkomunikasi melalui *controller/endpoint* Spring Boot yang terautentikasi, bukan mengakses PostgreSQL 17 secara langsung.
3. **Jejak audit dan status lintas subsistem bersifat dilindungi.** Tabel `audit_logs` bersifat *append-only* (tidak dapat diubah maupun dihapus). Status keputusan kelayakan (`DalamVerifikasi`, `Layak`, `TidakLayak`) dari Kelompok 10 bersifat *read-only* pada antarmuka Kelompok 9.
4. **Aturan bisnis dapat dikonfigurasi.** Ambang batas kemiripan duplikasi ($\ge 80\%$), batas masa aktif sesi (8 jam), *idle timeout* (60 menit), durasi kedaluwarsa URL dokumen (5 menit), serta ambang *k-anonymity* publik ($\ge 3$) dikelola melalui `application.yml` / *environment variable* Docker.
5. **Logika deteksi dan validasi dapat diuji secara terpisah.** Mesin pencocokan duplikasi (NIK/No. KK/Nama+Alamat) dan aturan validasi *field* dipisahkan di lapisan *service/domain* agar dapat diuji menggunakan JUnit 5 tanpa bergantung pada tampilan HTML.
6. **Setiap pengajuan dan akses data pribadi dapat ditelusuri.** Setiap calon penerima memiliki nomor registrasi unik otomatis (`BMT-PM-YYYYMM-XXXX`) dan setiap pembukaan detail maupun berkas sensitif tercatat lengkap beserta aktor, waktu WIB, dan alamat IP.
7. **Keamanan diterapkan di server (Spring Security).** Menyembunyikan menu pada template Thymeleaf (`sec:authorize`) bukan pengganti pemeriksaan izin peran (RBAC) di tingkat HTTP *endpoint* dan *method security* backend.

---

## 3. Technology Stack

Seluruh komponen perangkat lunak proyek ini telah ditetapkan menggunakan ekosistem Java Spring Boot dan PostgreSQL 17 yang dikemas dengan Docker:

| Lapisan | Teknologi | Fungsi dalam Sistem |
| :--- | :--- | :--- |
| **Backend Framework** | Java LTS (Java 17/21) + Spring Boot | Kerangka utama aplikasi web MVC, REST API, manajemen transaksi, dan orkestrasi logika bisnis. |
| **Frontend & Template Engine** | HTML5, CSS3, JavaScript & Thymeleaf | *Server-side rendering* (SSR) halaman antarmuka terpadu (`UI-01` s.d. `UI-10`) yang terintegrasi langsung dengan Spring MVC. |
| **Security & Session** | Spring Security | Autentikasi *form login* terpadu (`FR-UMUM-01`), *hashing* kata sandi (BCrypt), manajemen sesi 8 jam, dan otorisasi RBAC (`FR-PM-05`). |
| **Database Relasional** | PostgreSQL 17 | Penyimpanan data transaksional pemohon, susunan anggota keluarga (1 KK), metadata dokumen, dan tabel log audit. |
| **Data Access & Migrasi** | Spring Data JPA (Hibernate) & Flyway | Pemetaan objek-relasional (ORM) ke PostgreSQL 17 serta pengelolaan versi skema database yang terkontrol. |
| **Penyimpanan Dokumen** | Private Encrypted Storage (AES-256) | Penyimpanan berkas KTP, Kartu Keluarga, dan SKTM secara privat dengan akses melalui tautan sementara (*pre-signed* / token 5 menit). |
| **Build Tool** | Apache Maven (`pom.xml`) | Manajemen dependensi pustaka Spring Boot, kompilasi kode Java, dan eksekusi pengujian otomatis. |
| **Containerization** | Docker & Docker Compose | Pengemasan kontainer aplikasi Spring Boot dan PostgreSQL 17 agar konsisten di lingkungan *development* maupun *deployment*. |

---

## 4. Gambaran Arsitektur Sistem

Arsitektur sistem terdiri dari lapisan pengguna (*browser*), kontainer aplikasi Spring Boot + Thymeleaf, kontainer basis data PostgreSQL 17, penyimpanan dokumen terenkripsi, serta integrasi REST API dengan Kelompok 10 dan Portal Transparansi (Kelompok 12).

```mermaid
flowchart TB
    subgraph CLIENT["Lapisan Pengguna (Browser)"]
        ADMIN["Admin Pendataan"]
        STAF["Staf Operasional"]
        VIEW["Thymeleaf UI (HTML5, CSS, JS)"]
    end

    subgraph DOCKER_APP["Kontainer Aplikasi (Java Spring Boot - Maven)"]
        SEC["Spring Security & RBAC Filter (FR-UMUM-01, FR-PM-05)"]
        AUDIT["Fail-Closed Audit Logger (FR-PM-06)"]
        MOD_REG["Modul Pendataan 1 KK (FR-PM-01)"]
        MOD_DUP["Duplicate Detection Engine >= 80% (FR-PM-02)"]
        MOD_DOC["Document & Handoff Manager (FR-PM-03)"]
        MOD_REP["Search, Masking & Rekap Agregat (FR-PM-04)"]
        MOD_API["REST API Integration Controller (FR-PM-07)"]
    end

    subgraph DOCKER_DATA["Lapisan Penyimpanan"]
        DB[("PostgreSQL 17")]
        STORAGE["Private Encrypted File Storage (AES-256)"]
    end

    subgraph EXT["Subsistem Eksternal (Lintas Kelompok)"]
        KEL10["Subsistem Verifikasi Kelayakan (Kelompok 10)"]
        KEL12["Portal Transparansi Publik (Kelompok 12)"]
    end

    ADMIN --> VIEW
    STAF --> VIEW
    VIEW --> SEC

    SEC --> MOD_REG
    SEC --> MOD_DOC
    SEC --> MOD_REP
    SEC --> AUDIT

    MOD_REG --> MOD_DUP
    MOD_REG --> DB
    MOD_DUP --> DB
    MOD_DOC --> DB
    MOD_DOC --> STORAGE
    MOD_REP --> DB
    AUDIT --> DB

    MOD_API <-->|GET SiapVerifikasi / PATCH Status| KEL10
    MOD_API -->|GET Public Recap Zero PII| KEL12
    MOD_API --> SEC
    MOD_API --> DB
```

---

## 5. Alur Komunikasi dan Siklus Data

### 5.1 Alur Pendataan Internal hingga Handoff Siap Verifikasi

1. Petugas masuk melalui halaman login Thymeleaf; Spring Security memvalidasi kredensial (BCrypt) dan membentuk sesi aktif maksimal 8 jam (*idle timeout* 60 menit).
2. Petugas mengisi formulir Pemohon Baru (Perorangan/1 KK atau Lembaga) dan menekan tombol simpan.
3. *Service* deteksi duplikasi memeriksa kesamaan eksak NIK/No. KK serta kemiripan Nama+Alamat $\ge 80\%$ pada tabel `beneficiaries` dan `family_members` di PostgreSQL 17.
4. Jika ditemukan potensi duplikasi, layar menampilkan modal konfirmasi; petugas wajib membatalkan atau mengisi alasan wajib untuk menyimpannya sebagai `DitandaiGanda`.
5. Petugas mengunggah berkas wajib (KTP, KK, SKTM/Proposal $\le 5\text{ MB}$ format PDF/JPG/PNG) ke penyimpanan terenkripsi AES-256, lalu mengubah status menjadi `SiapVerifikasi`.

### 5.2 Diagram Alur Data Lintas Subsistem

```mermaid
flowchart TD
    A["Input Pemohon Baru & Susunan 1 KK (Thymeleaf Form)"] --> B["Validasi Server-Side Spring Boot"]
    B --> C{"Cek Duplikasi NIK/KK & Kemiripan >= 80%"}
    C -->|Terdeteksi Ganda| D["Modal Peringatan: Wajib Isi Alasan -> Status: DitandaiGanda"]
    C -->|Unik / Lolos| E["Simpan Data -> Status: Diajukan"]
    D --> F["Unggah Dokumen Wajib (KTP, KK, SKTM) ke Storage AES-256"]
    E --> F
    F --> G["Validasi Kelengkapan & Handoff -> Status: SiapVerifikasi"]
    G --> H["Kelompok 10: GET /api/v1/beneficiaries/ready-for-verification"]
    H --> I["Proses Survei & Sidang Asnaf di Kelompok 10"]
    I --> J["Kelompok 10: PATCH /api/v1/beneficiaries/{reg_no}/verification-status"]
    J --> K["Update Status Read-Only (DalamVerifikasi / Layak / TidakLayak)"]
    K --> L["Portal Transparansi: GET /api/v1/beneficiaries/public-recap (Zero PII)"]
```

---

## 6. Pembagian Modul dan Struktur Paket Kode (Maven)

Struktur direktori `source-code/` mengikuti standar proyek Apache Maven (Java Spring Boot) dengan pemisahan paket domain yang dipetakan langsung ke 9 fitur fungsional (`FR-UMUM-01` s.d. `FR-PM-07`):

```text
source-code/
├── pom.xml                                     # Konfigurasi Maven (Spring Boot, Thymeleaf, JPA, PostgreSQL 17, Flyway)
├── Dockerfile                                  # Build image aplikasi Spring Boot
├── docker-compose.yml                          # Orkestrasi kontainer app + PostgreSQL 17
└── src/
    ├── main/
    │   ├── java/id/bmtz/pendataan/
    │   │   ├── config/                         # Konfigurasi Security, Thymeleaf, Storage, & Parameter Bisnis
    │   │   ├── common/
    │   │   │   ├── exception/                  # Global Exception Handler (401, 403, 404, 422)
    │   │   │   └── masking/                    # Utilitas penyamaran 12 digit NIK & No. KK (UU PDP)
    │   │   ├── auth/                           # FR-UMUM-01 (Login, Sesi 8 Jam, Idle Timeout 60 Menit)
    │   │   ├── dashboard/                      # FR-UMUM-02 (Beranda Ringkasan & Sinkronisasi Status)
    │   │   ├── beneficiary/                    # FR-PM-01 (Pendataan Pemohon, Susunan 1 KK & Ekonomi)
    │   │   ├── deduplication/                  # FR-PM-02 (Mesin Deteksi Data Ganda >= 80%)
    │   │   ├── document/                       # FR-PM-03 (Unggah Dokumen AES-256 & Handoff SiapVerifikasi)
    │   │   ├── recap/                          # FR-PM-04 (Pencarian, Filter Masked & Rekap Agregat k-Anonymity)
    │   │   ├── user/                           # FR-PM-05 (RBAC Admin vs Staf & Kelola Akun)
    │   │   ├── audit/                          # FR-PM-06 (Aspect/Interceptor Log Audit Immutable & Fail-Closed)
    │   │   └── integration/                    # FR-PM-07 (REST API Controller untuk Kelompok 10 & 12)
    │   └── resources/
    │       ├── application.yml                 # Konfigurasi database, sesi, & ambang aturan bisnis
    │       ├── db/migration/                   # Skrip migrasi skema PostgreSQL 17 (Flyway V1__init.sql, dst.)
    │       ├── static/                         # Aset CSS, JavaScript validasi klien, dan logo BMTZ
    │       └── templates/                      # Halaman HTML5 + Thymeleaf (UI-01 s.d. UI-10)
    └── test/
        └── java/id/bmtz/pendataan/             # Unit & Integration Test (JUnit 5, SpringBootTest, MockMvc)
```

---

## 7. Desain Basis Data (PostgreSQL 17)

### 7.1 Diagram Relasi Entitas — ERD

```mermaid
erDiagram
    USERS ||--o{ BENEFICIARIES : mencatat
    USERS ||--o{ BENEFICIARY_DOCUMENTS : mengunggah
    USERS ||--o{ DUPLICATE_FLAGS : menandai
    BENEFICIARIES ||--o{ FAMILY_MEMBERS : memiliki_anggota_kk
    BENEFICIARIES ||--o{ BENEFICIARY_DOCUMENTS : melampirkan_dokumen
    BENEFICIARIES ||--o{ DUPLICATE_FLAGS : ditandai_ganda

    USERS {
        bigint id PK
        varchar username UK
        varchar password_hash
        varchar full_name
        varchar role
        boolean is_active
        timestamptz created_at
    }

    BENEFICIARIES {
        bigint id PK
        varchar reg_no UK
        varchar applicant_type
        varchar category
        varchar full_name
        varchar nik
        varchar kk_number
        text address
        varchar occupation
        numeric monthly_income
        int dependents_count
        varchar housing_status
        text aid_purpose
        varchar status
        text duplicate_reason
        bigint created_by FK
        timestamptz updated_at
    }

    FAMILY_MEMBERS {
        bigint id PK
        bigint beneficiary_id FK
        varchar full_name
        varchar nik
        varchar relationship
        int age
        varchar activity_status
        varchar health_condition
    }

    BENEFICIARY_DOCUMENTS {
        bigint id PK
        bigint beneficiary_id FK
        varchar doc_type
        varchar doc_description
        varchar storage_key
        bigint file_size
        varchar mime_type
        bigint uploaded_by FK
        timestamptz uploaded_at
    }

    DUPLICATE_FLAGS {
        bigint id PK
        bigint new_beneficiary_id FK
        varchar matched_reg_no
        varchar match_criteria
        numeric similarity_score
        text override_reason
        bigint flagged_by FK
        timestamptz created_at
    }

    AUDIT_LOGS {
        bigint id PK
        timestamptz timestamp_wib
        varchar actor_id
        varchar actor_type
        varchar target_reg_no
        varchar action_type
        varchar ip_address
        varchar status_log
    }
```

### 7.2 Kebijakan Transaksi dan Perlindungan Tabel Audit

- **Transaksi Atomik (`@Transactional`):** Penyimpanan biodata pemohon, daftar anggota keluarga (1 KK), dan penanda duplikasi dibungkus dalam satu transaksi Spring Data JPA agar tidak terjadi data parsial.
- **Hak Akses Append-Only pada PostgreSQL 17:** Role basis data yang digunakan oleh aplikasi hanya diberikan izin `INSERT` dan `SELECT` pada tabel `audit_logs` (izin `UPDATE` dan `DELETE` dicabut di tingkat PostgreSQL) sehingga integritas log audit tetap terjaga sesuai UU PDP.

---

## 8. Keamanan (Spring Security) dan Kontrak REST API

| Komponen / Endpoint | Spesifikasi Teknis & Aturan Keamanan |
| :--- | :--- |
| **Autentikasi & Sesi (`NFR-S1`)** | Spring Security Form Login + `HttpSession` dengan batas waktu maksimal 8 jam dan *idle timeout* 60 menit. Kata sandi di-*hash* menggunakan `BCryptPasswordEncoder`. |
| **Otorisasi RBAC (`NFR-S2`)** | Pembatasan peran `ADMIN_PENDATAAN` dan `STAF_OPERASIONAL` ditegakkan pada `SecurityFilterChain` dan anotasi `@PreAuthorize` di backend, serta penyesuaian menu Thymeleaf. |
| **Log Audit Fail-Closed (`NFR-S3`)** | Menggunakan Spring AOP (`@Aspect`) pada setiap pemanggilan detail pemohon dan pratinjau dokumen; jika *insert* ke `audit_logs` gagal/*rollback*, eksepsi langsung dilempar dan akses dokumen dibatalkan. |
| **`GET /api/v1/beneficiaries/ready-for-verification`** | *Endpoint* untuk Kelompok 10 (`scope: verification:read`) mengambil daftar pemohon berstatus `SiapVerifikasi` beserta susunan KK, penanda duplikasi, dan URL sementara dokumen. |
| **`PATCH /api/v1/beneficiaries/{reg_no}/verification-status`** | *Endpoint* untuk Kelompok 10 (`scope: verification:write`) menyinkronkan status hasil verifikasi (`DalamVerifikasi`, `Layak`, `TidakLayak`) secara *read-only*. |
| **`GET /api/v1/beneficiaries/public-recap`** | *Endpoint* untuk Portal Transparansi (`scope: public:aggregate`) menyajikan rekapitulasi jumlah pemohon tanpa PII (*Zero PII*) dan menyamarkan kategori dengan jumlah $< 3$ menjadi `< 3`. |

---

## 9. Containerization dan Deployment (Docker & Docker Compose)

Aplikasi dan basis data dikemas menggunakan Docker dan dijalankan secara terorkestrasi melalui Docker Compose dengan dua layanan utama yang terhubung dalam jaringan internal terisolasi:

| Layanan Kontainer | Konfigurasi & Peran Operasional |
| :--- | :--- |
| **`app` (Spring Boot Container)** | Dibangun menggunakan *multi-stage* `Dockerfile` (Maven *build* $\rightarrow$ Eclipse Temurin JRE 17/21). Mengekspos *port* internal aplikasi di balik *reverse proxy* HTTPS dan membaca seluruh kredensial dari *environment variable* (`.env`). |
| **`db` (PostgreSQL 17 Container)** | Menggunakan *image* resmi `postgres:17-alpine` dengan *persistent volume* (`pgdata_bmtz`) agar data pemohon dan *audit log* tidak hilang saat kontainer dimulai ulang, serta *timezone* disetel ke `Asia/Jakarta`. |
# [Modul Pendataan Penerima Manfaat]

Sistem informasi terpadu untuk pengelolaan dan validasi data calon penerima manfaat yang dilengkapi dengan kontrol akses berbasis wilayah (RBAC), deteksi duplikasi data otomatis, pencatatan *audit log* sesuai regulasi UU PDP, serta integrasi REST API.

---

## 👥 Tim Pengembang

| Nama Lengkap | NIM | Peran | Tanggung Jawab Utama |
| :--- | :--- | :--- | :--- |
| **Prameswari Kirana Jingga** | 241572010021 | Project Manager & System Analyst | Manajemen proyek, SRS, SA, & koordinasi tim |
| **Cantik Rahmi Shofiyanti** | [NIM] | Business Analyst | BRS, analisis alur bisnis, & validasi kebutuhan |
| **Muhammad Bagus Aliyy Rahmaan** | [NIM] | Fullstack Developer | Implementasi kode aplikasi (`src/`) & integrasi API |
| **Dzaki Abdurrahman** | [NIM] | Quality Control | Penyusunan *Test Scenario* (`TS`) & pengujian sistem |
| **Farel Omar Kardansyah** | [NIM] | Technical Writer | Penyusunan *Functional Requirement* (`FR`) & dokumentasi |

---

## 🛠️ Teknologi & Arsitektur (`src/`)

Aplikasi dibangun menggunakan pendekatan terpadu (*monolith*) dengan rincian teknologi sebagai berikut:
- **Frontend & Backend:** [Isi stack, misal: Node.js, Express.js, & EJS/React]
- **Database:** [Isi database, misal: PostgreSQL / MySQL]
- **Keamanan & Integrasi:** Autentikasi berbasis sesi/token, RBAC Wilayah, *Immutable Audit Log* (UU PDP), dan Bearer Token REST API.

---

### Desain UI / Mockup
- [Lihat Desain Figma](https://www.figma.com/design/0815laWssd4Bv3ddKuhRRm/Project-BTMZ?node-id=4311-2&p=f&t=oernGRjNKnyP8DRB-0)

---

## 📂 Indeks Dokumentasi (`docs/`)

Seluruh dokumen proyek disusun dalam format Markdown dan dapat diakses langsung melalui tautan berikut:

| Kategori | Dokumen | Keterangan |
| :--- | :--- | :--- |
| **Manajemen Proyek** | [Timeline](docs/01-manajemen-proyek/timeline.md) • [WBS](docs/01-manajemen-proyek/wbs.md) • [Notulensi](docs/01-manajemen-proyek/notulensi/) | Jadwal pengerjaan, pembagian tugas, dan catatan rapat |
| **Analisis Sistem** | [BRS](docs/02-analisis-sistem/brs.md) • [SRS](docs/02-analisis-sistem/srs.md) • [SA](docs/02-analisis-sistem/sa.md) • [Daftar Fitur](docs/02-analisis-sistem/daftar-fitur.md) | Spesifikasi kebutuhan bisnis, perangkat lunak, dan arsitektur |
| **FR & Pengujian** | [Folder FR-TS (Modul 01–12)](docs/03-fr-dan-ts/) | Spesifikasi kebutuhan fungsional (`FR`) & skenario uji (`TS`) |
| **Desain & Diagram** | [Dokumentasi UI](docs/04-desain-ui-diagram/dokumentasi-ui.md) • [Diagram](docs/04-desain-ui-diagram/diagram/) • [Mockup](docs/04-desain-ui-diagram/ui-mockup/) | BPMN, Use Case, Flowchart, dan *wireframe* antarmuka |

---

## 🚀 Cara Menjalankan Aplikasi

1. **Clone repositori ini:**
   ```bash
   git clone [https://github.com/](https://github.com/)[username]/[nama-repo].git
   cd [nama-repo]

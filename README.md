# Technical Assessment — Solution Analyst | PT. XYZ Aplikasi Pinjaman Online

> **Catatan Pembuatan:** Seluruh artefak dalam repositori ini disusun dengan bantuan platform **Onesist** — platform AI-assisted SDLC yang dikembangkan penulis — https://github.com/rogasper/onesist. Alur yang digunakan: FSD → discovery (asumsi & pertanyaan) → arsitektur → screen flow → ERD → API spec → screen behavior → consistency check, kemudian direview dan disempurnakan secara manual.

---

## 1. Untuk Assessor — Mulai di Sini

Repositori ini adalah jawaban untuk technical assessment Solution Analyst PT. XYZ. Anda tidak perlu membuka file sumber soal untuk menilai — semua yang dibutuhkan sudah dirangkum di bawah dan di artefak `output/`.

**Cara tercepat menilai:**

| Waktu | Yang dibaca | Yang didapat |
|-------|-------------|--------------|
| **15 menit (cepat)** | `output/reports/00_assumptions_questions.md` → `output/td/01_architecture.md` (diagram) → `output/erd/03_erd.md` (ER diagram) → `output/spec/04_spec_api.md` (ringkasan 15 endpoint) | Alur keputusan, arsitektur, model data, dan kontrak API |
| **45 menit (lengkap)** | Urutan di bawah | Pemahaman end-to-end dari discovery sampai perilaku layar |

**Aturan main penilaian:** Semua asumsi yang belum jelas di soal didokumentasikan eksplisit di `00_assumptions_questions.md` (Q1–Q13, A1–A14, D1–D3) — tidak ada tebakan diam-diam. Setiap artefak lain merujuk balik ke asumsi tersebut.

---

## 2. Ringkasan Tugas Assessment

### 2.1 Konteks PT. XYZ

PT. XYZ adalah perusahaan fintech yang ingin mengembangkan aplikasi mobile pinjaman online untuk menjangkau pengguna lebih luas. Aplikasi harus menangani alur finansial yang sensitif (data PII, foto KTP, keputusan kredit, penagihan) dengan kepatuhan regulasi OJK.

### 2.2 Tujuh User Story (Sumber Soal)

| # | User Story | Inti Kebutuhan |
|---|------------|----------------|
| US1 | Registrasi dengan data diri, email, nomor telepon, dan upload foto + KTP | Onboarding + KYC |
| US2 | Login dengan password atau biometric (jika tersedia di perangkat) | Autentikasi dua opsi |
| US3 | Melihat sisa hutang dan tagihan per bulan yang harus dibayarkan (jika ada) | Monitoring kewajiban |
| US4 | Meminjam uang paling besar Rp 12.000.000 dengan tenor maksimal 1 tahun | Pengajuan pinjaman berbatas |
| US5 | Proses peminjaman akan diproses dengan hasil diterima atau ditolak | Keputusan kredit |
| US6 | Jika pinjaman diterima maka ada notifikasi lewat email dan nomor telepon terdaftar | Notifikasi persetujuan |
| US7 | Tidak dapat meminjam lagi jika masih ada proses peminjaman yang belum dilunaskan | Guard satu pinjaman aktif |

### 2.3 Empat Tugas yang Diminta Soal

| Tugas | Perintah Soal | Jawaban di Repositori Ini |
|-------|---------------|---------------------------|
| **Tugas 1** | Buat high level design architecture atas project mobile apps ini | `output/td/01_architecture.md` |
| **Tugas 2** | Spesifikasikan design Screen Flow dan ERD atas rancangan yang ingin dibuat | `output/td/02_screen_flow.md` (Screen Flow) + `output/erd/03_erd.md` (ERD) |
| **Tugas 3** | Buat detail design untuk API dengan tools design seperti UML, ERD, flowchart, dll | `output/spec/04_spec_api.md` + `output/spec/openapi.yaml` (kontrak REST + 4 sequence diagram UML) |
| **Tugas 4** | Buat detail design untuk screen behavior dari mobile apps berdasarkan screen flow di atas | `output/td/05_screen_behavior.md` |

Dua dokumen tambahan dihasilkan untuk menjaga kualitas:

- `output/reports/00_assumptions_questions.md` — discovery report (asumsi, dan keputusan yang harus dikonfirmasi sebelum development).
- `output/reports/consistency_check.md` — pengecekan konsistensi lintas artefak (arsitektur ↔ ERD ↔ API ↔ screen).

---

## 3. Peta Artefak — Tugas ↔ File

| Tugas | File | Isi Penting |
|-------|------|-------------|
| **Discovery (pra-tugas)** | `output/reports/00_assumptions_questions.md` | 13 pertanyaan (Q1–Q13), 14 asumsi (A1–A14), 3 keputusan (D1–D3). Menjadi rujukan semua artefak lain. |
| **Tugas 1 — HLD Architecture** | `output/td/01_architecture.md` | Prinsip modular monolith (Go, D1–D3), diagram komponen (Client/Edge/Backend/Async/Queue/Data/Third-party), keamanan & compliance OJK, alur kritis end-to-end, roadmap skalabilitas. |
| **Tugas 2a — Screen Flow** | `output/td/02_screen_flow.md` | 18 layar (SCR-01 Splash s.d. SCR-18 Profil), navigation map, 5 journey detail (registrasi, login, dashboard, pengajuan, notifikasi), aturan routing splash. |
| **Tugas 2b — ERD** | `output/erd/03_erd.md` | 8 entitas (`users`, `user_devices`, `user_documents`, `loans`, `loan_installments`, `payments`, `notifications`, `audit_logs`), relasi, detail kolom per tabel, state machine `loans.status`, dan DBML siap paste ke dbdiagram.io. |
| **Tugas 3 — API Detail Design** | `output/spec/04_spec_api.md` + `output/spec/openapi.yaml` | Konvensi umum (base URL, auth JWT, envelope, pagination, idempotency), ringkasan 15 endpoint, 4 sequence diagram (registrasi→KYC, login biometric, pengajuan + guard US7, webhook pembayaran VA), detail request/response per endpoint. |
| **Tugas 4 — Screen Behavior** | `output/td/05_screen_behavior.md` | Perilaku per layar SCR-01–SCR-18 (elemen, validasi client, UI states ⏳/∅/⚠️/✅, API mapping, edge case), matriks guard bisnis per layar. |
| **Konsistensi** | `output/reports/consistency_check.md` | Cek silang FSD→layar→endpoint→tabel, ERD vs API, API vs Flow, arsitektur vs artefak lain. Hasil: 0 ERROR, 1 WARN, 4 INFO. |

Semua diagram di file `.md` ditulis dalam Mermaid sehingga langsung ter-render di GitHub. Versi resolusi tinggi/vektor ada di Draw.io (folder output/sketches).

---

## 4. Cara Membaca yang Disarankan

### Rute Cepat — 15 Menit
1. `output/reports/00_assumptions_questions.md` — pahami Q & A yang menjadi fondasi (terutama A1 hybrid scoring, A2 bunga flat 2% + denda 0,5%/hari, A7 KYC manual, A10 VA).
2. `output/td/01_architecture.md` — lihat diagram komponen + §5 alur kritis (sequence pengajuan).
3. `output/erd/03_erd.md` — lihat ER diagram + §4 state machine pinjaman.
4. `output/spec/04_spec_api.md` — lihat tabel 15 endpoint + §3 salah satu sequence (mis. 3.3 Pengajuan).

### Rute Lengkap — 45 Menit
1. `00_assumptions_questions.md` — discovery.
2. `01_architecture.md` — HLD lengkap.
3. `02_screen_flow.md` — pahami 18 layar dan navigation map.
4. `03_erd.md` — model data + DBML.
5. `04_spec_api.md` — kontrak API + buka `openapi.yaml` jika ingin import ke Swagger/Postman.
6. `05_screen_behavior.md` — perilaku tiap layar (validasi, state, error handling).
7. `consistency_check.md` — lihat bagaimana semua artefak saling mengunci (US7 guard dua lapis, PII masking, idempotency, dsb).


---

## 5. Diagram Lengkap

### 5.1 File Utama — Draw.io

```
output/sketches/assessment_solution_eningeer.drawio
```

Dibuka dengan **Draw.io / diagrams.net** (https://app.diagrams.net):

- Buka https://app.diagrams.net → `Open Existing Diagram` → pilih file `.drawio` di atas (atau drag & drop).
- Alternatif: extension **Draw.io Integration** di VS Code, atau aplikasi desktop Draw.io.

File ini memiliki **3 halaman**:

| Halaman | Isi |
|---------|-----|
| **1. Architecture** | Diagram komponen modular monolith (Client Layer, Edge Layer, Backend Go, Async Workers, Message Queue, Data Layer, Third-Party Services) + sequence diagram pengajuan pinjaman (scoring engine auto-approve vs antrean underwriter manual, publish `loan.approved` → notification worker + disbursement worker) |
| **2. Screen Flow** | Navigation map SCR-01 → SCR-18 (splash, onboarding, registrasi 3 langkah, verifikasi, login, dashboard 3 varian, simulasi pinjam, konfirmasi, status, hasil diterima/ditolak, detail pinjaman, bayar tagihan, riwayat, profil) |
| **4. ERD** | ER diagram lengkap 8 tabel dengan relasi, tipe data, dan constraint |

### 5.2 File Pendukung — Excalidraw

```
output/sketches/highorderlevel.excalidraw.json
```

Sebagian eksplorasi desain awal dibuat di **Excalidraw** sebelum difinalkan di Draw.io. File ini tetap disertakan di `output/sketches/` sebagai jejak proses desain. Untuk membukanya: https://excalidraw.com → `Open` → pilih file `.excalidraw.json`.

### 5.3 Ringkasan di Markdown

Jika tidak ingin membuka Draw.io/Excalidraw, semua ringkasan diagram sudah tersedia langsung di file `.md` dalam format Mermaid (ter-render otomatis di GitHub):

- Arsitektur komponen → `01_architecture.md` §3
- Alur kritis end-to-end → `01_architecture.md` §5
- Navigation map & journey → `02_screen_flow.md` §2–§3
- ER diagram & state machine → `03_erd.md` §2 & §4
- Sequence diagram API → `04_spec_api.md` §3

---

## 6. Struktur Direktori

```
loan-application/
├── README.md                          # ← Anda di sini (pemandu assessor)
├── .gitignore                         # mengecualikan input/fsd/sources/
├── input/
│   └── fsd/
│       └── sources/                   # sumber soal asli (di-gitignore, tidak ikut commit)
│           ├── 1_technical_assessment_solution_analyst.md
│           └── 1._Technical_Assessment_-_Solution_Analyst.pdf
├── output/
│   ├── reports/
│   │   ├── 00_assumptions_questions.md   # discovery: Q, A, D
│   │   └── consistency_check.md          # cek konsistensi lintas artefak
│   ├── td/
│   │   ├── 01_architecture.md            # Tugas 1
│   │   ├── 02_screen_flow.md             # Tugas 2a
│   │   └── 05_screen_behavior.md         # Tugas 4
│   ├── erd/
│   │   └── 03_erd.md                     # Tugas 2b
│   ├── spec/
│   │   ├── 04_spec_api.md                # Tugas 3 (narasi)
│   │   └── openapi.yaml                  # Tugas 3 (kontrak OpenAPI)
│   └── sketches/
│       ├── assessment_solution_eningeer.drawio      # diagram final (3 halaman)
│       └── highorderlevel.excalidraw.json           # eksplorasi awal Excalidraw
└── .agents/skills/                    # skill pendukung (fsd-analyzer, markitdown)
```

---

## 7. Catatan Pembuatan dengan Onesist

Seluruh artefak di `output/` disusun dengan bantuan **Onesist** — https://github.com/rogasper/onesist — platform yang dikembangkan penulis untuk membantu proses SDLC berbasis AI (mengubah FSD menjadi architecture, ERD, API spec, dan screen behavior secara terstruktur).

Peran Onesist dalam pengerjaan ini:

- **Skill `fsd-analyzer`** untuk menghasilkan kerangka awal `00_assumptions_questions.md`, `01_architecture.md`, `03_erd.md`, `04_spec_api.md`, dan `05_screen_behavior.md` sesuai konvensi API dan katalog error yang telah didefinisikan.
- **Skill `markitdown`** untuk konversi PDF soal menjadi Markdown (`input/fsd/sources/`).
- Hasil generasi kemudian **direview, dikoreksi, dan disempurnakan manual** oleh penulis — termasuk penyesuaian asumsi A1–A14, guard US7 dua lapis (partial index + validasi service), state machine pinjaman, perhitungan bunga flat, serta finalisasi diagram di Draw.io/Excalidraw.

Dengan pendekatan ini, proses assessment tetap sistematis, terdokumentasi, dan dapat direproduksi, tanpa mengorbankan kontrol desain manual.

---

*Terima kasih telah meluangkan waktu untuk menilai. Jika ada pertanyaan terkait asumsi atau keputusan desain, rujukan utama adalah `output/reports/00_assumptions_questions.md` — setiap baris di sana siap untuk dikonfirmasi bersama.*

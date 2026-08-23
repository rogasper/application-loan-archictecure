# 01 — High Level Design Architecture

> **Project:** Aplikasi Pinjaman Online PT. XYZ
> **Tugas 1 dari 4** — Technical Assessment Solution Analyst
> **Referensi asumsi:** `../reports/00_assumptions_questions.md` (A1–A14, D1–D3)

***

## 1. Konteks Sistem

PT. XYZ membutuhkan aplikasi mobile pinjaman online (fintech lending) yang menangani: registrasi + KYC (KTP & selfie), autentikasi (password/biometric), pengajuan pinjaman maks Rp 12 jt dengan tenor maksimal 12 bulan, keputusan diterima/ditolak (hybrid scoring), notifikasi email & SMS, serta pemantauan sisa hutang dan tagihan bulanan.

Karakteristik domain yang membentuk arsitektur:

| Karakteristik                                              | Konsekuensi Arsitektur                                          |
| ---------------------------------------------------------- | --------------------------------------------------------------- |
| Data finansial — transaksi harus ACID                      | Database relasional (PostgreSQL)                                |
| Keputusan pinjaman hybrid (scoring + review manual)        | Butuh backoffice admin terpisah dari app mobile                 |
| Notifikasi email/SMS tidak boleh memperlambat API          | Kirim async via message queue                                   |
| Integrasi pihak ketiga (SMS, email, VA bank, disbursement) | Isolasi lewat integration layer + anti-corruption layer         |
| Regulasi OJK (A13)                                         | Audit trail menyeluruh, enkripsi PII, data di wilayah Indonesia |

***

## 2. Prinsip Arsitektur

1. **Modular monolith** (D1): satu unit deploy dengan domain module terpisah (identity, lending, payment, notification). Skala MVP tetap ringan; tiap modul punya boundary jelas sehingga bisa diekstrak jadi microservice saat traffic tumbuh.
2. **API-first:** satu kontrak REST (`/api/v1`) dipakai mobile app dan backoffice admin.
3. **Async-by-default untuk hal non-kritis:** notifikasi, pencairan dana, dan webhook payment diproses lewat queue agar latensi API stabil.
4. **Security by design:** JWT short-lived + refresh token, enkripsi PII at-rest, audit log immutable.
5. **Idempotency pada integrasi uang:** semua endpoint/webhook terkait pembayaran & pencairan wajib idempotent (idempotency key).

***

## 3. Diagram Komponen

```mermaid
flowchart TB
    subgraph Clients["Client Layer"]
        MA["📱 Mobile App<br/>Android & iOS<br/>(Flutter/React Native — A12)"]
        BA["🖥 Backoffice Admin Web<br/>React SPA<br/>(verifikasi KYC, review loan)"]
    end

    subgraph Edge["Edge Layer"]
        CDN["CDN / WAF<br/>rate limiting, TLS"]
        LB["Load Balancer"]
    end

    subgraph Core["Backend — Modular Monolith (Go — D2)"]
        subgraph Modules["Domain Modules"]
            IDN["Identity Module<br/>registrasi, login, biometric,<br/>JWT, refresh token"]
            KYC["KYC Module<br/>upload KTP/selfie,<br/>status verifikasi"]
            LND["Lending Module<br/>pengajuan, scoring engine,<br/>approval workflow, installment"]
            PAY["Payment Module<br/>VA generation, webhook repayment,<br/>disbursement orchestration"]
        end
        APIGW["REST API Layer<br/>/api/v1 · auth middleware ·<br/>validation · error envelope"]
        QPUB["Queue Publisher"]
    end

    subgraph Async["Async Workers"]
        NW["Notification Worker<br/>retry ×3, dead letter"]
        DW["Disbursement Worker<br/>polling + callback"]
        SCH["Scheduler / Cron<br/>denda telat, reminder jatuh tempo"]
    end

    subgraph MQ["Message Queue<br/>(RabbitMQ / Redis Streams)"]
        Q1[["queue.notif.email"]]
        Q2[["queue.notif.sms"]]
        Q3[["queue.payment.disburse"]]
    end

    subgraph Data["Data Layer"]
        PG[("PostgreSQL<br/>primary + read replica")]
        OBJ[("Object Storage<br/>S3-compatible<br/>foto KTP/selfie — private bucket")]
        CACHE[("Redis<br/>cache, rate limit counter,<br/>failed-login lockout")]
    end

    subgraph Ext["Third-Party Services"]
        SMTP["Email Provider<br/>(SendGrid/SES)"]
        SMS["SMS Gateway<br/>(Zenziva/Twilio)"]
        BANK["Bank VA Provider<br/>(Xendit/Midtrans)"]
        DISP["Disbursement Provider<br/>(transfer bank)"]
    end

    MA -->|"HTTPS /api/v1"| CDN
    BA -->|"HTTPS /api/v1/admin"| CDN
    CDN --> LB --> APIGW
    APIGW --> IDN & KYC & LND & PAY
    IDN & LND & PAY --> PG
    KYC --> OBJ
    APIGW --> QPUB
    QPUB --> Q1 & Q2 & Q3
    Q1 --> NW --> SMTP
    Q2 --> NW --> SMS
    Q3 --> DW --> DISP
    BANK -->|"webhook repayment"| APIGW
    SCH --> PG
    SCH --> QPUB
```

### Penjelasan Komponen Utama

| Komponen                | Tanggung Jawab                                                                                                                             | Catatan Desain                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| **Mobile App**          | Seluruh journey user (US1–US7); akses biometric via native API (`local_auth`/`Keychain`+`Keystore`)                                        | Token refresh disimpan di secure storage, bukan plain preference              |
| **Backoffice Admin**    | Verifikasi KYC (A7), review pengajuan skor rendah (A1), monitoring pembayaran                                                              | Role-based access: `admin_kyc`, `underwriter`, `supervisor`                   |
| **API Layer**           | Auth middleware (JWT), validasi request, error envelope standar, rate limiting                                                             | Semua endpoint (kecuali registrasi/login) butuh Bearer token                  |
| **Identity Module**     | Registrasi, login password/biometric (device-bound token), lockout brute-force via Redis                                                   | Biometric \= unlock kredensial lokal, bukan pengganti server-side auth        |
| **KYC Module**          | Terima upload KTP+selfie, generate URL presigned, status verifikasi                                                                        | Foto TIDAK melewati API server → langsung ke object storage via presigned URL |
| **Lending Module**      | Validasi kelayakan (US4, US7), scoring engine (A1), approval/rejection, generate installment schedule (A14), hitung bunga flat 2%/bln (A2) | State machine status loan — lihat ERD & spec API                              |
| **Payment Module**      | Buat VA per angsuran, proses webhook bank, trigger pencairan saat loan approved                                                            | Idempotent key wajib pada webhook & disbursement                              |
| **Notification Worker** | Konsumsi queue email/SMS, retry 3× eksponensial, dead-letter queue                                                                         | US6: pinjaman diterima → email + SMS ke kontak terdaftar                      |
| **Scheduler/Cron**      | Denda harian (A2), reminder H-3 & H-0 jatuh tempo, ekspirasi dokumen KYC                                                                   | Idempotent per tanggal-jalankan                                               |
| **Object Storage**      | Simpan foto KTP & selfie, bucket privat, akses hanya via presigned URL berumur pendek                                                      | Enkripsi at-rest (SSE), retensi sesuai kebijakan OJK                          |

***

***

## 4. Arsitektur Keamanan & Compliance (A13)

| Area            | Desain                                                                                                                            |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Autentikasi     | JWT access token (15 menit) + refresh token (rotating, 30 hari); password hash Argon2id                                           |
| Biometric (US2) | Device-bound: kredensial dilindungi Keychain (iOS)/StrongBox (Android); biometric hanya membuka token, validasi tetap server-side |
| Brute force     | Lockout progresif via Redis (5 gagal → 15 menit), CAPTCHA setelah lockout kedua                                                   |
| PII             | NIK, no. telepon, alamat: AES-256-GCM at-rest; masking pada response API (mis. `0812***4567`)                                     |
| Dokumen KYC     | Bucket privat, presigned URL 5 menit, akses admin ter-audit                                                                       |
| Audit trail     | Tabel `audit_logs` append-only: siapa, apa, kapan, nilai sebelum/sesudah — untuk aksi admin & perubahan status loan               |
| Transport       | TLS 1.2+ wajib, certificate pinning di mobile app                                                                                 |
| Regulasi        | Plafon bunga & denda mengikuti POJK (A2); data disimpan di region Indonesia; hak hapus data user sesuai UU PDP                    |

***

## 5. Alur Kritis End-to-End (Ringkas)

```mermaid
sequenceDiagram
    autonumber
    participant U as User (Mobile)
    participant API as API Gateway
    participant L as Lending Module
    participant DB as PostgreSQL
    participant UW as Underwriter (Admin)
    participant Q as Queue
    participant N as Notif Worker
    participant E as Email/SMS
    participant P as Payment Module

    U->>API: POST /loans (amount, tenor)
    API->>L: validasi (limit, US7: tidak ada loan aktif)
    L->>DB: INSERT loan status=PENDING_REVIEW + schedule draft
    L->>L: Scoring engine
    alt Skor >= threshold (auto-approve)
        L->>DB: status=APPROVED, approved_at
        L->>Q: publish event loan.approved
        L->>Q: publish job disbursement
    else Skor < threshold
        L->>UW: masuk antrean review manual
        UW->>API: POST /admin/loans/{id}/decision
        L->>DB: status=APPROVED / REJECTED
        L->>Q: publish event loan.approved / loan.rejected
    end
    Q-->>N: consume loan.approved (US6)
    N->>E: kirim email + SMS ke kontak terdaftar
    P->>DB: buat instruksi pencairan → transfer ke rekening user
    P-->>API: callback status pencairan → status loan=DISBURSED
```

Detail lengkap per endpoint dan layar ada di:

* `../spec/04_spec_api.md` — kontrak API + sequence diagram detail
* `../td/02_screen_flow.md` — screen flow mobile
* `../erd/03_erd.md` — model data
* `../td/05_screen_behavior.md` — perilaku tiap layar

***

## 6. Skalabilitas & Roadmap Arsitektur

| Fase           | Pemicu                                             | Aksi                                                                                                                             |
| -------------- | -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| MVP (sekarang) | —                                                  | Modular monolith + worker terpisah, seperti di atas                                                                              |
| Pertumbuhan    | Traffic > threshold, modul lending jadi bottleneck | Ekstraksi **Payment Module** lebih dulu menjadi service tersendiri (paling kritis & paling sering diakses webhook eksternal)     |
| Skala besar    | Tim > 2 squad, domain makin kompleks               | Pecah penuh: identity, lending, payment, notification sebagai microservices; tambahkan Kafka untuk event streaming               |
| Fitur lanjutan | Kebutuhan bisnis                                   | Integrasi OCR/Dukcapil untuk KYC otomatis (A7), credit bureau (SLIK OJK), WhatsApp Business API sebagai channel notifikasi kedua |
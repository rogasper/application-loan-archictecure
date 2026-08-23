# 04 — Detail Design API

> **Project:** Aplikasi Pinjaman Online PT. XYZ
> **Tugas 3** — Detail design API (kontrak REST + UML sequence diagram)
> **Konvensi:** mengikuti `api_conventions` & `error_catalog` skill fsd-analyzer

---

## 1. Konvensi Umum

| Aspek | Keputusan |
|---|---|
| Base URL | `https://api.xyz-fintech.co.id/api/v1` |
| Versioning | URI path `/v1`; bump hanya untuk breaking change |
| Auth | `Authorization: Bearer {access_token}` — JWT 15 menit; refresh token rotating 30 hari |
| Response envelope | Single: `{ "data": {...} }` · List: `{ "data": [...], "meta": {...} }` |
| Field naming | JSON **camelCase**, DB **snake_case** (dimapping di layer API) |
| Timestamp | ISO 8601 UTC (`2026-08-22T08:30:00Z`) |
| Pagination | `page`, `perPage` (default 20, max 100), `sortBy`, `sortOrder` |
| Idempotency | Endpoint uang (loan create, webhook) wajib header `Idempotency-Key` |

### Envelope Error (semua endpoint)

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "One or more fields failed validation",
    "details": [
      { "field": "amount", "message": "must be greater than 0", "value": -1 }
    ],
    "traceId": "b7e2f9a1-4c3d-4f5a-8d21-99aa11bb22cc",
    "timestamp": "2026-08-22T08:30:00Z"
  }
}
```

### Kode Error Kustom Project (selain katalog standar)

| Code | HTTP | Message Template |
|---|---|---|
| `BUSINESS_ACTIVE_LOAN_EXISTS` | 422 | "Anda masih memiliki pinjaman yang belum lunas" (US7) |
| `BUSINESS_KYC_NOT_VERIFIED` | 403 | "Verifikasi identitas belum selesai" |
| `BUSINESS_AMOUNT_EXCEEDS_LIMIT` | 422 | "Jumlah melebihi limit tersedia Rp {limit}" (US4) |
| `BUSINESS_INVALID_TENOR` | 422 | "Tenor harus salah satu dari: 3, 6, 12 bulan" (A4) |
| `AUTH_BIOMETRIC_INVALID` | 401 | "Biometric signature tidak valid" (US2) |
| `RATE_LIMIT_ACCOUNT_LOCKED` | 429 | "Akun dikunci sementara. Coba lagi dalam {minutes} menit" |
| `CONFLICT_EMAIL_EXISTS` / `CONFLICT_NIK_EXISTS` | 409 | Sudah terdaftar |

---

## 2. Ringkasan Endpoint

| No | Method | Service | Auth | Purpose | US |
|----|--------|---------|------|---------|----|
| 1 | POST | `/registrations` | Public | Registrasi user + data diri + metadata dokumen KYC | US1 |
| 2 | POST | `/uploads/presign` | Bearer | Minta presigned URL upload foto KTP/selfie | US1 |
| 3 | POST | `/auth/login` | Public | Login password | US2 |
| 4 | POST | `/auth/biometric-challenge` | Public* | Login biometric device-bound | US2 |
| 5 | POST | `/auth/refresh` | Refresh token | Perpanjang access token | US2 |
| 6 | GET | `/me` | Bearer | Profil + limit + ringkasan hutang | US1–US4 |
| 7 | GET | `/kyc/status` | Bearer | Polling status verifikasi KYC | US1 |
| 8 | GET | `/loans` | Bearer | Riwayat pinjaman user | US3 |
| 9 | POST | `/loans` | Bearer | Ajukan pinjaman baru | US4, US7 |
| 10 | GET | `/loans/{id}` | Bearer | Detail pinjaman + jadwal angsuran | US3, US5 |
| 11 | GET | `/installments/{id}/payment-instructions` | Bearer | Nomor VA + instruksi bayar | US3 |
| 12 | POST | `/webhooks/payments` | Signature | Callback bank/provider pembayaran VA | US3 |
| 13 | POST | `/admin/kyc/documents/{id}/review` | Admin | Verifikasi/reject dokumen | US1 |
| 14 | POST | `/admin/loans/{id}/decision` | Underwriter | Approve/reject pengajuan manual | US5 |
| 15 | GET | `/admin/loans?status=PENDING_REVIEW` | Admin | Antrean review underwriter | US5 |

\* biometric-challenge memakai `deviceToken` bukan JWT.

---

## 3. Sequence Diagram Alur Kritis

### 3.1 Registrasi → KYC Approved (US1)

```mermaid
sequenceDiagram
    autonumber
    participant MA as Mobile App
    participant API as API Gateway
    participant IDN as Identity/KYC Module
    participant S3 as Object Storage
    participant DB as PostgreSQL
    participant ADM as Admin Backoffice
    participant Q as Queue
    participant N as Notif Worker

    MA->>API: POST /uploads/presign (KTP)
    API-->>MA: presigned URL (TTL 5 mnt)
    MA->>S3: PUT foto KTP (langsung, tanpa lewat API)
    MA->>API: POST /uploads/presign (SELFIE) then PUT selfie
    MA->>API: POST /registrations {dataDiri, password, dokumen[]}
    API->>IDN: validasi format, email/NIK unik
    IDN->>DB: INSERT users (kyc_status=PENDING) + user_documents
    API-->>MA: 201 { userId, kycStatus: PENDING }
    ADM->>API: POST /admin/kyc/documents/{id}/review
    IDN->>DB: documents.status=APPROVED then cek semua dokumen OK
    IDN->>DB: users.kyc_status=VERIFIED + set available_limit awal (A3)
    IDN->>Q: event kyc.approved
    Q->>N: kirim email "verifikasi berhasil"
    MA->>API: GET /kyc/status (polling 30 dtk dari SCR-06)
    API-->>MA: { status: VERIFIED } then redirect login
```

### 3.2 Login Biometric (US2)

```mermaid
sequenceDiagram
    autonumber
    participant MA as Mobile App
    participant BIO as OS Biometric (Keychain/StrongBox)
    participant API as API Gateway
    participant IDN as Identity Module
    participant DB as PostgreSQL

    MA->>BIO: minta sidik jari/FaceID
    BIO-->>MA: sukses then sign challenge dengan device key
    MA->>API: POST /auth/biometric-challenge {deviceId, challenge, signature}
    API->>IDN: verifikasi signature vs public_key perangkat
    IDN->>DB: SELECT user_devices WHERE device_fingerprint
    alt valid
        IDN->>DB: rotate refresh token
        API-->>MA: 200 { accessToken, refreshToken }
    else gagal x3
        API-->>MA: 401 AUTH_BIOMETRIC_INVALID - fallback password
    end
```

### 3.3 Pengajuan Pinjaman + Guard Satu Loan Aktif (US4, US7)

```mermaid
sequenceDiagram
    autonumber
    participant MA as Mobile App
    participant API as API Gateway
    participant LND as Lending Module
    participant DB as PostgreSQL
    participant Q as Queue
    participant PAY as Payment Module

    MA->>API: POST /loans {amount, tenorMonths} + Idempotency-Key
    API->>LND: validasi JWT + body
    LND->>DB: SELECT users WHERE id (cek kyc_status=VERIFIED)
    LND->>DB: SELECT loans WHERE user_id AND status IN aktif (guard US7)
    alt ada loan aktif
        LND-->>MA: 422 BUSINESS_ACTIVE_LOAN_EXISTS
    else amount > available_limit
        LND-->>MA: 422 BUSINESS_AMOUNT_EXCEEDS_LIMIT
    else lolos
        LND->>DB: BEGIN;
        LND->>DB: INSERT loans (PENDING_REVIEW, snapshot rate) + generate loan_installments
        LND->>DB: COMMIT;
        LND->>LND: scoring engine - credit_score
        alt skor >= threshold
            LND->>DB: UPDATE loans SET status=APPROVED, decision_type=AUTO
            LND->>Q: event loan.approved - notif email+SMS (US6)
            Q->>PAY: job disbursement (A10)
        else skor < threshold
            LND->>DB: tetap PENDING_REVIEW (masuk antrean underwriter)
        end
        API-->>MA: 202 { loanId, status }
    end
```

### 3.4 Pembayaran Angsuran via VA Webhook (US3)

```mermaid
sequenceDiagram
    autonumber
    participant BANK as Bank/Provider VA
    participant API as API Gateway
    participant PAY as Payment Module
    participant DB as PostgreSQL
    participant Q as Queue
    participant N as Notif Worker
    participant MA as Mobile App

    BANK->>API: POST /webhooks/payments {externalRef, vaNumber, amount} + signature
    API->>PAY: verifikasi signature + idempotency_key=externalRef
    PAY->>DB: SELECT payments WHERE idempotency_key
    alt sudah diproses (duplicate)
        API-->>BANK: 200 { received: true } (idempotent)
    else baru
        PAY->>DB: BEGIN transaction
        PAY->>DB: INSERT payments SUCCESS
        PAY->>DB: UPDATE installments paid_amount/status
        PAY->>DB: UPDATE loans outstanding_amount
        PAY->>DB: COMMIT
        alt installment PAID and semua angsuran lunas
            PAY->>DB: UPDATE loans SET status=CLOSED
            PAY->>DB: reset users.available_limit (A3/A5)
        end
        PAY->>Q: event payment.received
        Q->>N: SMS/email "pembayaran diterima"
        MA->>API: GET /loans/{id} saat user buka app - sisa hutang ter-update
    end
    API-->>BANK: 200 ACK
```

---

## 4. Detail Endpoint

### NO: 1 — POST `/api/v1/registrations`

- **Service:** `/registrations`
- **Method:** POST
- **Purpose:** Mendaftarkan user baru beserta data diri dan metadata dokumen KYC (US1)
- **Parameter Input:** header `Idempotency-Key`
- **Action:** Validasi unik email/NIK → insert user (KYC PENDING) + dokumen

**Flow Logic**

1. Rate limit per IP (10/menit)
2. Validasi body (format email, telepon `^08\d{8,11}$`, NIK 16 digit, usia ≥ 17, password policy)
3. Cek `email` & `nik` belum terdaftar → 409 jika ada
4. Verifikasi storage_path dokumen benar-benar ada di bucket (server-side head check)
5. Hash password Argon2id; enkripsi NIK & telepon AES-256-GCM
6. INSERT `users` + `user_documents` dalam satu transaksi
7. Publish event `user.registered` (opsional notifikasi selamat datang)

- **Parameter Output:** `userId`, `status`, `nextStep`

**Request Body:**
```json
{
  "fullName": "Budi Santoso",
  "nik": "3201234567890001",
  "birthDate": "1995-05-17",
  "address": "Jl. Merdeka No. 10, Bandung",
  "occupation": "Karyawan Swasta",
  "monthlyIncome": 7500000,
  "email": "budi@example.com",
  "phoneNumber": "+6281234567890",
  "password": "Str0ng!Pass",
  "documents": [
    { "type": "KTP",   "storagePath": "kyc/2026/08/uuid-ktp.jpg" },
    { "type": "SELFIE","storagePath": "kyc/2026/08/uuid-selfie.jpg" }
  ]
}
```

**Response Success (201):**
```json
{
  "data": {
    "userId": "9f1c2a34-...",
    "status": "PENDING",
    "nextStep": "WAITING_VERIFICATION"
  }
}
```

**Response Failed (409):**
```json
{
  "error": {
    "code": "CONFLICT_EMAIL_EXISTS",
    "message": "Email 'budi@example.com' is already registered",
    "traceId": "...",
    "timestamp": "..."
  }
}
```

- **Notes:** Public; idempotent via `Idempotency-Key` (re-submit key sama → return hasil pertama); PII tidak pernah dikirim balik utuh.

---

### NO: 2 — POST `/api/v1/uploads/presign`

- **Service:** `/uploads/presign`
- **Method:** POST
- **Purpose:** Memberi presigned URL upload langsung ke object storage privat (US1)
- **Parameter Input:** body `{ documentType, contentType, sizeBytes }`
- **Action:** Validasi tipe/ukuran → generate presigned PUT URL TTL 5 menit

**Flow Logic**

1. Validasi `contentType ∈ {image/jpeg, image/png, image/webp}` dan `sizeBytes ≤ 5 MB`
2. Generate path `kyc/{yyyy}/{mm}/{uuid}-{type}`
3. Return presigned URL + path final

**Response Success (201):**
```json
{ "data": { "uploadUrl": "https://bucket...sig...", "storagePath": "kyc/2026/08/uuid-KTP.jpg", "expiresAt": "..." } }
```
**Response Failed (400):** `VALIDATION_ERROR` (tipe/ukuran tidak sesuai)

- **Notes:** Foto tidak pernah menyentuh API server; bucket privat tanpa akses publik.

---

### NO: 3 — POST `/api/v1/auth/login`

- **Service:** `/auth/login`
- **Method:** POST
- **Purpose:** Login dengan email/telepon + password (US2)
- **Action:** Verifikasi kredensial → access + refresh token

**Flow Logic**

1. Rate limit per akun+IP; counter gagal di Redis
2. Cari user by email/telepon; verifikasi Argon2id
3. Gagal ≥5× → lockout 15 menit (`RATE_LIMIT_ACCOUNT_LOCKED`)
4. Sukses → issue access JWT (15 mnt, klaim: sub, role) + refresh token rotating (simpan hash di DB)
5. Catat `audit_logs LOGIN_SUCCESS/FAILED`

**Request Body:**
```json
{ "identifier": "budi@example.com", "password": "Str0ng!Pass" }
```
**Response Success (200):**
```json
{
  "data": {
    "accessToken": "eyJhbGciOi...",
    "refreshToken": "d9f8...",
    "expiresIn": 900,
    "user": { "id": "9f1c...", "fullName": "Budi Santoso", "kycStatus": "VERIFIED" },
    "biometricAvailable": true
  }
}
```
**Response Failed (401):** `AUTH_INVALID_CREDENTIALS` (pesan generik — tidak membocorkan field mana yang salah)

- **Notes:** Public. `biometricAvailable=true` bila perangkat support & user belum enable → client tampilkan prompt aktivasi.

---

### NO: 4 — POST `/api/v1/auth/biometric-challenge`

- **Service:** `/auth/biometric-challenge`
- **Method:** POST
- **Purpose:** Login via biometric device-bound (US2)
- **Action:** Verifikasi signature challenge terhadap public_key perangkat

**Flow Logic**

1. Client ambil `challenge` (nonce) via endpoint ini tahap 1 (GET nonce — implisit bagian flow)
2. OS biometric unlock private key → sign(nonce)
3. Server verifikasi signature dengan `user_devices.public_key`
4. Valid → issue token pair; invalid ×3 → fallback password

**Request Body:**
```json
{ "deviceId": "fp-a1b2c3", "challenge": "nonce-xyz", "signature": "base64..." }
```
**Response Success (200):** sama seperti login
**Response Failed (401):** `AUTH_BIOMETRIC_INVALID`

- **Notes:** Biometric hanya membuka kredensial lokal; otorisasi server-side tetap token-based.

---

### NO: 5 — POST `/api/v1/auth/refresh`

- **Service:** `/auth/refresh`
- **Method:** POST
- **Purpose:** Rotasi refresh token → access token baru
- **Response Failed (401):** `AUTH_REFRESH_TOKEN_INVALID` (reuse detection → revoke semua sesi)

---

### NO: 6 — GET `/api/v1/me`

- **Service:** `/me`
- **Method:** GET
- **Purpose:** Data profil, limit, ringkasan hutang untuk Dashboard (US3, US4)
- **Auth:** Bearer

**Flow Logic**

1. Ambil user by sub-JWT
2. Aggregate: `availableLimit`, pinjaman aktif (jika ada) + angsuran berikutnya (due date terdekat yang UNPAID), sisa hutang total
3. Masking telepon/NIK

**Response Success (200):**
```json
{
  "data": {
    "id": "9f1c...",
    "fullName": "Budi Santoso",
    "email": "budi@example.com",
    "phoneNumber": "+62 812***7890",
    "kycStatus": "VERIFIED",
    "availableLimit": 4000000,
    "maxLoanAmount": 12000000,
    "activeLoan": {
      "loanId": "77aa...",
      "outstandingAmount": 6500000,
      "nextInstallment": { "installmentId": "88bb...", "no": 2, "dueDate": "2026-09-05", "amount": 1080000, "status": "UNPAID" }
    },
    "canApplyLoan": false
  }
}
```

- **Notes:** `canApplyLoan=false` ketika ada pinjaman aktif/pending atau KYC belum verified (guard US7 di server, bukan hanya UI).

---

### NO: 7 — GET `/api/v1/kyc/status`

- **Service:** `/kyc/status`
- **Method:** GET
- **Purpose:** Polling status verifikasi KYC layar SCR-06 (US1)
- **Response Success (200):**
```json
{ "data": { "status": "REJECTED", "documents": [ { "type": "KTP", "status": "REJECTED", "reason": "Foto tidak terlihat jelas" } ] } }
```

- **Notes:** Polling interval disarankan 30 detik; alternatif push notification.

---

### NO: 8 — GET `/api/v1/loans`

- **Service:** `/loans`
- **Method:** GET
- **Purpose:** Riwayat semua pinjaman user (US3)
- **Parameter Input:** query `page`, `perPage`, `sortBy=createdAt`, `sortOrder=desc`, `filter[status]`
- **Response Success (200):** list + `meta` pagination standar

```json
{
  "data": [
    { "id": "77aa...", "loanNumber": "LN-20260801-00042", "principalAmount": 6000000, "tenorMonths": 6, "status": "ACTIVE", "outstandingAmount": 4300000, "createdAt": "2026-08-01T03:00:00Z" }
  ],
  "meta": { "page": 1, "perPage": 20, "totalPages": 1, "totalItems": 1 }
}
```

- **Notes:** Selalu scoped ke pemilik token (ownership check).

---

### NO: 9 — POST `/api/v1/loans`

- **Service:** `/loans`
- **Method:** POST
- **Purpose:** Mengajukan pinjaman baru (US4) dengan guard US7
- **Parameter Input:** header `Idempotency-Key` (wajib)
- **Action:** Validasi eligibility → scoring → auto/manual decision → generate schedule

**Flow Logic**

1. JWT valid; user `kyc_status=VERIFIED` → else 403 `BUSINESS_KYC_NOT_VERIFIED`
2. Guard US7: tidak ada loan ber-status aktif → else 422 `BUSINESS_ACTIVE_LOAN_EXISTS`
3. Validasi `amount ≤ min(availableLimit, 12000000)` → else 422 `BUSINESS_AMOUNT_EXCEEDS_LIMIT`
4. Validasi `tenorMonths ∈ {3,6,12}` → else 422 `BUSINESS_INVALID_TENOR`
5. Transaksi: INSERT loan `PENDING_REVIEW` + snapshot rate/denda + generate `loan_installments` (A14)
6. Scoring engine → skor ≥ threshold: `APPROVED` (AUTO) + enqueue notif (US6) + job disbursement; skor rendah: tetap `PENDING_REVIEW` untuk underwriter
7. Audit log

**Request Body:**
```json
{ "amount": 5000000, "tenorMonths": 6, "purpose": "Modal usaha" }
```

**Response Success (202):**
```json
{
  "data": {
    "id": "77cc...",
    "status": "APPROVED",
    "decisionType": "AUTO",
    "principalAmount": 5000000,
    "tenorMonths": 6,
    "monthlyInterestRate": 0.02,
    "installmentPreview": [
      { "no": 1, "dueDate": "2026-09-22", "totalAmount": 933333 },
      { "no": 2, "dueDate": "2026-10-22", "totalAmount": 933333 }
    ]
  }
}
```
*(angsuran flat = pokok/tenor + pokok×2% = 833.333 + 100.000)*

**Response Failed (422):**
```json
{ "error": { "code": "BUSINESS_ACTIVE_LOAN_EXISTS", "message": "Anda masih memiliki pinjaman yang belum lunas", "traceId": "...", "timestamp": "..." } }
```

- **Notes:** 202 karena proses keputusan bisa async; idempotency-key mencegah dobel submit dari retry mobile.

---

### NO: 10 — GET `/api/v1/loans/{id}`

- **Service:** `/loans/{id}`
- **Method:** GET
- **Purpose:** Detail pinjaman + seluruh jadwal angsuran (US3, US5)
- **Ownership:** `loan.user_id == sub-JWT` → else 404 (bukan 403, anti enumeration)

**Response Success (200):**
```json
{
  "data": {
    "id": "77aa...",
    "loanNumber": "LN-20260801-00042",
    "principalAmount": 6000000,
    "tenorMonths": 6,
    "monthlyInterestRate": 0.02,
    "lateFeeDailyRate": 0.005,
    "status": "ACTIVE",
    "disbursedAt": "2026-08-02T02:15:00Z",
    "outstandingAmount": 4300000,
    "installments": [
      { "id": "88bb...", "no": 1, "dueDate": "2026-09-05", "principalAmount": 1000000, "interestAmount": 120000, "feeAmount": 0, "totalAmount": 1120000, "paidAmount": 1120000, "status": "PAID" },
      { "id": "88bc...", "no": 2, "dueDate": "2026-10-05", "principalAmount": 1000000, "interestAmount": 120000, "feeAmount": 0, "totalAmount": 1120000, "paidAmount": 0, "status": "UNPAID" }
    ]
  }
}
```

- **Notes:** Status `OVERDUE` ditandai cron harian; fee_amount real-time dari scheduler.

---

### NO: 11 — GET `/api/v1/installments/{id}/payment-instructions`

- **Service:** `/installments/{id}/payment-instructions`
- **Method:** GET
- **Purpose:** Menampilkan nomor VA + nominal untuk bayar angsuran (SCR-16)
- **Flow Logic:** pastikan installment milik user & belum PAID → ambil/buat VA aktif dari provider → cache

**Response Success (200):**
```json
{
  "data": {
    "installmentId": "88bc...",
    "amount": 1120000,
    "dueDate": "2026-10-05",
    "virtualAccounts": [
      { "bank": "BCA", "vaNumber": "8808123456789012", "expiresAt": "2026-10-06T23:59:59Z" },
      { "bank": "BNI", "vaNumber": "98812345678901", "expiresAt": "2026-10-06T23:59:59Z" }
    ]
  }
}
```

- **Notes:** Pelunasan dipercepat (A6) memakai endpoint varian: `GET /loans/{id}/payoff-quote`.

---

### NO: 12 — POST `/api/v1/webhooks/payments`

- **Service:** `/webhooks/payments`
- **Method:** POST
- **Purpose:** Callback provider bank — pembayaran VA masuk (US3)
- **Auth:** HMAC signature header `X-Signature` (bukan JWT)
- **Action:** Idempotent processing → update installment/loan → notify user

**Flow Logic**

1. Verifikasi HMAC signature → else 401
2. Idempotency by `externalRef` → duplicate di-ACK 200 tanpa efek
3. Transaksi: INSERT payments SUCCESS; update installment paid/status (PARTIAL→PAID); recalc `outstanding_amount`; transisi loan `CLOSED` bila lunas semua; reset limit user (A3)
4. Publish `payment.received` → notif SMS/email
5. Balas 200 cepat (<2s); proses berat async

**Request Body:**
```json
{ "externalRef": "PAY-BANK-99182", "vaNumber": "8808123456789012", "amount": 1120000, "paidAt": "2026-10-04T07:31:00Z", "channel": "VA_BCA" }
```
**Response Success (200):** `{ "data": { "received": true } }`
**Response Failed (401):** `AUTH_INVALID_TOKEN` (signature mismatch) · (502) `INTEGRATION_PAYMENT_ERROR` bila payload tak bisa dipetakan

- **Notes:** Wajib idempotent — bank melakukan retry hingga ACK; replay protection window 24 jam.

---

### NO: 13 — POST `/api/v1/admin/kyc/documents/{id}/review`

- **Service:** `/admin/kyc/documents/{id}/review`
- **Method:** POST
- **Purpose:** Admin approve/reject dokumen KYC (A7)
- **Auth:** Bearer role `ADMIN_KYC`

**Flow Logic**

1. Role check → 403
2. Update `user_documents.status/rejection_reason/reviewed_by/reviewed_at`
3. Jika semua dokumen APPROVED → set `users.kyc_status=VERIFIED`, hitung limit awal (A3)
4. Jika ada REJECTED → `users.kyc_status=REJECTED` + reason
5. Audit log + publish event `kyc.approved/rejected` (notif email)

**Request Body:**
```json
{ "decision": "APPROVED", "note": "Dokumen jelas dan sesuai" }
```
**Response Success (200):** `{ "data": { "documentId": "...", "status": "APPROVED", "userKycStatus": "VERIFIED" } }`
**Response Failed (403):** `FORBIDDEN_ROLE_INSUFFICIENT`

---

### NO: 14 — POST `/api/v1/admin/loans/{id}/decision`

- **Service:** `/admin/loans/{id}/decision`
- **Method:** POST
- **Purpose:** Keputusan manual underwriter atas pengajuan skor-rendah (A1, US5)
- **Auth:** Bearer role `UNDERWRITER`

**Flow Logic**

1. Role check; loan harus `PENDING_REVIEW` → else 422 `BUSINESS_INVALID_STATUS_TRANSITION`
2. Set status APPROVED/REJECTED + `decision_type=MANUAL`, `decided_by/at`
3. APPROVED → publish `loan.approved` (notif US6 + disbursement job); REJECTED → `loan.rejected`
4. Audit log wajib (regulasi)

**Request Body:**
```json
{ "decision": "APPROVED", "note": "Pendapatan terverifikasi slip gaji" }
```
**Response Success (200):** `{ "data": { "loanId": "...", "status": "APPROVED" } }`
**Response Failed (422):** `BUSINESS_INVALID_STATUS_TRANSITION`

---

### NO: 15 — GET `/api/v1/admin/loans?status=PENDING_REVIEW`

- **Service:** `/admin/loans`
- **Method:** GET
- **Purpose:** Antrean review underwriter (US5)
- **Auth:** role `UNDERWRITER`/`SUPERVISOR`
- **Response:** paginated list detail pengajuan + skor + dokumen pendukung (presigned URL read-only 5 menit)

---

## 5. Checklist Kualitas API

- [x] Semua operasi FSD punya endpoint (notifikasi = async via worker, bukan endpoint)
- [x] Error konsisten dengan error catalog (`SCREAMING_SNAKE_CASE`, traceId)
- [x] List endpoints pakai pagination + meta
- [x] Field sensitif dimasking; PII tidak dikembalikan utuh
- [x] Ownership check pada semua resource user (404 anti-enumeration)
- [x] Endpoint uang idempotent (loan create, webhook, disbursement)
- [x] Guard bisnis di server-side (US7 tidak hanya UI)

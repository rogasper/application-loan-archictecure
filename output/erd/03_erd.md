# 03 — Entity Relationship Diagram (ERD)

> **Project:** Aplikasi Pinjaman Online PT. XYZ
> **Tugas 2 (bagian b):** Rancangan model data
> **Referensi asumsi:** `../reports/00_assumptions_questions.md`&#x20;

***

## 1. Gambaran Umum Entitas

| Entitas             | Peran                                      | Modul Pemilik |
| ------------------- | ------------------------------------------ | ------------- |
| `users`             | Akun & profil KYC user                     | Identity      |
| `user_devices`      | Perangkat yang terikat biometric login     | Identity      |
| `user_documents`    | Foto KTP & selfie + hasil verifikasi admin | KYC           |
| `loans`             | Pengajuan pinjaman & keputusan             | Lending       |
| `loan_installments` | Jadwal angsuran bulanan                    | Lending       |
| `payments`          | Transaksi pembayaran angsuran via VA       | Payment       |
| `notifications`     | Log pengiriman email/SMS                   | Notification  |
| `audit_logs`        | Jejak audit aksi admin & sistem            | Cross-cutting |

***

## 2. ER Diagram

```mermaid
erDiagram
    users ||--o{ user_devices : "login biometric"
    users ||--o{ user_documents : "upload KTP/selfie"
    users ||--o{ loans : "mengajukan"
    users ||--o{ notifications : "menerima"
    loans ||--o{ loan_installments : "memiliki jadwal"
    loans ||--o{ payments : "dibayar via"
    loan_installments ||--o{ payments : "melunasi"
    users ||--o{ audit_logs : "aktor"
    user_documents }o--|| audit_logs : "direview"

    users {
        uuid id PK
        varchar email UK
        varchar phone_number_enc
        varchar password_hash
        varchar full_name
        varchar nik_enc
        date birth_date
        text address
        varchar occupation
        numeric monthly_income
        enum kyc_status
        boolean biometric_enabled
        numeric available_limit
    }
    loans {
        uuid id PK
        uuid user_id FK
        varchar loan_number UK
        numeric principal_amount
        int tenor_months
        decimal monthly_interest_rate
        enum status
        int credit_score
        enum decision_type
        text rejected_reason
        numeric outstanding_amount
    }
    loan_installments {
        uuid id PK
        uuid loan_id FK
        int installment_no
        date due_date
        numeric principal_amount
        numeric interest_amount
        numeric total_amount
        enum status
    }
    payments {
        uuid id PK
        uuid loan_id FK
        uuid installment_id FK
        varchar va_number
        numeric amount
        enum status
        varchar external_ref
        varchar idempotency_key UK
    }
```

***

## 3. Detail Tabel

### Table: `users`

| Column                                  | Index | Type Data     | Nullable | Function Field                      | Default             | Notes                                              |
| --------------------------------------- | ----- | ------------- | -------- | ----------------------------------- | ------------------- | -------------------------------------------------- |
| id                                      | true  | uuid          | F        | PK                                  | gen\_random\_uuid() |                                                    |
| email                                   | true  | varchar(255)  | F        | Identitas login unik                |                     | UNIQUE; format divalidasi API                      |
| phone\_number\_enc                      | false | varchar(255)  | F        | No. telepon terenkripsi AES-256-GCM |                     | Ditampilkan masked di API                          |
| password\_hash                          | false | varchar(255)  | F        | Hash Argon2id                       |                     | Null jika belum set? Tidak — wajib saat registrasi |
| full\_name                              | false | varchar(150)  | F        | Nama lengkap sesuai KTP             |                     |                                                    |
| nik\_enc                                | true  | varchar(255)  | F        | NIK terenkripsi                     |                     | UNIQUE; 16 digit                                   |
| birth\_date                             | false | date          | F        | Tanggal lahir                       |                     | Usia ≥ 17 tahu divalidasi API                      |
| address                                 | false | text          | F        | Alamat KTP                          |                     |                                                    |
| occupation                              | false | varchar(100)  | F        | Pekerjaan: input scoring            |                     |                                                    |
| monthly\_income                         | false | numeric(15,2) | F        | Pendapatan/bulan: input scoring     |                     | IDR                                                |
| kyc\_status                             | false | enum          | F        | Status verifikasi identitas         | 'PENDING'           | `PENDING`, `VERIFIED`, `REJECTED`                  |
| kyc\_rejection\_reason                  | false | text          | T        | Alasan penolakan admin              |                     | Diisi saat REJECTED                                |
| biometric\_enabled                      | false | boolean       | F        | Flag opt-in biometric               | false               |                                                    |
| available\_limit                        | false | numeric(15,2) | F        | Limit pinjam tersedia saat ini      |                     | Maks produk Rp 12.000.000                          |
| created\_at / updated\_at / deleted\_at | false | timestamp     | T        | Audit fields                        | now()               | Soft delete                                        |

**Relationships:** `users.id` ← `user_devices.user_id`, `user_documents.user_id`, `loans.user_id`, `notifications.user_id`
**Indexes:** `idx_users_email` (unique), `idx_users_nik` (unique), partial index `(kyc_status) WHERE deleted_at IS NULL`

***

### Table: `user_devices`

| Column              | Index | Type Data    | Nullable | Function Field                        | Default             | Notes                                 |
| ------------------- | ----- | ------------ | -------- | ------------------------------------- | ------------------- | ------------------------------------- |
| id                  | true  | uuid         | F        | PK                                    | gen\_random\_uuid() |                                       |
| user\_id            | true  | uuid         | F        | FK → users.id                         |                     |                                       |
| device\_fingerprint | true  | varchar(255) | F        | ID unik perangkat                     |                     | UNIQUE(user\_id, device\_fingerprint) |
| platform            | false | enum         | F        | OS perangkat                          |                     | `ANDROID`, `IOS`                      |
| public\_key         | false | text         | T        | Key device-bound utk biometric unlock |                     | Null jika biometric tidak aktif       |
| last\_login\_at     | false | timestamp    | T        | Login terakhir perangkat ini          |                     |                                       |

**Relationships:** `user_devices.user_id` → `users.id`

***

### Table: `user_documents`

| Column                   | Index | Type Data            | Nullable | Function Field                    | Default             | Notes                             |
| ------------------------ | ----- | -------------------- | -------- | --------------------------------- | ------------------- | --------------------------------- |
| id                       | true  | uuid                 | F        | PK                                | gen\_random\_uuid() |                                   |
| user\_id                 | true  | uuid                 | F        | FK → users.id                     |                     |                                   |
| document\_type           | false | enum                 | F        | Jenis dokumen                     |                     | `KTP`, `SELFIE`                   |
| storage\_path            | false | varchar(500)         | F        | Path object storage privat        |                     | Bukan URL publik; akses presigned |
| mime\_type / size\_bytes | false | varchar(50) / bigint | F        | Validasi berkas                   |                     | jpg/png/webp ≤ 5 MB               |
| status                   | false | enum                 | F        | Hasil review                      | 'PENDING'           | `PENDING`, `APPROVED`, `REJECTED` |
| rejection\_reason        | false | text                 | T        | Alasan tolak (blur, tidak sesuai) |                     |                                   |
| reviewed\_by             | true  | uuid                 | T        | FK → users.id (admin)             |                     | Ter-audit                         |
| reviewed\_at             | false | timestamp            | T        | Waktu keputusan                   |                     |                                   |

**Relationships:** `user_documents.user_id` → `users.id`; `reviewed_by` → `users.id`
**Indexes:** composite `(user_id, document_type)`; partial `(status='PENDING')` untuk antrean kerja admin

***

### Table: `loans`

| Column                    | Index | Type Data     | Nullable | Function Field              | Default             | Notes                                        |
| ------------------------- | ----- | ------------- | -------- | --------------------------- | ------------------- | -------------------------------------------- |
| id                        | true  | uuid          | F        | PK                          | gen\_random\_uuid() |                                              |
| user\_id                  | true  | uuid          | F        | FK → users.id               |                     |                                              |
| loan\_number              | true  | varchar(20)   | F        | No. kontrak human-readable  |                     | Format `LN-YYYYMMDD-XXXXX`                   |
| principal\_amount         | false | numeric(15,2) | F        | Pokok pinjaman              |                     | ≤ min(available\_limit, 12.000.000) (US4/A3) |
| tenor\_months             | false | smallint      | F        | Tenor                       |                     | `3`, `6`, atau `12`                          |
| monthly\_interest\_rate   | false | numeric(5,4)  | F        | Bunga flat per bulan (A2)   | 0.0200              | Snapshot saat kontrak dibuat                 |
| late\_fee\_daily\_rate    | false | numeric(5,4)  | F        | Denda harian telat (A2)     | 0.0050              | Snapshot                                     |
| status                    | true  | enum          | F        | Status lifecycle            | 'PENDING\_REVIEW'   | Lihat state machine §4                       |
| credit\_score             | false | smallint      | T        | Skor engine (A1)            |                     | 0–100                                        |
| decision\_type            | false | enum          | T        | Asal keputusan              |                     | `AUTO`, `MANUAL` (A1)                        |
| decided\_by               | true  | uuid          | T        | FK → users.id underwriter   |                     | Null jika AUTO                               |
| decided\_at               | false | timestamp     | T        | Waktu keputusan             |                     |                                              |
| rejected\_reason          | false | varchar(255)  | T        | Alasan umum penolakan       |                     | Kode enum, bukan data sensitif               |
| outstanding\_amount       | false | numeric(15,2) | T        | Sisa hutang berjalan (US3)  |                     | Denormalisasi dari installments              |
| disbursement\_ref         | false | varchar(100)  | T        | Ref transfer provider (A10) |                     | Idempotent key pencairan                     |
| disbursed\_at             | false | timestamp     | T        | Waktu dana cair             |                     |                                              |
| created\_at / updated\_at | false | timestamp     | T        | Audit                       | now()               |                                              |

**Relationships:** `loans.user_id` → `users.id`; `loans.decided_by` → `users.id`; `loans.id` ← `loan_installments.loan_id`, `payments.loan_id`
**Indexes:** `idx_loans_user_status (user_id, status)` untuk guard US7; partial `(status IN ('PENDING_REVIEW'))` antrean underwriter
**Note Table:** Constraint bisnis US7 dijaga kombinasi unique partial index `(user_id) WHERE status IN ('PENDING_REVIEW','APPROVED','DISBURSED','ACTIVE','OVERDUE')` + validasi service layer (defense in depth).

***

### Table: `loan_installments`

| Column            | Index | Type Data     | Nullable | Function Field                 | Default             | Notes                                        |
| ----------------- | ----- | ------------- | -------- | ------------------------------ | ------------------- | -------------------------------------------- |
| id                | true  | uuid          | F        | PK                             | gen\_random\_uuid() |                                              |
| loan\_id          | true  | uuid          | F        | FK → loans.id                  |                     | UNIQUE(loan\_id, installment\_no)            |
| installment\_no   | false | smallint      | F        | Angsuran ke-n                  |                     | 1..tenor\_months                             |
| due\_date         | true  | date          | F        | Jatuh tempo                    |                     | Tanggal sama dengan disbursed\_at tiap bulan |
| principal\_amount | false | numeric(15,2) | F        | Pokok per bulan \= pokok/tenor |                     |                                              |
| interest\_amount  | false | numeric(15,2) | F        | Bunga flat \= pokok × rate     |                     |                                              |
| fee\_amount       | false | numeric(15,2) | F        | Denda akumulasi (cron harian)  | 0                   |                                              |
| total\_amount     | false | numeric(15,2) | F        | Yang harus dibayar             |                     | principal+interest+fee                       |
| paid\_amount      | false | numeric(15,2) | F        | Sudah dibayar                  | 0                   |                                              |
| status            | false | enum          | F        | Status angsuran                | 'UNPAID'            | `UNPAID`, `PARTIAL`, `PAID`, `OVERDUE`       |
| paid\_at          | false | timestamp     | T        | Lunas penuh pada               |                     |                                              |

**Relationships:** `loan_installments.loan_id` → `loans.id`
**Indexes:** `idx_installments_loan_due (loan_id, due_date)`; partial `(due_date < CURRENT_DATE, status <> 'PAID')` pekerjaan cron denda/reminder

***

### Table: `payments`

| Column           | Index | Type Data     | Nullable | Function Field               | Default             | Notes                                        |
| ---------------- | ----- | ------------- | -------- | ---------------------------- | ------------------- | -------------------------------------------- |
| id               | true  | uuid          | F        | PK                           | gen\_random\_uuid() |                                              |
| loan\_id         | true  | uuid          | F        | FK → loans.id                |                     |                                              |
| installment\_id  | true  | uuid          | T        | FK → loan\_installments.id   |                     | Null hanya utk pelunasan dipercepat campuran |
| va\_number       | true  | varchar(30)   | F        | Virtual Account tujuan (A10) |                     | Dibuat per angsuran oleh provider            |
| amount           | false | numeric(15,2) | F        | Nominal diterima             |                     |                                              |
| payment\_method  | false | varchar(30)   | F        | Kanal bayar                  |                     | `VA_BCA`, `VA_BNI`, …                        |
| status           | false | enum          | F        | Status transaksi             | 'PENDING'           | `PENDING`, `SUCCESS`, `FAILED`, `REFUNDED`   |
| external\_ref    | true  | varchar(100)  | T        | Ref unik dari bank/provider  |                     | UNIQUE bersama provider                      |
| idempotency\_key | true  | varchar(64)   | F        | Kunci anti-duplikat webhook  |                     | UNIQUE                                       |
| paid\_at         | false | timestamp     | T        | Waktu sukses                 |                     |                                              |

**Relationships:** `payments.loan_id` → `loans.id`; `payments.installment_id` → `loan_installments.id`
**Note Table:** Webhook masuk boleh duplikat (retry bank) → diproteksi `idempotency_key` + `external_ref`.

***

### Table: `notifications`

| Column         | Index | Type Data    | Nullable | Function Field                    | Default             | Notes                                                |
| -------------- | ----- | ------------ | -------- | --------------------------------- | ------------------- | ---------------------------------------------------- |
| id             | true  | uuid         | F        | PK                                | gen\_random\_uuid() |                                                      |
| user\_id       | true  | uuid         | F        | FK → users.id                     |                     |                                                      |
| channel        | false | enum         | F        | Jalur kirim (US6)                 |                     | `EMAIL`, `SMS`                                       |
| recipient      | false | varchar(255) | F        | Email/no. telepon tujuan snapshot |                     | Snapshot saat event, bukan join live                 |
| template\_code | false | varchar(50)  | F        | Template pesan                    |                     | `LOAN_APPROVED`, `LOAN_REJECTED`, `PAYMENT_REMINDER` |
| payload        | false | jsonb        | T        | Variabel template                 |                     |                                                      |
| status         | false | enum         | F        | Status pengiriman                 | 'QUEUED'            | `QUEUED`, `SENT`, `FAILED`                           |
| retry\_count   | false | smallint     | F        | Percobaan ulang                   | 0                   | Max 3 lalu DLQ                                       |
| sent\_at       | false | timestamp    | T        | Waktu terkirim                    |                     |                                                      |

**Relationships:** `notifications.user_id` → `users.id`

***

### Table: `audit_logs`

| Column                       | Index | Type Data          | Nullable | Function Field       | Default | Notes                                             |
| ---------------------------- | ----- | ------------------ | -------- | -------------------- | ------- | ------------------------------------------------- |
| id                           | true  | bigserial          | F        | PK                   |         | Append-only, tanpa update/delete                  |
| actor\_id                    | true  | uuid               | T        | FK → users.id pelaku |         | Null \= system/cron                               |
| actor\_role                  | false | enum               | F        | Peran pelaku         |         | `USER`, `ADMIN_KYC`, `UNDERWRITER`, `SYSTEM`      |
| action                       | false | varchar(50)        | F        | Aksi                 |         | `KYC_REVIEWED`, `LOAN_DECIDED`, `LOGIN_FAILED`, … |
| entity\_type / entity\_id    | true  | varchar(50) / uuid | F        | Objek terdampak      |         |                                                   |
| before\_state / after\_state | false | jsonb              | T        | Snapshot nilai       |         |                                                   |
| ip\_address                  | false | inet               | T        | Asal request         |         |                                                   |
| created\_at                  | true  | timestamp          | F        | Waktu                | now()   | Indexed                                           |

***

## 4. State Machine — Lifecycle Pinjaman (`loans.status`)

```mermaid
stateDiagram-v2
    [*] --> PENDING_REVIEW: POST /loans
    PENDING_REVIEW --> APPROVED: skor ≥ threshold (AUTO)<br/>atau underwriter setujui (MANUAL)
    PENDING_REVIEW --> REJECTED: skor < threshold ditolak otomatis<br/>atau underwriter menolak
    APPROVED --> DISBURSED: dana transfer berhasil
    APPROVED --> FAILED_DISBURSEMENT: transfer gagal → retry worker
    FAILED_DISBURSEMENT --> DISBURSED: retry berhasil
    DISBURSED --> ACTIVE: angsuran pertama berjalan
    ACTIVE --> OVERDUE: melewati jatuh tempo (cron)
    OVERDUE --> ACTIVE: tunggakan dilunasi
    ACTIVE --> CLOSED: semua angsuran PAID
    OVERDUE --> MACET: telat > X hari (kebijakan)
    REJECTED --> [*]: user boleh ajukan ulang (A5)
    CLOSED --> [*]
    MACET --> [*]
```

Aturan kunci:

* **Satu loan aktif per user:** status `PENDING_REVIEW`, `APPROVED`, `DISBURSED`, `ACTIVE`, `OVERDUE`, `MACET` (\= kredit macet / DEFAULT, telat > X hari) dihitung "mengunci" pengajuan baru.
* `outstanding_amount` \= Σ(`total_amount` − `paid_amount`) atas installment `<> PAID`.
* Semua transisi dicatat di `audit_logs`.

***

## 5. DBML (paste ke dbdiagram.io)

```dbml
Table users {
  id uuid [pk, default: `gen_random_uuid()`]
  email varchar(255) [not null, unique]
  phone_number_enc varchar(255) [not null]
  password_hash varchar(255) [not null]
  full_name varchar(150) [not null]
  nik_enc varchar(255) [not null, unique]
  birth_date date [not null]
  address text [not null]
  occupation varchar(100) [not null]
  monthly_income numeric(15,2) [not null]
  kyc_status varchar [not null, default: 'PENDING', note: 'PENDING|VERIFIED|REJECTED']
  kyc_rejection_reason text [null]
  biometric_enabled boolean [not null, default: false]
  available_limit numeric(15,2) [not null, note: 'max 12000000']
  created_at timestamp [not null, default: `now()`]
  updated_at timestamp [not null, default: `now()`]
  deleted_at timestamp [null]
}

Table user_devices {
  id uuid [pk]
  user_id uuid [not null]
  device_fingerprint varchar(255) [not null]
  platform varchar [not null, note: 'ANDROID|IOS']
  public_key text [null]
  last_login_at timestamp [null]
}

Table user_documents {
  id uuid [pk]
  user_id uuid [not null]
  document_type varchar [not null, note: 'KTP|SELFIE']
  storage_path varchar(500) [not null]
  mime_type varchar(50) [not null]
  size_bytes bigint [not null]
  status varchar [not null, default: 'PENDING', note: 'PENDING|APPROVED|REJECTED']
  rejection_reason text [null]
  reviewed_by uuid [null]
  reviewed_at timestamp [null]
  created_at timestamp [not null, default: `now()`]
}

Table loans {
  id uuid [pk]
  user_id uuid [not null]
  loan_number varchar(20) [not null, unique]
  principal_amount numeric(15,2) [not null, note: '<= min(limit, 12000000)']
  tenor_months smallint [not null, note: '3|6|12']
  monthly_interest_rate numeric(5,4) [not null, default: 0.02]
  late_fee_daily_rate numeric(5,4) [not null, default: 0.005]
  status varchar [not null, default: 'PENDING_REVIEW', note: 'see state machine']
  credit_score smallint [null]
  decision_type varchar [null, note: 'AUTO|MANUAL']
  decided_by uuid [null]
  decided_at timestamp [null]
  rejected_reason varchar(255) [null]
  outstanding_amount numeric(15,2) [null]
  disbursement_ref varchar(100) [null]
  disbursed_at timestamp [null]
  created_at timestamp [not null, default: `now()`]
  updated_at timestamp [not null, default: `now()`]
}

Table loan_installments {
  id uuid [pk]
  loan_id uuid [not null]
  installment_no smallint [not null]
  due_date date [not null]
  principal_amount numeric(15,2) [not null]
  interest_amount numeric(15,2) [not null]
  fee_amount numeric(15,2) [not null, default: 0]
  total_amount numeric(15,2) [not null]
  paid_amount numeric(15,2) [not null, default: 0]
  status varchar [not null, default: 'UNPAID', note: 'UNPAID|PARTIAL|PAID|OVERDUE']
  paid_at timestamp [null]
}

Table payments {
  id uuid [pk]
  loan_id uuid [not null]
  installment_id uuid [null]
  va_number varchar(30) [not null]
  amount numeric(15,2) [not null]
  payment_method varchar(30) [not null]
  status varchar [not null, default: 'PENDING', note: 'PENDING|SUCCESS|FAILED|REFUNDED']
  external_ref varchar(100) [null]
  idempotency_key varchar(64) [not null, unique]
  paid_at timestamp [null]
  created_at timestamp [not null, default: `now()`]
}

Table notifications {
  id uuid [pk]
  user_id uuid [not null]
  channel varchar [not null, note: 'EMAIL|SMS']
  recipient varchar(255) [not null]
  template_code varchar(50) [not null, note: 'LOAN_APPROVED|LOAN_REJECTED|PAYMENT_REMINDER']
  payload jsonb [null]
  status varchar [not null, default: 'QUEUED', note: 'QUEUED|SENT|FAILED']
  retry_count smallint [not null, default: 0]
  sent_at timestamp [null]
  created_at timestamp [not null, default: `now()`]
}

Table audit_logs {
  id bigserial [pk]
  actor_id uuid [null]
  actor_role varchar [not null, note: 'USER|ADMIN_KYC|UNDERWRITER|SYSTEM']
  action varchar(50) [not null]
  entity_type varchar(50) [not null]
  entity_id uuid [not null]
  before_state jsonb [null]
  after_state jsonb [null]
  ip_address inet [null]
  created_at timestamp [not null, default: `now()`]
}

Ref: user_devices.user_id > users.id
Ref: user_documents.user_id > users.id
Ref: user_documents.reviewed_by > users.id
Ref: loans.user_id > users.id
Ref: loans.decided_by > users.id
Ref: loan_installments.loan_id > loans.id
Ref: payments.loan_id > loans.id
Ref: payments.installment_id > loan_installments.id
Ref: notifications.user_id > users.id
Ref: audit_logs.actor_id > users.id
```

***

## 6. Checklist Kualitas ERD

* [x] Setiap FK ada di kedua sisi (tabel child & parent)
* [x] Audit fields (`created_at`, `updated_at`) + soft delete di `users`
* [x] Enum/status didokumentasikan di Note
* [x] PII (NIK, telepon) terenkripsi at-rest, masking di API layer
* [x] Guard bisnis dijaga index partial + validasi service
* [x] Idempotency pembayaran (`idempotency_key`, `external_ref`)
* [x] Naming konsisten dengan resource API (`users`, `loans`, `payments` → `/api/v1/users`, `/api/v1/loans`, dst.)
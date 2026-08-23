# Consistency Check — Lintas Artifact

> **Scope:** `01_architecture.md` ↔ `02_screen_flow.md` ↔ `03_erd.md` ↔ `04_spec_api.md` ↔ `05_screen_behavior.md`
> **Sumber kebenaran:** `reports/00_assumptions_questions.md` + ERD & API conventions skill

---

## 1. Cakupan FSD → Artifact

| User Story | Layar | Endpoint | Tabel |
|---|---|---|---|
| US1 Registrasi + KTP/selfie | SCR-03→05, SCR-06 | `POST /registrations`, `POST /uploads/presign`, `GET /kyc/status`, `POST /admin/kyc/.../review` | `users`, `user_documents`, `audit_logs` |
| US2 Login password/biometric | SCR-07, SCR-08 | `POST /auth/login`, `POST /auth/biometric-challenge`, `POST /auth/refresh` | `users`, `user_devices` |
| US3 Sisa hutang & tagihan bulanan | SCR-09, SCR-15→17 | `GET /me` (ringkasan), `GET /loans/{id}`, `GET /loans`, `GET /installments/{id}/payment-instructions`, `POST /webhooks/payments` | `loans`, `loan_installments`, `payments` |
| US4 Pinjam maks Rp 12 jt, tenor ≤12 bln | SCR-10, SCR-11 | `POST /loans` (guard limit/tenor) | `loans` (+ snapshot rate/denda), `loan_installments` schedule |
| US5 Proses diterima/ditolak | SCR-12→14, Admin review | `POST /admin/loans/{id}/decision`, polling `GET /loans/{id}` | `loans.status` state machine, `audit_logs` |
| US6 Notifikasi email + telepon jika diterima | SCR-13 banner | Event async `loan.approved` → worker | `notifications` (QUEUED→SENT, retry 3) |
| US7 Blokir pinjam saat ada pinjaman aktif | SCR-09 guard, SCR-10/11 CTA disabled | Guard server `POST /loans` → 422 `BUSINESS_ACTIVE_LOAN_EXISTS` | partial index `loans(user_id) WHERE status IN aktif` + validasi service |

> Semua 7 user story ter-cover end-to-end.

---

## 2. ERD vs API Spec

| Severity | Issue | ERD | API Spec | Saran Perbaikan |
|---|---|---|---|---|
| ✅ OK | Semua field persistent di payload punya kolom | `users` (NIK enc, pendapatan), `loans` (snapshot rate) | `POST /registrations`, `POST /loans` | — sudah selaras |
| ✅ OK | Enum/status sama | `loans.status` 9 state, `installments.status` 4, `kyc_status` 3 | error `BUSINESS_INVALID_STATUS_TRANSITION`, response `status` | — selaras; document `note` di ERD |
| ✅ OK | Tipe data konsisten | `uuid` PK, `numeric(15,2)` uang, `timestamp` | JSON `string` UUID, `number` uang, `string` ISO-8601 | — sesuai conventions (JSON camelCase ↔ DB snake_case) |
| INFO | PII handling: ERD simpan `*_enc`, API kembalikan masked | `phone_number_enc`, `nik_enc` | `GET /me` mask `+62 812***7890` | Pastikan layer API decode+mask sebelum return — sudah disebut di `01_architecture` & `04_spec_api` |
| INFO | Soft delete hanya di `users` | `users.deleted_at` | List endpoints filter `deleted_at IS NULL` default | Konsisten; tidak perlu soft delete di transaksi pinjaman (regulasi: data finansial immutable) |
| INFO | `payments.idempotency_key` UNIQUE | `payments` | `POST /webhooks/payments` idemp by `externalRef` | Sejalan; nama param `externalRef` = `idempotency_key` — simpan mapping eksplisit di handler |

**Tidak ada ERROR/WARN pada lapisan ini.**

---

## 3. API Spec vs Screen Flow & Screen Behavior

| Severity | Issue | Spec | Flow / Behavior | Saran |
|---|---|---|---|---|
| ✅ OK | Guard US7 di dua lapisan | `POST /loans` 422 aktif | `02_screen_flow §3.4` guard + `05 SCR-09/10` CTA disabled | — sejalan; guard UI untuk UX, guard server untuk kebenaran |
| ✅ OK | Biometric fallback | `POST /auth/biometric-challenge` 401 → fallback password | `SCR-08` fallback halus ke password | — selaras |
| ✅ OK | Upload dua tahap (presign → S3 → submit path) | `POST /uploads/presign` + `POST /registrations {storagePath}` | `SCR-05` progress per file → Kirim Pengajuan | — tidak ada celah file lewat API server |
| ✅ OK | Status pinjaman polling | `GET /loans/{id}` | `SCR-12` polling 45 dtk → auto ke 13/14 | — sejalan |
| ✅ OK | Pelunasan dipercepat | `GET /loans/{id}/payoff-quote` disebut di spec §11 Notes | `SCR-15/16` banner Lunasi sekarang (A6) | — konsisten |
| WARN | `GET /me.activeLoan.nextInstallment` memakai satu record terdekat | — | `SCR-09` kartu tagihan bulan ini | Pastikan query mengambil installment UNPAID dengan `due_date` terdekat, bukan installment_no terkecil — sudah implisit tapi perlu ditegaskan di implementasi (ORDER BY due_date ASC LIMIT 1) |

---

## 4. Arsitektur vs Artifact Lain

| Severity | Issue | Arsitektur | Artifact Terkait | Saran |
|---|---|---|---|---|
| ✅ OK | Notifikasi async via queue (A9) | `01 §3`: queue + worker + retry 3 | Spec event `loan.approved` tanpa endpoint, `05 SCR-13` banner "notifikasi terkirim" | — selaras |
| ✅ OK | Modular monolith D1 | `01 §2` | ERD domain terpisah per modul (identity/KYC/lending/payment) | — selaras |
| ✅ OK | PII enc + bucket privat | `01 §6` | ERD `*_enc` + behavior masking | — selaras |
| INFO | KYC manual vs OCR future | `01 §8 roadmap` (OCR future) + A7 | `02 §3.1` manual review admin | Ditandai eksplisit sebagai future enhancement — reviewer tidak akan bingung |

---

## 5. Ringkasan

- **ERROR:** 0 — tidak ada inkonsistensi yang berpotensi data salah/security hole/kontrak rusak.
- **WARN:** 1 — query `nextInstallment` perlu ORDER BY `due_date` (bukan implisit `installment_no`).
- **INFO:** 4 — semuanya bersifat dokumentasi/penegasan, bukan cacat desain.

**Next actions sebelum development:**
- [ ] Konfirmasi setiap baris di `00_assumptions_questions.md` (Q1–Q13, A1–A14) dengan BA / Product — terutama A2 (bunga/denda) dan A10 (VA provider).
- [ ] Pilih provider email/SMS & bank VA konkret (mengisi placeholder di `01_architecture`).
- [ ] Implementasi `GET /me` dengan subquery `nextInstallment` yang tepat.
- [ ] Penetapan Figma bila ada — sinkronisasi label field SCR-03/04 dengan data diri di ERD (`occupation`, `monthly_income`).

# 02 — Screen Flow Design

> **Project:** Aplikasi Pinjaman Online PT. XYZ
> **Tugas 2 (bagian a)** — Screen Flow atas rancangan aplikasi
> **Referensi asumsi:** `../reports/00_assumptions_questions.md` (A3–A7, A12, A14)

***

## 1. Daftar Layar (Screen Inventory)

| ID     | Nama Layar                                 | Tipe            | Tujuan Bisnis                                               | User Story |
| ------ | ------------------------------------------ | --------------- | ----------------------------------------------------------- | ---------- |
| SCR-01 | Splash / App Start                         | Sistem          | Cek sesi token & status KYC, routing awal                   | —          |
| SCR-02 | Onboarding (3 slide)                       | Marketing       | Perkenalan produk                                           | —          |
| SCR-03 | Registrasi — Data Diri                     | Form wizard 1/3 | Input identitas user (A8)                                   | US1        |
| SCR-04 | Registrasi — Akun & Kontak                 | Form wizard 2/3 | Email, telepon, password                                    | US1        |
| SCR-05 | Registrasi — Upload Dokumen                | Form wizard 3/3 | Foto KTP + selfie (A7)                                      | US1        |
| SCR-06 | Verifikasi Menunggu                        | Status          | Info KYC sedang diverifikasi admin                          | US1        |
| SCR-07 | Login — Password                           | Form            | Autentikasi kredensial                                      | US2        |
| SCR-08 | Login — Biometric Prompt                   | Overlay sistem  | Sidik jari/FaceID jika tersedia                             | US2        |
| SCR-09 | Dashboard                                  | Beranda         | Ringkasan: limit, sisa hutang, tagihan berjalan, CTA pinjam | US3        |
| SCR-10 | Ajukan Pinjaman — Simulasi                 | Form + slider   | Pilih jumlah & tenor → preview cicilan                      | US4        |
| SCR-11 | Ajukan Pinjaman — Konfirmasi & Persetujuan | Review          | Ringkasan penawaran + tanda tangan persetujuan digital      | US4        |
| SCR-12 | Status Pengajuan                           | Status          | Menunggu keputusan (pending/review)                         | US5        |
| SCR-13 | Hasil Diterima                             | Result          | Sukses + info pencairan & notifikasi terkirim               | US5, US6   |
| SCR-14 | Hasil Ditolak                              | Result          | Penolakan + alasan umum + CTA ajukan ulang (A5)             | US5        |
| SCR-15 | Detail Pinjaman Aktif                      | Detail          | Sisa hutang, jadwal angsuran, riwayat pembayaran            | US3        |
| SCR-16 | Bayar Tagihan                              | Aksi            | Tampilkan VA & nominal angsuran, instruksi bayar            | US3        |
| SCR-17 | Riwayat Transaksi                          | List            | Semua loan (lunas/aktif/ditolak)                            | US3        |
| SCR-18 | Profil & Pengaturan                        | Menu            | Data diri, ubah password, kelola biometric, logout          | US1–US2    |

***

## 2. Navigation Map (Peta Navigasi Global)

```mermaid
flowchart TD
    SCR01["SCR-01 Splash"] -->|"token valid + KYC verified"| SCR09["SCR-09 Dashboard"]
    SCR01 -->|"belum login"| SCR02["SCR-02 Onboarding"]
    SCR01 -->|"sudah registrasi"| SCR07["SCR-07 Login Password"]

    SCR02 -->|"Mulai / Lewati"| SCR03["SCR-03 Regis Data Diri"]
    SCR02 -->|"Sudah punya akun"| SCR07

    SCR03 -->|"Lanjut"| SCR04["SCR-04 Regis Akun"]
    SCR04 -->|"Lanjut"| SCR05["SCR-05 Regis Upload Dokumen"]
    SCR05 -->|"Submit"| SCR06["SCR-06 Verifikasi Menunggu"]
    SCR06 -->|"admin approve (polling/push)"| SCR07

    SCR07 -->|"sukses"| SCR09
    SCR07 -->|"device support biometric<br/>+ fitur aktif"| SCR08["SCR-08 Biometric Prompt"]
    SCR08 -->|"sukses"| SCR09

    subgraph Main["Area Login (bottom nav)"]
        SCR09
        SCR17["SCR-17 Riwayat"]
        SCR18["SCR-18 Profil"]
    end

    SCR09 -->|"CTA Pinjam<br/>(eligible)"| SCR10["SCR-10 Simulasi Pinjam"]
    SCR09 -->|"ada loan aktif"| SCR15["SCR-15 Detail Pinjaman"]
    SCR09 -->|"KYC belum verified"| SCR06

    SCR10 -->|"Lanjut"| SCR11["SCR-11 Konfirmasi"]
    SCR11 -->|"Setuju & Kirim"| SCR12["SCR-12 Status Pengajuan"]
    SCR12 -->|"approved"| SCR13["SCR-13 Diterima"]
    SCR12 -->|"rejected"| SCR14["SCR-14 Ditolak"]
    SCR14 -->|"Ajukan Ulang"| SCR10

    SCR13 -->|"Lihat Detail"| SCR15
    SCR15 -->|"Bayar Angsuran"| SCR16["SCR-16 Bayar Tagihan"]
    SCR16 -->|"kembali setelah bayar"| SCR15
    SCR09 -.-> SCR18
```

***

## 3. Flow Detail per Journey

### 3.1 Journey Onboarding & Registrasi (US1)

```mermaid
flowchart TD
    S([Buka app]) --> A{Splash:<br/>cek refresh token?}
    A -->|valid| H[Dashboard]
    A -->|tidak ada| B[Onboarding 3 slide]
    B -->|Daftar Sekarang| C[Form Data Diri<br/>nama, NIK, ttl, alamat,<br/>pekerjaan, pendapatan]
    B -->|Sudah Punya Akun| L[Login]
    C -->|validasi lolos| D[Form Email + Telepon + Password<br/>+ konfirmasi password]
    D -->|OTP email/SMS opsional*| E[Upload Foto KTP<br/>auto-capture + crop]
    E --> F[Upload Selfie<br/>guide oval face]
    F --> G{Semua file valid?<br/>jpg/png ≤ 5 MB}
    G -->|tidak| E
    G -->|ya| SUB[POST /registrations<br/>multipart via presigned URL]
    SUB --> OK[KYC Status = PENDING]
    OK --> V[Layar Verifikasi Menunggu]
    V -->|user tutup app| W[Push/SMS saat approved]
    V -->|polling tiap 30 dtk| X{status?}
    X -->|verified| L
    X -->|rejected + alasan| Y[Tampil alasan → edit dokumen]
    Y --> E
```

> \* OTP di tahap registrasi ditandai `DECISION_NEEDED` — MVP tanpa OTP, hanya verifikasi format.

### 3.2 Journey Login (US2)

```mermaid
flowchart TD
    S([Layar Login]) --> P[Input email/telepon + password]
    P --> V{Validasi server}
    V -->|401 salah| R[Tampil error + counter gagal]
    R -->|≥5x gagal| LOCK[Akun lockout 15 menit]
    V -->|sukses| B{Perangkat support<br/>biometric & sudah enable?}
    B -->|ya & pertama kali| ASK[Tawarkan aktifkan biometric]
    B -->|ya| BIO[Prompt biometric]
    B -->|tidak| DASH[Dashboard]
    ASK -->|ya| BIO
    ASK -->|tidak| DASH
    BIO -->|sukses| DASH
    BIO -->|gagal ×3| PW[Fallback ke password manual]
    PW --> DASH
    S --> FP[Lupa password?] --> RESET[Reset via email link] --> S
```

### 3.3 Journey Dashboard & Monitoring Hutang (US3)

```mermaid
flowchart TD
    DASH[Dashboard] --> Q1{Ada loan aktif?}
    Q1 -->|tidak, eligible| CTA[Kartu Limit Tersedia +<br/>CTA Ajukan Pinjaman]
    Q1 -->|tidak, KYC pending| PEND[Kartu status verifikasi]
    Q1 -->|ya| SUM[Kartu Sisa Hutang +<br/>Angsuran bulan ini + jatuh tempo]

    SUM --> DET[Detail Pinjaman Aktif:<br/>jadwal angsuran, riwayat bayar]
    DET --> PAY[Bayar Tagihan:<br/>nominal + nomor VA + copy]
    PAY --> CONF{Webhook bank masuk?}
    CONF -->|sudah dibayar| DONE[Status angsuran = PAID<br/>update sisa hutang]
    CONF -->|belum| WAIT[Menunggu pembayaran<br/>badge UNPAID di jadwal]
    CTA --> SIM[Simulasi Pinjaman]
```

### 3.4 Journey Pengajuan Pinjaman (US4, US7)

```mermaid
flowchart TD
    START([User pilih Ajukan Pinjaman]) --> GUARD{Guard check:<br/>1. KYC verified?<br/>2. Tidak ada loan aktif/pending? US7}
    GUARD -->|gagal #1| BLOCK1[Redirect Verifikasi Menunggu]
    GUARD -->|gagal #2| BLOCK2[Toast: Masih ada pinjaman<br/>yang belum lunas]
    GUARD -->|lolos| SIM[Slider Jumlah ≤ limit tersedia<br/>≤ Rp 12 jt<br/>Tenor: 3 / 6 / 12 bln]

    SIM --> CALC[Preview realtime:<br/>pokok/bln + bunga flat 2% + total]
    CALC --> NEXT[Lanjut ke Konfirmasi]
    NEXT --> REV[Rincian penawaran:<br/>schedule lengkap, bunga, denda telat]
    REV --> SIGN{Centang persetujuan<br/>pernyataan data benar?}
    SIGN -->|tidak| REV
    SIGN -->|ya| SEND[POST /loans]
    SEND --> PROC[Layar Status: Diproses]
    PROC --> SCORE{Scoring engine}
    SCORE -->|skor ≥ threshold| AUTO[Auto-approve]
    SCORE -->|skor rendah| MANUAL[Antrean review underwriter<br/>SLA maks 1×24 jam]
    MANUAL --> DEC{Keputusan}
    AUTO --> RES{Hasil}
    DEC --> RES
    RES -->|APPROVED| APP[Diterima: info pencairan<br/>notif email + SMS terkirim US6]
    RES -->|REJECTED| REJ[Ditolak: alasan umum<br/>CTA ajukan ulang A5]
    REJ --> SIM
```

### 3.5 Journey Notifikasi Diterima (US6)

```mermaid
sequenceDiagram
    autonumber
    participant BE as Backend
    participant Q as Queue
    participant EM as Email Provider
    participant SM as SMS Gateway
    participant MA as Mobile App

    BE->>Q: event loan.approved
    par Email
        Q->>EM: template "Pinjaman disetujui" → email terdaftar
    and SMS
        Q->>SM: SMS ringkas + deep-link → no. telepon terdaftar
    end
    EM-->>MA: (opsional) push notification in-app
    SM-->>MA: SMS diterima user
    MA->>MA: user buka app → deep-link ke SCR-13 / SCR-15
```

***

## 4. Aturan Routing Awal (Splash Decision)

```mermaid
flowchart LR
    SPLASH[Splash] --> T{Refresh token<br/>tersedia & valid?}
    T -->|tidak| OB{Pernah buka app?}
    OB -->|pertama| ONBOARD[Onboarding]
    OB -->|sudah| LOGIN[Login]
    T -->|ya| K{KYC status?}
    K -->|pending/rejected| VERIFY[Verifikasi Menunggu]
    K -->|verified| DASH[Dashboard]
```

***

## 5. State yang Mempengaruhi Flow

| State User                    | Layar yang Terdampak | Efek                                           |
| ----------------------------- | -------------------- | ---------------------------------------------- |
| KYC `PENDING`                 | Dashboard, pengajuan | CTA pinjam disabled; redirect SCR-06           |
| KYC `REJECTED`                | SCR-06               | Tampilkan alasan; tombol upload ulang          |
| Ada loan `ACTIVE`/`DISBURSED` | SCR-09, SCR-10       | CTA pinjam diganti kartu sisa hutang (US7)     |
| Ada loan `PENDING_REVIEW`     | SCR-09, SCR-10       | Redirect ke SCR-12 status pengajuan (US7)      |
| Biometric enabled             | SCR-07               | Tampilkan tombol ikon biometric (SCR-08)       |
| Loan baru `APPROVED` hari itu | SCR-09               | Banner konfirmasi pencairan + notifikasi badge |

Mapping lengkap state ↔ perilaku layar ada di `05_screen_behavior.md`.
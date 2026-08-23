# Discovery Report — Aplikasi Pinjaman Online PT. XYZ

> **Sumber:** `input/fsd/sources/1_technical_assessment_solution_analyst.md`
> **Mode:** Discovery → Freeze ringan → Generate artifact
> **Prinsip:** Tidak ada tebakan diam-diam. Semua keputusan atas informasi yang belum jelas didokumentasikan sebagai `ASSUMPTION` atau `QUESTION_FOR_BA`.

***

## Ringkasan Requirement

| #   | User Story                                               | Status Klarifikasi                                  |
| --- | -------------------------------------------------------- | --------------------------------------------------- |
| US1 | Registrasi: data diri, email, telepon, upload foto + KTP | ⚠️ Perlu asumsi (detail data diri & verifikasi KYC) |
| US2 | Login password / biometric                               | ✅ Jelas, detail teknis diasumsikan                  |
| US3 | Lihat sisa hutang & tagihan bulanan                      | ⚠️ Perlu asumsi (komponen tagihan)                  |
| US4 | Pinjam maks Rp 12 jt, tenor maks 1 tahun                 | ⚠️ Perlu asumsi (opsi tenor, limit per user)        |
| US5 | Proses pinjaman → diterima/ditolak                       | ⚠️ Perlu asumsi (siapa yang memutuskan)             |
| US6 | Notifikasi email + telepon jika diterima                 | ⚠️ Perlu asumsi (channel telepon \= SMS/WA)         |
| US7 | Blokir pinjam baru jika ada pinjaman aktif               | ✅ Jelas                                             |

***

## QUESTION\_FOR\_BA

| #   | Kategori   | Pertanyaan                                                                                       | Dampak Jika Tidak Terjawab             |
| --- | ---------- | ------------------------------------------------------------------------------------------------ | -------------------------------------- |
| Q1  | Bisnis     | Apakah keputusan pinjaman murni otomatis (credit scoring), manual oleh underwriter, atau hybrid? | Desain alur approval & ERD status loan |
| Q2  | Bisnis     | Berapa suku bunga dan metodenya (flat/menurun)? Ada denda keterlambatan?                         | Perhitungan tagihan bulanan (US3)      |
| Q3  | Bisnis     | Apakah limit Rp 12 jt berlaku seragam untuk semua user, atau bertahap sesuai profil/skor?        | Logika validasi pengajuan              |
| Q4  | Bisnis     | Tenor apa saja yang tersedia selain "maksimal 1 tahun"?                                          | Opsi dropdown form pengajuan           |
| Q5  | Bisnis     | Jika ditolak, boleh ajukan ulang? Ada masa tunggu?                                               | Screen behavior hasil penolakan        |
| Q6  | Bisnis     | Apakah pelunasan lebih awal diizinkan? Ada penalti/potongan bunga?                               | Endpoint repayment & flow pelunasan    |
| Q7  | Verifikasi | Apakah foto KTP diverifikasi otomatis (OCR/facematch/Dukcapil) atau review manual admin?         | Integrasi pihak ketiga & SLA proses    |
| Q8  | Data       | Field "data diri" apa saja yang wajib? (pekerjaan, gaji, alamat — penting untuk scoring)         | Form registrasi & tabel user           |
| Q9  | Notifikasi | Channel "nomor telepon" \= SMS atau WhatsApp? Provider mana?                                     | Integrasi gateway notifikasi           |
| Q10 | Pembayaran | Bagaimana pencairan dana (disbursement) dan metode pembayaran cicilan (VA bank/e-wallet)?        | Integrasi pihak ketiga kritis          |
| Q11 | Admin      | Apakah dibutuhkan backoffice admin untuk review pinjaman/KYC?                                    | Scope arsitektur & API internal        |
| Q12 | Regulasi   | Apakah harus patuh regulasi OJK (POJK 40/2024 tentang fintech lending)?                          | NFR, keamanan data, batasan bunga      |
| Q13 | UX         | Apakah ada referensi desain Figma untuk layar?                                                   | Kesesuaian screen flow vs desain final |

***

## ASSUMPTION

Semua asumsi di bawah ini dipakai sebagai dasar desain dan **wajib dikonfirmasi** sebelum development.

| #   | Asumsi                                                                                                                                                                                                                 | Alasan                                                                                                                                                            |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A1  | Keputusan pinjaman menggunakan model **hybrid**: scoring engine otomatis memberi rekomendasi (skor ≥ threshold → auto-approve; skor rendah → review manual underwriter)                                                | Best practice fintech lending; menyeimbangkan kecepatan dan kontrol risiko; menyediakan jalur manual tanpa menggantungkan semua keputusan pada manusia            |
| A2  | Bunga **flat 2% per bulan** (≈24%/tahun, masih dalam plafon bunga harian OJK), tanpa biaya provisi di fase ini; **denda telat bayar 0,5% per hari dari angsuran terutang**, dibatasi maksimal 100% dari pokok terutang | Mengikuti batas umum regulasi OJK untuk IFG (Illegally-Operating Fintech Lending → IFG: maks 0,3%/hari); angka mudah diganti karena tersimpan sebagai konfigurasi |
| A3  | Limit Rp 12 jt adalah **plafon produk**; first-time user mendapat limit awal **Rp 2–6 jt** berdasarkan skor, naik bertahap setelah rekam jejak baik                                                                    | Praktik umum industri untuk mitigasi risiko; tetap konsisten dengan narasi soal ("paling besar Rp 12 jt")                                                         |
| A4  | Opsi tenor yang tersedia: **3, 6, dan 12 bulan**                                                                                                                                                                       | Standar industri paylater/pinjol; memenuhi constraint "maksimal 1 tahun"                                                                                          |
| A5  | Pinjaman ditolak → user boleh mengajukan ulang kapan saja (tanpa masa tunggu), dengan saran perbaikan profil                                                                                                           | Menjaga user experience; tidak ada larangan di soal                                                                                                               |
| A6  | Pelunasan dipercepat **diizinkan** dengan membayar sisa pokok + bunga flat berjalan bulan tersebut; tanpa penalti                                                                                                      | Praktik ramah konsumen; disebut eksplisit di spec agar bisa direvisi                                                                                              |
| A7  | KYC \= upload foto selfie + KTP, diverifikasi **manual oleh admin/backoffice** (status: pending → verified/rejected); integrasi OCR/dukcapil ditandai sebagai future enhancement                                       | Tidak ada indikator integrasi eksternal di soal; manual paling realistis untuk MVP                                                                                |
| A8  | Data diri registrasi: nama lengkap, NIK, tanggal lahir, alamat KTP, pekerjaan, pendapatan bulanan, email, nomor telepon + foto selfie & KTP                                                                            | Field standar KYC pinjol Indonesia; pendapatan & pekerjaan dibutuhkan input scoring                                                                               |
| A9  | Notifikasi telepon via **SMS**; email via SMTP provider (mis. SendGrid). Keduanya async melalui message queue dengan retry                                                                                             | SMS lebih universal daripada WA (tidak butuh persetujuan bisnis WA); queue menjaga API tetap responsif                                                            |
| A10 | Disbursement transfer bank via payment gateway/disbursement provider; repayment via **Virtual Account** bank partner, webhook dari provider memperbarui status pembayaran                                              | Pola standar fintech lending Indonesia                                                                                                                            |
| A11 | Backoffice admin **dibutuhkan** (web) untuk: verifikasi KYC, review pengajuan ber-skor-rendah, monitoring pembayaran                                                                                                   | Implisit dibutuhkan oleh A1 & A7                                                                                                                                  |
| A12 | Target platform mobile: Android & iOS via **cross-platform framework (Flutter/React Native)**                                                                                                                          | Efisiensi tim kecil startup fintech; keputusan final di dokumen arsitektur                                                                                        |
| A13 | Compliance: mengikuti prinsip POJK — enkripsi data PII, audit trail, penyimpanan data di dalam wilayah hukum Indonesia                                                                                                 | Regulasi fintech lending Indonesia bersifat wajib; dirinci di dokumen arsitektur bagian keamanan                                                                  |
| A14 | Tagihan bulanan (US3) \= pokok/tenor + bunga flat per bulan; ditampilkan sebagai jadwal angsuran (installment schedule) dengan status per angsuran                                                                     | Interpretasi paling langsung dari "sisa hutang dan tagihan perbulan"                                                                                              |

***

## DECISION\_NEEDED

| #  | Keputusan                | Opsi                                           | Rekomendasi                                                                                                                 |
| -- | ------------------------ | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| D1 | Arsitektur backend       | (a) Modular monolith (b) Microservices penuh   | (a) Modular monolith dengan domain terpisah (identity, lending, payment, notification) sesuai skala MVP, siap dipecah nanti |
| D2 | Bahasa/framework backend | (a) Go (b) Node.js/NestJS (c) Java/Spring Boot | (a) Go: performa & concurrency baik untuk fintech; netral karena fokus asesmen adalah desain, bukan stack                   |
| D3 | Database utama           | (a) PostgreSQL (b) MySQL                       | (a) PostgreSQL: transaksi ACID kuat, cocok data finansial                                                                   |

***

## Konsekuensi ke Artifact

| Artifact                | Asumsi yang Dipakai                       |
| ----------------------- | ----------------------------------------- |
| `01_architecture.md`    | A1, A9–A13, D1–D3                         |
| `02_screen_flow.md`     | A3–A7, A12                                |
| `03_erd.md`             | A2–A4, A8, A14                            |
| `04_spec_api.md`        | A1–A10, error catalog & conventions skill |
| `05_screen_behavior.md` | A3–A7, A14                                |
# 05 — Detail Design Screen Behavior

> **Project:** Aplikasi Pinjaman Online PT. XYZ
> **Tugas 4** — Detail screen behavior berdasarkan screen flow
> **Mengacu ke:** `02_screen_flow.md` (daftar layar SCR-01–18) & `04_spec_api.md`

---

## Konvensi Umum Perilaku

| Aspek | Aturan |
|---|---|
| Navigasi kembali | Swipe-back / tombol back system; konfirmasi "Batalkan?" jika form diisi sebagian |
| Offline | Banner "Tidak ada koneksi" + retry tombol; panggilan API yang gagal di-cache dan diberi opsi coba lagi |
| Loading | Shimmer/skeleton saat fetching; disable tombol aksi untuk mencegah double tap |
| Error jaringan | Pesan generik + `traceId` ringkas (untuk laporan bantuan); tombol "Coba lagi" memanggil endpoint yang sama dengan idempotency-key |
| Masking PII | NIK & telepon selalu masked di layar; tap "tampilkan" butuh re-auth singkat bila tersedia |

### Legenda State

| State | Alias di Tabel | Deskripsi |
|---|---|---|
| Loading | ⏳ | Sedang memuat / memproses |
| Empty | ∅ | Tidak ada data |
| Error | ⚠️ | Gagal / invalid |
| Success | ✅ | Berhasil |

---

## SCR-01 — Splash / App Start

| Item | Deskripsi |
|---|---|
| **Tujuan** | Router awal: cek sesi & status KYC |
| **Masuk dari** | Cold start app |
| **API** | `GET /me` (jika refresh token ada) atau silent refresh |
| **Perilaku** | 1. Cek refresh token di secure storage. 2. Jika ada → `POST /auth/refresh` secara diam-diam. 3. Jika berhasil, `GET /me` → baca `kycStatus` & `activeLoan` → routing (lihat `02_screen_flow.md` §4). 4. Jika tidak ada token → setelah 2 detik ke Onboarding/Login. Timeout 5 dtk → error screen "Gagal memuat" + retry. |
| **UI States** | ⏳ logo + spinner; ⚠️ "Gagal terhubung" + tombol Coba lagi; ✅ auto-redirect tanpa interaksi user |

---

## SCR-02 — Onboarding (3 Slide)

| Item | Deskripsi |
|---|---|
| **Tujuan** | Perkenalan produk sebelum registrasi |
| **Elemen** | Slide 1: kecepatan cair — Slide 2: aman & terdaftar — Slide 3: transparan bunga 2%/bln. Indikator dot + tombol "Lewati / Lanjut / Mulai". |
| **Perilaku** | Swipe horizontal antar slide. Tombol "Daftar Sekarang" → SCR-03. "Lewati" → SCR-03. "Sudah punya akun" → SCR-07. Flag `hasSeenOnboarding` disimpan (first run saja, buka berikutnya langsung ke login). |
| **Exit** | Tidak ada validasi; tidak ada API call. |

---

## SCR-03 — Registrasi: Data Diri (Wizard 1/3)

| Item | Deskripsi |
|---|---|
| **Elemen** | Input: Nama lengkap*, NIK* (16 digit), Tanggal lahir* (date picker), Alamat KTP* (multiline), Pekerjaan* (dropdown: Karyawan Swasta/Wirausaha/PNS/Lainnya), Pendapatan/bulan* (currency input). Progress bar 33%. |
| **Validasi client** | NIK angka 16 digit; usia ≥ 17 tahun; semua field wajib; pendapatan > 0. Pesan error inline per field. |
| **Perilaku** | Tombol "Lanjut" disabled hingga semua valid. Ketuk Lanjut → simpan draft di memori wizard (bukan API) → navigasi ke SCR-04. Tombol Kembali → tetap simpan draft. |
| **Edge** | Paste NIK dengan spasi → auto-trim & validasi ulang. Tanggal lahir masa depan → tolak. |

---

## SCR-04 — Registrasi: Akun & Kontak (Wizard 2/3)

| Item | Deskripsi |
|---|---|
| **Elemen** | Email*, No. telepon* (format `08xx` / `+62`), Password* (8+ char, harus ada huruf besar/kecil + angka), Konfirmasi password*, checkbox "Setuju Syarat & Ketentuan"*. Progress 66%. |
| **Validasi client** | Email regex standar; telepon `^08\d{8,11}$` atau `^\+62\d{8,12}$` → dinormalisasi ke `+62`; password live strength meter; konfirmasi harus cocok. |
| **Perilaku** | Mata toggle untuk show/hide password. Checkbox wajib dicentang untuk mengaktifkan "Lanjut". Tap "Syarat & Ketentuan" → bottom sheet teks ringkas. Lanjut → simpan wizard state → SCR-05. |
| **Error** | Jika email/NIK sudah dipakai (terdeteksi baru di submit akhir SCR-05), kembali ke SCR-03/04 dengan pesan "Email/NIK sudah terdaftar" (409). |

---

## SCR-05 — Registrasi: Upload Dokumen (Wizard 3/3)

| Item | Deskripsi |
|---|---|
| **Elemen** | Dua kartu upload: **Foto KTP** dan **Foto Selfie** (oval guide). Tombol "Ambil Foto / Pilih Galeri" per kartu, preview thumbnail + badge Valid/Invalid, tombol "Kirim Pengajuan". Progress 100%. |
| **Perilaku upload** | 1. Tap kartu → camera/gallery → cek ukuran ≤ 5 MB & mime `jpeg/png/webp` secara lokal → jika fail langsung error "File terlalu besar / format tidak didukung". 2. Yang valid → app minta `POST /uploads/presign` per dokumen → `PUT` langsung ke S3, menampilkan progress bar per file. 3. Booking gagal presign → retry 2× dengan backoff. |
| **Submit akhir** | Tombol "Kirim Pengajuan" aktif hanya saat kedua file presetUrl diperoleh. Tap → `POST /registrations` dengan `storagePath` hasil presign (bukan file). Loading fullscreen "Mengirim data...". |
| **UI States** | ⏳ progress upload per kartu + loading submit; ⚠️ "Gagal mengunggah, coba lagi"; ✅ auto-navigate SCR-06 setelah 201. |
| **API mapping** | `POST /uploads/presign` ×2, `PUT S3` ×2, `POST /registrations`. |

---

## SCR-06 — Verifikasi Menunggu

| Item | Deskripsi |
|---|---|
| **Elemen** | Ilustrasi jam pasir + teks "Dokumen sedang diverifikasi (maks 1×24 jam)" + status badge PENDING. Tombol "Perbarui Status" + "Hubungi Bantuan". List dokumen dengan chip PENDING/APPROVED/REJECTED. |
| **Perilaku** | Polling otomatis `GET /kyc/status` tiap 30 detik (stop setelah 10 menit atau app background). Hasil `VERIFIED` → snackbar "Verifikasi berhasil" → auto ke Login. Hasil `REJECTED` → pindah ke varian rejected: tampilkan `reason` per dokumen + CTA "Upload Ulang" yang kembali ke SCR-05 (dokumen terkait saja). |
| **UI States** | ⏳ polling spinner kecil; ∅ tidak ada (selalu ada konteks dokumen); ⚠️ polling error → silent retry 3×, lalu "Gagal memuat status — Tarik untuk refresh"; ✅ transition ke login. |
| **Edge** | User tutup paksa app → di landing berikutnya SCR-01 mendeteksi token & `kycStatus=PENDING` → kembali ke SCR-06. Push/SMS `kyc.approved` (A7) bisa diterima walau app tertutup — tap notifikasi deep-link ke Login. |

---

## SCR-07 — Login Password

| Item | Deskripsi |
|---|---|
| **Elemen** | Field Email/Telepon* + Password* + "Lupa password?" link, tombol "Masuk", tombol ikon biometric (jika device support & sudah pernah login). Logo kecil di atas. |
| **Validasi & perilaku** | Tombol Masuk disabled bila kosong. Tap Masuk → ⏳ mask field + spinner + disable tombol → `POST /auth/login`. Sukses → simpan token pair di secure storage → routing Dashboard atau Biometric Prompt (SCR-08) jika ada opt-in tertunda. Gagal 401 → snackbar "Email/telepon atau password salah" + increment counter lockout. Gagal 429 → banner "Akun terkunci {n} menit". Jaringan fail → tetap di layar + snackbar + retry. |
| **Brute force** | Counter gagal ditampilkan halus: "Percobaan {x}/5". ≥5 → lockout full 15 menit, tombol masuk disabled + countdown. |
| **Lupa password** | Deep-link → halaman reset external (email link). Setelah reset berhasil, kembali ke SCR-07 dengan toast "Password diperbarui, silakan login". |

---

## SCR-08 — Biometric Prompt (Overlay Sistem)

| Item | Deskripsi |
|---|---|
| **Elemen** | Sheet sistem OS + (fallback app) ikon sidik jari/face + teks "Verifikasi identitas" + tombol "Gunakan password". |
| **Perilaku** | Dipicu otomatis setelah login password pertama saat biometric tersedia (penawaran aktivasi) atau saat login berikutnya bila user sudah enable. Sukses → `POST /auth/biometric-challenge` di latar; Masuk → Dashboard. Gagal sistem (3×) → fallback halus ke SCR-07 tanpa error keras, tampilkan toast "Biometric gagal, gunakan password". Batalkan → fokus ke password. Toggle biometric tersedia juga di Profil (SCR-18). |
| **API** | `POST /auth/biometric-challenge` (401 → fallback). |

---

## SCR-09 — Dashboard (Beranda)

> Layar paling dinamis — 3 varian tampilannya tergantung state user.

| Varian | Kondisi | Tampilan |
|---|---|---|
| A. Belum eligible | `kycStatus=PENDING/REJECTED`, tidak ada loan | Kartu status verifikasi + CTA "Lengkapi dokumen". Limit tidak ditampilkan. |
| B. Eligible, tanpa loan aktif | `VERIFIED` + `canApplyLoan=true` | Kartu "Limit Tersedia Rp 4 jt dari Rp 12 jt" + slider visual + CTA besar "Ajukan Pinjaman". Ringkasan tenor & bunga. |
| C. Ada loan aktif | `activeLoan != null` | Kartu "Sisa hutang Rp 6.500.000" + kartu "Tagihan bulan ini Rp 1.080.000 • jatuh tempo 5 Sep" (warna: hijau >7 hari, kuning 3–7 hari, merah <3 hari / lewat jatuh tempo). CTA berubah jadi "Lihat Detail Pinjaman". Banner sukses pencairan bila loan baru DISBURSED hari itu. |

| Item | Detail |
|---|---|
| **Pull-to-refresh** | `GET /me` ulang; menampilkan skeleton saat refresh pertama. |
| **Tap CTA eligible** | Guard client: jika `canApplyLoan=false` (US7) → toast; jika lolos → SCR-10. Guard server tetap dijalankan (05_spec). |
| **Bottom nav** | Dashboard (aktif) • Riwayat • Profil. |
| **UI States** | ⏳ skeleton 2 kartu + shimmer; ∅ tidak ada (variannya sudah mencakup); ⚠️ offline banner + tombol Coba lagi; ✅ sesuai varian A/B/C. |
| **API** | `GET /me` (initial + pull). |

---

## SCR-10 — Ajukan Pinjaman: Simulasi (Form)

| Item | Deskripsi |
|---|---|
| **Elemen** | Slider jumlah (step Rp 500 rb, min Rp 500 rb, max = limit tersedia) + input angka yang sinkron dengan slider; chip tenor 3/6/12 bln; kartu preview realtime "Cicilan/bulan Rp 933.333 • Total bayar Rp 5.600.000" (rumus: pokok/tenor + pokok×2%). Tombol "Lanjut". |
| **Perilaku** | Slider & input dua arah: ubah mana pun, kartu preview hitung ulang instant (client-side). Batas max slider mengikuti `availableLimit` dari `/me`. Pilih tenor di luar 3/6/12 → tombol disabled + helper text merah. Tombol Lanjut disabled hingga amount & tenor valid. Tap Lanjut → simpan draft di memori → SCR-11. |
| **Perhitungan** | Contoh: pokok 5 jt tenor 6 → 5.000.000/6 = 833.333 + 100.000 (2%×5jt) = 933.333/bln. Rounding ke rupiah terdekat; selisih rounding diletakkan di angsuran terakhir. |
| **Edge** | Back dari SCR-11 → nilai tersimpan (tidak reset). |

---

## SCR-11 — Ajukan Pinjaman: Konfirmasi & Persetujuan

| Item | Deskripsi |
|---|---|
| **Elemen** | Rincian penawaran: pokok, tenor, bunga flat 2%/bln, total bunga, total bayar, tabel jadwal angsuran (no, jatuh tempo, total). Checkbox "Saya menyatakan data benar & setuju syarat pinjaman" + link ringkasan. Tombol "Setuju & Kirim Pengajuan". |
| **Perilaku** | Checkbox wajib dicentang untuk mengaktifkan tombol Kirim. Tap Kirim → konfirmasi kecil "Ajukan pinjaman Rp 5.000.000 tenor 6 bln?" → Ya → ⏳ fullscreen "Memproses..." → `POST /loans` + `Idempotency-Key` (UUID per tap). |
| **Double submit** | Idempotency-Key mencegah duplikasi jika user tap dua kali / jaringan retry. Response 202 tetap bawa ke SCR-12. Kesalahan 422 (limit/tenor/kyc/loan aktif) → snackbar spesifik + tetap di SCR-11 agar bisa memperbaiki. Loading disable tombol; back disabled selama submit. |
| **API** | `POST /loans`. |

---

## SCR-12 — Status Pengajuan (Pending)

| Item | Deskripsi |
|---|---|
| **Elemen** | Status besar PENDING_REVIEW + animasi jam + teks "Sedang ditinjau — keputusan maks 1×24 jam" + nomor pengajuan `LN-...`. Timeline: Diajukan ✅ → Ditinjau ⏳ → Keputusan —. Tombol "Kembali ke Beranda". |
| **Perilaku** | Polling `GET /loans/{id}` tiap 45 detik atau pull-to-refresh manual. Hasil APPROVED → auto-navigate SCR-13 (tanpa tap). Hasil REJECTED → auto-navigate SCR-14. User yang menutup app dan membuka lagi → SCR-01 melihat ada loan PENDING → routing langsung ke SCR-12. |
| **UI States** | ⏳ spinner kecil di status Ditinjau; ⚠️ polling gagal → silent; ✅ transisi otomatis. |

---

## SCR-13 — Hasil Diterima

| Item | Deskripsi |
|---|---|
| **Elemen** | Ilustrasi sukses + "Selamat, pinjaman disetujui!" + kartu ringkasan (no. kontrak, jumlah cair, tenor, cicilan/bulan) + banner "Dana sedang diproses — masuk maks 2 jam" + info "Notifikasi email & SMS telah dikirim" (US6) + tombol "Lihat Detail Pinjaman". |
| **Perilaku** | Confetti kecil sekali tampil. Tombol "Lihat Detail" → SCR-15. Tombol kembali device → Dashboard varian C. Notifikasi email/SMS sebenarnya dikirim server async; layar hanya menampilkan konfirmasi. Tidak ada aksi destruktif. |
| **API** | Data sudah ada dari polling SCR-12; tidak perlu fetch baru (atau refresh `GET /loans/{id}` saat masuk). |

---

## SCR-14 — Hasil Ditolak

| Item | Deskripsi |
|---|---|
| **Elemen** | Ilustrasi sedih netral (tidak menyalahkan user) + "Pengajuan belum disetujui" + alasan umum (mis. "Skor belum memenuhi kriteria") — bukan detail scoring internal sensitif + saran "Lengkapi profil / coba jumlah lebih kecil" + dua CTA: "Ajukan Ulang" dan "Kembali ke Beranda". |
| **Perilaku** | "Ajukan Ulang" → kembali ke SCR-10 dengan draft sebelumnya (jumlah bisa diubah). Tidak ada masa tunggu (A5). Event ditolak tetap tercatat di Riwayat (SCR-17) sebagai REJECTED. User boleh ajukan lagi segera. |
| **Edge** | Jangan tampilkan alasan yang membocorkan logika scoring (regulasi & pencegahan gaming). |

---

## SCR-15 — Detail Pinjaman Aktif

| Item | Deskripsi |
|---|---|
| **Elemen** | Header: Sisa hutang besar (A14), progress bar (terbayar / total). Kartu info kontrak: no. kontrak, pokok, tenor, bunga, status ACTIVE/OVERDUE. Timeline vertikal jadwal angsuran: per baris — no, jatuh tempo (badge UNPAID/PAID/OVERDUE), nominal, tombol "Bayar" (hanya untuk angsuran yang akan jatuh tempo / lewat tempo berikutnya). |
| **Perilaku** | Tap "Bayar" → SCR-16 untuk angsuran tersebut. Paid angsuran hanya read-only. Pull-to-refresh → `GET /loans/{id}`. Status OVERDUE ditandai merah + denda harian agregat (`fee_amount`). Saat semua PAID → banner "Pinjaman lunas 🎉" + confetti, dan loan beralih CLOSED (progress bar 100%). Limit user diperbarui di Dashboard. |
| **API** | `GET /loans/{id}`. |

---

## SCR-16 — Bayar Tagihan

| Item | Deskripsi |
|---|---|
| **Elemen** | Kartu tagihan: nominal, jatuh tempo, denda (jika OVERDUE). Daftar VA: bank BCA/BNI (format `8808...` / `988...`) — tap untuk copy nomor VA + tombol Copy. Instruksi langkah bayar expandable per bank. Tombol "Saya sudah bayar" (opsional — untuk refresh manual, bukan trigger proses), dan footer "Pembayaran via transfer VA — verifikasi otomatis maks 5 menit setelah transfer". |
| **Perilaku** | Masuk layar → `GET /installments/{id}/payment-instructions` untuk mendapatkan VA aktif. Tap copy → snackbar "VA disalin". User membayar di mobile banking masing-masing; setelah transfer, provider bank memanggil webhook `POST /webhooks/payments` ke server — app tidak perlu polling terus. Pull-to-refresh atau tap "Periksa status" → `GET /loans/{id}` hingga status angsuran = PAID. |
| **UI States** | ⏳ skeleton VA cards; ⚠️ "Gagal memuat VA — Coba lagi"; ✅ VA ditampilkan. |
| **Pelunasan dipercepat (A6)** | Jika loan ACTIVE dan user ingin lunas sekaligus, banner "Lunasi sekarang" di SCR-15 → variant SCR-16 menampilkan `GET /loans/{id}/payoff-quote` (total sisa + bunga berjalan bulan ini). |
| **Edge** | VA expired → auto-generate ulang saat buka SCR-16 (provider). Nominal yang ditransfer tidak cocok → webhook ditolak sebagai FAILED; user diberi tahu nominal harus tepat. |

---

## SCR-17 — Riwayat Transaksi

| Item | Deskripsi |
|---|---|
| **Elemen** | List kronologis semua loan (baru→lama): chip status (ACTIVE hijau, OVERDUE merah, CLOSED abu, REJECTED kuning, PENDING_REVIEW biru). Tap item → detail sesuai status (REJECTED → SCR-14 varian read-only, lainnya → SCR-15). |
| **Perilaku** | Pagination infinite scroll (`GET /loans?page&perPage`). Filter chip "Semua / Aktif / Lunas / Ditolak". Empty state bila belum pernah pinjam → ilustrasi + CTA "Ajukan Pinjaman Pertama". Pull-to-refresh. |

---

## SCR-18 — Profil & Pengaturan

| Item | Deskripsi |
|---|---|
| **Elemen** | Avatar + nama + email (masked) + NIK (masked, perlu auth ulang untuk lihat penuh). Section: Pengaturan biometric (toggle — mengaktifkan device binding), Ubah password (form lama+baru), Informasi limit, Versi app, Logout, Hapus akun (dengan konfirmasi & syarat tidak ada loan aktif). |
| **Perilaku** | Toggle biometric ON → memicu flow enroll device: OS prompt biometric → `POST /auth/biometric-challenge` enroll public_key → toast sukses. Toggle OFF → hapus device record. Logout → konfirmasi → hapus token dari secure storage → kembali ke SCR-07. Ubah password → `PATCH /me/password` → refresh semua sesi invalidated. |
| **API** | `GET /me`, `PATCH /me`, `DELETE /me` (hapus akun). |

---

## Matriks Guard Bisnis per Layar

| Guard | Layar yang Diblokir | Pesan |
|---|---|---|
| KYC belum VERIFIED | SCR-10/11 | "Lengkapi verifikasi identitas dulu" → redirect SCR-06 |
| Ada loan aktif (US7) | SCR-10/11 | "Masih ada pinjaman yang belum lunas" |
| Biometric tidak tersedia di perangkat | SCR-08 | Tombol biometric tidak ditampilkan |
| Loan REJECTED ditampilkan | SCR-14 | "Ajukan Ulang" tersedia — tidak ada jeda paksa (A5) |

> Guard UI hanya untuk UX. Enforce sesungguhnya selalu di `POST /loans` server-side.

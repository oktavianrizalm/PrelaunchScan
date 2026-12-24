# Pre-Launch Report Template (Phase 4)

Use this template when delivering the final `/prelaunch` report. Match the user's language (Indonesian default below; switch headings to English if user writes in English). Keep secrets redacted at all times.

---

```markdown
# Laporan Pre-Launch Security Audit

- **Proyek / Path**: `<repo atau path>`
- **Tanggal**: `<YYYY-MM-DD>`
- **Stack Terdeteksi**: `<bahasa, framework, DB/ORM, auth, payment, hosting>`
- **Mode Audit**: `<Full Read-Only / Quick / With Fixes>`
- **Status Launch (Verdict)**: **`<NO-GO | GO WITH CONDITIONS | GO>`**

## Ringkasan Eksekutif

- **PASS**: `<N>` / 31
- **FAIL**: `<N>` / 31 (`<P0>` P0, `<P1>` P1, `<P2>` P2, `<P3>` P3)
- **WARN**: `<N>` / 31
- **MANUAL** (perlu cek dashboard/staging/prod): `<N>` / 31
- **N/A**: `<N>` / 31

> `<1–2 kalimat ringkas tentang kesiapan launch saat ini dan risiko terbesar yang ditemukan.>`

---

## Checklist Lengkap 31 Kontrol

| # | Kontrol Pemeriksaan | Status | Prioritas | Bukti / Catatan Singkat |
|---|---|---|---|---|
| 1 | Proper authentication | `PASS/FAIL/WARN/MANUAL/N/A` | `—/P0–P3` | `<file:line atau ringkasan>` |
| 2 | Hash passwords | | | |
| 3 | Lock down admin routes | | | |
| 4 | Enforce object-level auth (IDOR / BOLA) | | | |
| 5 | Secure session cookies | | | |
| 6 | Add CSRF protection | | | |
| 7 | Make password reset links expire | | | |
| 8 | Hide API keys (no keys in frontend) | | | |
| 9 | Secure your database | | | |
| 10 | Validate env vars & `.gitignore` | | | |
| 11 | Disable prod debug mode & source maps | | | |
| 12 | Block `/.git`, `.env`, backups & exposed files | | | |
| 13 | Scan Git history for leaked secrets | | | |
| 14 | List compromised keys for revocation | | | |
| 15 | Validate forms server-side | | | |
| 16 | Protect against XSS | | | |
| 17 | Use parameterized queries | | | |
| 18 | Protect against SSRF, Open Redirect & Path Traversal | | | |
| 19 | Restrict file upload types + sizes | | | |
| 20 | Verify prices, payments & race conditions | | | |
| 21 | Audit JWT & cryptography config | | | |
| 22 | Enforce HTTPS & TLS verification | | | |
| 23 | Log + monitor suspicious activity | | | |
| 24 | Add rate limiting | | | |
| 25 | Restrict CORS settings | | | |
| 26 | Add security headers (HSTS & CSP) | | | |
| 27 | Audit vulnerable dependencies | | | |
| 28 | Audit unused packages | | | |
| 29 | Keep private repos & previews protected | | | |
| 30 | Disable folder listings | | | |
| 31 | Check what each package ships | | | |

---

## Detail Temuan & Cara Memperbaiki

Kelompokkan temuan berdasarkan prioritas (`P0` → `P1` → `P2` → `P3`). Untuk setiap `FAIL` atau `WARN`:

### `[P0/P1/P2/P3]` #<nomor> — <Judul Temuan>
- **Lokasi**: `<file:line atau commit hash>`
- **Bukti**: `<ringkasan kode/config/output command; secret HARUS disensor>`
- **Dampak**: `<risiko nyata jika tidak diperbaiki sebelum launch>`
- **Perbaikan**:
  ```<lang>
  <snippet perbaikan atau command>
  ```
- **Cara Verifikasi**: `<cara memastikan sudah beres>`

---

## Pengujian Proteksi (Phase 3 — Test Like a Stranger)

- **Build / Test yang dijalankan**: `<command + hasil singkat>`
- **Probe lokal (jika server berjalan)**: `<hasil probe /.git, /.env, unauth API, IDOR, invalid input>`
- **Verifikasi manual yang masih diperlukan di staging/production**:
  - [ ] `<contoh: cek HTTPS redirect & header live dengan curl -I>`
  - [ ] `<contoh: pastikan RLS aktif di dashboard Supabase production>`
  - [ ] `<contoh: rotasi secret yang ditemukan di Check #14>`

---

## 🚨 Rekomendasi Perbaikan Paling Mendesak (Kerjakan Pertama)

Urutkan **3–5 tindakan teratas** berdasarkan kombinasi **Severity (`P0 → P1`) × Dampak Bisnis/Exploitability × Kecepatan Perbaikan**:

1. **`[P0]` <Aksi #1>** — `<lokasi>` | Alasan mendesak: `<dampak singkat>` | Estimasi: `<mis. 10 menit / 1 jam>`
2. **`[P0]` <Aksi #2>** — `<lokasi>` | Alasan mendesak: `<dampak singkat>` | Estimasi: `<...>`
3. **`[P1]` <Aksi #3>** — `<lokasi>` | Alasan mendesak: `<dampak singkat>` | Estimasi: `<...>`

> **Langkah berikutnya**: Balas `perbaiki poin 1-3` atau jalankan `/prelaunch --fix` jika ingin saya bantu menerapkan perbaikan aman di kode.
```
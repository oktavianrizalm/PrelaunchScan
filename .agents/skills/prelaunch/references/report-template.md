# Pre-Launch Report Template (Item #28)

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

- **PASS**: `<N>` / 28
- **FAIL**: `<N>` / 28 (`<P0>` P0, `<P1>` P1, `<P2>` P2, `<P3>` P3)
- **WARN**: `<N>` / 28
- **MANUAL** (perlu cek dashboard/staging/prod): `<N>` / 28
- **N/A**: `<N>` / 28

> `<1–2 kalimat ringkas tentang kesiapan launch saat ini dan risiko terbesar yang ditemukan.>`

---

## Checklist Lengkap 28 Item

| # | Item Pemeriksaan | Status | Prioritas | Bukti / Catatan Singkat |
|---|---|---|---|---|
| 1 | Proper authentication | `PASS/FAIL/WARN/MANUAL/N/A` | `—/P0–P3` | `<file:line atau ringkasan>` |
| 2 | Hide API keys | | | |
| 3 | Secure your database | | | |
| 4 | Enforce HTTPS | | | |
| 5 | Hash passwords | | | |
| 6 | Validate forms server-side | | | |
| 7 | Protect against XSS | | | |
| 8 | Log + monitor suspicious activity | | | |
| 9 | Lock down admin routes | | | |
| 10 | Use parameterized queries | | | |
| 11 | Check environment variables | | | |
| 12 | Add rate limiting | | | |
| 13 | Restrict CORS settings | | | |
| 14 | Add security headers | | | |
| 15 | Secure session cookies | | | |
| 16 | Add CSRF protection | | | |
| 17 | Make password reset links expire | | | |
| 18 | Restrict file upload types + sizes | | | |
| 19 | Verify prices + payments | | | |
| 20 | Disable production debug mode | | | |
| 21 | Update vulnerable dependencies | | | |
| 22 | Remove unused packages | | | |
| 23 | Check for exposed files | | | |
| 24 | Scan Git history for leaked secrets | | | |
| 25 | Revoke + replace compromised keys | | | |
| 26 | Run a thorough security review | | | |
| 27 | Test the protections | | | |
| 28 | Report of findings + fixes | `PASS` | `—` | Laporan ini |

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

## Pengujian Proteksi (#27)

- **Build / Test yang dijalankan**: `<command + hasil singkat>`
- **Verifikasi manual yang masih diperlukan di staging/production**:
  - [ ] `<contoh: cek HTTPS redirect & header live dengan curl -I>`
  - [ ] `<contoh: pastikan RLS aktif di dashboard Supabase production>`
  - [ ] `<contoh: rotasi secret yang ditemukan di Check #25>`

---

## 🚨 Rekomendasi Perbaikan Paling Mendesak (Kerjakan Pertama)

Urutkan **3–5 tindakan teratas** berdasarkan kombinasi **Severity (`P0 → P1`) × Dampak Bisnis/Exploitability × Kecepatan Perbaikan**:

1. **`[P0]` <Aksi #1>** — `<lokasi>` | Alasan mendesak: `<dampak singkat>` | Estimasi: `<mis. 10 menit / 1 jam>`
2. **`[P0]` <Aksi #2>** — `<lokasi>` | Alasan mendesak: `<dampak singkat>` | Estimasi: `<...>`
3. **`[P1]` <Aksi #3>** — `<lokasi>` | Alasan mendesak: `<dampak singkat>` | Estimasi: `<...>`

> **Langkah berikutnya**: Balas `perbaiki poin 1-3` atau jalankan `/prelaunch --fix` jika ingin saya bantu menerapkan perbaikan aman di kode.
```

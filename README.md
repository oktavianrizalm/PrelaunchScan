# Pre-Launch Security & Readiness Skill (`/prelaunch`)

[English Version](./README.en.md)

Skill untuk AI Agent (Antigravity & kompatibel dengan format `SKILL.md`) yang melakukan pemeriksaan keamanan dan kesiapan aplikasi menyeluruh terhadap **28 item penting** sebelum aplikasi dirilis (*launch*). Di akhir laporan, AI Agent memberikan **verdict launch** (`NO-GO` / `GO WITH CONDITIONS` / `GO`) serta daftar **Rekomendasi Perbaikan Paling Mendesak** yang diurutkan berdasarkan tingkat risiko dan kemudahan perbaikan.

## Fitur Utama

- **Trigger cepat**: cukup ketik `/prelaunch` di chat AI Agent.
- **Read-only by default**: tidak mengubah kode, menghapus dependency, atau menulis ulang riwayat Git tanpa konfirmasi eksplisit.
- **Berbasis bukti**: setiap status (`PASS`, `FAIL`, `WARN`, `MANUAL`, `N/A`) wajib menyertakan referensi `file:line`, konfigurasi, atau output command.
- **Sensor secret otomatis**: tidak pernah menampilkan nilai penuh API key, token, atau private key di laporan.
- **Prioritas yang jelas**: setiap temuan diberi label urgensi **`P0`–`P3`** dan ditutup dengan daftar aksi paling mendesak.

## Mode Penggunaan

| Command | Fungsi |
| --- | --- |
| `/prelaunch` | Audit penuh 28 item (read-only) pada workspace saat ini |
| `/prelaunch <path>` | Audit subfolder atau path repositori tertentu |
| `/prelaunch --quick` | Pemeriksaan cepat fokus ke blocker `P0`/`P1` |
| `/prelaunch --fix` | Audit penuh terlebih dahulu, lalu terapkan perbaikan aman setelah konfirmasi pengguna |

## Daftar 28 Item Pemeriksaan

### A. Identitas, Autentikasi & Kontrol Akses
1. Proper authentication
5. Hash passwords
9. Lock down admin routes
15. Secure session cookies
16. Add CSRF protection
17. Make password reset links expire

### B. Secrets, Konfigurasi & Eksposur Data
2. Hide API keys
3. Secure your database
11. Check environment variables
20. Disable production debug mode
23. Check for exposed files
24. Scan Git history for leaked secrets
25. Revoke + replace compromised keys

### C. Input, Output & Logika Bisnis
6. Validate forms server-side
7. Protect against XSS (Cross-Site Scripting)
10. Use parameterized queries
18. Restrict file upload types + sizes
19. Verify prices + payments

### D. Transport, Header & Hardening Runtime
4. Enforce HTTPS
8. Log + monitor suspicious activity
12. Add rate limiting
13. Restrict CORS settings
14. Add security headers

### E. Supply Chain, Verifikasi & Laporan
21. Update vulnerable dependencies
22. Remove unused packages
26. Run a thorough security review
27. Test the protections
28. Report of findings + fixes

## Struktur Repositori

```text
.
├── .agents/
│   └── skills/
│       └── prelaunch/
│           ├── SKILL.md                      # Instruksi utama & alur 4 fase
│           └── references/
│               ├── checks-catalog.md         # Pola pencarian & command audit untuk 28 item
│               └── report-template.md        # Template laporan + daftar prioritas mendesak
├── README.md                                 # Dokumentasi (Bahasa Indonesia)
└── README.en.md                              # Documentation (English)
```

## Cara Pemasangan

### 1. Per-Proyek (Workspace)
Salin folder `.agents/skills/prelaunch/` ke dalam root proyek Anda:

```text
<project-root>/.agents/skills/prelaunch/
```

### 2. Global (Semua Proyek di Antigravity)
Salin folder `prelaunch/` ke direktori global Antigravity:

**Windows (PowerShell):**
```powershell
$dest = "$env:USERPROFILE\.gemini\config\skills\prelaunch"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
Copy-Item -Path ".agents\skills\prelaunch\*" -Destination $dest -Recurse -Force
```

**macOS / Linux:**
```bash
mkdir -p ~/.gemini/config/skills/prelaunch
cp -r .agents/skills/prelaunch/* ~/.gemini/config/skills/prelaunch/
```

Setelah dipasang, buka sesi baru atau ketik `/prelaunch` di chat proyek mana pun.

## Sistem Penilaian & Verdict Launch

| Prioritas | Arti |
| --- | --- |
| **`P0 — BLOCKER`** | Risiko kompromi langsung, kebocoran data/secret, atau kerugian finansial. Wajib diperbaiki sebelum launch. |
| **`P1 — TINGGI`** | Celah berbahaya atau risiko exploit tinggi. Sangat disarankan beres sebelum traffic publik. |
| **`P2 — SEDANG`** | Celah *defense-in-depth*. Perbaiki pada minggu pertama setelah launch. |
| **`P3 — RENDAH`** | Perapihan & *hardening* lanjutan. |

- **`NO-GO`** — Ada minimal 1 temuan `P0` (atau secret aktif yang wajib dirotasi).
- **`GO WITH CONDITIONS`** — 0 `P0`, masih ada temuan `P1` atau pengecekan `MANUAL` penting.
- **`GO`** — 0 `P0` dan 0 `P1` (hanya `P2`/`P3` atau semua `PASS`).

## Catatan Keamanan

Skill ini hanya membantu proses audit kode & konfigurasi secara defensif. Untuk item yang bergantung pada konsol hosting, DNS, TLS live, WAF, atau aturan database cloud, hasil akan ditandai `MANUAL` agar dapat Anda verifikasi langsung di dashboard terkait.

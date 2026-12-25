# Pre-Launch Security, UI & Readiness Skill (`/prelaunch`)

[English Version](./README.en.md)

Skill untuk AI Agent (Antigravity & kompatibel dengan format `SKILL.md`) yang melakukan pemeriksaan keamanan, anti-cloning, desain UI, dan kesiapan aplikasi menyeluruh terhadap **43 kontrol penting** sebelum aplikasi dirilis (*launch*). Di akhir laporan, AI Agent memberikan **verdict launch** (`NO-GO` / `GO WITH CONDITIONS` / `GO`) serta daftar **Rekomendasi Perbaikan Paling Mendesak** yang diurutkan berdasarkan tingkat risiko dan kemudahan perbaikan.

## Fitur Utama

- **Trigger cepat**: cukup ketik `/prelaunch` di chat AI Agent.
- **Read-only by default**: tidak mengubah kode, meng-update/menghapus dependency, atau menulis ulang riwayat Git tanpa konfirmasi eksplisit.
- **Berbasis bukti**: setiap status (`PASS`, `FAIL`, `WARN`, `MANUAL`, `N/A`) wajib menyertakan referensi `file:line`, konfigurasi, atau output command.
- **Sensor secret otomatis**: tidak pernah menampilkan nilai penuh API key, token, atau private key di laporan.
- **Prioritas yang jelas**: setiap temuan diberi label urgensi **`P0`–`P3`** dan ditutup dengan daftar aksi paling mendesak.

## Mode Penggunaan

| Command | Fungsi |
| --- | --- |
| `/prelaunch` | Audit penuh 43 kontrol (keamanan + desain UI, read-only) pada workspace saat ini |
| `/prelaunch <path>` | Audit subfolder atau path repositori tertentu |
| `/prelaunch --quick` | Pemeriksaan cepat fokus ke blocker `P0`/`P1` |
| `/prelaunch --security` | Audit keamanan & teknis saja (Group A–E, poin `1–31`) |
| `/prelaunch --ui` | Audit desain UI, responsivitas & visual craft saja (Group F, poin `32–43`) |
| `/prelaunch --fix` | Audit penuh terlebih dahulu, lalu terapkan perbaikan aman setelah konfirmasi pengguna |

## Daftar 43 Kontrol Pemeriksaan

### A. Identitas, Autentikasi & Kontrol Akses (`1–7`)
1. Proper authentication
2. Hash passwords
3. Lock down admin routes
4. Enforce object-level authorization (IDOR / BOLA)
5. Secure session cookies
6. Add CSRF protection
7. Make password reset links expire

### B. Secrets, Konfigurasi & Eksposur Data (`8–14`)
8. Hide API keys (no keys in frontend)
9. Secure your database
10. Validate environment variables & `.gitignore`
11. Disable production debug mode & source maps
12. Block `/.git`, `.env`, backups & exposed files
13. Scan Git history for leaked secrets
14. List compromised keys for revocation & rotation

### C. Input, Output & Logika Bisnis (`15–21`)
15. Validate forms server-side
16. Protect against XSS (Cross-Site Scripting)
17. Use parameterized queries
18. Protect against SSRF, Open Redirect & Path Traversal
19. Restrict file upload types + sizes
20. Verify prices, payments & race conditions
21. Audit JWT & cryptography configuration

### D. Transport, Header & Hardening Runtime (`22–26`)
22. Enforce HTTPS & TLS verification
23. Log + monitor suspicious activity
24. Add rate limiting
25. Restrict CORS settings
26. Add security headers (including HSTS & CSP)

### E. Supply Chain, Anti-Cloning & Kebersihan Paket (`27–31`)
27. Audit vulnerable dependencies
28. Audit unused packages
29. Keep private repos & preview deployments protected
30. Disable folder listings (directory indexing)
31. Check what each package ships

### F. UI Design, Responsiveness & Polish (`32–43`)
> Untuk proyek backend-only / API / CLI tanpa antarmuka, Group F otomatis ditandai `N/A`.

32. Responsive layout, `svh` & no horizontal overflow
33. Visual hierarchy, alignment lines & typography
34. Color contrast, same hue & theme consistency
35. Interactive states, one-line buttons & focus ring
36. Empty, loading & error states
37. Form UX, urgency in words & clean copy
38. Assets, images, icons & media polish
39. Accessibility (a11y) & semantic HTML
40. Meta tags, OG preview & render readiness
41. Design system & token adherence
42. Smooth motion & GPU-composited (`>= 24fps`)
43. CSS & typographic craft (shadows, gradients, code, quotes)

> Selain 43 kontrol di atas, alur `/prelaunch` juga menjalankan **Phase 3 (Test Like a Stranger)** untuk pengujian non-destruktif dan **Phase 4** untuk menyusun laporan serta daftar prioritas perbaikan paling mendesak.

## Struktur Repositori

```text
.
├── .agents/
│   └── skills/
│       └── prelaunch/
│           ├── SKILL.md                      # Instruksi utama & alur 4 fase
│           └── references/
│               ├── checks-catalog.md         # Pola pencarian & command audit untuk 43 kontrol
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

# Pre-Launch Security, UI & Readiness Skill (`/prelaunch`)

[Versi Bahasa Indonesia](./README.md)

An AI Agent skill (built for Antigravity and compatible with the `SKILL.md` format) that runs a thorough **43-point security, anti-cloning, UI design, and readiness audit** before launching an application. Every report ends with a **launch verdict** (`NO-GO` / `GO WITH CONDITIONS` / `GO`) and a ranked list of the **most urgent fixes to tackle first**.

## Key Features

- **Simple trigger**: just type `/prelaunch` in your AI Agent chat.
- **Read-only by default**: never modifies code, updates/removes packages, or rewrites Git history without explicit confirmation.
- **Evidence-driven**: every status (`PASS`, `FAIL`, `WARN`, `MANUAL`, `N/A`) cites concrete `file:line`, config keys, or command output.
- **Automatic secret redaction**: never prints full API keys, tokens, or private keys in reports.
- **Clear prioritization**: findings are labeled **`P0`–`P3`**, ending with a focused top-urgency action plan.

## Usage Modes

| Command | Description |
| --- | --- |
| `/prelaunch` | Full read-only 43-point audit (security + UI design) of the current workspace |
| `/prelaunch <path>` | Audit a specific subdirectory or repository path |
| `/prelaunch --quick` | Fast pass focused on `P0`/`P1` launch blockers |
| `/prelaunch --security` | Audit security & technical readiness only (Group A–E, items `1–31`) |
| `/prelaunch --ui` | Audit UI design, responsiveness & visual craft only (Group F, items `32–43`) |
| `/prelaunch --fix` | Full audit first, then apply safe fixes after user confirmation |

## The 43-Point Checklist

### A. Identity, Authentication & Access Control (`1–7`)
1. Proper authentication
2. Hash passwords
3. Lock down admin routes
4. Enforce object-level authorization (IDOR / BOLA)
5. Secure session cookies
6. Add CSRF protection
7. Make password reset links expire

### B. Secrets, Configuration & Data Exposure (`8–14`)
8. Hide API keys (no keys in frontend)
9. Secure your database
10. Validate environment variables & `.gitignore`
11. Disable production debug mode & source maps
12. Block `/.git`, `.env`, backups & exposed files
13. Scan Git history for leaked secrets
14. List compromised keys for revocation & rotation

### C. Input, Output & Business Logic (`15–21`)
15. Validate forms server-side
16. Protect against XSS (Cross-Site Scripting)
17. Use parameterized queries
18. Protect against SSRF, Open Redirect & Path Traversal
19. Restrict file upload types + sizes
20. Verify prices, payments & race conditions
21. Audit JWT & cryptography configuration

### D. Transport, Headers & Runtime Hardening (`22–26`)
22. Enforce HTTPS & TLS verification
23. Log + monitor suspicious activity
24. Add rate limiting
25. Restrict CORS settings
26. Add security headers (including HSTS & CSP)

### E. Supply Chain, Anti-Cloning & Package Hygiene (`27–31`)
27. Audit vulnerable dependencies
28. Audit unused packages
29. Keep private repos & preview deployments protected
30. Disable folder listings (directory indexing)
31. Check what each package ships

### F. UI Design, Responsiveness & Polish (`32–43`)
> For backend-only, API, or CLI projects with no user-facing UI, Group F is automatically marked `N/A`.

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

> Alongside these 43 controls, `/prelaunch` runs **Phase 3 (Test Like a Stranger)** for non-destructive verification and **Phase 4** to produce the structured report and urgent fix plan.

## Repository Structure

```text
.
├── .agents/
│   └── skills/
│       └── prelaunch/
│           ├── SKILL.md                      # Main instructions & 4-phase workflow
│           └── references/
│               ├── checks-catalog.md         # Search patterns & read-only commands for all 43 controls
│               └── report-template.md        # Report template + urgent priority section
├── README.md                                 # Documentation (Indonesian default)
└── README.en.md                              # Documentation (English)
```

## Installation

### 1. Per-Project (Workspace)
Copy `.agents/skills/prelaunch/` into your project root:

```text
<project-root>/.agents/skills/prelaunch/
```

### 2. Global (All Projects in Antigravity)
Copy `prelaunch/` to your global Antigravity skills directory:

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

Once installed, start a new session or invoke `/prelaunch` in any project.

## Severity & Launch Verdict

| Priority | Meaning |
| --- | --- |
| **`P0 — BLOCKER`** | Direct compromise, leaked live secret, data breach, or payment loss. Must fix before launch. |
| **`P1 — HIGH`** | High exploitability or major security gap. Strongly recommended before public traffic. |
| **`P2 — MEDIUM`** | Defense-in-depth gap. Fix within the first week after launch. |
| **`P3 — LOW`** | Hygiene and ongoing hardening improvements. |

- **`NO-GO`** — One or more `P0` issues exist (or a live secret requires rotation).
- **`GO WITH CONDITIONS`** — Zero `P0` issues, one or more `P1` issues or critical `MANUAL` checks pending.
- **`GO`** — Zero `P0` and zero `P1` issues (`P2`/`P3` only or all `PASS`).

## Security Note

This skill is designed strictly for defensive code and configuration audits. Checks that depend on live hosting consoles, DNS, TLS termination, WAF rules, or cloud database policies are marked `MANUAL` so you can verify them directly in the respective dashboard.

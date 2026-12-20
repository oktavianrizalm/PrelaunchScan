# Pre-Launch Security & Readiness Skill (`/prelaunch`)

[Versi Bahasa Indonesia](./README.md)

An AI Agent skill (built for Antigravity and compatible with the `SKILL.md` format) that runs a thorough **28-point security and readiness audit** before launching an application. Every report ends with a **launch verdict** (`NO-GO` / `GO WITH CONDITIONS` / `GO`) and a ranked list of the **most urgent fixes to tackle first**.

## Key Features

- **Simple trigger**: just type `/prelaunch` in your AI Agent chat.
- **Read-only by default**: never modifies code, removes packages, or rewrites Git history without explicit confirmation.
- **Evidence-driven**: every status (`PASS`, `FAIL`, `WARN`, `MANUAL`, `N/A`) cites concrete `file:line`, config keys, or command output.
- **Automatic secret redaction**: never prints full API keys, tokens, or private keys in reports.
- **Clear prioritization**: findings are labeled **`P0`–`P3`**, ending with a focused top-urgency action plan.

## Usage Modes

| Command | Description |
| --- | --- |
| `/prelaunch` | Full read-only 28-point audit of the current workspace |
| `/prelaunch <path>` | Audit a specific subdirectory or repository path |
| `/prelaunch --quick` | Fast pass focused on `P0`/`P1` launch blockers |
| `/prelaunch --fix` | Full audit first, then apply safe fixes after user confirmation |

## The 28-Point Checklist

### A. Identity, Authentication & Access Control
1. Proper authentication
5. Hash passwords
9. Lock down admin routes
15. Secure session cookies
16. Add CSRF protection
17. Make password reset links expire

### B. Secrets, Configuration & Data Exposure
2. Hide API keys
3. Secure your database
11. Check environment variables
20. Disable production debug mode
23. Check for exposed files
24. Scan Git history for leaked secrets
25. Revoke + replace compromised keys

### C. Input, Output & Business Logic
6. Validate forms server-side
7. Protect against XSS (Cross-Site Scripting)
10. Use parameterized queries
18. Restrict file upload types + sizes
19. Verify prices + payments

### D. Transport, Headers & Runtime Hardening
4. Enforce HTTPS
8. Log + monitor suspicious activity
12. Add rate limiting
13. Restrict CORS settings
14. Add security headers

### E. Supply Chain, Verification & Reporting
21. Update vulnerable dependencies
22. Remove unused packages
26. Run a thorough security review
27. Test the protections
28. Report of findings + fixes

## Repository Structure

```text
.
├── .agents/
│   └── skills/
│       └── prelaunch/
│           ├── SKILL.md                      # Main instructions & 4-phase workflow
│           └── references/
│               ├── checks-catalog.md         # Search patterns & read-only commands for all 28 checks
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

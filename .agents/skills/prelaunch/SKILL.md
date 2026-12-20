---
name: prelaunch
description: >-
  Run a comprehensive 28-point pre-launch security and readiness audit on an
  application before going live, ending with a prioritized list of the most
  urgent fixes. Triggered when the user types "/prelaunch" (optionally with
  arguments like a target path, "--quick", or "--fix"), or asks for a
  pre-launch security checklist / pemeriksaan keamanan sebelum launch aplikasi.
---

# Pre-Launch Security & Readiness Audit (`/prelaunch`)

Audit the target codebase/application against all **28 pre-launch checks**, verify protections with concrete evidence, and deliver an actionable report ending with the **most urgent fixes to resolve first**.

## Invocation Modes

- `/prelaunch` — Full 28-point read-only audit of the current workspace.
- `/prelaunch <path>` — Audit a specific subdirectory or repo path.
- `/prelaunch --quick` — Fast pass focused on `P0`/`P1` blockers (secrets, auth, DB, payment, exposed files, debug mode, git history, vulnerable deps). Still list all 28 items (mark skipped deep items as `MANUAL` / not inspected).
- `/prelaunch --fix` — Run the full audit first, present the report and urgent priority list, then apply safe fixes **after** user confirmation (never silently rotate keys, rewrite git history, or touch live production).

## Core Operating Rules

1. **Read-only by default**: Do not modify source code, delete packages, rewrite git history, or run destructive/offensive tests against live production URLs unless explicitly instructed.
2. **Evidence over speculation**: Every `PASS`, `FAIL`, or `WARN` must cite concrete evidence (`file:line`, config key, dependency name/version, or command output). Never report hypothetical flaws as confirmed failures.
3. **Redact secrets**: If you find a real API key, token, password, or private key, **never echo the full value** in your output or report. Show only the file, line, variable name, and a redacted preview (e.g., `sk_live_****...9a2f`).
4. **Honest scope**: Items that depend on external hosting/dashboard state (TLS certificates, DNS, WAF, cloud IAM, live DB rules, revoked keys) should be marked `MANUAL` with exact steps for the user to verify.

## Workflow

### Phase 1: Discover Stack & Attack Surface

Quickly map the project before checking individual items:
- Read root manifests (`package.json`, `pyproject.toml`, `requirements.txt`, `go.mod`, `composer.json`, `Cargo.toml`, `Gemfile`, etc.).
- Identify framework (Next.js, Express, Django, FastAPI, Laravel, Rails, Go, etc.), database/ORM, auth mechanism, payment SDK (Stripe, Midtrans, Xendit, Paddle, etc.), file upload handler, deployment config (`Dockerfile`, `vercel.json`, `wrangler.*`, `netlify.toml`, `.github/workflows/`), and `.gitignore`.
- Check if the workspace is a git repository (`git rev-parse --is-inside-work-tree`) so Check #24 can run safely.

### Phase 2: Execute All 28 Checks

Read [checks-catalog.md](./references/checks-catalog.md) for concrete search patterns, commands, and stack-specific red flags.

Evaluate **every** item below and assign one status:
- `PASS` — Verified protected with evidence.
- `FAIL` — Confirmed missing, broken, or misconfigured (cite `file:line` or command output).
- `WARN` — Partially implemented, weak default, or risky pattern needing hardening.
- `N/A` — Feature does not exist in this app (state why briefly, e.g., "No file upload endpoint").
- `MANUAL` — Requires checking live hosting/cloud/dashboard or manual confirmation.

#### Group A — Identity, Authentication & Access Control
1. **Proper authentication** — Enforce auth on every non-public route/API; verify tokens server-side; avoid spoofable client headers.
5. **Hash passwords** — Use `argon2id`, `scrypt`, or `bcrypt` (cost >= 10); reject plaintext, MD5, SHA-1, or unsalted SHA-256.
9. **Lock down admin routes** — Require strict server-side role/permission checks on all admin endpoints/pages, never just hidden UI or client-side checks.
15. **Secure session cookies** — Set `HttpOnly`, `Secure`, `SameSite=Lax|Strict`, short/appropriate `Max-Age`, and regenerate session ID on login/privilege change.
16. **Add CSRF protection** — Protect cookie-authenticated state-changing requests (`POST`/`PUT`/`PATCH`/`DELETE`) with CSRF tokens, `SameSite`, and/or `Origin`/`Referer` validation.
17. **Make password reset links expire** — Use CSPRNG one-time tokens, short TTL (e.g., 15–60 min), hash stored tokens, invalidate after use, and avoid user enumeration.

#### Group B — Secrets, Configuration & Data Exposure
2. **Hide API keys** — Keep private keys server-side only; never expose secrets via `NEXT_PUBLIC_*`, `VITE_*`, `REACT_APP_*`, mobile bundles, or hardcoded strings.
3. **Secure your database** — Enforce least-privilege DB credentials, TLS connections, network restrictions, and Row Level Security (RLS) / tenant scoping where applicable (e.g., Supabase/Firebase/Postgres).
11. **Check environment variables** — Validate required env vars at startup; ensure `.env*` files are gitignored; keep `.env.example` free of real values; check separate prod vs dev configs.
20. **Disable production debug mode** — Ensure `DEBUG=false`, `APP_DEBUG=false`, `NODE_ENV=production`, no verbose stack traces, no dev error pages, no exposed profiling/Swagger/GraphQL playground in prod unless protected.
23. **Check for exposed files** — Block public serving of `.env`, `.git`, `.sql`, backups, `.log`, `.DS_Store`, source maps (`*.js.map`), private keys, or internal docs in `public/` / static directories.
24. **Scan Git history for leaked secrets** — Inspect commit history using `gitleaks`/`trufflehog` (if installed) or safe `git log` pattern search for keys, tokens, credentials, and previously committed `.env` files.
25. **Revoke + replace compromised keys** — For **every** real secret found in code, frontend bundles, public assets, or git history, list it for immediate rotation/revocation (deleting the line from git is NOT enough).

#### Group C — Input, Output & Business Logic
6. **Validate forms server-side** — Validate and sanitize all request bodies, query params, and path params on the server with strict schemas (Zod/Joi/Pydantic/etc.); never trust client-side validation alone.
7. **Protect against XSS (Cross-Site Scripting)** — Escape/encode untrusted output; audit `dangerouslySetInnerHTML`, `innerHTML`, `v-html`, `{@html}`, `document.write`, `|safe`, `raw()`; check DOM sanitization (e.g., DOMPurify).
10. **Use parameterized queries** — Eliminate SQL/NoSQL/command string concatenation or interpolation; audit `$queryRawUnsafe`, `execute(f"...")`, raw ORM fragments, and shell exec calls.
18. **Restrict file upload types + sizes** — Enforce allowlist of MIME + extension + magic bytes, max file size, randomized server-generated filenames, safe storage outside webroot, and non-executable serving.
19. **Verify prices + payments** — Recompute prices, discounts, taxes, and totals server-side from authoritative DB records; verify webhook HMAC signatures; enforce idempotency and handle currency/rounding/negative quantities.

#### Group D — Transport, Headers & Runtime Hardening
4. **Enforce HTTPS** — Redirect HTTP -> HTTPS, configure HSTS (`Strict-Transport-Security`), avoid mixed content and `http://` external API/webhook URLs in production configs.
8. **Log + monitor suspicious activity** — Log auth failures, admin actions, permission denials, payment events, and unexpected errors with structured logging; ensure secrets/PII are not logged; check alerting/monitoring integration (e.g., Sentry).
12. **Add rate limiting** — Apply rate limiting/throttling to login, signup, password reset, OTP, AI/expensive endpoints, webhooks, and public APIs (prefer shared store like Redis for multi-instance deploys).
13. **Restrict CORS settings** — Avoid `Access-Control-Allow-Origin: *` with credentials, blind origin reflection, or overly broad regexes; explicitly allowlist trusted origins, methods, and headers.
14. **Add security headers** — Configure `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options` / `frame-ancestors`, `Referrer-Policy`, `Permissions-Policy`, and `Strict-Transport-Security`.

#### Group E — Supply Chain, Verification & Reporting
21. **Update vulnerable dependencies** — Run the ecosystem's read-only audit command (`npm audit`, `pnpm audit`, `pip-audit`, `composer audit`, `govulncheck`, `cargo audit`, etc.) and highlight High/Critical CVEs.
22. **Remove unused packages** — Check for dead/unused dependencies (e.g., `depcheck`/`knip` or manifest vs import comparison) that widen the attack surface and bundle size.
26. **Run a thorough security review** — Check for cross-cutting flaws not caught above: IDOR/BOLA (missing ownership checks), SSRF, open redirects, path traversal, mass assignment, race conditions (TOCTOU on coupons/balances), and weak crypto/JWT config (`alg: none`, hardcoded secret, missing `exp`).
27. **Test the protections** — Run existing automated tests/build checks and, where safe (local/unit/static), verify key guards (unauthenticated access returns 401/403, invalid input returns 400/422, expired reset token rejected, oversized upload rejected). Clearly distinguish **tested locally** vs **needs staging/live verification**.
28. **Report of findings + fixes** — Compile the complete structured report using [report-template.md](./references/report-template.md), including exact locations, fix snippets/commands, and the final urgent priority list.

### Phase 3: Score Urgency & Determine Launch Verdict

Assign every `FAIL` and `WARN` finding an urgency tier:
- **`P0 — BLOCKER`** — Direct compromise, data breach, payment loss, or exposed live secret (e.g., leaked live keys in repo/git, unauth admin routes, SQLi/RCE, client-trusted payment amounts, plaintext passwords, disabled auth/RLS on sensitive data). **Must fix before launch.**
- **`P1 — TINGGI`** — High-risk exploitability or major compliance/security gap (e.g., missing CSRF on cookie auth, XSS, missing rate limit on auth/OTP, CORS wildcard + credentials, missing password reset expiry, unrestricted file upload, High/Critical reachable CVE, production debug mode on). **Strongly recommended before public traffic.**
- **`P2 — SEDANG`** — Meaningful defense-in-depth gap (e.g., missing CSP/security headers, incomplete cookie flags, unused dependencies, weak logging/alerting, non-expiring non-critical tokens). **Fix in the first week after launch.**
- **`P3 — RENDAH`** — Hygiene & hardening improvements (e.g., minor low-severity transitive dep, tightening header directives, documentation cleanup). **Backlog.**

Compute **Launch Verdict**:
- **`NO-GO`** — Any `P0` issue exists (or a critical secret requires rotation).
- **`GO WITH CONDITIONS`** — Zero `P0` issues, one or more `P1` issues or critical `MANUAL` checks pending.
- **`GO`** — Zero `P0` and zero `P1` issues (only `P2`/`P3` or all `PASS`).

### Phase 4: Deliver Report & Urgent Action Plan

Follow [report-template.md](./references/report-template.md) strictly.
- Match the user's language (Indonesian when invoked in Indonesian, English when invoked in English).
- **Always end the report with `Rekomendasi Perbaikan Paling Mendesak` (Most Urgent Fixes First)** — a concise, ranked Top 3–5 action list ordered by `Urgency (P0 → P1) × Blast Radius × Ease of Fix`, telling the user **what to fix first, why it matters, exact file/location, and estimated effort** so they can act immediately.
- Never claim a finding is fixed unless you actually applied and re-verified the fix.

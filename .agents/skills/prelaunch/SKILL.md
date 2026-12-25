---
name: prelaunch
description: >-
  Run a comprehensive 43-point pre-launch security, anti-cloning, UI design, and
  readiness audit on an application before going live, ending with a
  prioritized list of the most urgent fixes. Triggered when the user types
  "/prelaunch" (optionally with arguments like a target path, "--quick",
  "--security", "--ui", or "--fix"), or asks for a pre-launch security/UI
  checklist / pemeriksaan keamanan & UI sebelum launch aplikasi.
---

# Pre-Launch Security, UI & Readiness Audit (`/prelaunch`)

Audit the target codebase/application against all **43 pre-launch controls** (31 security/readiness + 12 UI design/UX/visual craft), verify protections with non-destructive stranger testing, and deliver an actionable report ending with the **most urgent fixes to resolve first**.

## Invocation Modes

- `/prelaunch` — Full 43-point read-only audit (security + UI design) of the current workspace.
- `/prelaunch <path>` — Audit a specific subdirectory or repo path.
- `/prelaunch --quick` — Fast pass focused on `P0`/`P1` blockers (secrets, auth, DB, payment, exposed files, source maps, debug mode, git history, vulnerable deps, and critical UI blockers). Still list all 43 items (mark skipped deep items as `MANUAL` / not inspected).
- `/prelaunch --security` — Audit security & technical readiness only (Group A–E, items `1–31`).
- `/prelaunch --ui` — Audit UI design, responsiveness & visual craft only (Group F, items `32–43`).
- `/prelaunch --fix` — Run the full audit first, present the report and urgent priority list, then apply safe fixes **after** user confirmation (never silently rotate keys, rewrite git history, or touch live production).

## Core Operating Rules

1. **Read-only by default**: Never modify source code, update/uninstall packages, rotate keys, rewrite git history, or run destructive/offensive tests against live production URLs unless explicitly instructed (e.g., `/prelaunch --fix` after confirmation).
2. **Evidence over speculation**: Every `PASS`, `FAIL`, or `WARN` must cite concrete evidence (`file:line`, config key, dependency name/version, or command output). Never report hypothetical flaws as confirmed failures.
3. **Redact secrets**: If you find a real API key, token, password, or private key, **never echo the full value** in your output or report. Show only the file, line, variable name, and a redacted preview (e.g., `sk_live_****...9a2f`).
4. **Honest scope**: Items that depend on external hosting/dashboard state (TLS certificates, DNS, WAF, cloud IAM, live DB rules, revoked keys) should be marked `MANUAL` with exact steps for the user to verify.

## Workflow

### Phase 1: Discover Stack & Attack Surface

Quickly map the project before checking individual items:
- Read root manifests (`package.json`, `pyproject.toml`, `requirements.txt`, `go.mod`, `composer.json`, `Cargo.toml`, `Gemfile`, etc.).
- Identify framework (Next.js, Express, Django, FastAPI, Laravel, Rails, Go, etc.), UI/styling stack (Tailwind CSS, CSS Modules, styled-components, component library, or backend/API/CLI-only), database/ORM, auth mechanism, payment SDK (Stripe, Midtrans, Xendit, Paddle, etc.), file upload handler, deployment config (`Dockerfile`, `vercel.json`, `wrangler.*`, `netlify.toml`, `.github/workflows/`), and `.gitignore`.
- Check if the workspace is a git repository (`git rev-parse --is-inside-work-tree`) so Check #13 can run safely.

### Phase 2: Audit All 43 Controls

Read [checks-catalog.md](./references/checks-catalog.md) for concrete search patterns, commands, and stack-specific red flags.

Evaluate **every** item (`1–43`) and assign one status:
- `PASS` — Verified protected with evidence.
- `FAIL` — Confirmed missing, broken, or misconfigured (cite `file:line` or command output).
- `WARN` — Partially implemented, weak default, or risky pattern needing hardening.
- `N/A` — Feature or requirement does not apply to this project (state why briefly, e.g., "No file upload endpoint" or "Intentionally open-source repository").
- `MANUAL` — Requires checking live hosting/cloud/dashboard or manual confirmation.

#### Group A — Identity, Authentication & Access Control
1. **Proper authentication** — Enforce auth on every non-public route/API; verify sessions/tokens server-side; avoid spoofable client headers (`x-user-id`, `req.body.userId`).
2. **Hash passwords** — Use `argon2id`, `scrypt`, or `bcrypt` (cost >= 10); reject plaintext, MD5, SHA-1, or unsalted SHA-256.
3. **Lock down admin routes** — Require strict server-side role/permission checks on all admin endpoints/pages, never just hidden UI or client-side checks.
4. **Enforce object-level authorization (IDOR / BOLA)** — Verify ownership or tenant scoping on every resource endpoint (`/orders/:id`, `/users/:id`, `/documents/:id`).
5. **Secure session cookies** — Set `HttpOnly`, `Secure`, `SameSite=Lax|Strict`, appropriate `Max-Age`, and regenerate session ID on login/privilege change.
6. **Add CSRF protection** — Protect cookie-authenticated state-changing requests (`POST`/`PUT`/`PATCH`/`DELETE`) with CSRF tokens, `SameSite`, and/or `Origin`/`Referer` validation.
7. **Make password reset links expire** — Use CSPRNG one-time tokens, short TTL (15–60 min), hash stored tokens, invalidate after use, and avoid user enumeration.

#### Group B — Secrets, Configuration & Data Exposure
8. **Hide API keys (no keys in frontend)** — Keep private keys server-side only; never expose secrets via `NEXT_PUBLIC_*`, `VITE_*`, `REACT_APP_*`, client bundles (`dist/`, `.next/static/`), or hardcoded strings.
9. **Secure your database** — Enforce least-privilege DB credentials, TLS connections, network restrictions, and Row Level Security (RLS) / tenant policies where applicable.
10. **Validate environment variables & `.gitignore`** — Validate required env vars at startup (no insecure dev fallbacks); ensure `.env*` files are gitignored and `.env.example` contains placeholders only.
11. **Disable production debug mode & source maps** — Ensure `DEBUG=false`, `APP_DEBUG=false`, `NODE_ENV=production`, **source maps off in live builds** (`sourcemap: false`, `productionBrowserSourceMaps: false`, no `*.js.map` emitted), no verbose stack traces, and no exposed Swagger/GraphQL playground/profiler in prod.
12. **Block `/.git`, `.env`, backups & exposed files** — Block public serving of `.git/`, `.env*`, backups (`.bak`, `.old`, `.sql`, `.zip`, `.tar.gz`, `.swp`), `.log`, `.DS_Store`, and private keys at web-server/CDN/Docker level, and keep them out of `public/` / `dist/`.
13. **Scan Git history for leaked secrets** — Inspect commit history using `gitleaks`/`trufflehog` (if installed) or safe `git log` pattern searches for keys, tokens, credentials, and previously committed `.env` files.
14. **List compromised keys for revocation & rotation** — For **every** real secret found in code, frontend bundles, or git history (or dev keys reused for prod), list it for immediate revocation and rotation with new keys (deleting from HEAD is NOT enough).

#### Group C — Input, Output & Business Logic
15. **Validate forms server-side** — Validate and sanitize all request bodies, query params, and path params on the server with strict schemas (Zod/Joi/Pydantic/etc.); prevent mass assignment.
16. **Protect against XSS (Cross-Site Scripting)** — Escape/encode untrusted output; audit `dangerouslySetInnerHTML`, `innerHTML`, `v-html`, `{@html}`, `document.write`, `|safe`, `raw()`; check DOM sanitization (e.g., DOMPurify).
17. **Use parameterized queries** — Eliminate SQL/NoSQL/command string concatenation or interpolation; audit `$queryRawUnsafe`, `execute(f"...")`, raw ORM fragments, and shell exec calls.
18. **Protect against SSRF, Open Redirect & Path Traversal** — Block private/metadata IPs on server-side URL fetches, allowlist redirect targets (`?next=`, `?redirect=`), and sanitize paths before `fs`/`open` calls.
19. **Restrict file upload types + sizes** — Enforce allowlist of MIME + extension + magic bytes, max file size, randomized server-generated filenames, safe storage outside webroot, and non-executable serving.
20. **Verify prices, payments & race conditions** — Recompute prices, discounts, taxes, and totals server-side from authoritative DB records; verify webhook HMAC signatures; enforce idempotency and atomic DB transactions/locks for balances and coupons (TOCTOU).
21. **Audit JWT & cryptography configuration** — Verify strong signing algorithms (reject `alg: none` and weak/hardcoded secrets), enforce `exp`/`iss`/`aud`, and use CSPRNG for security-sensitive tokens.

#### Group D — Transport, Headers & Runtime Hardening
22. **Enforce HTTPS & TLS verification** — Redirect HTTP -> HTTPS, avoid mixed content and `http://` external API/webhook URLs in production configs, and never disable TLS certificate verification (`rejectUnauthorized: false`, `verify=False`).
23. **Log + monitor suspicious activity** — Log auth failures, admin actions, permission denials, payment events, and unexpected errors with structured logging; ensure secrets/PII are not logged; check alerting/monitoring integration (e.g., Sentry).
24. **Add rate limiting** — Apply rate limiting/throttling to login, signup, password reset, OTP, AI/expensive endpoints, webhooks, and public APIs (prefer shared store like Redis for multi-instance deploys).
25. **Restrict CORS settings** — Avoid `Access-Control-Allow-Origin: *` with credentials, blind origin reflection, or overly broad regexes; explicitly allowlist trusted origins, methods, and headers.
26. **Add security headers (including HSTS & CSP)** — Configure `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options` / `frame-ancestors`, `Referrer-Policy`, and `Permissions-Policy`.

#### Group E — Supply Chain, Anti-Cloning & Package Hygiene
27. **Audit vulnerable dependencies** — Run the ecosystem's read-only audit command (`npm audit`, `pnpm audit`, `pip-audit`, `composer audit`, `govulncheck`, `cargo audit`, etc.) and flag reachable High/Critical CVEs for update.
28. **Audit unused packages** — Check for dead/unused dependencies (static import comparison or `depcheck`/`knip` if installed) that widen the attack surface and bundle size.
29. **Keep private repos & preview deployments protected** — Verify private repository visibility (mark `N/A` if intentionally open-source) and ensure preview/staging deployments (Vercel Preview, Netlify Deploy Preview, Cloudflare Pages) require authentication/access control.
30. **Disable folder listings (directory indexing)** — Ensure directory auto-indexing is off across web servers, frameworks, and storage buckets (`autoindex off;` in Nginx, `Options -Indexes` in Apache, no `serve-index` in Express, S3/R2/GCS public listing disabled).
31. **Check what each package ships** — For publishable packages, audit `package.json` (`files`, `.npmignore`) and `npm pack --dry-run`; for web apps, inspect production build output (`dist/`, `.next/`, `build/`) to ensure no internal source, tests, `.env`, or unintended assets are shipped.

#### Group F — UI Design, Responsiveness & Polish (Mark `N/A` for Backend/API/CLI-only projects)
32. **Responsive layout, `svh` & no horizontal overflow** — Ensure nothing scrolls sideways across mobile (`375px`), tablet (`768px`), and desktop (`1280px+`); use `svh` (`100svh`/`h-svh`, not `100vh`/`h-screen`) for full-screen mobile sections so address bars don't clip content.
33. **Visual hierarchy, alignment lines & typography** — Use fewer alignment lines across the layout; make highlights stick out; avoid thin small text (light weights `< 400` at small sizes `<= 13px`); keep type scale, line-height, and spacing consistent.
34. **Color contrast, same hue & theme consistency** — Ensure text and icon contrast meets WCAG AA (`>= 4.5:1` normal text, `>= 3:1` large text/UI), keep neutral shades in the same hue, and verify Light/Dark mode legibility.
35. **Interactive states, one-line buttons & focus ring** — Keep buttons on one line (`whitespace-nowrap`/concise labels), keep the focus ring (`focus-visible`), and verify `hover`, `active`, `disabled`, and async loading states.
36. **Empty, loading & error states** — Provide clear UI for empty data (with helpful CTA), loading states (skeleton/spinner), recoverable error states (friendly message + retry), and custom `404`/`500` pages.
37. **Form UX, urgency in words & clean copy** — Pair inputs with visible labels, show inline validation near fields, use proper input types, write active copy with urgency in words for CTAs/errors, and remove all *lorem ipsum* or dev placeholders.
38. **Assets, images, icons & media polish** — Ensure no broken images (`404`), stable dimensions/aspect ratios (preventing CLS), descriptive `alt` text, favicon/app icons configured, and consistent icon styles.
39. **Accessibility (a11y) & semantic HTML** — Use semantic elements (`<main>`, `<nav>`, `<button>` instead of `<div onClick>`), `aria-label` on icon-only controls, logical heading hierarchy (`h1` -> `h2`), and working keyboard navigation (`Tab`/`Esc`).
40. **Meta tags, OG preview & render readiness** — Configure meta tags + preview image (`<title>`, `meta description`, `og:title`, `og:description`, `og:image`), and avoid unoptimized/oversized render-blocking assets.
41. **Design system & token adherence** — Use the project's design system, theme tokens, and shared primitives for colors, spacing, radius, and typography rather than hardcoded magic values.
42. **Smooth motion & GPU-composited (`>= 24fps`)** — Ensure animations run smoothly (`>= 24fps`, targeting 60fps) by animating `transform`/`opacity` instead of layout-triggering properties (`width`, `height`, `top`, `left`), and respect `prefers-reduced-motion`.
43. **CSS & typographic craft (shadows, gradients, code, quotes)** — Tint shadows on colored surfaces (no muddy black shadows), use eased gradients (no harsh banding), fade overlaps as a group (`isolation: isolate` / wrapper opacity), use slashed zeros in code (`slashed-zero tabular-nums`), and hang the quote marks on editorial blockquotes.

### Phase 3: Test Protections (Test Like a Stranger)

Run available non-destructive verification in the workspace (build, typecheck, lint, existing tests) and, when a local/staging server is reachable, probe from an unauthenticated stranger / low-privilege perspective:
- Probe `/.git/HEAD`, `/.env`, `/backup.zip`, `/*.js.map`, and directory URLs (`/assets/`, `/uploads/`) to confirm `403`/`404` and no folder listing.
- Send unauthenticated requests to protected/admin API routes to confirm `401`/`403` (never `200` with data).
- Test cross-user/IDOR access and malformed input (`400`/`422` without stack traces).
- For UI projects, check rendered pages (if a dev server/browser tool is available) for console/runtime errors, broken assets, mobile overflow, and interactive states; mark live visual checks as `MANUAL` when no browser is attached.
- Clearly distinguish **tested locally** vs **needs staging/live verification** in the report.

### Phase 4: Score Urgency, Determine Verdict & Deliver Report

Assign every `FAIL` and `WARN` finding an urgency tier:
- **`P0 — BLOCKER`** — Direct compromise, data breach, payment loss, exposed live secret, or UI crash/overlap that completely blocks a core user flow (e.g., leaked live keys in repo/git, unauth admin routes, SQLi/RCE, client-trusted payment amounts, plaintext passwords, disabled auth/RLS on sensitive data, blank screen on main route). **Must fix before launch.**
- **`P1 — TINGGI`** — High-risk exploitability, major security gap, or severe launch-blocking UX defect (e.g., missing CSRF on cookie auth, XSS, IDOR, SSRF, missing rate limit on auth/OTP, CORS wildcard + credentials, missing password reset expiry, unrestricted file upload, High/Critical reachable CVE, production debug mode/source maps on, severe mobile layout breakage, *lorem ipsum*/dummy copy in public pages, forms without error/loading feedback). **Strongly recommended before public traffic.**
- **`P2 — SEDANG`** — Meaningful defense-in-depth or UX polish gap (e.g., missing CSP/security headers, incomplete cookie flags, unused dependencies, weak logging/alerting, missing `focus-visible`, plain empty states, missing OG tags/favicon, minor contrast issues). **Fix in the first week after launch.**
- **`P3 — RENDAH`** — Hygiene, hardening & visual refinement (e.g., minor low-severity transitive dep, tightening header directives, minor spacing/icon inconsistency, documentation cleanup). **Backlog.**

Compute **Launch Verdict**:
- **`NO-GO`** — Any `P0` issue exists (or a critical secret requires rotation).
- **`GO WITH CONDITIONS`** — Zero `P0` issues, one or more `P1` issues or critical `MANUAL` checks pending.
- **`GO`** — Zero `P0` and zero `P1` issues (only `P2`/`P3` or all `PASS`).

Deliver the complete report following [report-template.md](./references/report-template.md) strictly:
- Match the user's language (Indonesian when invoked in Indonesian, English when invoked in English).
- **Always end the report with `Rekomendasi Perbaikan Paling Mendesak` (Most Urgent Fixes First)** — a concise, ranked Top 3–5 action list ordered by `Urgency (P0 -> P1) x Blast Radius x Ease of Fix`, telling the user **what to fix first, why it matters, exact file/location, and estimated effort**.
- Never claim a finding is fixed unless you actually applied and re-verified the fix.

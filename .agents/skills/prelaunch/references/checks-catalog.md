# Pre-Launch 28-Point Inspection Catalog

Quick reference of concrete patterns, files, and read-only commands for each of the 28 `/prelaunch` checks. Adapt patterns to the detected stack.

> Always run **read-only** commands during audit mode. Never print full secret values in output or reports.

---

### 1. Proper authentication
- **Look for**: Protected routes/API handlers missing auth middleware/session checks; trust in client-supplied `userId`, `x-user-id`, `email`, or `role` headers/body fields; JWT verification using `decode()` instead of `verify()`, missing `exp`/`iss`/`aud`, or accepting `alg: none`.
- **Patterns**: `jwt.decode(`, `alg.*none`, `req.body.userId`, `req.headers['x-user`, middleware matchers excluding `/api/` accidentally.
- **Stack notes**:
  - Next.js: verify auth inside **every** Route Handler / Server Action (do not rely on `middleware.ts` alone).
  - Express/Fastify: inspect router registration order (`app.use(auth)` after routes).
  - Django/DRF: check `DEFAULT_PERMISSION_CLASSES` and `@permission_classes([AllowAny])`.
  - Laravel: inspect `routes/api.php` & `routes/web.php` for missing `auth`/`auth:sanctum` middleware.

### 2. Hide API keys
- **Look for**: Hardcoded API keys/tokens in source or frontend code; private keys prefixed with public bundler prefixes (`NEXT_PUBLIC_`, `VITE_`, `REACT_APP_`, `NUXT_PUBLIC_`, `EXPO_PUBLIC_`).
- **Patterns**: `sk_live_`, `sk_test_`, `AIza`, `AKIA[0-9A-Z]{16}`, `ghp_`, `github_pat_`, `xox[baprs]-`, `-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----`, `SUPABASE_SERVICE_ROLE`, `FIREBASE_PRIVATE_KEY`, `DATABASE_URL=`.

### 3. Secure your database
- **Look for**:
  - DB URLs with weak/default creds (`root:root`, `postgres:postgres`), `sslmode=disable`, or `0.0.0.0/0` binding in Docker/compose.
  - Supabase: tables without Row Level Security (RLS) or policies with `USING (true)` on sensitive tables; `service_role` key used in client code.
  - Firebase/Firestore: `allow read, write: if true;`.
  - MongoDB: missing auth or exposed port `27017`.
  - SQL: missing tenant/owner scoping (`WHERE id = ?` without `AND user_id = ?`).

### 4. Enforce HTTPS
- **Look for**: Hardcoded `http://` URLs in prod config/API clients/callbacks; missing HTTP→HTTPS redirect in reverse proxy/server config; missing `Strict-Transport-Security`; `rejectUnauthorized: false` or `verify=False` disabling TLS verification.
- **Patterns**: `rejectUnauthorized\s*:\s*false`, `NODE_TLS_REJECT_UNAUTHORIZED.*0`, `verify\s*=\s*False`, `InsecureSkipVerify\s*:\s*true`.

### 5. Hash passwords
- **Look for**: Plaintext password comparisons (`user.password === password`), weak/fast hashes (`md5`, `sha1`, `sha256`), low bcrypt rounds (`< 10`), missing salt, or passwords logged in request bodies.
- **Good**: `argon2` (`argon2id`), `scrypt`, `bcrypt`/`bcryptjs` (cost >= 10), Django/Laravel default password hashers.

### 6. Validate forms server-side
- **Look for**: Direct pass-through of `req.body` into DB `create`/`update` (mass assignment), missing schema validation (`zod`, `joi`, `yup`, `valibot`, `pydantic`, `marshmallow`, FormRequest, `go-playground/validator`), validation only in frontend components.
- **Check**: Numeric bounds (negative values, huge numbers), string lengths, email/URL format, enum allowlists, required fields.

### 7. Protect against XSS (Cross-Site Scripting)
- **Patterns**:
  - React/Next.js: `dangerouslySetInnerHTML`, `href={userUrl}` (`javascript:` URI risk), `eval(`, `new Function(`.
  - DOM/JS: `innerHTML`, `outerHTML`, `document.write(`, `insertAdjacentHTML(`.
  - Vue/Svelte: `v-html`, `{@html`.
  - Python/PHP/Templates: `|safe`, `mark_safe(`, `Markup(`, `{!!`, `echo $_GET`, `template.HTML(`.
- **Check**: Is untrusted HTML sanitized with a maintained sanitizer (e.g., `DOMPurify`, `bleach`) and URL schemes allowlisted (`http:`, `https:`)?

### 8. Log + monitor suspicious activity
- **Look for**: Error tracking/monitoring (Sentry, Datadog, OpenTelemetry, etc.); structured logging of auth failures, password resets, admin actions, 401/403 spikes, payment failures/webhooks.
- **Red flags**: Empty `catch {}` blocks swallowing security errors; logging `req.headers.authorization`, cookies, passwords, tokens, or full credit card/PII payloads.

### 9. Lock down admin routes
- **Look for**: Routes matching `/admin`, `/dashboard/admin`, `/internal`, `/staff`, `/api/admin`, `/manage`, `/backoffice`.
- **Verify**: Role/permission check runs **server-side** on every handler (including API endpoints, Server Actions, GraphQL resolvers), not just hiding nav links or checking `isAdmin` on the client. Ensure users cannot self-assign `role: "admin"` during signup or profile update.

### 10. Use parameterized queries
- **Patterns**:
  - JS/TS/Prisma: `$queryRawUnsafe`, `$executeRawUnsafe`, string interpolation in `.query(\`SELECT ...\${...}\`)`.
  - Python: `cursor.execute(f"...")`, `.execute("..." + ...)`, `.raw(f"...")`, `text(f"...")`.
  - PHP/Laravel: `DB::raw(`, `whereRaw(`, `orderByRaw(`, unescaped `mysqli_query`.
  - Go: `fmt.Sprintf("SELECT ...")` passed to `db.Query`.
  - Also check command injection (`exec(`, `spawn(..., { shell: true })`, `os.system(`, `subprocess.*shell=True`) and NoSQL operator injection (`$where`, unvalidated `$regex`, raw query objects).

### 11. Check environment variables
- **Verify**:
  - `.env`, `.env.local`, `.env.production` listed in `.gitignore` and NOT tracked in git (`git ls-files '*.env*'`).
  - `.env.example` exists with placeholder values only.
  - Required env vars validated at boot (e.g., Zod env schema, pydantic-settings) — fail fast, no silent insecure fallback like `process.env.JWT_SECRET || 'dev-secret'`.

### 12. Add rate limiting
- **Look for**: Rate limiter middleware/gateway on login, signup, forgot-password, OTP/MFA verification, contact/email forms, AI/LLM endpoints, file upload, search, and public APIs.
- **Check**: Multi-instance deployments using in-memory limiters (weak across replicas) vs Redis/Upstash/Cloudflare rate limiting; proper client IP handling behind proxies (`trust proxy`).

### 13. Restrict CORS settings
- **Patterns**: `Access-Control-Allow-Origin: *`, `cors()` with no options, `origin: true` (reflects any origin), `credentials: true` combined with wildcard or unanchored regex (`origin.includes('example.com')`).
- **Good**: Explicit allowlist of exact production origins + restricted methods & headers.

### 14. Add security headers
- **Check** (`next.config.*`, `helmet`, `vercel.json`, `_headers`, `nginx.conf`, middleware, framework settings):
  - `Content-Security-Policy`
  - `Strict-Transport-Security` (`max-age=31536000; includeSubDomains`)
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: DENY` or `SAMEORIGIN` (and/or CSP `frame-ancestors`)
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `Permissions-Policy`

### 15. Secure session cookies
- **Look for**: Cookie options in session/auth libraries (`res.cookie`, `cookies().set`, `SESSION_COOKIE_*`, `Set-Cookie`).
- **Verify**: `httpOnly: true`, `secure: true` (in prod), `sameSite: 'lax'` or `'strict'`, explicit `maxAge`/`expires`, scoped `path`/`domain`, and session regeneration on login/privilege change + proper invalidation on logout.

### 16. Add CSRF protection
- **Verify**:
  - If using cookie-based sessions: CSRF token middleware, Double Submit Cookie, framework built-in CSRF (Django `CsrfViewMiddleware`, Rails `protect_from_forgery`, Laravel `VerifyCsrfToken`), or strict `SameSite=Lax/Strict` + `Origin` header check for non-GET endpoints.
  - State-changing operations must **not** use `GET`.
  - Pure `Authorization: Bearer` header APIs (no ambient cookies) are generally lower CSRF risk — document clearly.

### 17. Make password reset links expire
- **Verify**:
  - Token generated with CSPRNG (`crypto.randomBytes(32)`, `secrets.token_urlsafe(32)`), not UUID v1/timestamp/`Math.random()`.
  - Stored hashed in DB with explicit `expiresAt` (15–60 min recommended).
  - Single-use: invalidated immediately after reset; old active sessions ideally revoked after password change.
  - Endpoint returns generic response regardless of whether email exists (prevents user enumeration).

### 18. Restrict file upload types + sizes
- **Verify**:
  - Explicit allowlist of MIME types + file extensions + magic-byte/content verification (never trust client `Content-Type` or filename extension alone).
  - Hard file size limit (server + proxy level).
  - Server-generated random filename (prevents path traversal like `../../shell.php`).
  - Stored in object storage (S3/R2/GCS) or outside executable webroot; block dangerous types (`.html`, `.svg` XSS if inline, `.php`, `.exe`, `.sh`).
  - Serve user uploads with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff` (or on a separate sandbox domain).

### 19. Verify prices + payments
- **Verify**:
  - Prices, discounts, coupons, taxes, shipping, and currency are computed **server-side** from authoritative DB records — never accept `amount`, `price`, `total`, or `isPaid` from client body.
  - Validate quantity > 0 (integer, reject negative/NaN/fraction exploits).
  - Verify payment webhook cryptographic signatures using the **raw request body** (e.g., `stripe.webhooks.constructEvent`, HMAC-SHA256 with timing-safe compare).
  - Enforce idempotency (processed webhook/order IDs) and handle race conditions on coupon/credit redemption.

### 20. Disable production debug mode
- **Patterns**: `DEBUG = True`, `APP_DEBUG=true`, `NODE_ENV !== 'production'`, `app.use(errorHandler())`, `sourceMap: true` in prod build, GraphQL `introspection: true` / Playground enabled in prod, unauthenticated `/docs`, `/swagger`, `/redoc`, `/actuator`, `/__debug__`, `/phpinfo.php`.

### 21. Update vulnerable dependencies
- **Read-only commands by stack** (run whichever match the repo):
  - Node: `npm audit --omit=dev` (or `pnpm audit --prod` / `yarn audit`)
  - Python: `pip-audit` (or `safety check`) if installed
  - PHP: `composer audit`
  - Go: `govulncheck ./...` if installed
  - Rust: `cargo audit` if installed
  - Ruby: `bundle-audit check` if installed
- Highlight `Critical` and `High` CVEs, especially reachable runtime dependencies (not just dev-only).

### 22. Remove unused packages
- **Check**: Compare manifest dependencies against actual imports, or run read-only tools if available (`npx --no-install depcheck`, `knip`, etc.). Avoid running `npx` downloads without asking; prefer static inspection when offline/tool missing.
- Flag suspicious/typosquatted, deprecated, or obviously unused heavy dependencies.

### 23. Check for exposed files
- **Look inside**: `public/`, `static/`, `dist/`, `build/`, `www/`, repo root.
- **Flag**: `.env*`, `.git/`, `*.sql`, `*.sqlite`, `*.db`, `*.bak`, `*.old`, `*.zip`, `*.tar.gz`, `*.log`, `*.pem`, `*.key`, `*.map` (source maps), `credentials.json`, `serviceAccount*.json`, `.DS_Store`, `phpinfo.php`, internal admin docs.
- Check web server / Dockerfile (`COPY . .` without `.dockerignore` leaking `.env`/`.git` into images).

### 24. Scan Git history for leaked secrets
- **Preferred** (if installed, read-only):
  - `gitleaks detect --source . --no-banner`
  - `trufflehog git file://. --only-verified` (or without `--only-verified`)
- **Fallback** (built-in `git`, read-only):
  - `git log --all --full-history --stat -- "*.env*" "*.pem" "*.key" "*serviceAccount*" "*credentials*"`
  - `git log --all -S "sk_live_" --oneline` (and similar high-signal prefixes: `AKIA`, `AIza`, `ghp_`, `PRIVATE KEY`)
- Always redact matched secret contents in output.

### 25. Revoke + replace compromised keys
- **Action rule**: Every real secret discovered in Check #2, #11, #23, or #24 MUST be listed here with:
  - Provider / key name (redacted)
  - Where it was exposed (current code / client bundle / git commit hash)
  - Exact revocation & rotation step (e.g., Stripe Dashboard → Roll key; AWS IAM → Deactivate & delete access key; GitHub → Revoke PAT)
  - Reminder that removing from HEAD does **not** invalidate a leaked key.

### 26. Run a thorough security review
- Cross-cutting manual logic checks beyond the standard 25:
  - **IDOR / BOLA**: Accessing `/api/orders/:id`, `/api/users/:id`, `/api/documents/:id` without verifying ownership or tenant ID.
  - **SSRF**: Server fetching user-supplied URLs (avatars, webhooks, PDF generators, link previews) without blocking private/loopback/metadata IPs (`169.254.169.254`, `127.0.0.1`, `10.0.0.0/8`, `192.168.0.0/16`).
  - **Open Redirect**: `?next=`, `?redirect=`, `?callbackUrl=` redirecting to arbitrary external URLs.
  - **Path Traversal**: User input joined directly into `fs.readFile`, `path.join`, `sendFile`, or `open()`.
  - **Race Conditions / TOCTOU**: Check-then-update balances, credits, coupons, or invites outside atomic DB transactions/locks.
  - **OAuth / SSO**: Missing `state` param, weak `redirect_uri` validation.

### 27. Test the protections
- Run non-destructive verification available in the workspace:
  - Build / typecheck / lint / existing unit & integration tests (report pass/fail summary).
  - If a local dev server or test suite is safe to run, verify:
    1. Unauthenticated request to protected/admin route returns `401`/`403`.
    2. Invalid/malformed input returns `400`/`422` without stack trace leak.
    3. Rate limiter / CSRF / CORS behavior matches config.
  - Never run active exploit payloads against production hosts. List staging/live tests the user should run manually.

### 28. Report of findings + fixes
- Populate [report-template.md](./report-template.md) cleanly.
- Ensure all 28 items appear in the summary checklist.
- Provide actionable fixes (code snippet, config diff, or exact command) for every `FAIL`/`WARN`.
- Finish with the ranked **Rekomendasi Perbaikan Paling Mendesak** (Top Urgent Fixes) section.

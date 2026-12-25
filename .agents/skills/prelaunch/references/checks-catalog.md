# Pre-Launch 43-Point Inspection Catalog

Quick reference of concrete patterns, files, and read-only commands for each of the 43 `/prelaunch` controls. Adapt patterns to the detected stack.

> Always run **read-only** commands during audit mode. Never print full secret values in output or reports.

---

### 1. Proper authentication
- **Look for**: Protected routes/API handlers missing auth middleware/session checks; trust in client-supplied `userId`, `x-user-id`, `email`, or `role` headers/body fields.
- **Patterns**: `req.body.userId`, `req.headers['x-user`, middleware matchers accidentally excluding `/api/`.
- **Stack notes**:
  - Next.js: verify auth inside **every** Route Handler / Server Action (do not rely on `middleware.ts` alone).
  - Express/Fastify: inspect router registration order (`app.use(auth)` after routes).
  - Django/DRF: check `DEFAULT_PERMISSION_CLASSES` and `@permission_classes([AllowAny])`.
  - Laravel: inspect `routes/api.php` & `routes/web.php` for missing `auth`/`auth:sanctum` middleware.

### 2. Hash passwords
- **Look for**: Plaintext password comparisons (`user.password === password`), weak/fast hashes (`md5`, `sha1`, `sha256`), low bcrypt rounds (`< 10`), missing salt, or passwords logged in request bodies.
- **Good**: `argon2` (`argon2id`), `scrypt`, `bcrypt`/`bcryptjs` (cost >= 10), Django/Laravel default password hashers.

### 3. Lock down admin routes
- **Look for**: Routes matching `/admin`, `/dashboard/admin`, `/internal`, `/staff`, `/api/admin`, `/manage`, `/backoffice`.
- **Verify**: Role/permission check runs **server-side** on every handler (including API endpoints, Server Actions, GraphQL resolvers), not just hiding nav links or checking `isAdmin` on the client. Ensure users cannot self-assign `role: "admin"` during signup or profile update.

### 4. Enforce object-level authorization (IDOR / BOLA)
- **Look for**: Resource endpoints (`/api/orders/:id`, `/api/users/:id`, `/api/documents/:id`) querying solely by `id` without checking `user_id` or `tenant_id` against the authenticated user.
- **Good**: `WHERE id = ? AND user_id = ?` or explicit ownership/policy checks before returning or mutating records.

### 5. Secure session cookies
- **Look for**: Cookie options in session/auth libraries (`res.cookie`, `cookies().set`, `SESSION_COOKIE_*`, `Set-Cookie`).
- **Verify**: `httpOnly: true`, `secure: true` (in prod), `sameSite: 'lax'` or `'strict'`, explicit `maxAge`/`expires`, scoped `path`/`domain`, and session regeneration on login/privilege change + proper invalidation on logout.

### 6. Add CSRF protection
- **Verify**:
  - If using cookie-based sessions: CSRF token middleware, Double Submit Cookie, framework built-in CSRF (Django `CsrfViewMiddleware`, Rails `protect_from_forgery`, Laravel `VerifyCsrfToken`), or strict `SameSite=Lax/Strict` + `Origin` header check for non-GET endpoints.
  - State-changing operations must **not** use `GET`.
  - Pure `Authorization: Bearer` header APIs (no ambient cookies) are lower CSRF risk — document clearly.

### 7. Make password reset links expire
- **Verify**:
  - Token generated with CSPRNG (`crypto.randomBytes(32)`, `secrets.token_urlsafe(32)`), not UUID v1/timestamp/`Math.random()`.
  - Stored hashed in DB with explicit `expiresAt` (15–60 min recommended).
  - Single-use: invalidated immediately after reset; old active sessions ideally revoked after password change.
  - Endpoint returns generic response regardless of whether email exists (prevents user enumeration).

### 8. Hide API keys (no keys in frontend)
- **Look for**: Hardcoded API keys/tokens in source or frontend code; private keys prefixed with public bundler prefixes (`NEXT_PUBLIC_`, `VITE_`, `REACT_APP_`, `NUXT_PUBLIC_`, `EXPO_PUBLIC_`); secrets bundled into `dist/`, `build/`, or `.next/static/`.
- **Patterns**: `sk_live_`, `sk_test_`, `AIza`, `AKIA[0-9A-Z]{16}`, `ghp_`, `github_pat_`, `xox[baprs]-`, `-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----`, `SUPABASE_SERVICE_ROLE`, `FIREBASE_PRIVATE_KEY`, `DATABASE_URL=`.

### 9. Secure your database
- **Look for**:
  - DB URLs with weak/default creds (`root:root`, `postgres:postgres`), `sslmode=disable`, or `0.0.0.0/0` binding in Docker/compose.
  - Supabase: tables without Row Level Security (RLS) or policies with `USING (true)` on sensitive tables; `service_role` key used in client code.
  - Firebase/Firestore: `allow read, write: if true;`.
  - MongoDB: missing auth or exposed port `27017`.

### 10. Validate environment variables & `.gitignore`
- **Verify**:
  - `.env`, `.env.local`, `.env.production` listed in `.gitignore` and NOT tracked in git (`git ls-files '*.env*'`).
  - `.env.example` exists with placeholder values only.
  - Required env vars validated at boot (e.g., Zod env schema, pydantic-settings) — fail fast, no silent insecure fallback like `process.env.JWT_SECRET || 'dev-secret'`.

### 11. Disable production debug mode & source maps
- **Patterns**: `DEBUG = True`, `APP_DEBUG=true`, `NODE_ENV !== 'production'`, `app.use(errorHandler())`, GraphQL `introspection: true` / Playground enabled in prod, unauthenticated `/docs`, `/swagger`, `/redoc`, `/actuator`, `/__debug__`, `/phpinfo.php`.
- **Source maps off in live build**:
  - Vite: `build.sourcemap` must be `false` (not `true`, `'inline'`, or `'hidden'` if `.map` is uploaded publicly).
  - Next.js: `productionBrowserSourceMaps: false` (default `false` — verify it was not set to `true`).
  - Webpack / CRA: `GENERATE_SOURCEMAP=false`, `devtool: false` in prod config.
  - Nuxt / Astro / SvelteKit / Angular: verify `sourcemap: false` / `sourceMap: false` in prod build config and ensure no `*.js.map` / `*.css.map` files exist in `dist/` or `build/`.

### 12. Block `/.git`, `.env`, backups & exposed files
- **Look inside**: `public/`, `static/`, `dist/`, `build/`, `www/`, repo root.
- **Flag**: `.env*`, `.git/`, `*.sql`, `*.sqlite`, `*.db`, `*.bak`, `*.old`, `*.orig`, `*.swp`, `*~`, `*.zip`, `*.tar.gz`, `*.log`, `*.pem`, `*.key`, `credentials.json`, `serviceAccount*.json`, `.DS_Store`, `phpinfo.php`, internal admin docs.
- **Server / proxy / container block rules**:
  - Nginx: `location ~ /\.(?!well-known) { deny all; }` and block `\.(bak|old|sql|zip|tar\.gz|log|swp)$`.
  - Apache: `RedirectMatch 404 /\.git` and `<FilesMatch "\.(env|bak|old|sql|log|zip)$"> Require all denied </FilesMatch>`.
  - Docker: verify `.dockerignore` excludes `.git`, `.env*`, `*.log`, `*.sql`, `backups/`.

### 13. Scan Git history for leaked secrets
- **Preferred** (if installed, read-only):
  - `gitleaks detect --source . --no-banner`
  - `trufflehog git file://. --only-verified` (or without `--only-verified`)
- **Fallback** (built-in `git`, read-only):
  - `git log --all --full-history --stat -- "*.env*" "*.pem" "*.key" "*serviceAccount*" "*credentials*"`
  - `git log --all -S "sk_live_" --oneline` (and similar high-signal prefixes: `AKIA`, `AIza`, `ghp_`, `PRIVATE KEY`)
- Always redact matched secret contents in output.

### 14. List compromised keys for revocation & rotation
- **Action rule (read-only)**: Every real secret discovered in Check #8, #10, #12, or #13 MUST be listed here with:
  - Provider / key name (redacted)
  - Where it was exposed (current code / client bundle / git commit hash)
  - Exact revocation & rotation step (e.g., Stripe Dashboard -> Roll key; AWS IAM -> Deactivate & delete access key; GitHub -> Revoke PAT)
  - Reminder that removing from `HEAD` does **not** invalidate a leaked key.

### 15. Validate forms server-side
- **Look for**: Direct pass-through of `req.body` into DB `create`/`update` (mass assignment), missing schema validation (`zod`, `joi`, `yup`, `valibot`, `pydantic`, `marshmallow`, FormRequest, `go-playground/validator`), validation only in frontend components.
- **Check**: Numeric bounds (negative values, huge numbers), string lengths, email/URL format, enum allowlists, required fields.

### 16. Protect against XSS (Cross-Site Scripting)
- **Patterns**:
  - React/Next.js: `dangerouslySetInnerHTML`, `href={userUrl}` (`javascript:` URI risk), `eval(`, `new Function(`.
  - DOM/JS: `innerHTML`, `outerHTML`, `document.write(`, `insertAdjacentHTML(`.
  - Vue/Svelte: `v-html`, `{@html`.
  - Python/PHP/Templates: `|safe`, `mark_safe(`, `Markup(`, `{!!`, `echo $_GET`, `template.HTML(`.
- **Check**: Is untrusted HTML sanitized with a maintained sanitizer (e.g., `DOMPurify`, `bleach`) and URL schemes allowlisted (`http:`, `https:`)?

### 17. Use parameterized queries
- **Patterns**:
  - JS/TS/Prisma: `$queryRawUnsafe`, `$executeRawUnsafe`, string interpolation in `.query(\`SELECT ...\${...}\`)`.
  - Python: `cursor.execute(f"...")`, `.execute("..." + ...)`, `.raw(f"...")`, `text(f"...")`.
  - PHP/Laravel: `DB::raw(`, `whereRaw(`, `orderByRaw(`, unescaped `mysqli_query`.
  - Go: `fmt.Sprintf("SELECT ...")` passed to `db.Query`.
  - Also check command injection (`exec(`, `spawn(..., { shell: true })`, `os.system(`, `subprocess.*shell=True`) and NoSQL operator injection (`$where`, unvalidated `$regex`, raw query objects).

### 18. Protect against SSRF, Open Redirect & Path Traversal
- **SSRF**: Server fetching user-supplied URLs (avatars, webhooks, PDF generators, link previews) without blocking private/loopback/metadata IPs (`169.254.169.254`, `127.0.0.1`, `10.0.0.0/8`, `192.168.0.0/16`).
- **Open Redirect**: `?next=`, `?redirect=`, `?callbackUrl=` redirecting to arbitrary external URLs without host allowlist or relative-path enforcement.
- **Path Traversal**: User input joined directly into `fs.readFile`, `path.join`, `sendFile`, or `open()` without `path.basename` or root-boundary checks.

### 19. Restrict file upload types + sizes
- **Verify**:
  - Explicit allowlist of MIME types + file extensions + magic-byte/content verification (never trust client `Content-Type` or filename extension alone).
  - Hard file size limit (server + proxy level).
  - Server-generated random filename (prevents path traversal like `../../shell.php`).
  - Stored in object storage (S3/R2/GCS) or outside executable webroot; block dangerous types (`.html`, `.svg` XSS if inline, `.php`, `.exe`, `.sh`).
  - Serve user uploads with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff` (or on a separate sandbox domain).

### 20. Verify prices, payments & race conditions
- **Verify**:
  - Prices, discounts, coupons, taxes, shipping, and currency are computed **server-side** from authoritative DB records — never accept `amount`, `price`, `total`, or `isPaid` from client body.
  - Validate quantity > 0 (integer, reject negative/NaN/fraction exploits).
  - Verify payment webhook cryptographic signatures using the **raw request body** (e.g., `stripe.webhooks.constructEvent`, HMAC-SHA256 with timing-safe compare).
  - Enforce idempotency (processed webhook/order IDs) and atomic DB transactions/locks against race conditions (TOCTOU) on balances, credits, or coupon redemptions.

### 21. Audit JWT & cryptography configuration
- **Look for**: `jwt.decode()` used instead of `jwt.verify()`, missing `exp`/`iss`/`aud` validation, accepting `alg: none`, weak/hardcoded JWT secrets, or `Math.random()` / `md5` used for security tokens.
- **Verify**: Explicit algorithm allowlist (`HS256`/`RS256`/`EdDSA`), secret length/entropy, and `crypto.timingSafeEqual` for secret/HMAC comparisons.

### 22. Enforce HTTPS & TLS verification
- **Look for**: Hardcoded `http://` URLs in prod config/API clients/callbacks; missing HTTP->HTTPS redirect in reverse proxy/server config; mixed content; TLS verification disabled.
- **Patterns**: `rejectUnauthorized\s*:\s*false`, `NODE_TLS_REJECT_UNAUTHORIZED.*0`, `verify\s*=\s*False`, `InsecureSkipVerify\s*:\s*true`.

### 23. Log + monitor suspicious activity
- **Look for**: Error tracking/monitoring (Sentry, Datadog, OpenTelemetry, etc.); structured logging of auth failures, password resets, admin actions, 401/403 spikes, payment failures/webhooks.
- **Red flags**: Empty `catch {}` blocks swallowing security errors; logging `req.headers.authorization`, cookies, passwords, tokens, or full credit card/PII payloads.

### 24. Add rate limiting
- **Look for**: Rate limiter middleware/gateway on login, signup, forgot-password, OTP/MFA verification, contact/email forms, AI/LLM endpoints, file upload, search, and public APIs.
- **Check**: Multi-instance deployments using in-memory limiters (weak across replicas) vs Redis/Upstash/Cloudflare rate limiting; proper client IP handling behind proxies (`trust proxy`).

### 25. Restrict CORS settings
- **Patterns**: `Access-Control-Allow-Origin: *`, `cors()` with no options, `origin: true` (reflects any origin), `credentials: true` combined with wildcard or unanchored regex (`origin.includes('example.com')`).
- **Good**: Explicit allowlist of exact production origins + restricted methods & headers.

### 26. Add security headers (including HSTS & CSP)
- **Check** (`next.config.*`, `helmet`, `vercel.json`, `_headers`, `nginx.conf`, middleware, framework settings):
  - `Content-Security-Policy`
  - `Strict-Transport-Security` (`max-age=31536000; includeSubDomains`)
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: DENY` or `SAMEORIGIN` (and/or CSP `frame-ancestors`)
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `Permissions-Policy`

### 27. Audit vulnerable dependencies
- **Read-only commands by stack** (run whichever match the repo; never update/install packages during audit mode):
  - Node: `npm audit --omit=dev` (or `pnpm audit --prod` / `yarn audit`)
  - Python: `pip-audit` (or `safety check`) if installed
  - PHP: `composer audit`
  - Go: `govulncheck ./...` if installed
  - Rust: `cargo audit` if installed
  - Ruby: `bundle-audit check` if installed
- Highlight `Critical` and `High` CVEs, especially reachable runtime dependencies (not just dev-only).

### 28. Audit unused packages
- **Check (read-only)**: Compare manifest dependencies against actual imports, or run read-only tools if available (`npx --no-install depcheck`, `knip`, etc.). Avoid running `npx` downloads without asking; prefer static inspection when offline/tool missing.
- Flag suspicious/typosquatted, deprecated, or obviously unused heavy dependencies.

### 29. Keep private repos & preview deployments protected
- **Check**:
  - If `gh` CLI is authenticated: `gh repo view --json visibility,isPrivate` (read-only). If the project is intentionally open-source, mark repo visibility `N/A` and focus on preview/staging protection.
  - Check hosting configs (`vercel.json`, `netlify.toml`, `wrangler.*`, `.github/workflows/`) for unauthenticated public preview URLs or PR comment bots exposing staging links.
  - Mark `MANUAL` with exact dashboard steps if Vercel Deployment Protection, Cloudflare Access, or Netlify Password protection must be verified in the hosting console.

### 30. Disable folder listings (directory indexing)
- **Look for**:
  - Nginx: missing `autoindex off;` or presence of `autoindex on;`.
  - Apache: missing `Options -Indexes` or presence of `Options +Indexes`.
  - Express/Node: `serve-index` middleware enabled on static folders.
  - Python/PHP/Go: custom file servers (`http.FileServer` in Go without directory listing guard, `SimpleHTTPRequestHandler`).
  - Cloud Storage (S3/R2/GCS): public bucket `ListObjects` / `s3:ListBucket` permissions.

### 31. Check what each package ships
- **Check (read-only)**:
  - Publishable packages: run `npm pack --dry-run` (or `pnpm pack --dry-run`) and inspect `package.json` `files` and `.npmignore` to ensure tests, `.env*`, `src/`, docs, or internal scripts aren't unexpectedly included.
  - Web apps (`"private": true`): inspect production build output (`dist/`, `build/`, `.next/static/`) for unintended internal files, leftover test fixtures, or dev-only modules.

---

## Group F — UI Design, Responsiveness & Polish (`32–43`)

> If the project has no user-facing UI (pure backend API, CLI, or library), mark items `32–43` as `N/A`.

### 32. Responsive layout, `svh` & no horizontal overflow
- **Look for**: `100vh` / `h-screen` / `min-h-screen` on full-screen mobile sections (replace with `100svh` / `h-svh` / `min-h-svh`); fixed pixel widths (`w-[600px]`, `width: 1200px`, `min-width` without responsive prefix); missing `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- **Check**: Multi-column grids (`grid-cols-3`, `flex-row`) that fail to stack on mobile (`grid-cols-1 md:grid-cols-3`), long unbroken strings/URLs without `break-words`/`truncate`, and wide tables without `overflow-x-auto` so nothing scrolls sideways.

### 33. Visual hierarchy, alignment lines & typography
- **Look for**: Too many distinct vertical alignment edges in one view (fewer alignment lines = cleaner scan); thin small text (`font-light` / `font-thin` / `font-weight: 100..300` paired with `text-xs` / `<= 13px`); weak visual separation where highlights/primary CTAs fail to stick out; broken `@font-face` / `next/font` links; cramped line-height on multi-line copy.

### 34. Color contrast, same hue & theme consistency
- **Look for**: Mixed neutral hues (e.g., warm `stone`/`zinc` mixed unintentionally with cool `slate`/`gray` — keep shades in the same hue); hardcoded colors (`text-white`, `bg-white`, `#fff`) colliding with `dark:` mode classes; muted/placeholder text failing WCAG AA contrast (`>= 4.5:1` normal text, `>= 3:1` large text/UI).

### 35. Interactive states, one-line buttons & focus ring
- **Look for**: Buttons wrapping onto two lines on mobile or narrow cards (add `whitespace-nowrap` and keep button labels concise); `outline-none` / `outline: 0` without a visible `focus-visible:ring-*` replacement (keep the focus ring); missing `hover:`, `disabled:`, or async loading states (`disabled={isLoading}` to prevent double-submit).

### 36. Empty, loading & error states
- **Look for**: Lists/tables/dashboards rendering `null`, blank space, or crashing on `data.length === 0`; missing loading skeletons/spinners during async fetch; raw error objects (`err.message`, JSON dumps) shown directly to users instead of friendly messages + retry action; missing custom `404` / `error.tsx` boundary.

### 37. Form UX, urgency in words & clean copy
- **Look for**: Passive/vague CTA and error copy instead of direct, active wording (*urgency in words*); inputs with only `placeholder` and no `<label>` or `aria-label`; wrong `type` (`type="text"` for email/password/number); missing inline error messages next to fields; leftover dev/template copy (`Lorem ipsum`, `TODO`, `Test User`, `Acme Corp`, `example.com`, dead `Coming soon` links).

### 38. Assets, images, icons & media polish
- **Look for**: Hardcoded local paths or broken URLs in `src="/..."`; `<img>` without `alt` attribute or explicit `width`/`height` / `aspect-*` (causing CLS); missing `favicon.ico` / `icon.*` / `apple-touch-icon`; mixed icon libraries or mismatched stroke weights/sizes.

### 39. Accessibility (a11y) & semantic HTML
- **Patterns**: `<div onClick={...}>`, `<span onClick={...}>` without `role="button"`/`tabIndex` (prefer native `<button>`); icon-only buttons without `aria-label` or `sr-only` text; skipped heading levels (`h1` -> `h4`) or multiple `<h1>`s; modals/drawers lacking `Esc` close or focus management.

### 40. Meta tags, OG preview & render readiness
- **Check** (`index.html`, `app/layout.tsx`, `next/head`, `useSeoMeta`):
  - `<title>` and `<meta name="description">` present and non-generic (not `Vite App` / `Create Next App`).
  - Open Graph & Twitter tags (`og:title`, `og:description`, `og:image`, `twitter:card`) configured with valid public preview images.
  - Uncompressed multi-MB PNGs/GIFs/videos in `public/` or `assets/` that block initial paint.

### 41. Design system & token adherence
- **Look for**: Hardcoded hex/rgb colors (`#[0-9a-fA-F]{3,8}`, `rgb(`), arbitrary pixel spacing/radius (`p-[13px]`, `rounded-[7px]`, `text-[15px]`) bypassing the project's theme tokens (`tailwind.config.*`, CSS custom properties, or UI primitives).

### 42. Smooth motion & GPU-composited (`>= 24fps`)
- **Look for**: CSS transitions/keyframes animating layout-triggering properties (`transition-all`, `width`, `height`, `top`, `left`, `margin`, `padding`) instead of GPU-composited `transform` and `opacity` (keep motion `>= 24fps` / 60fps); missing `@media (prefers-reduced-motion: reduce)` or `motion-reduce:` support.

### 43. CSS & typographic craft (shadows, gradients, code, quotes)
- **Look for**:
  - **Tint shadows on color**: Pure black/gray `box-shadow` (`rgba(0,0,0,...)`) on colored cards/buttons instead of surface-tinted shadows.
  - **Eased gradients**: 2-stop `linear-gradient` spanning wide hue/lightness gaps causing muddy midpoints or banding (use multi-stop eased gradients or `in oklch`).
  - **Fade overlaps as a group**: Applying `opacity` directly on overlapping child elements (avatar stacks, layered badges) instead of wrapping with `isolation: isolate` / group opacity.
  - **Slashed zeros in code**: `<code>`, `<pre>`, API keys, and IDs missing `font-variant-numeric: slashed-zero tabular-nums` (or a slashed-zero monospace font).
  - **Hang the quote marks**: Editorial `<blockquote>` / testimonials missing `hanging-punctuation: first` or negative indent so opening quotes hang outside the text margin.

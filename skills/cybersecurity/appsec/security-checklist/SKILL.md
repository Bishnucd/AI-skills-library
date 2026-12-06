---
name: security-checklist
description: Executes a sequential security checklist item by item against a target project, verifying every control in order without skipping and writing a clear, plain-language Markdown report explaining what to do for each item. Use when auditing an app against the built-in checklist or a user-supplied list of security checks.
license: MIT
metadata:
  author: community-list
  version: "1.6.0"
  created: "2026-12-06"
---

# Security Checklist

Guides an agent through a security checklist **one item at a time**, verifying every check in order and writing a clear, plain-language Markdown report (`SECURITY_CHECKLIST.md`) explaining exactly what to do for each item, what was checked, and what needs to be fixed.

## When to use

- Auditing a web app, API, or codebase against the built-in 49-point security checklist (or any custom items appended by the user).
- Ensuring every single checklist item is checked sequentially without skipping or collapsing items.
- Producing a clear, beginner-friendly Markdown file (`SECURITY_CHECKLIST.md`) that explains in plain words what to do for each check.

Do not use this skill when no target codebase, URL, or configuration scope is available to inspect.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Target scope | yes | Repository path, application URL, environment, or config files to inspect |
| Extra checklist items | no | Optional additional items to append (deduplicated against the master list below) |
| Output Markdown path | no | Defaults to `SECURITY_CHECKLIST.md` in the target project root |
| Tooling available | no | Optional scanners (MobSF, OWASP ZAP, SafeLine WAF, Semgrep, Trivy, npm/pip audit) |

## Checklist Items

Work through every item below **strictly in order (`1` to `49`)**, checking for duplicates before adding any new items:

### Secrets and access

1. **Hide API Keys and Secrets** — Search source code, client bundles, and frontend files (`NEXT_PUBLIC_`, `VITE_`, `REACT_APP_`, mobile configs) so private keys, tokens, and credentials are never hardcoded or shipped to browsers/clients; store them only in server-side environment variables or a secret manager (e.g., Vault, AWS Secrets Manager, Doppler).
2. **Check Environment Variables** — Verify `.env` files are gitignored and never committed or pushed to GitHub/remote repositories, `.env.example` contains only dummy placeholders, required variables are validated on startup, and server secrets are not leaked into client-exposed env prefixes or error logs.
3. **Check Git History for Leaks** — Scan the entire Git commit history (not just `HEAD`) using `gitleaks` (`gitleaks detect --source . --verbose` or `gitleaks git -v`) for leaked API keys, `.env` files, private keys, or passwords; if any secret appears in history, revoke/rotate it immediately, scrub Git history, and re-run `gitleaks` until zero leaks remain.
4. **Protect Admin Pages** — Confirm all admin routes and direct URLs (`/admin`, `/dashboard`, internal tools) enforce server-side authentication and an explicit admin role check (blocking forced browsing or link manipulation without login—never rely on hidden UI links alone), and restrict admin panels by IP/MFA where possible.
5. **Add Secure Authentication** — Verify login, signup, password reset, and MFA flows enforce brute-force lockouts, generic login errors (no user enumeration), strict sanitization of login fields and `?next=`/`?redirect=` URLs, and trusted auth libraries; prevent password reset token prediction by generating `>= 128-bit` CSPRNG tokens (`crypto.randomBytes` / `secrets.token_urlsafe`, never `Math.random()`), storing only their cryptographic hashes, and expiring/invalidating them after one use.
6. **Check User Permissions** — Enforce server-side authorization (RBAC/ABAC) and ownership checks on every action and record lookup so changing URL path/query IDs or request body IDs cannot expose or modify another user's private data (preventing IDOR/BOLA).

### Sessions, inputs and APIs

7. **Secure Login Sessions and Tokens** — Confirm session cookies use `HttpOnly`, `Secure`, and `SameSite` flags; generate session/CSRF/API tokens strictly with CSPRNG (never `Math.random()`); prevent JWT forging by verifying signatures with strong rotated secrets, pinning expected algorithms (reject `alg: none` and `RS256`-to-`HS256` confusion), checking `exp`/`iss`/`aud`, and revoking sessions/refresh tokens on logout or password change.
8. **Validate All Form Inputs** — Validate and sanitize type, length, format, and allowed ranges on the server (not only HTML/client-side forms) using strict schemas (e.g., Zod, Pydantic, Joi), stripping/normalizing unsafe characters and rejecting unexpected fields or oversized payloads.
9. **Protect Against XSS Attacks** — Ensure user-supplied text (including login-page inputs, `?error=` banners, and URL parameters) is contextually escaped/encoded before rendering, avoid unsafe sinks (`dangerouslySetInnerHTML`, `innerHTML`, `eval`, `javascript:` URLs), sanitize rich HTML with a proven sanitizer (e.g., DOMPurify), and pair with CSP.
10. **Prevent SQL Injection** — Verify all database queries use parameterized statements, prepared queries, or safe ORM query builders—never string concatenation or template interpolation with user input—verify endpoints against automated probing (e.g., `sqlmap` on authorized staging targets), and apply least-privilege DB roles.
11. **Add CSRF Protection** — Protect state-changing cookie-authenticated endpoints (`POST`, `PUT`, `PATCH`, `DELETE`) with anti-CSRF tokens, `SameSite=Lax`/`Strict` cookies, and `Origin`/`Referer` verification; never mutate state on `GET` requests.
12. **Add Rate Limiting** — Apply per-IP and per-account/email rate limits (returning HTTP `429`) on login, signup, password reset, OTP, search, and expensive API endpoints; prevent spoofed IP header bypasses (`X-Forwarded-For`/`X-Real-IP`/`True-Client-IP`) on rate limits and IP allowlists by trusting only verified proxy hops, normalizing route casing/trailing slashes, and aggregating IPv6 `/64` prefixes.
13. **Secure All API Endpoints** — Audit every REST and GraphQL route for auth middleware coverage, strict HTTP method handling, pagination limits, mass-assignment protection (allowlisted fields only), disabled production GraphQL introspection with query cost and alias-batching limits (preventing rate-limit bypass via GraphQL aliases), and clean error responses that never leak stack traces.

### Browser and production safety

14. **Check CORS Settings** — Verify `Access-Control-Allow-Origin` uses an explicit allowlist of trusted origins (never `*` together with `Access-Control-Allow-Credentials: true` or blindly reflecting the request `Origin` header).
15. **Add Security Headers** — Confirm responses include `Strict-Transport-Security` (HSTS), `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options` or CSP `frame-ancestors`, and `Referrer-Policy`.
16. **Enforce HTTPS** — Ensure all production traffic redirects HTTP to HTTPS, TLS certificates are valid (TLS 1.2+), internal API/webhook calls use `https://`, and mixed-content insecure assets are blocked.
17. **Disable Debug Mode** — Verify production configs turn off debug flags (`DEBUG=false`, `NODE_ENV=production`), disable verbose stack traces, remove dev-only mock auth bypasses, and hide Swagger/GraphQL playgrounds unless gated.
18. **Update Dependencies** — Run package audit tools (`npm audit`, `pip-audit`, Trivy, Dependabot/OSV) to identify known CVEs in third-party libraries and base images, upgrade vulnerable packages, and verify lockfile integrity.
19. **Remove Unnecessary Code** — Delete anything unused—dead endpoints, unused dependencies/packages, leftover test/seed routes, unused config files, commented-out credentials, and unused admin scripts—so nothing extra widens the attack surface.
20. **Check for Exposed Files** — Confirm web roots and reverse proxies block public access to `.git/`, `.env`, `.DS_Store`, backup archives (`.sql`, `.bak`, `.zip`), source maps (`.map`), and internal status/metrics dashboards (e.g., Grafana/Jaeger/Prometheus), and verify with directory discovery (`gobuster` / `ffuf`) on authorized targets.

### Data, payments and recovery

21. **Secure the Database** — Ensure databases are not exposed publicly (`0.0.0.0` without firewall), require strong auth and TLS in transit, use least-privilege app users (no superuser in app code), and encrypt sensitive data at rest.
22. **Hash Passwords Properly** — Verify passwords are hashed with a modern slow adaptive algorithm (`Argon2id`, `bcrypt`, or `scrypt`) with unique per-user salts—never plain text, MD5, SHA-1, or unsalted SHA-256.
23. **Secure File Uploads** — Restrict file size, validate MIME types and magic bytes (not just extensions), block executable/scriptable types (`.php`, `.jsp`, `.exe`, `.sh`, `.html`, active `.svg`), scan uploads for malware (e.g., ClamAV), rename files to random UUIDs, and store outside executable web roots.
24. **Secure Payments and Webhooks** — Prevent payment manipulation, fake payments, and negative pay by calculating catalog prices and totals strictly on the server, rejecting negative/zero/NaN amounts and quantities, confirming settlement status directly with the payment provider API (never trusting client `?success=true` redirects), validating webhook `HMAC` signatures + timestamps, and enforcing idempotency keys.
25. **Prevent Unsafe Server Requests** — Protect any server-side URL fetchers, webhooks, or image proxies against SSRF by allowlisting domains/schemes (`https` only), resolving DNS safely, and blocking private/loopback/cloud-metadata IPs (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.169.254`).
26. **Add Security Monitoring and Backups** — Verify structured audit logging for auth/admin/payment events (with PII/secrets redacted), alerting on suspicious spikes, and automated encrypted backups with tested restore procedures.
27. **Run a Full Security Audit** — Execute end-to-end verification across static analysis (SAST), dependency/container scanning, web/CVE template scanning (`nuclei`, `nikto`), dynamic testing (`OWASP ZAP` / `MobSF` or sandboxed autonomous pentesting like `PentAGI` in Assistant mode on authorized targets), and WAF/edge rules (`SafeLine WAF`), iterating until findings are resolved.

### Abuse prevention, OTP and AI safety

28. **Enforce Coupon and Discount Limits** — Enforce single-use, per-user, and global redemption limits atomically inside database transactions (preventing concurrent race-condition double-redeems), validate expiry and eligibility on the server, and cap discounts so payable totals never drop below zero.
29. **Prevent Unauthorized Admin Creation** — Block mass-assignment of privilege fields (`role`, `isAdmin`, `permissions`) on signup, invite, and profile-update endpoints so users cannot auto-add themselves as admins; disable public seed/first-user admin bootstrap routes in production and require existing-admin approval plus MFA for new admins.
30. **Secure OTP Flows and Verification Messages** — Enforce short OTP expiry (5–10 minutes), single-use invalidation to block 2FA/TOTP code replay within the validity window, strict wrong-attempt lockouts, and per-IP/phone/email send cooldowns; never leak OTPs in API responses or client logs, and lock down/escape OTP email/SMS templates so attackers cannot inject phishing links, scripts, or malware payloads into verification messages.
31. **Prevent AI Prompt Injection** — Isolate system instructions from untrusted user input, RAG documents, and external web content; validate and sanitize LLM outputs before passing them to SQL, shell, HTML, or tool calls; run autonomous agent tools inside isolated sandboxes with human-in-the-loop approval (Assistant mode) and tool-call caps for sensitive actions; and never store secrets inside system prompts.
32. **Prevent Server Crashes and Resource Exhaustion (DoS)** — Enforce strict request body/upload size limits, JSON and GraphQL nesting depth caps, HTTP/2 Rapid Reset (`RST_STREAM`) stream-rate protections on proxies/servers, request timeouts, safe non-backtracking regexes (preventing ReDoS), bounded archive decompression (stopping zip bombs), and global error/promise-rejection handlers so malformed requests return `4xx` instead of crashing the server.
33. **Enforce Row-Level Security (RLS) and Private Data Isolation** — Enable Row-Level Security on every database table/collection (e.g., PostgreSQL/Supabase RLS, Firebase rules), set `security_invoker = true` on PostgreSQL SQL views so views cannot bypass RLS, bind `SELECT`/`INSERT`/`UPDATE`/`DELETE` policies strictly to `auth.uid()` or tenant ID (never leave `USING (true)` on private data), and keep `service_role`/admin keys strictly server-side.

### Load, performance and audit verification

34. **Load & Concurrency Stress Test (`autocannon`)** — Run `npx autocannon -c 100 -d 10 <your-app-url>` (100 concurrent connections for 10 seconds, strictly on your own authorized local or staging app—never third-party targets); inspect the latency percentiles, throughput, timeouts, and 5xx errors in the report, fix slow queries/memory spikes/crashes, and re-run until results are satisfactory.
35. **Mobile & Slow-Network Page Speed Audit (`lighthouse`)** — Run `npx lighthouse <url> --only-categories=performance,accessibility,best-practices,seo` with mobile emulation and network/CPU throttling (simulating a budget phone on a slow connection); review the report's Performance, LCP, TBT, CLS, Accessibility, and Best Practices scores, optimize heavy JS/images/render-blocking assets, and re-run until scores are satisfactory.

### Network, DNS and container hardening

36. **Scan Open Ports and Network Services (`nmap`)** — Scan public and host interfaces (`nmap -sV` on authorized targets) to detect unexpected open ports, exposed internal services (Redis, Neo4j, Grafana, Jaeger, SSH, Docker API), or outdated service banners; close unnecessary ports via firewall rules and bind internal tools to loopback or private VPN networks.
37. **Audit Subdomains and DNS Records** — Enumerate active subdomains (`subfinder` or DNS zone export) and remove dangling `CNAME` records pointing to unclaimed third-party hosts (S3, GitHub Pages, Vercel, Heroku, Netlify) to prevent subdomain takeover, while verifying `SPF`, `DKIM`, and `DMARC` email records.
38. **Eliminate Default Credentials and Weak Signing Salts** — Verify no default vendor, seed, or Docker Compose credentials (e.g., `admin/admin`, default DB passwords) or static/example signing salts (`COOKIE_SIGNING_SALT`, session secrets) exist in staging or production; rotate with unique high-entropy values per environment.
39. **Harden Containers and Sandbox Isolation** — Confirm production and worker containers run as non-root (`USER`), drop unnecessary Linux capabilities (`cap_drop: ALL`), never mount `/var/run/docker.sock` into untrusted app containers, enforce CPU/memory/PIDs resource limits, and isolate network namespaces to prevent container escape or lateral movement.

### Advanced protocol, crypto and injection hardening

40. **Prevent Input and Password Truncation Collisions** — Reject overlong usernames, emails, and identifiers at API/schema validation rather than letting database `VARCHAR(N)` columns silently truncate strings into collisions (e.g., 52-char username truncation takeover), and prevent `bcrypt` 72-byte password truncation issues by enforcing length bounds or pre-hashing consistently.
41. **Secure SAML and OAuth Account Linking** — Prevent SAML XML Signature Wrapping (XSW) and comment-injection bypasses by validating the exact signed assertion, `Recipient`, `Audience`, and `InResponseTo`; prevent `nOAuth` account takeovers by linking external logins only via immutable provider subject IDs (`sub`) and verified `email_verified` claims rather than mutable unverified `email` fields.
42. **Prevent HTTP Request Smuggling** — Align HTTP framing between CDN/reverse proxies and origin servers (`CL.TE` / `TE.CL` / HTTP/2 downgrade), reject ambiguous `Content-Length` + `Transfer-Encoding` headers and malformed chunk sizes, and disable unsafe HTTP/1.1 connection reuse across untrusted boundaries.
43. **Prevent Web Cache Poisoning** — Ensure CDN and reverse-proxy cache keys include every header or parameter that influences responses (never reflect unkeyed `X-Forwarded-Host`, `X-Original-URL`, or `Origin` headers into cached HTML/redirects), and disable caching on error pages and personalized endpoints.
44. **Use Constant-Time Checks and Authenticated Encryption** — Prevent timing attacks by comparing secrets, tokens, and HMAC signatures with constant-time functions (`crypto.timingSafeEqual`, `hmac.compare_digest`), and prevent padding oracle attacks by using authenticated encryption (AEAD like AES-GCM or ChaCha20-Poly1305) instead of unauthenticated CBC while returning uniform decryption error responses.
45. **Prevent Prototype Pollution** — Block `__proto__`, `constructor`, and `prototype` keys in JavaScript/TypeScript JSON parsing, query-string parsers, and deep-merge helpers; use `Object.create(null)` or `Map` for dynamic dictionaries and validate object shapes with strict schemas.
46. **Prevent Server-Side Template Injection (SSTI)** — Never pass raw user input into server-side template strings (`Jinja2`, `EJS`, `Pug`, `Handlebars`, `Twig`, `Nunjucks`); always pass untrusted data strictly as escaped template variables/context and enable auto-escaping plus sandboxed template environments.
47. **Prevent XML External Entity (XXE) Injection** — Disable DTDs, external entities, and `XInclude` in all XML, SOAP, SAML, SVG, and document (`DOCX`/`XLSX`) parsers (`FEATURE_SECURE_PROCESSING` / `defusedxml`) so uploaded or posted XML cannot read local files or trigger SSRF.
48. **Prevent Cross-Site WebSocket Hijacking (CSWSH)** — Because browsers do not enforce CORS on WebSocket handshakes, strictly validate the `Origin` header on every WebSocket upgrade request and require short-lived CSRF/auth tokens rather than relying solely on ambient session cookies.
49. **Normalize Unicode and Prevent Homoglyph Collisions** — Normalize usernames, emails, and slugs (`NFKC`/`NFC`) *before* case-folding and uniqueness checks (stopping Unicode case-folding collisions like Kelvin `K` or dotless `ı` hijacking accounts), and reject unexpected mixed-script homoglyphs in sensitive identifiers.

## Workflow

### 1. Lock the checklist order & deduplicate

1. Load items `1`–`49` from `## Checklist Items` plus any new items supplied by the user.
2. Deduplicate before running: if a newly requested check matches an existing item (exact or semantic duplicate), keep the single canonical item and note it—never leave duplicate checks.
3. Initialize the output Markdown file (default: `SECURITY_CHECKLIST.md`) with an overview table listing every item as `PENDING`.

### 2. Process every item one by one (strictly sequential)

Work through item `1`, then item `2`, continuing one by one until the last item (`N`). For **each single item**, complete all four steps before advancing:

1. **Explain what to do in clear words:** Write a plain-language explanation of why the check matters and concrete, step-by-step instructions on what to do to satisfy and verify it.
2. **Verify against the target:** Inspect the relevant source files, config files, routes, headers, dependency manifests, git history, or scanner outputs.
3. **Assign an explicit status:**
   - `[x]` **PASS** — Verified directly in files, configs, or tool output during this run.
   - `[ ]` **FAIL** — Vulnerability, missing control, or misconfiguration found.
   - `[ ]` **BLOCKED** — Cannot verify with available access/tools (state exactly what is needed).
   - `[-]` **N/A** — Not applicable to the target (state why, e.g., no payment flow exists).
4. **Record evidence and remediation:** Cite exact file paths, line ranges, config keys, or command results. If status is `FAIL` or `BLOCKED`, provide clear step-by-step fix instructions.
5. **Iterate on reports until satisfactory:** For report-driven checks (`gitleaks`, `autocannon`, `lighthouse`, full audit), take the generated report, fix the reported bottlenecks, leaks, or failures, and re-run the tool until the report passes your target threshold before marking `[x]` PASS.

### 3. Perform a completeness pass before finishing

1. Verify every item `1..N` is present in `SECURITY_CHECKLIST.md` in order, with zero duplicates and zero skipped items.
2. Confirm each item contains a status checkbox, plain-language "What to do" guidance, evidence (or blocker/N/A reason), and remediation if needed.
3. Update the summary counts (`Total`, `Passed`, `Failed`, `Blocked`, `N/A`) at the top of the report.

## Rules

- **One by one, no skipping:** Never skip an item, merge distinct checks into one generic note, or stop without accounting for remaining items.
- **No duplicates:** Keep the checklist strictly deduplicated; merge overlapping additions into one clear check.
- **Never mark `[x]` without proof:** Only check `[x]` when directly verified in files, configs, or command/tool output.
- **Clear, plain explanations:** Every item in the generated `.md` must clearly explain *what to do* in everyday engineering terms.
- **Protect secrets:** Never paste real API keys, tokens, passwords, or private keys found during an audit into `SECURITY_CHECKLIST.md`.

## Output format

Write the report to `SECURITY_CHECKLIST.md` (or user-specified `.md` path):

```markdown
# Security Checklist Report: <Project / Target>

- **Date:** YYYY-MM-DD
- **Scope:** <files / environment / URL>
- **Summary:** X Passed | Y Failed | Z Blocked | W N/A (Total: N)

## Overview Table
| # | Check Name | Status | Summary |
|---|------------|--------|---------|
| 1 | Hide API Keys and Secrets | PASS / FAIL / BLOCKED / N/A | <short note> |

---

## Detailed Checks (One by One)

### 1. Hide API Keys and Secrets
- **Status:** `[x]` PASS (or `[ ]` FAIL / `[ ]` BLOCKED / `[-]` N/A)
- **Why it matters:** <1-2 plain sentences>
- **What to do:**
  1. <clear, actionable step 1>
  2. <clear, actionable step 2>
- **What was checked (Evidence):** <exact file paths, config keys, or command results>
- **Remediation (if failed/blocked):** <exact fix steps or "None needed — verified.">
```

## Error handling

| Condition | Action |
|-----------|--------|
| Duplicate check submitted | Deduplicate against existing items and keep a single clear entry |
| Check depends on live deployment/scanner not available locally | Mark that item `BLOCKED`, explain how to verify it, and continue to the next item |
| Feature does not exist in project (e.g., no payments or file uploads) | Mark `[-]` N/A with verified explanation and continue sequentially |

## Examples

**Input:** `Run security-checklist on ./my-web-app and write results to SECURITY_CHECKLIST.md.`

**Output:** Checks all 49 items one by one in order from `1. Hide API Keys and Secrets` through `49. Normalize Unicode and Prevent Homoglyph Collisions`, writing plain-language "What to do" steps, inspected file paths/configs, status checkboxes, and exact remediations into `SECURITY_CHECKLIST.md`.

# security-checklist

## What it does

Executes a 49-point (and extensible) security checklist **one by one** against a target project or environment, verifying every control sequentially without skipping or duplicating items and generating a clear, plain-language Markdown report (`SECURITY_CHECKLIST.md`) that explains what to do for each check, what was observed, and how to fix any gaps.

## Why it exists

Ad-hoc security reviews often skip checklist items, mark controls complete without verification, or leave vague notes that developers cannot act on. Enforcing a sequential one-by-one workflow with mandatory plain-English "What to do" instructions guarantees full coverage across secrets, access control, sessions, inputs, APIs, browser/production safety, data, payments, and recovery.

## When to use

- Auditing an application, API, or repository before launch or security review.
- Walking through all 49 built-in security checks (plus any custom checks you add) sequentially without skipping or duplicating items.
- Generating a clear, readable `.md` file explaining what each check means and exactly what to do for every item.

## When not to use

- As a substitute for running dedicated deep scanners when binary or dynamic testing is needed (pair check #27 with `mobsf-mobile-security-scanner`, `owasp-zap-dast-scanner`, or `safeline-waf-semantic-protection`).

## Covered Categories (49 Checks)

- **Secrets and access (1–6):** Hide API Keys and Secrets, Check Environment Variables, Check Git History for Leaks (`gitleaks`), Protect Admin Pages, Add Secure Authentication, Check User Permissions.
- **Sessions, inputs and APIs (7–13):** Secure Login Sessions and Tokens, Validate All Form Inputs, Protect Against XSS Attacks, Prevent SQL Injection, Add CSRF Protection, Add Rate Limiting, Secure All API Endpoints.
- **Browser and production safety (14–20):** Check CORS Settings, Add Security Headers, Enforce HTTPS, Disable Debug Mode, Update Dependencies, Remove Unnecessary Code, Check for Exposed Files.
- **Data, payments and recovery (21–27):** Secure the Database, Hash Passwords Properly, Secure File Uploads, Secure Payments and Webhooks, Prevent Unsafe Server Requests, Add Security Monitoring and Backups, Run a Full Security Audit.
- **Abuse prevention, OTP and AI safety (28–33):** Enforce Coupon and Discount Limits, Prevent Unauthorized Admin Creation, Secure OTP Flows and Verification Messages, Prevent AI Prompt Injection, Prevent Server Crashes and Resource Exhaustion (DoS), Enforce Row-Level Security (RLS) and Private Data Isolation.
- **Load, performance and audit verification (34–35):** Load & Concurrency Stress Test (`autocannon`), Mobile & Slow-Network Page Speed Audit (`lighthouse`).
- **Network, DNS and container hardening (36–39):** Scan Open Ports and Network Services (`nmap`), Audit Subdomains and DNS Records, Eliminate Default Credentials and Weak Signing Salts, Harden Containers and Sandbox Isolation.
- **Advanced protocol, crypto and injection hardening (40–49):** Prevent Input and Password Truncation Collisions, Secure SAML and OAuth Account Linking, Prevent HTTP Request Smuggling, Prevent Web Cache Poisoning, Use Constant-Time Checks and Authenticated Encryption, Prevent Prototype Pollution, Prevent Server-Side Template Injection (SSTI), Prevent XML External Entity (XXE) Injection, Prevent Cross-Site WebSocket Hijacking (CSWSH), Normalize Unicode and Prevent Homoglyph Collisions.

## Requirements

- Read access to the target codebase, configuration files, or authorized scan outputs.
- Optional CLI tools for automated checks (`git`, `npm audit` / `pip-audit`, Trivy, Semgrep, OWASP ZAP, MobSF).

## How to use

1. Point your agent at your target project path, URL, or environment (and optionally supply any additional non-duplicate check names).
2. Run `security-checklist`.
3. The agent checks each item sequentially from `1` to `N` and writes the explained results to `SECURITY_CHECKLIST.md` (or your chosen `.md` path).

## Example

```text
Use security-checklist on ./backend-app and write the explained report to SECURITY_CHECKLIST.md.
```

## Limitations

- Checks that depend on live production infrastructure, cloud consoles, or external scanners not available in the workspace are marked `BLOCKED` with instructions rather than verified automatically.
- Accuracy depends on access to all relevant config, deployment, and application source files.

## Source and attribution

Originally authored for Community List. Format follows the Agent Skills specification (`https://github.com/agentskills/agentskills`). No third-party skill content is included.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).

---
name: owasp-zap-dast-scanner
description: Runs automated Dynamic Application Security Testing (DAST) against web applications and REST, GraphQL, or SOAP APIs using OWASP ZAP Docker packaged scans and the ZAP Automation Framework. Use when scanning staging or production targets for runtime vulnerabilities, missing security headers, or API regressions in CI/CD.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# OWASP ZAP DAST Scanner

Executes Dynamic Application Security Testing (DAST) against live web applications and APIs using OWASP ZAP Docker packaged scripts (`zap-baseline.py`, `zap-full-scan.py`, `zap-api-scan.py`) and declarative Automation Framework YAML plans.

## When to use

- Running non-destructive passive security checks (`zap-baseline.py`) against production or pre-release web URLs.
- Executing active vulnerability scans (`zap-full-scan.py` or `activeScan`) against staging or ephemeral test environments.
- Scanning OpenAPI, GraphQL, or SOAP APIs (`zap-api-scan.py`) in CI/CD pipelines.
- Orchestrating authenticated multi-step DAST workflows with custom contexts and alert filters using the ZAP Automation Framework.

Do not use this skill for static source/dependency auditing (use `semgrep-custom-security-ruleset-authoring` or `osv-open-source-vulnerability-scanner`), or to run active attacks against production or third-party systems without explicit authorization.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Target URL or schema | yes | Base URL (`https://staging.example.com`) or OpenAPI/GraphQL/SOAP spec path/URL |
| Environment tier | yes | `production` (passive only) or `staging` / `local` (active allowed) |
| Scan profile | yes | `baseline`, `full`, `api`, or `automation` (YAML plan) |
| Auth config | no | Bearer token, cookie, or Automation Framework auth context (via env vars) |
| Output directory | no | Host directory mounted to `/zap/wrk` for reports (`html`, `json`, `md`, `sarif`) |

## Workflow

### 1. Select the scan profile for the target environment

Match the ZAP execution mode strictly to target sensitivity:

| Environment | Allowed Profile | Behavior |
|-------------|-----------------|----------|
| Production (live) | `zap-baseline.py` | Time-boxed spider + passive inspection only; zero active attack payloads |
| Staging / Ephemeral | `zap-full-scan.py` | Spider (+ optional `-j` AJAX spider) + full active attack scan |
| API (Staging / Ephemeral) | `zap-api-scan.py` | Imports `-f openapi`, `graphql`, or `soap` schema and runs API-tuned active rules |
| Authenticated / Custom | `zap.sh -cmd -autorun` | Executes version-controlled Automation Framework YAML plan |

### 2. Run a Docker packaged scan (quick CI integration)

Mount the report directory to `/zap/wrk/:rw` using `ghcr.io/zaproxy/zaproxy:stable` (or `zaproxy/zap-stable`):

**Baseline (safe passive check):**
```bash
docker run --rm -v "$(pwd):/zap/wrk/:rw" -t zaproxy/zap-stable zap-baseline.py \
  -t https://example.com \
  -r zap-baseline.html \
  -J zap-baseline.json
```

**API Scan (OpenAPI / GraphQL / SOAP):**
```bash
docker run --rm -v "$(pwd):/zap/wrk/:rw" -t zaproxy/zap-stable zap-api-scan.py \
  -t https://staging.example.com/openapi.json \
  -f openapi \
  -r zap-api.html \
  -J zap-api.json
```

**Full Scan (staging/ephemeral only, with optional AJAX spider `-j`):**
```bash
docker run --rm -v "$(pwd):/zap/wrk/:rw" -t zaproxy/zap-stable zap-full-scan.py \
  -t https://staging.example.com \
  -j \
  -r zap-full.html \
  -J zap-full.json
```

Note packaged scan exit codes: `0` = no issues, `1` = FAIL alerts found, `2` = WARN alerts only, `3` = execution/config error.

### 3. Author a ZAP Automation Framework plan (recommended for complex flows)

When authentication, SPA crawling, alert filtering, or custom pass/fail thresholds are needed, generate a minimal template (`zap.sh -cmd -autogenmin /zap/wrk/zap-plan.yaml`) and configure `env` + `jobs`:

```yaml
env:
  contexts:
    - name: app-staging
      urls: ["https://staging.example.com"]
      includePaths: ["https://staging.example.com/.*"]
      excludePaths: ["https://staging.example.com/logout.*"]
  parameters:
    failOnError: true
    failOnWarning: false

jobs:
  - type: passiveScan-config
    parameters:
      maxAlertsPerRule: 10
  - type: spider
    parameters:
      maxDuration: 5
  - type: spiderAjax
    parameters:
      maxDuration: 5
  - type: passiveScan-wait
  - type: activeScan
    parameters:
      policy: API-minimal
  - type: alertFilter
    alertFilters: []
  - type: report
    parameters:
      template: traditional-json
      reportDir: /zap/wrk
      reportFile: zap-report
```

Run the plan headlessly:

```bash
docker run --rm -v "$(pwd):/zap/wrk/:rw" -t zaproxy/zap-stable zap.sh \
  -cmd -autorun /zap/wrk/zap-plan.yaml
```

### 4. Triage alerts and suppress verified false positives

1. Group findings by **Risk** (`High`, `Medium`, `Low`, `Informational`) and **Confidence** (`Confirmed`, `High`, `Medium`, `Low`).
2. Inspect the exact HTTP request/response evidence inside the JSON or HTML report to confirm exploitability (e.g., verify whether a flagged missing header applies to an API-only JSON endpoint vs HTML).
3. Suppress confirmed false positives explicitly using a packaged scan rules file (`-c rules.tsv` with `IGNORE`) or an `alertFilter` job in the Automation Framework, with written justification and owner.

## Rules

- Never run `zap-full-scan.py`, `zap-api-scan.py` (default active mode), or `activeScan` against production environments or targets without written authorization; active scans send destructive/mutating payloads (SQLi, XSS, path traversal, form submissions).
- Never commit API keys, session cookies, or test user passwords into `zap-plan.yaml`; inject secrets via CI environment variables (`${ZAP_AUTH_TOKEN}`) or `replacer` rules at runtime.
- Do not expose ZAP's daemon API port (`8080`) on public or untrusted network interfaces; packaged scans run an unauthenticated local API inside the container.
- Always exclude logout, password-reset, and destructive admin endpoints from spider/active-scan scopes when scanning authenticated sessions.

## Output format

```markdown
# OWASP ZAP DAST Report: <target>

- **Environment:** <production / staging / local>
- **Profile:** <baseline / full / api / automation-framework>
- **Exit Code:** <0 | 1 | 2 | 3>

## Verified Findings
| Risk | Confidence | Alert Name | URL / Endpoint | Evidence Summary | Remediation |
|------|------------|------------|----------------|------------------|-------------|

## Suppressed / False Positives
| Rule ID | Alert Name | Scope | Justification |
|---------|------------|-------|---------------|
```

## Error handling

| Condition | Action |
|-----------|--------|
| Target unreachable from container (e.g., `localhost` on host) | Use `--network=host` (Linux) or `host.docker.internal` (macOS/Windows) |
| Exit code `2` breaks CI unexpectedly | Distinguish `WARN` (`2`) from `FAIL` (`1`) in CI wrapper or tune `-c` rules file |
| SPA routes not discovered by traditional spider | Enable AJAX spider (`-j` or `spiderAjax` job) or seed with OpenAPI/HAR |
| Authenticated routes return 401/403 | Configure `env.contexts[].authentication` + `users` or `replacer` Bearer header |

## Examples

**Input:** `Run a safe baseline ZAP check against https://example.com and flag High/Medium issues.`

**Output:** Runs `zap-baseline.py` via `zaproxy/zap-stable` (passive only, zero active payloads), parses `zap-baseline.json`, reports missing `Content-Security-Policy` and `Strict-Transport-Security` headers as Medium/Low alerts with exact remediation header values, and preserves exit code semantics for CI.

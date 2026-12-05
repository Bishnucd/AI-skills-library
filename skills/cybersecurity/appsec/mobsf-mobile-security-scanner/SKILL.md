---
name: mobsf-mobile-security-scanner
description: Automates static and dynamic mobile application security testing for APK, IPA, APPX, and source archives using Mobile Security Framework (MobSF) via Docker and its REST API. Use when auditing mobile apps for insecure permissions, hardcoded secrets, MASVS/MASTG compliance, or CI/CD mobile security gating.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# MobSF Mobile Security Scanner

Automates static (SAST) and dynamic (DAST) mobile security assessments using Mobile Security Framework (MobSF) and translates findings into prioritized OWASP MASVS / MASTG remediations.

## When to use

- Auditing Android (`.apk`, `.aab`, `.xapk`), iOS (`.ipa`), Windows (`.appx`), or zipped source projects before release.
- Integrating automated mobile security gates into CI/CD via the MobSF REST API.
- Checking mobile binaries for hardcoded API keys, cleartext network traffic, exported components, weak cryptography, or missing binary protections (PIE, ARC, stack canaries).
- Running Frida-assisted dynamic runtime analysis against an authorized Android emulator or test device.

Do not use this skill when scanning pure web backends without a mobile client (use `owasp-zap-dast-scanner`), or when analyzing third-party binaries you are not authorized to test.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Artifact path | yes | Path to `.apk`, `.aab`, `.ipa`, `.appx`, or zipped mobile source |
| MobSF server URL | yes | Base URL (e.g., `http://127.0.0.1:8000` for local Docker) |
| MobSF API key | yes | Passed via environment variable (`MOBSF_API_KEY`); never hardcoded |
| Analysis mode | no | `static` (default) or `dynamic` (requires emulator/device + Frida) |
| Fail threshold | no | Minimum security score or High/Warning finding count for CI gates |

## Workflow

### 1. Provision or verify the MobSF runtime

Start MobSF locally with Docker if no shared instance is running:

```bash
docker run -it --rm -p 127.0.0.1:8000:8000 \
  opensecurity/mobile-security-framework-mobsf:latest
```

For persistent scan history across restarts, mount a local volume (`-v mobsf_data:/home/mobsf/.MobSF`) and configure `MOBSF_API_KEY` via environment variables or retrieve it from the MobSF UI under **API Docs**.

### 2. Upload the mobile artifact

Upload the binary or source archive to `/api/v1/upload` and capture the returned MD5 `hash` and `scan_type`:

```bash
UPLOAD_JSON=$(curl -sS -F "file=@${APP_PATH}" \
  -H "Authorization: ${MOBSF_API_KEY}" \
  "${MOBSF_URL}/api/v1/upload")

HASH=$(echo "${UPLOAD_JSON}" | jq -r '.hash')
```

Verify `HASH` is non-empty and not `null` before proceeding.

### 3. Run static analysis and export reports

Trigger the static scan using the artifact `hash`, then pull both structured JSON (for triage/CI gates) and PDF (for archival):

```bash
curl -sS -X POST "${MOBSF_URL}/api/v1/scan" \
  -H "Authorization: ${MOBSF_API_KEY}" \
  -d "hash=${HASH}" > /dev/null

curl -sS -X POST "${MOBSF_URL}/api/v1/report_json" \
  -H "Authorization: ${MOBSF_API_KEY}" \
  -d "hash=${HASH}" \
  -o mobsf-report.json

curl -sS -X POST "${MOBSF_URL}/api/v1/download_pdf" \
  -H "Authorization: ${MOBSF_API_KEY}" \
  -d "hash=${HASH}" \
  -o mobsf-report.pdf
```

Optionally fetch `/api/v1/scorecard` for the summary security score and CVSS breakdown.

### 4. Run dynamic analysis (optional, authorized Android targets only)

When runtime verification is required (e.g., testing TLS certificate pinning, runtime keystore access, or live API endpoints):

1. Boot a rooted Android emulator (Android Studio AVD / Genymotion) reachable by MobSF.
2. Initialize MobSF dynamic setup (`/api/v1/android/mobsfy`) and launch the app inside the instrumented environment.
3. Attach Frida scripts to observe sensitive API calls, file writes, and unpinned TLS traffic, then stop the session and pull the dynamic report.

### 5. Triage and map findings to OWASP MASVS

Review `mobsf-report.json` by category and filter out third-party SDK noise before filing issues:

| Area | What to verify |
|------|----------------|
| Manifest / Info.plist | `android:debuggable=false`, `allowBackup=false`, minimal permissions, no unintended exported activities/services/receivers, ATS / `network_security_config.xml` |
| Code & Crypto | No ECB mode, hardcoded IVs, MD5/SHA1 for security, `WebView` `setJavaScriptEnabled` + `addJavascriptInterface` exposure, SQLite raw query concatenation |
| Secrets | Distinguish real credentials/tokens from public identifiers (e.g., Firebase project IDs or OAuth client IDs) |
| Binary Hardening | PIE, stack canaries, NX, ARC, stripped symbols (`.so` and Mach-O binaries) |
| Trackers & Domains | Unexpected third-party trackers, HTTP (non-HTTPS) endpoints, or staging URLs left in release builds |

### 6. Enforce gate and clean up

Fail the CI check if any confirmed High-severity finding or unmitigated secret appears in first-party code. In shared or ephemeral MobSF instances, delete temporary scan artifacts via `POST /api/v1/delete_scan` when retention is not desired.

## Rules

- Never embed `MOBSF_API_KEY` or extracted application secrets in commits, logs, or markdown reports.
- Bind local Docker ports to `127.0.0.1` rather than `0.0.0.0` unless explicitly deployed behind authenticated network controls.
- Confirm every flagged secret or crypto finding in source/decompiled code before failing a release gate; MobSF regex secret scanners can produce false positives on public constants.
- Never run dynamic instrumentation against production user accounts or unauthorized third-party binaries.
- Redact sensitive tokens, internal URLs, and PII from `mobsf-report.json` before sharing externally.

## Output format

```markdown
# MobSF Assessment: <app-name> (<version / scan_type>)

- **Artifact Hash:** <md5>
- **Security Score:** <score>/100
- **Analysis Mode:** Static / Static + Dynamic

## Critical & High Findings
| ID | MASVS Category | Component / File | Finding | Verified? | Remediation |
|----|----------------|------------------|---------|-----------|-------------|

## Manifest, Binary & Network Checks
- Debuggable / Backup / Cleartext flags
- Binary protections (PIE, Stack Canary, ARC)

## Gate Decision
PASS / FAIL (with justification and exception owner if waived)
```

## Error handling

| Condition | Action |
|-----------|--------|
| Missing `MOBSF_API_KEY` or HTTP 401 | Prompt user to supply `MOBSF_API_KEY` from the MobSF UI/env without printing secrets |
| Upload fails or unsupported extension | Verify file exists and is `.apk`, `.aab`, `.ipa`, `.appx`, or `.zip` |
| Static scan times out on large binary | Increase HTTP client timeout; check MobSF container memory limits (recommend >= 4 GB RAM) |
| Dynamic analyzer cannot connect to emulator | Confirm `adb devices` sees the emulator and MobSF container has network/ADB access |

## Examples

**Input:** `Run a static MobSF scan on build/app-release.apk against http://127.0.0.1:8000 and summarize High findings.`

**Output:** Uploads `app-release.apk` to `/api/v1/upload`, runs `/api/v1/scan` and `/api/v1/report_json`, verifies 2 High findings (`android:allowBackup="true"` and an exported `DeepLinkActivity` missing input validation) while dismissing 1 false-positive public Google Maps API key, and returns a structured MASVS remediation table with a `FAIL` gate recommendation.

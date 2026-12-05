# mobsf-mobile-security-scanner

## What it does

Automates mobile application security testing (SAST and DAST) for Android (`.apk`, `.aab`), iOS (`.ipa`), Windows (`.appx`), and zipped mobile source code using Mobile Security Framework (MobSF) via Docker and its REST API, then triages findings against OWASP MASVS/MASTG.

## Why it exists

Manual mobile security reviews miss manifest misconfigurations, weak cryptography, insecure WebViews, and missing binary protections across release builds. Integrating MobSF through a deterministic API workflow catches regressions early while separating true first-party vulnerabilities from third-party SDK noise.

## When to use

- Pre-release security checks for Android and iOS builds.
- CI/CD pipeline gating using MobSF JSON reports and security scorecards.
- Auditing mobile apps for hardcoded secrets, insecure network configurations, and binary hardening flags.
- Authorized dynamic instrumentation with Frida in an emulator environment.

## When not to use

- Scanning web applications or standalone backend APIs (use `owasp-zap-dast-scanner`).
- Reverse-engineering or dynamically testing third-party applications without explicit authorization.

## Requirements

- Docker (or an existing MobSF server instance with >= 4 GB RAM recommended).
- `curl` and `jq` for REST API automation.
- A valid `MOBSF_API_KEY` stored in an environment variable or CI secret store.
- Android emulator / Genymotion + ADB access (only if running dynamic analysis).

## How to use

1. Start MobSF locally or point `MOBSF_URL` to your CI MobSF server and export `MOBSF_API_KEY`.
2. Ask your agent to run `mobsf-mobile-security-scanner` on your `.apk`, `.ipa`, or source `.zip`.
3. The agent uploads the artifact, triggers `/api/v1/scan`, downloads JSON/PDF reports, verifies findings against MASVS, and produces a gate report.

## Example

```bash
export MOBSF_URL="http://127.0.0.1:8000"
export MOBSF_API_KEY="<your-key>"
# Agent runs upload -> scan -> report_json and summarizes verified High/Warning issues
```

## Limitations

- Regex-based secret scanning can flag public keys or SDK constants as secrets; human or code-level verification is required.
- iOS dynamic analysis requires jailbroken/specialized instrumentation environments and is not supported by standard Docker containers alone.
- Large binaries may exceed default HTTP client timeouts if the MobSF host lacks sufficient CPU/RAM.

## Source and attribution

Originally authored for Community List based on official Mobile Security Framework (MobSF) documentation (`https://mobsf.github.io/docs/` and `https://github.com/MobSF/Mobile-Security-Framework-MobSF`). No third-party skill content is copied.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).

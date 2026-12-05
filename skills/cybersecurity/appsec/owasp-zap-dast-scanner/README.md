# owasp-zap-dast-scanner

## What it does

Executes automated Dynamic Application Security Testing (DAST) against web applications and REST, GraphQL, or SOAP APIs using OWASP ZAP Docker packaged scans (`zap-baseline.py`, `zap-full-scan.py`, `zap-api-scan.py`) and the declarative ZAP Automation Framework.

## Why it exists

Static code scanners cannot observe runtime HTTP headers, authentication state transitions, TLS/cookie behavior, or live injection flaws. Standardizing ZAP invocation prevents accidental active attacks against production while giving CI/CD pipelines reproducible, triaged DAST reports.

## When to use

- Passive header, cookie, and passive-rule checks against production web apps (`zap-baseline.py`).
- Full active DAST scanning against staging or ephemeral preview environments (`zap-full-scan.py`).
- Automated security testing of OpenAPI, GraphQL, or SOAP endpoints (`zap-api-scan.py`).
- Complex authenticated scans orchestrated via a version-controlled Automation Framework YAML plan.

## When not to use

- Source-level SAST or dependency CVE scanning (use `semgrep-custom-security-ruleset-authoring` or `dependency-vulnerability-triage`).
- Active scanning against production databases/services or targets without explicit authorization.

## Requirements

- Docker (`zaproxy/zap-stable` or `ghcr.io/zaproxy/zaproxy:stable`).
- Network reachability from the ZAP container to the target URL.
- For API scans: an OpenAPI, GraphQL, or SOAP definition file or endpoint.
- For authenticated scans: test account credentials or bearer token injected via environment variables.

## How to use

1. Determine the target environment tier (`production` -> baseline passive only; `staging`/`local` -> API/full/active allowed).
2. Ask your agent to run `owasp-zap-dast-scanner` with your target URL, scan profile, and optional OpenAPI spec or Automation Framework YAML.
3. Review the generated HTML/JSON report and verified remediation table.

## Example

```bash
docker run --rm -v "$(pwd):/zap/wrk/:rw" -t zaproxy/zap-stable zap-api-scan.py \
  -t https://staging.example.com/openapi.json \
  -f openapi \
  -r zap-api.html \
  -J zap-api.json
```

## Limitations

- Traditional spidering misses client-side SPA routes unless `spiderAjax` (`-j`) or an OpenAPI/HAR seed is supplied.
- Active scanning generates substantial request volume and mutating payloads that can corrupt non-ephemeral state or trigger WAF/rate-limit blocks.
- Automated DAST cannot reliably discover business-logic authorization flaws like complex cross-tenant BOLA without custom scripts.

## Source and attribution

Originally authored for Community List based on official OWASP ZAP documentation (`https://www.zaproxy.org/docs/desktop/addons/docker/` and `https://www.zaproxy.org/docs/desktop/addons/automation-framework/`). No third-party skill content is copied.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).

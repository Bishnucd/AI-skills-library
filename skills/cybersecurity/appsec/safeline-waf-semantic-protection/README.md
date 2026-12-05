# safeline-waf-semantic-protection

## What it does

Deploys, configures, and tunes Chaitin SafeLine WAF as a semantic-analysis reverse proxy using Docker Compose and the SafeLine Open API (`/api/open/site`), protecting web applications and APIs against SQLi, XSS, RCE, SSRF, bots, and layer-7 floods.

## Why it exists

Traditional regex-based WAFs suffer from high false-positive rates and trivial obfuscation bypasses. SafeLine parses HTTP payloads with an intelligent semantic analysis engine, and following a structured rollout (`Monitor` -> scoped whitelists -> `Balanced`) prevents production outages while blocking real attacks.

## When to use

- Standing up a self-hosted reverse-proxy WAF in front of web apps or APIs.
- Automating virtual-host onboarding and rule management via SafeLine's Open API (`X-SLCE-API-TOKEN`).
- Mitigating layer-7 floods, credential stuffing, and OWASP Top 10 injection payloads while tuning false positives safely.

## When not to use

- As a substitute for fixing underlying code vulnerabilities (use WAFs as defense-in-depth alongside code/dependency remediation).
- On unsupported CPU architectures without verifying SafeLine Community Edition requirements (Linux `x86_64`).

## Requirements

- Linux `x86_64` host with Docker (`>= 20.10.14`) and Docker Compose (`>= 2.0.0`).
- Ports `80`/`443` for reverse-proxy traffic and restricted port `9443` for the Management UI and Open API.
- TLS certificates for protected HTTPS domains and an API token (`X-SLCE-API-TOKEN`) if automating via Open API.

## How to use

1. Prepare the host environment and `.env` configuration (with restricted access to port `9443`).
2. Ask your agent to run `safeline-waf-semantic-protection` with your domain, upstream URL, and rollout mode.
3. The agent guides Docker Compose deployment or Open API site registration, starts in `Monitor` mode, configures scoped whitelists and rate limits, and verifies protection before promoting to `Balanced`.

## Example

```bash
export SAFELINE_HOST="waf-admin.internal"
export SAFELINE_API_TOKEN="<your-token>"
# Agent registers site via POST /api/open/site in Monitor mode and verifies rules
```

## Limitations

- SafeLine Community Edition primarily targets Linux `x86_64`; ARM64 or multi-node clustering may require commercial editions.
- Reverse-proxy WAF deployment introduces a network hop and requires proper `X-Forwarded-For` / `X-Real-IP` trust configuration on upstream servers.
- Aggressive `Strict` semantic thresholds can flag legitimate rich-text or code-snippet submissions unless scoped whitelists are configured.

## Source and attribution

Originally authored for Community List based on official Chaitin SafeLine WAF documentation (`https://docs.waf.chaitin.com/` and `https://github.com/chaitin/SafeLine`). No third-party skill content is copied.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).

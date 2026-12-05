---
name: safeline-waf-semantic-protection
description: Deploys, configures, and tunes Chaitin SafeLine WAF as a semantic-analysis reverse proxy using Docker Compose and the SafeLine Open API. Use when protecting web applications and APIs against SQLi, XSS, RCE, SSRF, bots, and layer-7 floods without fragile regex rules.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# SafeLine WAF Semantic Protection

Deploys and operates Chaitin SafeLine WAF as a reverse proxy in front of web applications and APIs, combining semantic payload analysis, rate limiting, bot challenges, and Open API automation.

## When to use

- Deploying a self-hosted reverse-proxy Web Application Firewall (WAF) via Docker Compose to protect web apps or APIs.
- Mitigating SQLi, XSS, RCE, SSRF, XXE, and path traversal using SafeLine's semantic analysis engine rather than brittle signature regexes.
- Automating site onboarding, upstream routing, and attack log retrieval through SafeLine's Open API (`/api/open/site`).
- Tuning false positives safely from `Monitor` mode to `Balanced` or `Strict` enforcement, plus configuring rate limiting and bot challenges.

Do not use this skill for source-level vulnerability patching (a WAF mitigates runtime exploits, it does not replace code fixes), or on unsupported hosts without verifying Docker/Compose architecture compatibility.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Protected domain(s) | yes | Public hostnames (`app.example.com`) and TLS certificate strategy |
| Upstream origin(s) | yes | Internal backend URLs (`http://10.0.1.25:8080`) |
| Host environment | yes | Linux x86_64 (Community Edition), Docker >= 20.10.14, Compose >= 2.0.0 |
| Protection mode | no | `monitor` (recommended initial rollout), `balanced`, or `strict` |
| Open API token | no | Generated in Management UI (`X-SLCE-API-TOKEN`), stored via env var |

## Workflow

### 1. Verify host prerequisites and deploy SafeLine

Confirm host architecture (`uname -m` -> `x86_64` for Community Edition), Docker/Compose versions, and port availability (`80`, `443` for Tengine proxy traffic; `9443` for Management UI).

Prepare the installation directory (e.g., `/data/safeline`) and configure `.env` before starting the stack:

```env
SAFELINE_DIR=/data/safeline
IMAGE_TAG=latest
MGT_PORT=9443
POSTGRES_PASSWORD=<strong-random-password>
SUBNET_PREFIX=172.22.222
```

Start and verify containers:

```bash
cd /data/safeline
docker compose up -d
docker compose ps
```

Restrict firewall / security group access to `MGT_PORT` (`9443`) so only admin VPN or bastion IPs can reach the management console.

### 2. Register protected sites and upstreams

Add each application either in the Management UI (`https://<host-ip>:9443`) or programmatically via the SafeLine Open API (`/api/open/site`) using an API token generated under **System Management -> API Tokens**:

```bash
curl -sS -X POST "https://${SAFELINE_HOST}:9443/api/open/site" \
  -H "X-SLCE-API-TOKEN: ${SAFELINE_API_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "ports": ["443"],
    "server_names": ["app.example.com"],
    "upstreams": ["http://192.168.10.50:8080"],
    "comment": "Primary web app",
    "load_balance": { "balance_type": 1 }
  }'
```

Verify upstream health checks, TLS termination settings, and real client IP forwarding (`X-Forwarded-For` / `X-Real-IP`) so downstream apps log true client addresses.

### 3. Roll out semantic protection safely (`Monitor` -> `Balanced`)

1. Start newly onboarded sites in **Monitor** (observation) mode so SafeLine evaluates HTTP requests with its semantic parser and records attack events without dropping legitimate traffic.
2. Review attack logs over a representative traffic window (or staging regression suite) for false positives (e.g., rich-text CMS editors, base64 payloads, GraphQL/SQL-like query strings).
3. Add **scoped Custom Whitelists** (matching exact URI path, HTTP method, and parameter/header name, or specific semantic module) rather than disabling WAF protection globally.
4. Promote the site to **Balanced** mode (recommended production default) once false positives are cleared, reserving **Strict** mode for high-risk endpoints after testing.

### 4. Configure rate limiting, bot defense, and IP controls

- **Rate Limiting / Anti-Flood (CC):** Set per-IP request thresholds on expensive endpoints (`/login`, `/api/auth/token`, `/search`, `/register`) to return `429` or trigger challenges on bursts.
- **Bot / Human Challenge:** Enable interactive verification / anti-bot challenge for automated scraping or credential-stuffing paths while exempting authenticated machine-to-machine webhook IPs.
- **IP Allowlist / Blocklist:** Explicitly allow trusted health-checkers, monitoring probes, and payment webhook CIDRs before enforcing strict blocks.

### 5. Monitor telemetry and validate end-to-end

1. Confirm normal application flows (`200`/`3xx` responses, WebSocket/gRPC/upload sizes if applicable) pass through SafeLine cleanly.
2. Verify known attack payloads (e.g., `' OR 1=1--`, `<script>alert(1)</script>`, `../../etc/passwd`) are blocked (`403`) in `Balanced` mode in a staging test.
3. Export attack events via `/api/ReportResultAPI` or forward WAF logs to your SIEM for alerting and incident response.

## Rules

- Never expose the SafeLine management port (`9443`) to the public internet; restrict it to VPN/bastion/allowlisted admin IPs.
- Never commit `SAFELINE_API_TOKEN`, `POSTGRES_PASSWORD`, or TLS private keys to source control.
- Always onboard production sites in **Monitor** mode first and verify normal application workflows before switching to blocking (`Balanced` / `Strict`).
- Never suppress a false positive by turning off the entire semantic engine globally; scope whitelist exceptions narrowly to the specific path, parameter, and rule.
- Always back up `/data/safeline` configuration and PostgreSQL state before upgrading `IMAGE_TAG`.

## Output format

```markdown
# SafeLine WAF Rollout Plan / Audit: <domain>

- **Deployment:** Docker Compose (`MGT_PORT` restricted to <admin-cidr>)
- **Upstream:** <upstream-url>
- **Protection Mode:** <Monitor | Balanced | Strict>

## Site & Proxy Configuration
- Ports / TLS / Real-IP headers

## Protection & Exception Rules
| Control | Scope (Path / Param) | Mode / Threshold | Notes |
|---------|----------------------|------------------|-------|

## Verification Checks
- Legitimate traffic regression pass/fail
- Synthetic attack block verification (staging)
```

## Error handling

| Condition | Action |
|-----------|--------|
| Docker subnet conflict on startup | Adjust `SUBNET_PREFIX` in `.env` (e.g., `172.22.223`) and rerun `docker compose up -d` |
| HTTP 401/403 from Open API | Verify `X-SLCE-API-TOKEN` is active and request targets `MGT_PORT` (`9443`) |
| Legitimate payloads blocked (403) | Inspect attack event ID in Management UI, confirm trigger parameter, and add a scoped whitelist |
| Backend sees SafeLine container IP | Enable/forward `X-Forwarded-For` / `X-Real-IP` and configure trusted proxy settings on the upstream server |

## Examples

**Input:** `Onboard api.example.com (upstream http://10.0.2.15:8080) onto SafeLine WAF safely without breaking webhook callbacks.`

**Output:** Configures `/data/safeline/.env` with restricted `9443` access, registers `api.example.com` via `POST /api/open/site` in `Monitor` mode, adds an IP allowlist rule for verified webhook provider CIDRs and path-scoped rate limiting on `/v1/auth/login`, verifies zero false positives across staging traffic, and transitions the site to `Balanced` mode.

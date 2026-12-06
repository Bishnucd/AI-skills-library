---
name: deploy-checklist
description: Executes a 26-point pre-deployment and post-launch readiness checklist item by item (hosting, DNS/SSL, legal policies, accessibility, SEO/GEO, analytics, Lighthouse, broken links, and free-tier limits), writing clear plain-language instructions for each item into DEPLOY_CHECKLIST.md. Use when preparing or verifying an app for production launch.
license: MIT
metadata:
  author: community-list
  version: "1.1.0"
  created: "2026-12-06"
---

# Deploy Checklist

Guides an agent through a complete **26-point** pre-deployment and launch checklist **one item at a time**, verifying every release gate in order and writing a clear, plain-language Markdown report (`DEPLOY_CHECKLIST.md`) explaining what to do for each item, what was checked, and what must be fixed before or right after launch.

## When to use

- Running a structured pre-launch and post-deploy readiness check for a website, SaaS, or full-stack web application.
- Verifying hosting, DNS/SSL, environment variables, legal/privacy policies, accessibility, SEO/GEO, indexing, analytics, Lighthouse performance, and live forms/links sequentially without skipping items.
- Evaluating free-tier hosting/service constraints (Vercel, Netlify, Cloudflare Pages, Railway, Supabase, MongoDB Atlas, Resend, MailerSend, Umami, Plausible, Tally) before traffic hits production.

Do not use this skill as a substitute for deep vulnerability auditing (pair it with `security-checklist`).

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Target scope | yes | Repository path, staging/production URLs, and hosting/DNS provider details |
| Extra checklist items | no | Optional release-specific checks (deduplicated against items `1`–`26`) |
| Output Markdown path | no | Defaults to `DEPLOY_CHECKLIST.md` in the target project root |
| Business type | no | Commercial SaaS vs personal/hobby, local business vs global web app (controls Hobby tier & Google Business Profile applicability) |

## Checklist Items

Work through every item below **strictly in order (`1` to `26`)**, deduplicating any newly supplied items against this list:

### Hosting, backend/frontend & domain setup

1. **Push Completed Code to GitHub & Lock Branch Hygiene** — Push the completed, tested codebase to GitHub with clean `.gitignore` rules (never commit `.env` or secrets), pin dependency lockfiles, and protect the `main` branch against accidental force-pushes.
2. **Provision Backend, Database & Check Tier Limits** — Deploy backend services and databases (e.g., Railway, Render, Fly.io, Supabase, MongoDB Atlas, or a VPS / AWS EC2 for sustained traffic); confirm free-tier sleep/pause rules (e.g., Railway trial limits, Supabase 7-day inactivity pause, MongoDB M0 30-day pause & no auto-backups) won't break production.
3. **Configure Production Environment Variables & Secrets** — Set all required production env vars (DB URLs, auth secrets, payment/webhook keys, AI API keys) inside your hosting provider or secret manager, verify `.env.example` documents every key, and confirm startup fails fast if a required key is missing.
4. **Inspect Build & Deployment Logs** — Trigger a fresh production build and inspect runtime/deploy logs to confirm zero unhandled exceptions, missing environment errors, crash-restart loops, or failing migrations.
5. **Deploy Frontend (Static vs SSR Runtime)** — Deploy static sites to an edge CDN (`Cloudflare Pages`, `Vercel`, `Netlify`); deploy SSR apps (`Next.js`, `Nuxt`, `Remix`, `SvelteKit`) to a compatible Node/Edge runtime and verify dynamic routes and API routes work.
6. **Set Up CI/CD, Email & Server-Side AI Integrations** — Wire CI checks (tests/lint/build) on pull requests, configure transactional email (`Resend` / `MailerSend` with `SPF`/`DKIM`/`DMARC` DNS records verified), and keep any Generative AI API calls strictly server-side with spend/rate caps.
7. **Connect Custom Domain & Configure DNS** — Add your custom domain (e.g., GoDaddy/Namecheap) to `Cloudflare` or your host's DNS, configure `A`/`AAAA`/`CNAME` records plus `www` -> apex (or apex -> `www`) canonical redirects, and verify DNS propagation.
8. **Enable SSL/TLS & Enforce HTTPS** — Enable TLS certificates (`Cloudflare Full (Strict)` or host-managed HTTPS), force HTTP -> HTTPS redirects, and verify zero browser mixed-content warnings on assets or API calls.
9. **Run Frontend + Backend Integration Smoke Test** — Test the live custom domain end-to-end: frontend pages load cleanly, API calls succeed without CORS errors, login/auth sessions work, database reads/writes persist, and transactional emails deliver.

### Legal, privacy, accessibility & content compliance

10. **Publish Privacy Policy & Data Collection Disclosure** — Publish a clear Privacy Policy stating exactly **what user data you collect** (emails, names, IPs, analytics, payment metadata), why you collect it, third-party processors used, retention windows, and how users can request deletion.
11. **Publish Terms and Conditions & Refund Policy** — Publish Terms and Conditions (acceptable use, liability limits, governing law) and a clear **Refund / Cancellation Policy** for any paid plans, trials, subscriptions, or digital/physical sales.
12. **Publish Cookie Policy & Gate Cookie/Form Consent** — Publish a Cookie Policy explaining essential vs tracking cookies, block non-essential analytics/ad cookies until consent is granted where required, and include explicit policy-consent checkboxes on signup, contact, and `Tally` forms.
13. **Audit Third-Party Embeds & Scripts** — Inventory all external embeds and scripts (`Tally`, YouTube, maps, chat widgets, fonts, analytics) to verify they load over HTTPS, comply with CSP, do not drop undisclosed tracking cookies, and do not degrade page speed.
14. **Verify Image Alt Text & Color Contrast** — Confirm every meaningful image and icon button has descriptive `alt` text (or `aria-hidden="true"` if decorative), and ensure text/buttons meet WCAG AA contrast (`>= 4.5:1` normal text, `>= 3:1` large text and UI controls).
15. **Verify Keyboard-Friendly Forms & Clear Buttons** — Navigate every page, menu, modal, and form using keyboard only (`Tab`, `Shift+Tab`, `Enter`, `Esc`), confirming visible focus outlines, proper `<label>`/`for` bindings, clear error messages, and unambiguous action button text.
16. **Remove Fake Reviews, Unsupported Claims & Add Disclaimers** — Audit marketing copy to eliminate fabricated testimonials/reviews or unverified metric claims, and add required legal, financial, health, affiliate, or AI-output disclaimers.
17. **Verify Copyrighted Media & Local Legal Compliance** — Confirm all images, icons, fonts, and videos are original or properly licensed (never unattributed copyrighted stock), and verify regional requirements (GDPR/CCPA, e-commerce tax/invoicing, age restrictions).

### SEO, GEO, analytics, QA & launch discovery

18. **Set Up Google Search Console & Verify Page Indexing** — Verify the live domain in Google Search Console (via DNS TXT), submit the site, and explicitly inspect key URLs to confirm Google is actually indexing your pages (indexing is never guaranteed automatically).
19. **Configure `robots.txt` & Submit XML Sitemap** — Verify `/robots.txt` allows public pages, disallows `/admin`, `/api`, and private routes, and links to `/sitemap.xml`; generate a valid XML sitemap and submit it inside Google Search Console.
20. **Verify Meta Titles, Descriptions & Social Previews** — Ensure every public page has a unique `<title>` (`50–60` chars), meta `description` (`140–160` chars), canonical URL (`<link rel="canonical">`), and Open Graph / Twitter share cards.
21. **Optimize for SEO & GEO (Generative Engine Optimization)** — Use one clear `<h1>` per page with logical `<h2>`/`<h3>` hierarchy, semantic HTML, Schema.org JSON-LD structured data, direct factual answers/FAQs, and optional `/llms.txt` so both search engines and AI answer engines parse and cite your content accurately.
22. **Connect Analytics & Conversion Tracking** — Set up website analytics (`Umami`, `Plausible`, or `Google Analytics`) aligned with consent rules, and verify conversion events (signups, form submits, purchases, demo bookings) fire accurately once per action.
23. **Run Lighthouse Audit & Iterate Until Satisfactory** — Run `npx lighthouse <live-url>` (mobile throttled emulation) for Performance, Accessibility, Best Practices, and SEO; fix oversized images, render-blocking scripts, CLS layout shifts, or missing tags and re-run until scores are satisfactory.
24. **Fix Mobile Responsiveness** — Test key routes at mobile (`375px`), tablet (`768px`), and desktop (`1440px`) viewports; eliminate horizontal overflow, clipped modals, overlapping sticky bars, and cramped tap targets (`>= 44x44px`).
25. **Check for Broken Links & Test All Forms/Buttons** — Crawl the live site for `404`/`5xx` internal or external links, dead images, and broken redirects, then test every button and form submission (contact, `Tally`, auth, checkout) including error states.
26. **Set Up Google Business Profile, Directories & Backlinks** — For local or public commercial brands, create/verify a Google Business Profile (consistent name, address/service area, hours, URL), submit to relevant trustworthy directories, and build genuine relevant backlinks (mark `N/A` if internal/non-local).

## Free-for-Dev Stack Reference (Verify Before Launch)

Reference baseline from official free tiers (always confirm current provider limits before commercial launch):

| Tool / Role | Free Tier Summary | Key Production Gotcha |
|-------------|-------------------|-----------------------|
| **GitHub** | Unlimited public/private repos + Actions minutes (free public, capped private) | Private repo CI minutes are metered monthly |
| **Cloudflare Pages** | Unlimited static bandwidth, 500 builds/month | Static/JAMstack unless paired with Workers |
| **Vercel (Hobby)** | 100 GB bandwidth, 6,000 build min/month | **Non-commercial use only** on Hobby tier |
| **Netlify (Free)** | Credit-based bandwidth (~15–30 GB), 300 build min/month | Site pauses automatically if monthly credits exhaust |
| **Railway (Trial/Free)** | Limited trial/usage credit | Services sleep after inactivity; use VPS/EC2 or paid plan for heavy prod |
| **Supabase (Free)** | 500 MB Postgres, 1 GB storage, 5 GB egress, 50k MAU | **Pauses after 7 days of inactivity**; max 2 free projects |
| **MongoDB Atlas (M0)** | 512 MB storage, 500 connections, 100 ops/sec | **No automated backups**; pauses after 30 days inactivity |
| **Resend (Free)** | 3,000 emails/month, 100/day, 3 domains | Hard `429` error once daily/monthly cap hits |
| **MailerSend (Free)** | 500 emails/month, 100/day | Evaluation/low-volume tier only |
| **Tally (Free)** | Unlimited forms & submissions, logic, webhooks, 10 MB uploads | Shows "Made with Tally" badge; custom domain requires Pro |
| **Umami** | Cloud Hobby: 100k events/mo, 1 site, 6-mo retention; self-host: unlimited | Cloud pauses collection above 100k events/month |
| **Plausible** | Cloud: 30-day trial only (paid thereafter); self-host CE (AGPL): free | No free hosted cloud tier; self-hosting requires Postgres + ClickHouse |

## Workflow

### 1. Lock the checklist order & deduplicate

1. Load items `1`–`26` from `## Checklist Items` plus any extra items supplied by the user.
2. Deduplicate before running: merge exact or semantic duplicates into one canonical item.
3. Initialize `DEPLOY_CHECKLIST.md` with an overview table listing every item as `PENDING`.

### 2. Process every item one by one (strictly sequential)

Work through item `1` to `N` in order. For **each single item**:

1. **Explain what to do in clear words:** Write a plain-language explanation of why the check matters before launch and concrete step-by-step instructions.
2. **Verify against the target:** Inspect source code, hosting configs, DNS/SSL, live URLs, policies, forms, or command output.
3. **Assign an explicit status:** `[x]` **PASS**, `[ ]` **FAIL**, `[ ]` **BLOCKED** (requires cloud/console access), or `[-]` **N/A** (with reason).
4. **Record evidence and remediation:** Cite exact files, URLs, or command outputs; provide step-by-step fixes for any `FAIL` or `BLOCKED` item.
5. **Iterate until satisfactory:** Re-run failed builds, Lighthouse audits, broken-link checks, or integration tests after fixing until clean.

### 3. Perform completeness pass & release decision

Confirm all `1..N` items appear in `DEPLOY_CHECKLIST.md` with zero skipped items and issue an explicit **GO / NO-GO** release decision.

## Rules

- **One by one, no skipping:** Never skip an item or declare launch-ready while critical checks (`1`–`9`, `10`–`12`, `23`–`25`) are `FAIL`.
- **No duplicates:** Keep all added checks deduplicated.
- **Never mark `[x]` without proof:** Only check `[x]` after observing actual file, URL, or command verification.
- **Clear, plain explanations:** Every item in `DEPLOY_CHECKLIST.md` must explain *what to do* clearly for developers and founders alike.
- **Protect secrets:** Never paste real API keys, DB credentials, or tokens into `DEPLOY_CHECKLIST.md`.

## Output format

Write the report to `DEPLOY_CHECKLIST.md` (or user-specified `.md` path):

```markdown
# Deploy Checklist Report: <Project / Release>

- **Date:** YYYY-MM-DD
- **Scope:** <repo / live URL / hosting stack>
- **Summary:** X Passed | Y Failed | Z Blocked | W N/A (Total: N)
- **Release Decision:** GO / NO-GO

## Overview Table
| # | Check Name | Status | Summary |
|---|------------|--------|---------|
| 1 | Push Completed Code to GitHub & Lock Branch Hygiene | PASS / FAIL / BLOCKED / N/A | <short note> |

---

## Detailed Checks (One by One)

### 1. Push Completed Code to GitHub & Lock Branch Hygiene
- **Status:** `[x]` PASS (or `[ ]` FAIL / `[ ]` BLOCKED / `[-]` N/A)
- **Why it matters:** <1-2 plain sentences>
- **What to do:**
  1. <clear step 1>
  2. <clear step 2>
- **What was checked (Evidence):** <exact files, URLs, or command results>
- **Remediation (if failed/blocked):** <exact fix steps or "None needed — verified.">
```

## Error handling

| Condition | Action |
|-----------|--------|
| Check depends on live registrar/Search Console/host dashboard | Mark `BLOCKED`, write exact verification instructions for the user, and continue to next item |
| Site has no paid plans or local physical presence | Mark Refund Policy (`#11`) or Google Business Profile (`#26`) `[-]` N/A with reason |
| Duplicate check submitted | Deduplicate against existing `1`–`26` items and keep one clear entry |

## Examples

**Input:** `Run deploy-checklist on ./my-saas-app and https://myapp.example.com before launch.`

**Output:** Walks sequentially through items `1`–`26` (checking GitHub push, hosting tier limits, env vars, SSL, frontend+backend smoke test, legal/cookie policies, WCAG contrast/forms, Search Console/sitemap/robots/SEO+GEO, analytics, Lighthouse, mobile layout, broken links, and buttons/forms), explains what to do for each in `DEPLOY_CHECKLIST.md`, and issues an evidence-backed `GO` or `NO-GO` decision.

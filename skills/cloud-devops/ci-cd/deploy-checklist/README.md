# deploy-checklist

## What it does

Executes a comprehensive **26-point** pre-deployment and launch readiness checklist **one by one** against a target project and live domain, verifying hosting, DNS/SSL, free-tier limits, legal/privacy policies, accessibility, SEO/GEO, Search Console indexing, analytics, Lighthouse scores, mobile responsiveness, broken links, and live forms/buttons, then outputs a clear, plain-language `DEPLOY_CHECKLIST.md` report with a `GO` / `NO-GO` decision.

## Why it exists

Launching without a structured checklist leads to missing production env vars, sleeping free-tier databases, missing legal/cookie consent, unindexed pages, broken forms, or slow mobile performance. Sequential verification with plain-English "What to do" steps prevents avoidable launch-day failures.

## When to use

- Running a complete pre-launch and post-deploy verification pass on a web app, SaaS, or landing site.
- Checking free-tier stack limits (GitHub, Vercel, Netlify, Cloudflare Pages, Railway, Supabase, MongoDB Atlas, Resend, MailerSend, Umami, Plausible, Tally) before public traffic.
- Generating a clear `.md` checklist explaining what each launch step requires and whether it passed.

## When not to use

- As a replacement for deep application security testing (pair it with `security-checklist`).

## Covered Categories (26 Checks)

- **Hosting, backend/frontend & domain setup (1–9):** GitHub & branch hygiene, backend/DB & tier limits, production env vars, build/deploy logs, static/SSR frontend deploy, CI/CD + email/AI config, custom domain & DNS, SSL/HTTPS, end-to-end smoke test.
- **Legal, privacy, accessibility & content compliance (10–17):** Privacy Policy & data disclosure, Terms & Refund Policy, Cookie Policy & cookie/form consent, third-party embeds, alt text & contrast, keyboard/form/button a11y, claims/reviews/disclaimers, copyrighted media & local laws.
- **SEO, GEO, analytics, QA & launch discovery (18–26):** Google Search Console & indexing check, `robots.txt` & XML sitemap, meta titles/descriptions/OG tags, SEO & GEO optimization, analytics & conversion tracking, Lighthouse audit, mobile responsiveness, broken links & live forms/buttons, Google Business Profile/directories/backlinks.

## Requirements

- Access to the target repository, build/deploy configs, and staging/live URLs.
- Optional tools: `npx lighthouse`, browser testing, and access to DNS/Search Console/hosting dashboards.

## How to use

1. Point your agent at your project directory and target domain (and optionally supply any extra non-duplicate checks).
2. Run `deploy-checklist`.
3. The agent checks items `1`–`26` sequentially and writes the explained results and `GO` / `NO-GO` decision to `DEPLOY_CHECKLIST.md`.

## Example

```text
Use deploy-checklist on ./my-saas-app and https://app.example.com and write DEPLOY_CHECKLIST.md.
```

## Limitations

- Registrar DNS, Google Search Console, hosting dashboards, and Google Business Profile steps that require authenticated consoles not accessible locally are marked `BLOCKED` with step-by-step manual instructions.
- Free-tier quotas change over time; verify current provider pricing pages before relying on free limits for commercial production workloads.

## Source and attribution

Originally authored for Community List. Format follows the Agent Skills specification (`https://github.com/agentskills/agentskills`). Free-tier summaries are independently documented from official provider tiers (`free-for.dev` used as a discovery reference only; no third-party text is copied).

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).

---
name: hand-raiser-lead-router
description: Captures, qualifies, enriches, and routes high-intent inbound hand-raiser leads (demo requests, pricing inquiries, contact forms) into SLA-tracked SDR call lists and personalized outreach drafts. Use when triaging inbound leads, auditing unconverted hand-raisers, or automating speed-to-lead workflows.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# Hand-Raiser Lead Router

Automates Go-To-Market (GTM) triage for high-intent inbound **hand-raisers**—prospects who explicitly request a demo, submit pricing/contact forms, or trigger high-intent product actions—minimizing speed-to-lead decay and preventing unconverted warm leads from slipping through CRM cracks.

## When to use

- Triaging new inbound demo, sales-contact, or enterprise pricing requests against Ideal Customer Profile (ICP) criteria.
- Auditing CRM exports to build a daily **unconverted hand-raiser call list** for SDRs/AEs.
- Generating instant Slack/CRM routing digests and personalized first-touch follow-up drafts tied to the prospect's exact intent signal.

Do not use this skill for cold unsolicited spam blasts or scraping personal contact data without lawful GTM consent.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Inbound lead payload or CRM export | yes | Form submission JSON/CSV, CRM view, or webhook fields (name, email, company, intent note, timestamp) |
| ICP & routing rules | yes | Target segments, disqualifiers, territory/owner mapping, and response SLA (e.g., `< 5 min` for Tier 1) |
| Enriched context | no | Product usage, pricing page visits, or prior CRM activity if available |

## Workflow

### 1. Normalize intake & deduplicate

1. Extract lead fields: contact name, work email/domain, company, role/title, stated intent/message, source campaign, and submission timestamp.
2. Check against existing CRM accounts/contacts by domain and email so duplicate records are merged rather than double-routed.

### 2. Score ICP fit and intent urgency

Assign a clear priority tier combining **Intent Signal** and **ICP Fit**:

| Tier | Criteria | SLA Target | Action |
|------|----------|------------|--------|
| **Tier 1 (Hot)** | Explicit demo/pricing request + strong ICP match | `< 5–15 min` | Immediate owner alert + personalized outreach + calendar link |
| **Tier 2 (Warm)** | Unconverted hand-raiser (`> 24h` without meeting booked) or partial ICP fit | Same business day | Add to SDR priority call/follow-up queue with context brief |
| **Tier 3 (Nurture / Disqualify)** | Student/personal email, non-ICP region/size, or support inquiry | Automated | Route to support or self-serve onboarding sequence |

### 3. Audit unconverted hand-raisers (anti-leakage pass)

When auditing a CRM export, flag any Tier 1/2 hand-raiser with **no logged outbound touch within SLA** or **no booked meeting**, surfacing owner assignment gaps and overdue hours.

### 4. Draft contextual Slack alert & first-touch outreach

Generate:
- A crisp internal routing brief (Who raised their hand, Why now, ICP signals, Recommended next step, SLA deadline).
- A short, human, reference-specific first-touch email/DM referencing the exact problem or page the prospect submitted—never generic filler.

## Rules

- Never fabricate firmographic metrics, job titles, or CRM history that were not present in the provided input.
- Never expose sensitive PII or internal CRM credentials in public logs or shared templates.
- Route support tickets and non-sales inquiries cleanly away from sales SLAs.
- Always highlight missing owner assignments or overdue SLA breaches explicitly.

## Output format

```markdown
# Hand-Raiser Triage & Call List

- **Processed Leads:** <N> | **Tier 1:** <X> | **Tier 2 (Unconverted/Follow-up):** <Y> | **Tier 3:** <Z>

## Priority Routing & Call List
| Lead & Company | Intent Signal | Tier | Assigned Owner | SLA / Age | Next Action |
|----------------|---------------|------|----------------|-----------|-------------|

## Personalized Outreach Drafts (Tier 1 / Overdue)
### <Lead Name – Company>
- **Internal Alert:** <2-line Slack/CRM summary>
- **Draft Follow-Up:** <concise, intent-specific email/DM>
```

## Error handling

| Condition | Action |
|-----------|--------|
| Missing ICP rules or owner mapping | Ask once for target ICP criteria and territory/owner rules, or output unrouted priority tiers |
| Missing email domain / personal Gmail only | Flag for manual verification before Tier 1 enterprise routing |
| Duplicate CRM entries detected | Merge signals under the earliest/primary record and note the duplicate |

## Examples

**Input:** `Audit these 14 inbound demo leads from our CRM export and build today's unconverted hand-raiser SDR call list.`

**Output:** Deduplicates 2 repeat submissions, flags 4 Tier 1 enterprise demo requests with 0 logged replies over 18 hours, assigns owners by territory, and produces a prioritized SDR call table plus tailored follow-up drafts referencing each lead's submitted use case.

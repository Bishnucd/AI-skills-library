---
name: identity-eraser-data-broker-optout
description: Locates a user's own exposed personal identifiable information (PII) on public people-search and data-broker directories and guides official opt-out removal requests via browser automation. Use when auditing personal data exposure or submitting authorized privacy deletion requests.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# Identity Eraser (Data Broker Opt-Out)

Automates self-service privacy defense by discovering where a user's **own** personal information (name, address, phone, email) appears on public people-search and data-broker directories, submitting official opt-out/suppression forms, and tracking verification status in a structured removal ledger.

## When to use

- Auditing where your own personal data (PII) is publicly indexed across people-search and data-broker sites.
- Systematically navigating official broker opt-out forms and logging suppression confirmation tickets.
- Generating a reusable opt-out tracker (`OPT_OUT_TRACKER.md`) for follow-up verification (typically 7–30 days later).

Do not use this skill to look up, dox, or alter records for another person without their explicit authorization, or to solve/bypass CAPTCHAs or anti-bot challenges automatically.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| User's authorized identity details | yes | Full name, city/state, and optional opt-out email alias (stored only in local session/tracker—never committed) |
| Target broker list | no | Specific data brokers or general people-search sweep (e.g., Whitepages, Spokeo, Radaris, BeenVerified, FastPeopleSearch) |
| Browser automation session | no | Interactive browser tool/pane so the user can handle CAPTCHAs, SMS, or email confirmations directly |

## Workflow

### 1. Prepare a dedicated opt-out email & tracking ledger

1. Recommend using a dedicated/alias email address for broker opt-out confirmations so personal primary inboxes stay insulated.
2. Initialize a local tracking table (`Broker`, `Profile URL`, `Status`, `Ticket / Reference ID`, `Follow-Up Date`).

### 2. Discover exposed public listings (self-audit only)

Query each target data broker's public search page for the user's name and city/state, recording exact matching profile URLs while distinguishing unrelated namesakes (verify age range / city match without printing raw SSNs or sensitive secrets).

### 3. Submit official opt-out requests

For each confirmed listing:
1. Navigate to the broker's official `/optout`, `/suppression`, or privacy rights (CCPA/GDPR) portal.
2. Fill the required removal URL and confirmation email field.
3. **Pause immediately for human action** whenever the form presents a CAPTCHA, human verification challenge, phone/SMS code, or email confirmation link—notify the user to complete that step in the visible browser/inbox before continuing.

### 4. Verify & schedule re-check

Log the submitted reference ID or confirmation state (`SUBMITTED`, `AWAITING_EMAIL_CLICK`, `NEEDS_CAPTCHA`, `REMOVED`) and set a reminder window (14–30 days) to verify deletion and catch re-scraping.

## Rules

- **Authorized self-data only:** Only search and submit opt-outs for the requesting user's own identity (or an explicitly authorized dependent/client).
- **Never solve or bypass CAPTCHAs:** If any site displays reCAPTCHA, hCaptcha, Cloudflare Turnstile, or another anti-bot gate, stop and ask the user to complete it directly.
- **Never store raw PII in git repos:** Keep personal addresses, phone numbers, and opt-out logs out of tracked source repositories.
- **Verify exact profile match:** Confirm city/age clues before submitting an opt-out so another person's record is not mistakenly submitted.

## Output format

```markdown
# Identity Eraser Opt-Out Ledger

- **Checked Brokers:** <N> | **Submitted:** <X> | **Needs User Verification:** <Y>

| Broker | Listing URL | Status | Action Needed / Reference | Re-Check Date |
|--------|-------------|--------|---------------------------|---------------|
```

## Error handling

| Condition | Action |
|-----------|--------|
| Site presents CAPTCHA or human check | Stop on that broker, mark `NEEDS_CAPTCHA`, and ask user to complete it directly |
| Site requires email/SMS verification link | Mark `AWAITING_USER_CONFIRM` and instruct user to click the confirmation link |
| Listing returns 404 or already suppressed | Mark `REMOVED / NOT_FOUND` with check date |

## Examples

**Input:** `Check Whitepages, Spokeo, and Radaris for my public profile (Jane Doe, Austin TX) and guide official opt-outs.`

**Output:** Searches the three public directories, confirms 2 matching listings, navigates to each official opt-out page, pauses cleanly at Spokeo's CAPTCHA and Whitepages' phone/email confirmation step for the user to complete directly, and outputs the status ledger with follow-up dates.

# identity-eraser-data-broker-optout

## What it does

Helps users audit where their own personal details (name, city, phone, address) appear on public people-search and data-broker sites, guides official opt-out submissions via browser workflows, and tracks deletion confirmations in a structured ledger.

## Why it exists

Data brokers continuously index and resell public records across dozens of sites, making manual opt-outs tedious and easy to lose track of. A structured browser workflow with clear handoffs for CAPTCHAs and email/SMS confirmations makes recurring self-removal manageable.

## When to use

- Running a personal privacy sweep across major people-search directories.
- Tracking opt-out submission tickets and follow-up verification dates.

## When not to use

- Gathering PII on other people without authorization (doxxing/stalking) or attempting automated CAPTCHA circumvention.

## Requirements

- A browser automation environment (e.g., visible Playwright/webview pane) for navigating opt-out portals.
- The user's own authorized identity details and an email address for broker verification links.

## How to use

1. Provide your name, city/state, and target broker list (or default sweep).
2. Run `identity-eraser-data-broker-optout` in an interactive browser session.
3. Complete any CAPTCHA, SMS, or email confirmation prompts directly when the agent pauses, and retain the tracking ledger for 14–30 day re-checks.

## Example

```text
Use identity-eraser-data-broker-optout to find and submit opt-out requests for my public listings on Spokeo and Radaris.
```

## Limitations

- Brokers frequently re-ingest public records over time, requiring periodic re-audits.
- Many opt-out portals enforce CAPTCHAs, SMS codes, or ID verification that require direct user interaction.

## Source and attribution

Originally authored for Community List inspired by the MIT-licensed `identity-eraser` (`https://github.com/AKCodez/identity-eraser`). No third-party code is copied.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).

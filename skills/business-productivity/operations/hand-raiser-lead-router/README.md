# hand-raiser-lead-router

## What it does

Captures, deduplicates, ICP-scores, and routes high-intent inbound hand-raiser leads (demo requests, pricing inquiries, unconverted sales forms) into SLA-tracked SDR call lists and personalized outreach briefs.

## Why it exists

Inbound hand-raisers convert at multiples higher than cold outbound, yet slow follow-up ("speed-to-lead" decay) and unassigned CRM rows silently waste pipeline. A structured triage workflow keeps every warm lead routed and actionable.

## When to use

- Building daily unconverted hand-raiser call lists from CRM exports.
- Triaging inbound demo/contact webhooks against ICP criteria and response SLAs.

## When not to use

- Bulk cold-email scraping or unsolicited outreach without inbound intent.

## Requirements

- Inbound lead payloads or CRM CSV/JSON exports.
- Defined ICP criteria, owner/territory mapping, and target response SLAs.

## How to use

1. Supply your inbound leads or CRM export alongside your ICP and routing rules.
2. Run `hand-raiser-lead-router`.
3. Review the priority routing table, SLA breach flags, and personalized follow-up drafts.

## Example

```text
Use hand-raiser-lead-router on leads-export.csv to surface unconverted demo requests from the last 7 days.
```

## Limitations

- Depends on CRM export accuracy; missing timestamps or activity logs prevent exact SLA calculation.
- Does not send emails or mutate CRM state automatically without an explicit connected integration/approval.

## Source and attribution

Originally authored for Community List inspired by Zapier's MIT-licensed `gtm-cheat-codes` hand-raiser workflows (`https://github.com/zapier/gtm-cheat-codes`). No third-party proprietary content is copied.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).

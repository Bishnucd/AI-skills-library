---
name: competitor-ad-spy-intelligence
description: Analyzes public competitor ad campaigns across the Meta Ad Library and Google Ads Transparency Center, tagging hooks, offer architecture, funnel stages, and creative longevity to produce actionable messaging teardowns. Use when auditing competitor paid ads or building a structured creative swipe file.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# Competitor Ad Spy Intelligence

Turns raw public ad-library exports (Meta Ad Library, Google Ads Transparency Center, TikTok/LinkedIn public ad libraries) into structured creative intelligence: hook classification, offer breakdowns, funnel mapping, longevity signals, and differentiated messaging recommendations.

## When to use

- Auditing active competitor ads in public ad transparency libraries to understand positioning, offers, and creative formats.
- Identifying long-running ("winner") ads based on active run duration and creative iteration patterns.
- Building a structured creative swipe file and testable ad angles for your own campaigns.

Do not use this skill to scrape private ad-account analytics, bypass rate limits/CAPTCHAs, or plagiarize competitor copy/creatives verbatim.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Competitor brand(s) or ad exports | yes | Brand names, public Ad Library URLs, or exported CSV/JSON/screenshots |
| Target market & offer | yes | Your product category, ICP, and core value proposition for comparison |
| Channel focus | no | Meta, Google, LinkedIn, or TikTok public ad libraries |

## Workflow

### 1. Gather public ad inventory

Collect active and recent ads strictly from public transparency portals (Meta Ad Library, Google Ads Transparency Center) or user-provided ad exports. Record for each ad:
- Ad ID / library URL, format (`video`, `static`, `carousel`), start date (longevity proxy), CTA button, and landing page URL.

### 2. Tag creative patterns and funnel stage

Classify every ad across four structured dimensions:

| Dimension | Tags to assign |
|-----------|----------------|
| Hook family | Pain-point, Contrarian, Social Proof, Before/After, Demo-First, Founder Story, Pricing/Offer |
| Funnel stage | Top-of-funnel (problem aware), Mid-funnel (solution/comparison), Bottom-of-funnel (trial/discount/retargeting) |
| Offer & proof | Free trial, audit/lead magnet, money-back guarantee, customer count, case study metrics |
| Visual pattern | UGC talking head, UI screen recording, comparison table, founder memo, meme/native |

### 3. Identify winning patterns and white-space gaps

1. Rank ads by **active longevity** (e.g., running `> 30–60+ days` signals sustained profitable spend) and count how many copy/visual variants test the same core angle.
2. Spot **saturation vs white space**: highlight angles every competitor repeats (commoditized hooks) vs unaddressed objections or segments you can own.

### 4. Generate original ad concepts and swipe file

Produce a structured teardown report plus **original** differentiated hook/copy/creative briefs tailored to your brand—never copying competitor trademarks or copy word-for-word.

## Rules

- Use only publicly accessible ad transparency libraries or user-supplied exports; never attempt to access private ad manager accounts or bypass anti-bot/CAPTCHA gates.
- Never plagiarize competitor copy, brand names, or creative assets verbatim—synthesize patterns into original messaging angles.
- Separate observed facts (ad copy, start dates, active count) from inferred performance (longevity is a proxy, not verified ROAS).

## Output format

```markdown
# Competitor Ad Intelligence: <Competitor(s)>

- **Ads Analyzed:** <N> | **Longest-Running Active Ad:** <date / days>

## Pattern Breakdown
| Angle / Hook Family | Count | Avg Longevity | Funnel Stage | Example Hook Summary |
|---------------------|-------|---------------|--------------|----------------------|

## Top Winning Themes & Landing Page Flow
- <theme + why it aligns with offer/CTA>

## White-Space Opportunities & Recommended Angles
1. **Angle:** <original concept, hook, proof point, format>
```

## Error handling

| Condition | Action |
|-----------|--------|
| Ad library portal blocked or gated by login/CAPTCHA | Ask user to supply public ad screenshots/CSV or complete verification directly |
| Few or zero active ads found | Check brand legal/page name variants and expand date/country filters |
| Missing own-product context | Ask once for target ICP and core offer before writing angle recommendations |

## Examples

**Input:** `Analyze these 18 Meta Ad Library ads from Competitor X for our B2B invoicing SaaS.`

**Output:** Groups the 18 ads into 4 hook families, flags 3 ads running 90+ days focused on "chase-free automated reminders" + interactive ROI calculator landing pages, identifies zero competitors addressing multi-currency tax compliance, and outputs 5 original ad briefs targeting that gap.

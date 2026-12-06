---
name: replica-clean-room-app-rebuilder
description: Orchestrates a clean-room multi-phase workflow to analyze an existing software product's public behavior, write an original architectural specification, rebuild it from scratch, verify tests, and rebrand cleanly without copying proprietary code or assets. Use when rebuilding or modernizing an application from behavioral specs.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# Replica Clean-Room App Rebuilder

Executes a structured, multi-phase **clean-room** software engineering workflow (`observe -> architect -> build -> test -> verify -> rebrand`) to recreate desired product capabilities from scratch with original code, original design tokens, and full automated test coverage.

## When to use

- Modernizing or rebuilding a legacy internal application into a clean new codebase from observed user flows and API contracts.
- Creating an original, rebranded implementation inspired by public software workflows using clean-room architectural specifications.
- Running a disciplined end-to-end build pipeline that enforces architectural planning, test verification, and zero direct code copying.

Do not use this skill to decompile, scrape, or copy proprietary source code, copyrighted visual assets, brand trademarks, or paid gated content.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Reference product / legacy app spec | yes | User flows, screenshots, public feature requirements, or legacy app behavior description |
| Target tech stack | yes | Desired framework, language, database, and UI library for the clean rebuild |
| Brand & domain identity | yes | Original product name, color/typography tokens, and domain copy for the new build |

## Workflow

### 1. Behavioral Observation (Black-Box Spec Only)

Document **what** the application does from a user and API perspective—never copy source code, CSS verbatim, or proprietary assets:
- Core user journeys, routes, states (empty/loading/error/success), and data entities.
- Functional requirements, edge cases, and non-functional constraints (auth, permissions, latency, accessibility).

### 2. Clean-Room Architecture & Data Modeling

Design an original architecture for the target stack:
- Database schema, API endpoints/contracts, state management, and auth/security boundaries (RBAC, input validation, rate limits).
- Original design tokens (palette, typography scale, spacing, component hierarchy) distinct from any reference brand.

### 3. Phased Implementation

Build module by module cleanly:
1. Core data layer, schemas, and auth/authorization foundations.
2. Backend API handlers with server-side validation and error envelopes.
3. Frontend views and interactive flows wired to real contracts (no mocked dead-end buttons).
4. Rebranding pass: original name, logo/SVG assets, copy, metadata, and legal/README files.

### 4. Verification, Hardening & Polish

1. Run unit, integration, and E2E checks (`test`, `typecheck`, `lint`, `build`) across every core user flow.
2. Audit for security essentials (no hardcoded secrets, auth/ownership checks, clean headers/CORS) and responsive layout across mobile/desktop viewports.
3. Fix all failing tests or broken flows and re-verify before declaring complete.

## Rules

- **Clean-room separation:** Never copy proprietary source code, scraped HTML/CSS bundles, copyrighted illustrations/icons, or third-party trademarks.
- **No fake stubs:** Every user-facing action in the rebuilt app must connect to working logic and error handling, or be explicitly scoped out.
- **Security built-in:** Apply server-side auth, ownership checks, and input validation during implementation—not as an afterthought.
- **Verify after final edit:** Always run tests, typechecks, and production build checks after the final change.

## Output format

```markdown
# Clean-Room Rebuild Summary: <New Product Name>

- **Stack:** <Frontend / Backend / DB>
- **Behavioral Spec:** `<path to spec / architecture doc>`
- **Implemented Modules:**
  - `<module>` — <implemented capabilities & files>
- **Rebranding & Original Assets:** <new brand tokens, copy, metadata>
- **Verification:** `<test / typecheck / build outputs>`
```

## Error handling

| Condition | Action |
|-----------|--------|
| Request asks to copy proprietary code/trademarks directly | Refuse verbatim copying and offer a clean-room behavioral rebuild with original code and branding |
| Ambiguous reference feature or missing business rule | Ask once or document the clean-room assumption clearly in the spec |
| Build or E2E verification fails | Fix the failing module and re-run the suite before moving to the next phase |

## Examples

**Input:** `Use replica-clean-room-app-rebuilder to rebuild our legacy internal expense-tracker workflows in Next.js + PostgreSQL under the new brand "LedgerFlow".`

**Output:** Documents the black-box expense submission, approval, and CSV export flows; designs a fresh PostgreSQL schema and Next.js App Router architecture; builds auth, RBAC, and UI using original "LedgerFlow" design tokens; and verifies unit tests, typecheck, and `npm run build` pass.

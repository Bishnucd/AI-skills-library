# motionsites-ai-motion-prompts

## What it does

Applies the MotionSites (`motionsites.ai`) two-step motion engineering workflow—structuring clean base layouts first, then layering deterministic Motion (`framer-motion`), GSAP, Tailwind, or Three.js animations with GPU-composited properties, reduced-motion fallbacks, and LCP/CLS guardrails.

## Why it exists

Generic AI frontend prompts produce flat, static pages, while unconstrained animation prompts often trigger hydration errors, layout shifts, conflicting animation libraries, and dropped frames on mobile. This skill turns MotionSites-style motion specs into reliable, high-FPS production React/Next.js code.

## When to use

- Transforming static landing pages, SaaS heroes, pricing sections, or portfolios using MotionSites prompt specs or MCP design context.
- Structuring explicit motion physics, scroll choreography, liquid-glass surfaces, and 3D hero fallbacks.
- Auditing laggy scroll animations or missing `prefers-reduced-motion` support.

## When not to use

- Redistributing paid MotionSites prompt packs, templates, or video assets publicly.
- Data-entry enterprise admin tables or forms where decorative motion adds friction.

## Requirements

- React or Next.js frontend project (typically with Tailwind CSS).
- Motion library depending on target effect (`motion` / `framer-motion`, `gsap`, or `three`).
- Optional MotionSites account/MCP server if pulling curated MotionSites prompts directly.

## How to use

1. Establish your page's base layout, responsive structure, and copy first.
2. Provide your MotionSites prompt spec (or describe the target motion style) and ask your agent to apply `motionsites-ai-motion-prompts`.
3. The agent translates the spec into clean client components with GPU-only transforms, `prefers-reduced-motion` support, and verified builds.

## Example

```text
Use motionsites-ai-motion-prompts to upgrade our landing page hero and feature bento grid with smooth scroll reveals and Motion spring physics.
```

## Limitations

- Complex Three.js/WebGL scenes and background videos require careful mobile testing and poster fallbacks to protect LCP and battery life.
- Paid MotionSites templates and video backgrounds require an active MotionSites subscription/license.

## Source and attribution

Originally authored for Community List based on public MotionSites (`https://motionsites.ai/`) workflow documentation. No third-party paid prompts, templates, or skill content are included.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).

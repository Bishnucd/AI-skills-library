---
name: motionsites-ai-motion-prompts
description: Applies MotionSites (motionsites.ai) structured motion-design prompts, scroll-choreography specs, and Motion/GSAP/Three.js animation workflows on top of a React or Next.js layout. Use when transforming static AI-generated UI into cinematic, GPU-smooth animated pages or using MotionSites specs and MCP tools.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# MotionSites (`motionsites.ai`) Motion Prompts

Implements MotionSites (`https://motionsites.ai/`) two-step motion engineering workflow—separating base layout/copy from architectural animation specs—to build fluid scroll-linked, liquid-glass, and 3D web interfaces using Motion (`motion` / `framer-motion`), Tailwind CSS, GSAP, or Three.js without hurting frame rates or accessibility.

## When to use

- Applying a MotionSites prompt spec (or MotionSites MCP design context) to upgrade a static landing page, hero, SaaS dashboard, or portfolio into an animated experience.
- Authoring structured motion-design prompts that specify concrete spring physics, scroll triggers, stagger timings, typography, and color tokens instead of vague one-liners ("make it look modern").
- Auditing and fixing laggy animations, layout shifts (CLS), or missing `prefers-reduced-motion` support in motion-heavy React/Next.js sites.

Do not use this skill to copy proprietary paid MotionSites templates or video assets without an authorized MotionSites account/license, or to add gratuitous heavy 3D/video loops to data-dense enterprise forms where speed and clarity matter most.

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Base UI or page scope | yes | Existing components/routes (Hero, Features, Pricing, Showcase) or target page spec |
| MotionSites prompt or style | yes | Pasted MotionSites spec prompt, MCP-fetched spec, or desired motion archetype (scrollytelling, liquid glass, 3D hero, bento glow) |
| Target stack | yes | React / Next.js + Tailwind CSS, plus chosen motion engine (`motion`, `gsap`, `three`) |
| Performance budget | no | Target LCP/CLS and mobile fallback behavior (default: GPU-only properties + reduced-motion fallback) |

## Workflow

### 1. Establish base layout and copy first (Step 1 of two-step workflow)

Before layering animations:

1. Confirm semantic HTML structure, responsive grid/flex layout, typography hierarchy, and real product copy are in place.
2. Verify the static baseline renders cleanly on mobile (`375px`) and desktop (`1440px`) with zero horizontal overflow.

### 2. Translate the MotionSites spec into deterministic code (Step 2)

Parse the MotionSites prompt or MCP blueprint into explicit engineering parameters rather than ad-hoc magic numbers:

| Spec Layer | What to extract & standardize |
|------------|-------------------------------|
| Color & Surface Tokens | Dark/light surface palette, HSL/hex tokens, hairline borders, backdrop-blur (`liquid glass`) layers |
| Motion Engine & Physics | Single primary engine (`motion/react` spring stiffness/damping/mass, or `gsap` ScrollTrigger timelines) — avoid mixing competing engines on the same DOM node |
| Choreography & Scroll | Entrance stagger delays (`0.05s–0.1s`), `viewport={{ once: true, amount: 0.2 }}`, parallax ranges (`useScroll` + `useTransform`) |
| 3D / Video Backgrounds | Poster image fallback, `playsInline muted loop` for video loops, lazy/dynamic mount for Three.js canvases |

### 3. Enforce 60fps GPU rendering and zero layout shift

1. **Animate compositor properties only:** Restrict transitions to `transform` (`x`, `y`, `scale`, `rotate`) and `opacity`. Never animate `width`, `height`, `top`, `left`, `margin`, or `padding` in scroll loops.
2. **Reserve space to prevent CLS:** Give animated heroes, video backgrounds, and 3D canvases explicit aspect ratios or `min-height` containers so content never jumps on load.
3. **Gate heavy assets on intersection/hydration:** Dynamically import Three.js/WebGL scenes (`ssr: false`) and pause offscreen animations or video loops when not in viewport.
4. **Wrap with reduced-motion support:** Respect `prefers-reduced-motion: reduce` (e.g., `<MotionConfig reducedMotion="user">` in Motion, or disabling parallax/auto-scroll triggers in GSAP/CSS) so motion-sensitive users get instant, readable states.

### 4. Verify runtime performance and build

Run typecheck and production build (`npm run build`), then inspect key sections on desktop and mobile viewports:
- Confirm above-the-fold hero content is visible immediately (do not trap initial hero text at `opacity: 0` waiting for slow hydration).
- Confirm interactive controls (buttons, nav links, forms) remain clickable above glowing/blur overlays (`pointer-events-none` on decorative layers).

## Rules

- Always keep Step 1 (solid structure, copy, responsive layout) separate from Step 2 (motion choreography) so removing or reducing motion never breaks page usability.
- Never copy or redistribute paid MotionSites prompts/assets into public repos without proper licensing; apply the generated implementation code cleanly to the target project.
- Animate only GPU-composited properties (`transform`, `opacity`) and avoid animating layout-triggering CSS properties on scroll.
- Never hide critical above-the-fold hero content behind slow JS-only `opacity: 0` gates that hurt LCP or fail when reduced motion is active.
- Always apply `pointer-events-none` on decorative glow, gradient, and particle overlays.

## Output format

```markdown
# MotionSites Motion Implementation Summary

- **Target Scope:** <pages / sections updated>
- **Motion Stack:** <Motion / GSAP / Three.js / Tailwind>
- **Implemented Sections & Effects:**
  - `<Section>` — <animation type, physics/timing, scroll trigger>
- **Performance & A11y Guardrails:**
  - Compositor-only properties (`transform`, `opacity`)
  - `prefers-reduced-motion` handling
  - Dynamic SSR / mobile fallback for 3D or video assets
- **Verification:** `<build / typecheck / viewport check results>`
```

## Error handling

| Condition | Action |
|-----------|--------|
| Base layout/copy does not exist yet | Scaffold clean semantic sections and responsive layout first before adding motion |
| Prompt mixes conflicting libraries (e.g., GSAP + Framer Motion on same element) | Consolidate onto one primary motion library per component/tree |
| Next.js App Router hydration/window error | Add `"use client"` to animated wrappers and `dynamic(..., { ssr: false })` for Three.js/WebGL |
| Frame drops or mobile jank | Replace blur/box-shadow animations with `transform`/`opacity` and disable heavy 3D shaders on low-power/mobile viewports |

## Examples

**Input:** `Apply a MotionSites-style dark scrollytelling hero and glowing bento grid to src/app/page.tsx using Motion and Tailwind CSS.`

**Output:** Separates layout and copy first, defines centralized spring presets and surface tokens, adds GPU-composited scroll reveals (`viewport={{ once: true }}`) and non-blocking pointer-glow bento cards (`pointer-events-none` overlay), wraps the app in `<MotionConfig reducedMotion="user">`, and verifies `npm run build` passes with zero SSR errors.

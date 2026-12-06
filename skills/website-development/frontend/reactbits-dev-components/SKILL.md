---
name: reactbits-dev-components
description: Integrates animated React UI components, text effects, and shader or canvas backgrounds from React Bits (reactbits.dev) via the shadcn registry, shadcn MCP server, or jsrepo across JS/TS and CSS/Tailwind variants. Use when adding interactive React Bits components or configuring the @react-bits registry in a React or Next.js project.
license: MIT
metadata:
  author: community-list
  version: "1.0.0"
  created: "2026-12-06"
---

# React Bits (`reactbits.dev`) Components

Integrates animated components, text animations, micro-interactions, and shader/canvas backgrounds from React Bits (`https://reactbits.dev/`) into React and Next.js applications cleanly, preserving bundle performance, accessibility, and license compliance.

## When to use

- Installing or configuring React Bits (`@react-bits`) animated components, text effects, cursors, or WebGL/canvas backgrounds in a React or Next.js codebase.
- Setting up `components.json` and the `shadcn` MCP server so coding agents can browse and add `@react-bits` components directly.
- Adapting React Bits components to match a project's variant (`JS-CSS`, `JS-TW`, `TS-CSS`, `TS-TW`), Next.js App Router (`"use client"`), and reduced-motion rules.

Do not use this skill to repackage or redistribute React Bits components as a competing template pack or component library (prohibited by React Bits' MIT + Commons Clause license for free components).

## Inputs

| Input | Required | Notes |
|-------|----------|-------|
| Project root & stack | yes | React / Next.js (`App` or `Pages` router), TypeScript vs JavaScript, Tailwind vs CSS |
| Desired component(s) | yes | Component name(s) and category (Text Animations, Animations, Components, Micro, Backgrounds) |
| Variant suffix | yes | `TS-TW`, `TS-CSS`, `JS-TW`, or `JS-CSS` matching the target repo |
| Install method | no | `shadcn` CLI (default), `shadcn` MCP server, `jsrepo`, or manual copy |

## Workflow

### 1. Detect project variant and registry configuration

1. Inspect `package.json`, `tsconfig.json`, and Tailwind config (`tailwind.config.*` or Tailwind v4 CSS `@import "tailwindcss"`) to select the exact React Bits variant suffix:
   - TypeScript + Tailwind CSS -> `-TS-TW`
   - TypeScript + CSS -> `-TS-CSS`
   - JavaScript + Tailwind CSS -> `-JS-TW`
   - JavaScript + CSS -> `-JS-CSS`
2. Check `components.json` for the `@react-bits` registry entry; if missing and using `shadcn` CLI/MCP, add:

```json
{
  "registries": {
    "@react-bits": "https://reactbits.dev/r/{name}.json"
  }
}
```

### 2. Install via CLI or MCP server

- **shadcn CLI (recommended):**
  ```bash
  npx shadcn@latest add @react-bits/<ComponentName>-<VARIANT>
  ```
  Example: `npx shadcn@latest add @react-bits/SplitText-TS-TW`
- **shadcn MCP initialization (for AI coding clients):**
  ```bash
  npx shadcn@latest mcp init --client <claude|cursor|vscode>
  ```
- Inspect any peer dependencies installed by the component (e.g., `motion` / `framer-motion`, `gsap`, `three`, `ogl`, `lenis`) so no conflicting or duplicate animation packages are introduced.

### 3. Adapt for Next.js App Router, accessibility, and performance

1. **Client boundaries (Next.js App Router):** Add `"use client";` at the top of components using React hooks (`useEffect`, `useRef`, `useState`), `window`/`document`, or WebGL/canvas APIs.
2. **Code-split heavy WebGL/Three.js backgrounds:** Wrap heavy shader/canvas backgrounds (e.g., *Liquid Chrome*, *Aurora*, *Ballpit*) in `next/dynamic(..., { ssr: false })` or `React.lazy` so they do not block initial LCP or fail SSR.
3. **Reduced motion (`prefers-reduced-motion`):** Ensure text reveals and motion effects respect `window.matchMedia('(prefers-reduced-motion: reduce)')` or Motion's `<MotionConfig reducedMotion="user">` so content remains immediately readable without forced motion.
4. **Contrast & legibility:** Verify text overlaid on animated backgrounds meets WCAG contrast ratios (`>= 4.5:1` body, `>= 3:1` large text).

### 4. Verify build, types, and runtime rendering

Run the project's typecheck (`tsc --noEmit`), linter, and production build (`npm run build`) to verify there are no SSR hydration mismatches, missing CSS imports, or missing peer dependencies.

## Rules

- Always match the repository's existing language and styling flavor (`TS-TW`, `TS-CSS`, `JS-TW`, `JS-CSS`) — never mix JS/CSS files into a TS/Tailwind repo unnecessarily.
- Never load heavy WebGL/canvas backgrounds synchronously in SSR paths without `"use client"` and dynamic client-only loading where appropriate.
- Respect React Bits licensing: free components use MIT + Commons Clause (usable in personal and commercial end products/sites, not for reselling/repackaging as a competing UI library or template kit); Pro items (`pro.reactbits.dev`) require a valid commercial license.
- Keep animated effects subordinate to usability: never block keyboard focus, screen readers, or clickable controls (`pointer-events: none` on decorative background/cursor layers).

## Output format

```markdown
# React Bits Integration Summary

- **Variant:** <TS-TW | TS-CSS | JS-TW | JS-CSS>
- **Registry Configured:** `components.json` (`@react-bits`)
- **Added Components:**
  - `<ComponentName>` (`<installed-path>`) — peer deps: `<deps>`
- **Performance & A11y Checks:**
  - `"use client"` / dynamic SSR guard applied
  - `prefers-reduced-motion` & `pointer-events: none` verified
- **Build Verification:** `<typecheck / build command & result>`
```

## Error handling

| Condition | Action |
|-----------|--------|
| `components.json` missing `@react-bits` registry | Add `"@react-bits": "https://reactbits.dev/r/{name}.json"` under `"registries"` before running `shadcn add` |
| SSR error (`window is not defined`) in Next.js | Add `"use client"` and load WebGL/canvas components with `dynamic(..., { ssr: false })` |
| Component name or variant mismatch (404 from registry) | Confirm exact PascalCase component name and variant suffix (`-TS-TW`, `-TS-CSS`, `-JS-TW`, `-JS-CSS`) on `reactbits.dev` |
| Missing animation/WebGL dependency | Install only the specific peer package required (`ogl`, `three`, `gsap`, or `motion`) |

## Examples

**Input:** `Add the React Bits SplitText and Aurora background to our Next.js TypeScript + Tailwind app.`

**Output:** Configures `@react-bits` in `components.json`, runs `npx shadcn@latest add @react-bits/SplitText-TS-TW` and `Aurora-TS-TW`, ensures `"use client"` and `dynamic(..., { ssr: false })` on `Aurora`, sets `pointer-events-none` on the background layer with `prefers-reduced-motion` handling, and verifies `npm run build` passes.

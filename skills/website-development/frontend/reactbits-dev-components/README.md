# reactbits-dev-components

## What it does

Guides AI coding agents to configure the React Bits (`reactbits.dev`) component registry, install animated React components, text effects, and shader/canvas backgrounds in the exact project flavor (`TS-TW`, `TS-CSS`, `JS-TW`, `JS-CSS`), and harden them for Next.js SSR, accessibility, and Web Vitals.

## Why it exists

Copy-pasting animated WebGL/canvas or motion components blindly often causes Next.js SSR crashes (`window is not defined`), mismatched TypeScript/Tailwind flavors, blocked clicks over background layers, or degraded LCP. This skill enforces the official `shadcn` registry/MCP setup alongside clean client boundaries and reduced-motion safeguards.

## When to use

- Adding animated UI components, cursors, text reveals, or shader backgrounds from `reactbits.dev` into React or Next.js projects.
- Setting up the `@react-bits` registry in `components.json` and initializing the `shadcn` MCP server for AI-assisted component installation.

## When not to use

- Repackaging or reselling React Bits components as a competing UI library or template marketplace (not permitted by the MIT + Commons Clause license).
- Projects not using React (e.g., Vue, Svelte, or plain static HTML).

## Requirements

- A React or Next.js project (`package.json`).
- Node.js / `npx` (`shadcn` CLI) or manual registry access to `https://reactbits.dev/`.
- Peer dependencies required by individual components (such as `motion`, `gsap`, `three`, or `ogl`).

## How to use

1. Tell your agent which React Bits components or backgrounds you want to add.
2. The agent checks your TypeScript/JavaScript and Tailwind/CSS setup, configures `@react-bits` in `components.json`, and installs the matching variant.
3. The agent applies `"use client"`, lazy-loading for heavy canvas/WebGL layers, `prefers-reduced-motion`, and verifies your build.

## Example

```bash
npx shadcn@latest add @react-bits/SplitText-TS-TW
```

## Limitations

- Pro components and full-page kits (`pro.reactbits.dev`) require a paid React Bits Pro license and are not fetched from the free registry.
- Heavy WebGL shader backgrounds can impact mobile GPU battery/FPS if multiple shaders run simultaneously on one page.

## Source and attribution

Originally authored for Community List based on official React Bits documentation (`https://reactbits.dev/`). No third-party skill or component source code is copied. Note: React Bits free components themselves are distributed under MIT + Commons Clause; Pro assets are commercial.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).

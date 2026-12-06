# replica-clean-room-app-rebuilder

## What it does

Orchestrates a multi-phase clean-room software rebuild workflow (`observe -> architect -> build -> test -> verify -> rebrand`), helping AI agents design, implement, test, and brand original applications based on behavioral requirements without copying proprietary code or assets.

## Why it exists

Asking an agent to "clone" an app in one prompt leads to copyright/trademark issues, fragile spaghetti code, and missing tests. Enforcing a clean-room behavioral spec, fresh architecture, original design tokens, and mandatory build/test gates yields maintainable, legally clean software.

## When to use

- Modernizing legacy internal tools onto a modern stack from behavioral specs.
- Building an original, rebranded application inspired by public product workflows.

## When not to use

- Decompiling, scraping, or copying proprietary source code, copyrighted assets, or trademarks.

## Requirements

- Behavioral feature requirements or legacy workflow documentation.
- Target tech stack, runtime, and test/build toolchain.

## How to use

1. Provide the behavioral scope, target tech stack, and original brand identity.
2. Run `replica-clean-room-app-rebuilder`.
3. Review the clean-room spec, phased implementation, and verified test/build results.

## Example

```text
Use replica-clean-room-app-rebuilder to modernize our legacy booking portal into Next.js + TypeScript under a new brand.
```

## Limitations

- Cannot replicate closed-source backend algorithms whose behavior is unobservable; requires explicit business rules.
- Clean-room compliance still requires user review of third-party licenses and original brand assets.

## Source and attribution

Originally authored for Community List inspired by the MIT-licensed `replica-skill` workflow (`https://github.com/Jakeschincariol/replica-skill`). No third-party code or proprietary assets are copied.

## Licence

MIT. See the repository [LICENSE](../../../../LICENSE).

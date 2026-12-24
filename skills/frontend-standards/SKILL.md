---
name: frontend-standards
description: Use when writing, reviewing, refactoring or structuring frontend code (React, TypeScript, CSS modules), including deciding where code belongs and which layer or package may import which.
license: MIT
---

# Frontend standards

Read the file that matches the task, in full, before changing code.

| Task | Read |
| --- | --- |
| Writing or editing a component, hook, style, type or test | [STYLEGUIDE.md](./STYLEGUIDE.md) |
| Adding or moving code, creating a module or package, changing imports between layers, data access or domain logic | [ARCHITECTURE.md](./ARCHITECTURE.md) |
| Building a feature, refactoring or reviewing | Both |

## Precedence

1. Project-specific deviations in the repo's `PROJECT.md` take priority over both files.
2. So do the repo's own `STYLEGUIDE.md` and `ARCHITECTURE.md`, if it has them.
3. Where existing code disagrees with these standards, follow the standards for new code and don't rewrite old code just to match.

Lint, formatting and compiler rules come from the project's ESLint, Prettier and TypeScript configs; run them instead of checking those by hand.

---
name: setup-frontend-agents
description: Set up or update AGENTS.md, CLAUDE.md and PROJECT.md in a React + TypeScript project. Only run when the user explicitly asks for it.
disable-model-invocation: true
license: MIT
---

Run from the project root. If the current directory isn't the repo root, say so and stop.

1. AGENTS.md: copy `templates/AGENTS.md` to the project root. If one exists and differs, show the diff and ask before overwriting. Never put project-specific rules into AGENTS.md; they belong in PROJECT.md.
2. CLAUDE.md: if missing, create it from `templates/CLAUDE.md`. If it exists, make sure it contains `@AGENTS.md`; add it at the top if not, and keep everything else.
3. PROJECT.md: if missing, create it from `templates/PROJECT.md` and fill in what you can find in the repo (package manager, package.json scripts, workspace packages/apps). Mark anything you can't determine as `TODO`. If it exists, don't change it; just list missing sections.
4. Check the required skills are installed: `frontend-standards`, `grilling`, `grill-with-docs`, `domain-modeling`. List any missing ones with the install command.
5. Report what was created, updated, skipped, and every TODO left.

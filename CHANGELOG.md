# Changelog

## 2026-12-07: setup skill

- Added `setup-frontend-agents`, which sets up or updates `AGENTS.md`, `CLAUDE.md` and `PROJECT.md` in a project. Replaces copying the files by hand.
- Moved the `AGENTS.md` template from the root `templates/` folder into the skill, and added `CLAUDE.md` and `PROJECT.md` templates.

## 2026-12-07: restructure

- Dropped the Claude Code plugin and marketplace approach. Skills live in `skills/<name>/`, reference each other by plain name (no `planning:` or `standards:` prefixes) and are installed only with the skills CLI.
- Added a root `LICENSE`, the upstream MIT license in the four adapted skills, and `license: MIT` in every `SKILL.md`.
- `grilling`: rounds of up to 10 questions, 2 rounds max, then listed assumptions. Replaces one question at a time.
- `grill-with-docs`: writes `docs/plans/<feature>.md` and implements in vertical slices, with a review stop after each.
- `grill-me` and `grill-with-docs`: run only on explicit request, and stop if `grilling` is missing.
- `frontend-standards`: project deviations are read from `PROJECT.md` instead of `AGENTS.md`.
- Rewrote the README.

## 2026-12-07

- Skills: `grilling`, `grill-me`, `grill-with-docs`, `domain-modeling`, `frontend-standards`.
- Installed with the skills CLI (`npx skills add`).

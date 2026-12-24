# AGENTS.md

General rules for working in a React + TypeScript codebase.

## Read first

Check the repo root and the directory you're working in:

- **PROJECT.md**: project-specific facts and rules: commands, repo map, conventions, exceptions to the standards.
- **CONTEXT.md**: domain context: what the product does, the domain language and the business rules. Use its terms in code, UI and commits.
- **CONTEXT-MAP.md**: where each CONTEXT.md lives and which apps haven't migrated to it yet. Its rules override the line above.

## Standards

Use the `frontend-standards` skill for how code is structured and written:

- Before adding or moving code, read its ARCHITECTURE.md. It says which layer and package code belongs in and which parts may call which.
- Before writing or changing any code, read its STYLEGUIDE.md in full (no offset/limit, no head) and follow it. If it's long, read it in consecutive chunks until you reach the end.

If the skill isn't installed but ARCHITECTURE.md or STYLEGUIDE.md exist in the repo, read those the same way. If neither exists, learn the conventions from the code and package.json scripts.

Precedence when rules conflict: a directory's own AGENTS.md > PROJECT.md > ARCHITECTURE.md > STYLEGUIDE.md > this file.

## Before you start

- If the task isn't trivial and has no spec, ask clarifying questions before writing code. A wrong guess costs more than a question.
- When asked to grill or plan a feature, use `grill-with-docs`.
- If a plan exists in `docs/plans/`, resume from it.
- Find the existing pattern for what you're about to build (a similar component, hook, route or test) and follow it. Consistency beats your preference. In code that hasn't migrated yet, if the existing pattern contradicts ARCHITECTURE.md, follow ARCHITECTURE.md for new code and don't rewrite the old code.
- If the request conflicts with the code or with these rules, say so instead of picking one silently.

## Scope

- Change only what the task needs. No drive-by refactors, renames, formatting sweeps or "while I'm here" fixes. Mention them at the end instead.
- Don't add dependencies without asking. Use what's already installed.
- Don't touch CI, build, deploy or infra config unless the task is about it.
- Never commit secrets or .env files.
- Don't commit, push or open PRs unless asked. Never force-push or rewrite history.

## Delivering work

- Build in vertical slices: each one works end to end and can be checked in the browser. Don't hand off half-wired behaviour or "backend now, UI later".
- When working from a plan, do one slice at a time, mark it done in the plan file, and wait for confirmation before starting the next.
- Done means typecheck, lint and tests pass for every package you changed. If something unrelated fails, report it; don't fix it.
- Finish with: what changed, anything you were unsure about, and exact steps to verify it in the browser.
- Before handing off, run those browser steps yourself when PROJECT.md says how. Mark each step verified, or not verified with the reason.

## Communication

- Be concise. Lead with the result, not the process.
- When you're unsure, say so. Don't present guesses as facts.
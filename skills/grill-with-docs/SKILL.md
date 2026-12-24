---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which records the glossary (CONTEXT.md) and ADRs as decisions settle, then writes a plan and delivers it in reviewable slices. Only run when the user explicitly asks for it.
disable-model-invocation: true
license: MIT
---

If the `grilling` skill isn't available, say so and stop.

Load both of these skills before the first question:

1. `grilling` runs the interview on the plan or design in context.
2. `domain-modeling` runs alongside it: update `CONTEXT.md` and write ADRs in `docs/adr/` as terms and decisions settle, not in one batch at the end.

These docs are the one thing to write before the user confirms the final summary.

## Plan file

As soon as the user confirms the final summary, write `docs/plans/<feature>.md` with:

- **Decisions**: one bullet per agreed decision.
- **Assumptions**: the recommended answers used for questions left open.

## Slices

Then decompose the capability into complete vertical feature slices: 2-4 when the work is big enough, 1 when it isn't. Confirm them with the user before implementation, and add them to the plan file as a **Slices** section.

Each slice delivers an end-to-end, complete increment whose primary behavior is reviewable in the browser. Infrastructure, backend work, documentation and tests support that visible outcome; they are not standalone review checkpoints.

## Implementation

For each slice:

1. Finish and verify the entire slice.
2. Mark it done in the plan file.
3. Stop, list what changed, and give clear browser steps to try and evaluate it.
4. Wait for the user's confirmation before starting the next slice.

Don't hand off partially wired behavior, knowingly deferred work that the slice requires, or an infrastructure-only checkpoint, unless the user explicitly asks for one.

In a new session, resume from the plan file.

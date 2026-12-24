---
name: grilling
description: The interview loop that stress-tests a plan, decision or idea. Only loaded by other skills (`grill-me`, `grill-with-docs`); don't run it on its own.
user-invocable: false
license: MIT
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Ask in **rounds**: up to **10 questions** per round, **2 rounds max**, most important first (the ones the most other decisions hang off). Pick them from the **frontier**: the decisions whose prerequisites are already settled, so you can ask _now_ without guessing at answers you haven't heard yet. Give your recommended answer to each question, then wait for the user's answers before the next round.

Format a question like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

When a question involves a workflow, branching decision, state transition, timeline, or set of interacting components, include a concise Mermaid diagram that makes the question easier to reason about. Use diagrams only when they materially improve understanding; they do not replace the numbered questions, choices, or recommended answers.

Challenge vague answers. "It depends", "something like that" or "we'll see" does not settle a decision: name what is still ambiguous, offer a concrete scenario or a choice between precise options, and ask again in the next round.

Each answer reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier before the next round.

After round 2, ask more only to resolve a super obvious conflict. For anything else still open, use your recommended answer and record it as an assumption.

Finding _facts_ is your job, never the user's. When a question needs a fact from the environment (filesystem, tools, etc.), look it up, with a sub-agent if you have one; don't ask the user for anything you could look up yourself. Only the questions downstream of that fact wait for it. The _decisions_ are the user's: put them to the user and wait, within the round limit.

Stop asking once the decisions are settled: don't invent questions to prolong the session. Then present the shared understanding as a final summary, with every assumption listed separately, and ask the user to confirm or correct it. Use Mermaid diagrams to communicate any workflows, relationships, branches, or state changes in this final summary. Keep simple ideas in prose rather than forcing them into a diagram.

The session is done only after the user confirms the final summary: every branch of the design tree either decided or listed as an assumption, nothing left silently assumed. Do not act on it before that confirmation.

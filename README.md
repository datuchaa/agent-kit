# agent-kit

Shared AI agent skills, installed with the [skills CLI](https://github.com/vercel-labs/skills).

## Skills

| Skill | What it does | Needs |
| --- | --- | --- |
| `grill-me` | Interviews you about the plan in context, then summarizes the decisions and assumptions | `grilling` |
| `grill-with-docs` | The same interview with `CONTEXT.md` and ADRs, then a plan delivered in reviewable slices | `grilling`, `domain-modeling` |
| `grilling` | The interview loop behind both (not run on its own) | |
| `domain-modeling` | Builds the project's glossary and records ADRs | |
| `frontend-standards` | Frontend style guide and architecture principles | |
| `setup-frontend-agents` | Sets up or updates `AGENTS.md`, `CLAUDE.md` and `PROJECT.md` in a React + TypeScript project | `frontend-standards`, `grilling`, `grill-with-docs`, `domain-modeling` |

## Install

Into a project (run from the project's root):

```sh
npx skills add datuchaa/agent-kit --all
```

Specific skills, always including their dependencies:

```sh
npx skills add datuchaa/agent-kit --skill grilling --skill grill-me
npx skills add datuchaa/agent-kit --skill grilling --skill domain-modeling --skill grill-with-docs
npx skills add datuchaa/agent-kit --skill frontend-standards
npx skills add datuchaa/agent-kit --skill setup-frontend-agents --skill frontend-standards --skill grilling --skill grill-with-docs --skill domain-modeling
```

For your user, in every project, add `-g`:

```sh
npx skills add datuchaa/agent-kit --all -g
```

## Update

Commit the project's `skills-lock.json`. To update the installed skills:

```sh
npx skills update
```

## Project setup

1. [Install](#install) the skills into the project.
2. In Claude Code, from the project root, run:

   ```
   /setup-frontend-agents
   ```

It creates `AGENTS.md`, `CLAUDE.md` and `PROJECT.md`. Put project-specific rules in `PROJECT.md`, never in `AGENTS.md`.

Run it again after `npx skills update` to pull template changes into the project. It shows the diff and asks before overwriting `AGENTS.md`.

## License

MIT, see [LICENSE](./LICENSE). `grilling`, `grill-me`, `grill-with-docs` and `domain-modeling` are adapted from [mattpocock/skills](https://github.com/mattpocock/skills); each of those folders carries the original MIT license.

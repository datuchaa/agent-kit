# Contributing

Thanks for contributing! This guide covers how to get set up, branch, commit and open a pull request from the very first change.

## Getting started

1. Fork the repository (external contributors) or clone it (maintainers).
2. Create a branch from the latest `main` (see [Branch names](#branch-names)).
3. Make your change, commit it following [Commit standards](#commit-standards), and push.
4. Open a pull request against `main`.

## Branch names

Branches follow this pattern:

```
feature/[feature-name]
```

- `[feature-name]` is a short, lowercase, hyphen-separated description.
- Create each branch from an up-to-date `main`, and keep one concern per branch.
- Never commit directly to `main`.

Examples:

```
feature/user-login
feature/csv-export
feature/fix-date-parsing
```

## Commit standards

Commit messages follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/). This keeps history readable and makes changelogs and version bumps automatable.

### Format

```
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

- The **description** is a short summary in the imperative mood ("add", not "added"), lowercase, with no trailing period. Aim for 72 characters or fewer on the first line.
- The **body** starts one blank line after the description and explains *what* and *why*, not *how*.
- **Footers** start one blank line after the body, in `Token: value` or `Token #value` form (for example `Refs: #123`, `Reviewed-by: Name`). Use `-` instead of spaces in tokens, except `BREAKING CHANGE`.

### Types

| Type | Use for | SemVer |
| --- | --- | --- |
| `feat` | A new feature | MINOR |
| `fix` | A bug fix | PATCH |
| `docs` | Documentation only | none |
| `style` | Formatting; no change in meaning (whitespace, semicolons) | none |
| `refactor` | Code change that neither fixes a bug nor adds a feature | none |
| `perf` | A performance improvement | none |
| `test` | Adding or correcting tests | none |
| `build` | Build system or dependency changes | none |
| `ci` | CI configuration and scripts | none |
| `chore` | Other changes that don't touch `src` or tests | none |
| `revert` | Reverts a previous commit | none |

`feat` and `fix` are required by the specification; the other types are the common conventions (Angular) and are allowed by this project. Any type combined with a breaking change triggers a MAJOR bump.

### Scope

A scope is an optional noun in parentheses naming the part of the codebase affected:

```
feat(parser): add support for arrays
fix(api): handle empty response body
```

Use the same scope names consistently across the project (for example a module, package or component name).

### Breaking changes

A breaking change (a MAJOR version bump) is signalled in either or both of these ways:

1. Append `!` immediately before the colon:
   ```
   feat(api)!: remove deprecated v1 endpoints
   ```
2. Add a footer starting with `BREAKING CHANGE:` (uppercase, followed by a description):
   ```
   feat: allow config to extend other configs

   BREAKING CHANGE: the `extends` key is now resolved relative to the config file.
   ```

If `!` is used, the `BREAKING CHANGE:` footer may be omitted and the description then describes the break.

### Examples

Simple commit:

```
docs: correct spelling of CHANGELOG
```

With scope:

```
feat(lang): add Polish language
```

With body and footers:

```
fix: prevent racing of requests

Introduce a request id and a reference to the latest request. Dismiss
incoming responses other than from the latest request.

Reviewed-by: Z
Refs: #123
```

Breaking change with `!` and footer:

```
feat!: send an email to the customer when a product is shipped

BREAKING CHANGE: the shipping hook now requires an SMTP configuration.
```

Revert:

```
revert: let us never speak of the noodle incident

Refs: 676104e, a215868
```

### Rules of thumb

- One logical change per commit.
- Keep the type and scope lowercase.
- Don't mix unrelated changes in one commit; split them.
- Commit early and often on your branch; history will be reviewed as written, so keep messages meaningful.

## Pull requests

- Open the PR from your `feature/[feature-name]` branch into `main`.
- Give the PR a title in Conventional Commits format (it may become the squash-merge commit message).
- Describe what changed and why, and link related issues (`Closes #123`).
- Keep PRs small and focused; make sure tests and checks pass before requesting review.
- Address review feedback with new commits, then keep your branch up to date with `main`.

## Reporting issues

Search existing issues first. When opening a new one, include steps to reproduce, expected vs. actual behaviour, and your environment.

# Architecture

A single React + TypeScript app, layered with folders, not packages. Domain terms are defined in `CONTEXT.md`.

Logic moves **by kind, not by volume**; each kind has one home.

| Kind | Home |
| --- | --- |
| Business rules (validation, derived values, URL or payload building, grouping and filtering) | `src/domain/` |
| API access and response validation | `src/data/` |
| Use-case flow and task state, composition | non-brick components |
| Rendering, interaction, accessibility, motion | bricks |

The backend is a REST API the team controls, and the app is **Conformist** to it: it uses the API's field names, nesting and enum values as they are, with no mappers. A bad name is fixed at the API, not translated in the frontend.

## Folders

```
src/
  domain/       pure rules; flat, kebab-case files, one concern each (order-status.ts, price.ts)
  data/         API access, grouped by feature (orders/, users/)
  components/   bricks and non-bricks, one folder each (Name/Name.tsx, Name.module.css, index.ts)
  hooks/        use-case hooks, only when a flow is complex or reused
  lib/          domain-agnostic helpers, only when needed
```

`hooks/` and `lib/` are created when first needed. Each folder is imported through its `index.ts` only, never by deep path.

## Dependency rules

```mermaid
flowchart TD
  NB["components (non-brick)<br/>application layer"] --> D[data]
  NB --> Dom[domain]
  NB --> B["components (brick)<br/>plain props only"]
  Dom -. "import type only" .-> D
```

| From → To | Allowed | Notes |
| --- | --- | --- |
| Non-brick → data | Yes | `useQuery` / `useMutation` call data functions directly |
| Non-brick → domain | Yes | Calls rules; decides *where* a rule applies |
| Non-brick → brick | Yes | Maps domain and data values to plain props |
| Domain → data | `import type` only | Response types come from data schemas; no runtime import |
| Data → domain / components | No | |
| Domain → components / React | No | |
| Brick → data / domain | No | Plain props only |

## Domain (`src/domain/`)

Plain readonly types and pure functions.

- **Expected outcomes are values, not exceptions:** functions return `Result<T, Errors>` with discriminated-union errors (`{ type: 'Required' }`). Throw only for programmer errors.
- **No hidden inputs:** time, config and rules are parameters. No clock, randomness, fetch, `window`, React or storage inside.
- **Business rules live here and only here,** never in a component, hook or `Component.helpers.ts` (helpers hold presentation logic only).
- **Flat files, one concern each,** with doc comments in `CONTEXT.md` terms. The folder's `index.ts` exports only what callers need.
- Imports from `data/` are `import type` only.

## Data (`src/data/`)

One folder per feature (`launch/`), a shared `client/`, and a composition root.

```
data/
  index.ts      root barrel: ready API objects, factories, client, error, types
  api.ts        composition root: reads VITE_API_URL once and builds the ready API objects
  client/       createLobbyClient({ baseUrl, fetch? }) and LobbyError
  <feature>/    <feature>.schema.ts, <feature>.types.ts, <feature>-api.ts, index.ts
```

- **Types are inferred from schemas:** each endpoint has a Zod schema in `<feature>.schema.ts`, private to the feature folder (not exported from its `index.ts`). Exported types in `<feature>.types.ts` are `z.infer` of it. Nothing is shared between endpoints, even when field names repeat.
- **No mappers:** schemas validate and never rename or reshape fields. Parsing is allowed: ISO dates to `Date`, branded ids produced by parsing, never by `as` casts.
- **The client throws `LobbyError`** (`Rejected` for 400, `Unavailable` for network failures and other non-2xx, `InvalidResponse` for a body that fails the schema). No status codes or `Response` objects leave `data/`.
- **Feature APIs return `Result` only for expected outcomes** (such as `{ type: 'BadRequest' }`); everything else is rethrown. React Query's `queryFn` relies on the throw.
- **Factories, no hidden state:** `createXApi(client)` takes the client; the client takes `fetch`, so tests inject a fake. `api.ts` is the only place that reads config. The client holds no token or user state.
- **The backend's words outward:** exported names use the API's terms.

## Components (`src/components/`)

A component is a **brick** or a **non-brick**. The two are not separated by folder or by name. The difference is what the component imports.

- **Brick:** takes plain props only. It imports nothing from `data/` or `domain/` and calls no fetching hooks. It owns rendering, interaction, accessibility, motion and theming. Examples: `Button`, `Dialog`, `Card` (takes `title`, `image`, `badge`).
- **Non-brick:** any component that imports `data/` or `domain/` (or both). Page, view or spinoff makes no difference: it is the **application layer**. It fetches what it needs, applies domain rules and maps results to brick props.

Rules:

- A new product requirement becomes a new non-brick, never a new prop or branch inside a brick.
- Business conditions in components call the domain. The component decides *where* a rule applies, and the domain decides *what* the rule is.
- Data is fetched where it is used, with `useQuery` (React Query dedupes and shares the cache), not fetched in a parent and drilled down. A parent wraps a suspending or failing component in an error boundary and a loading fallback.

## Application flow

- **Flows stay in the component.** A non-brick calls React Query and domain functions directly.
- **No business rules and no business state** in the application layer, only task progress (`loading`, `editing`, `saving`, `redirecting`, `error`). Every decision is delegated to a domain function.
- **When states appear,** model them as a `useReducer` with a discriminated union.
- **Extract a `hooks/` use-case hook** only when a flow is complex or reused across components. A hook that only forwards calls is worse than none. XState is not adopted unless races or timeouts make a reducer insufficient.
- **Navigation and side effects are application decisions:** the domain decides whether and where to go (and builds the URL), and the component performs it.

## Libraries

Zod and React Query are the intended libraries for `data/`. Adopt them when the first API module is written, and ask before installing. This document does not install anything.

## Ports

None for now: non-bricks import `data/` directly. The app is protected from API changes by stable signatures in `data/`, not by interfaces. There is one backend, owned by the same team, and test doubles can replace modules or mock the network.

Revisit when integrations differ in a way that needs several implementations at runtime, when a demo mode needs real and fake side by side, or when `data/` is maintained by someone other than the feature owners.

## Enforcement

Review checklist:

- A business rule sits in `domain/`, never in a component, hook or `Component.helpers.ts`.
- `domain/` has no I/O, clock, `window` or framework imports, and imports `data/` as `import type` only.
- Every exported `data/` type is `z.infer` of a schema with the backend's names. No mapper, status code or `Response` leaks.
- A brick imports nothing from `data/` or `domain/`. No new prop or branch in a brick for a business condition.
- No hook exists only to forward calls.
- Folders are imported through `index.ts` only.

Planned follow-up (not done yet): lint the import rules with the built-in `no-restricted-imports` (`data/` must not import `domain/` or `components/`; `domain/` must not import `components/` or React). Because bricks are identified by what they import, not by folder or name, linting them needs a marker, such as a comment tag or a naming convention. That is still to be decided.
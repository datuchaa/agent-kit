# STYLEGUIDE.md

How code is written. Layers and dependency rules are in `ARCHITECTURE.md`. Rules that ESLint,
Prettier or the compiler already enforce are left out.

## Components
Every component gets its own folder, named after the component in PascalCase:

```
Component/
  Component.tsx          the component
  Component.module.css   its styles
  index.tsx              re-exports only: export { Component } from './Component';

  # only when needed:
  Component.types.ts     types that belong to this component (props, local unions)
  Component.helpers.ts   pure functions used by this component
  Component.test.tsx     tests for this component
  ComponentPlaceholder.tsx          loading skeleton, when it's more than 6 lines
  ComponentPlaceholder.module.css   only if the placeholder needs styles of its own
```

- Create the optional files only when there's something to put in them. No empty files.
- Keep a type next to the only code that uses it. Types used only inside `Component.tsx` can
  stay there. Move them to `.types.ts` when they're exported or when they get long.
- Forms use react-hook-form. Its resolver turns the inputs into the domain's types and calls the
  domain's validation; the form holds no rules of its own, only the error messages. Use a Zod
  schema only for a form with no domain rules.
- `.helpers.ts` holds pure presentation logic only: no React, no hooks, no side effects, and no
  business rules. A pure function that encodes a business rule belongs in the domain.
- If a type or helper is needed by another component, move it out to a shared place
  instead of importing it from another component's folder.
- Styles go in `Component.module.css` only. No inline `style` props for static styling,
  no global CSS, no CSS-in-JS.
- Import the component through its folder (`./Component`), never `./Component/Component`.
- `index.tsx` only re-exports. No logic in it.
- A child component used only by its parent lives in its own folder inside the parent's folder.
  Placeholders are the exception: they stay in the component's own folder (see below).

### Pages
- A page is a component a route renders. It lives in `src/pages/`, flat, in its own folder
  named `…Page` (`pages/OrdersPage/`), with the same folder structure as any component.
- Everything else, including the layout that renders the routes, lives in `src/components/`.
- Pages may import from `components/`; components never import from `pages/`. The only
  exception is the layout component that declares the routes.

### Imports
- Import from another top-level `src` folder through the `@/` alias:
  `@/components/Button`, `@/hooks`.
- Inside a component's own folder (its files, children and parent), import relatively:
  `./Sidebar`, `../DataTable.types`.

```tsx
// ❌ Avoid
import { Button } from '../../../Button';

// ✅ Prefer
import { Button } from '@/components/Button';
```

### Class names
- Class names in CSS modules are camelCase: `.orderCard`, `.isActive`. Never kebab-case,
  snake_case or PascalCase.
- The root element of a component uses the class `.wrapper`. Don't name it after the
  component (`.card`, `.orderList`); the CSS module already scopes it.
- Combine classes with `clsx` whenever a class is conditional or comes from props
  (e.g. `className`). A single static class stays plain: `className={styles.wrapper}`.
- Never build class strings by hand: no `[...].filter(Boolean).join(' ')`, no template
  literals, no string concatenation with ternaries.
- Before using `clsx`, check that it's in the package's `package.json`. If it isn't, stop and
  ask the developer to install it in that package. Don't install it yourself, and don't fall
  back to joining classes by hand in the meantime.

```tsx
// ❌ Avoid
<div className={[styles.wrapper, padded && styles.padded, className].filter(Boolean).join(' ')} />

// ✅ Prefer
<div className={clsx(styles.wrapper, padded && styles.padded, className)} />
```

### Placeholders (loading skeletons)
Every component that suspends has a placeholder, attached as `Component.Placeholder`.

| Size | Where it goes |
|---|---|
| 6 lines or fewer | Same file as the component |
| More than 6 lines | `ComponentPlaceholder.tsx` in the same folder |

```tsx
// Small: same file
function FlagPlaceholder() {
  return <div className={styles.placeholder} />;
}

Flag.Placeholder = FlagPlaceholder;
```

- Name it `{Component}Placeholder`.
- Reuse the component's CSS module when the placeholder styles already live there. Create
  `ComponentPlaceholder.module.css` only for styles unique to the placeholder.

## Data fetching
- Fetch in the component that uses the data, with `useSuspenseQuery`. Don't fetch in parents,
  route loaders or effects when the consuming component can own the query. Non-bricks fetch
  their own data too; don't fetch at the page and drill props down.
- The `queryFn` calls a function from a data module's `<feature>-api.ts`. Never call
  `fetch` directly in a component.

```tsx
function OrderList({ status, sortBy }: Props) {
  const { data } = useSuspenseQuery({
    queryKey: ['orders', status, sortBy],
    queryFn: () => ordersApi.getOrders({ status, sortBy }),
  });
  // ...
}
```

- A parent that renders a suspending component wraps it in an error boundary (outside)
  and `Suspense` with the component's placeholder (inside):

```tsx
<ErrorBoundary>
  <Suspense fallback={<OrderList.Placeholder />}>
    <OrderList status={status} sortBy={sortBy} />
  </Suspense>
</ErrorBoundary>
```

## React
- Deep modules, shallow interfaces. A component or hook should hide complexity, not forward it.
  No HOCs or wrapper layers that only pass props through.
- Derive values during render. Don't keep in state what can be computed.
- `useEffect` is for syncing with things outside React. It's not for data flow, event handling
  or deriving state.
- Keys must be stable ids, never array indexes for lists that can change.
- Don't add `useMemo`/`useCallback`/`memo` by reflex. Add them to fix a measured problem
  or to keep a value referentially stable.
- Concurrent features (`startTransition`, Suspense, `flushSync`) are easy to get subtly wrong.
  If you touch them, explain why the update ordering is correct.

## TypeScript
- Strict types. No `any`, no non-null `!`, no `as` casts to silence errors. Fix the type instead.
- Validate untrusted data (API responses, URL params, storage) at the boundary. Inside the app, trust the types.
- Model states with discriminated unions, not piles of optional booleans.
- Branded ids (`OrderId`) are produced by parsing at the boundary (`z.string().brand<'OrderId'>()`
  or a smart constructor in the data module), never with `as`.

### Use properties inline, not shallow aliases
Don't create a local variable or destructure only to rename or hold a single property read.
Use the property at the call site.

```tsx
// ❌ Avoid
const customerId = order.customerId;
const { status: orderStatus } = order;
<CustomerCard customerId={customerId} />;
getAvailableActions(orderStatus, editState);

// ✅ Prefer
<CustomerCard customerId={order.customerId} />;
getAvailableActions(order.status, editState);
```

A local is fine when it does real work:
- the value is derived or computed (`const total = a + b`)
- the same expression is used many times and a name makes it clearer
- you need a stable reference for hook deps or an early return
- the name explains something the property path doesn't

## Comments
- Write a comment only when it says something the code can't: why it's done this way, a
  constraint, a workaround, a non-obvious consequence.
- No comments that repeat the name or the code. If a comment is needed to explain *what*
  something is or does, rename it instead.

```tsx
// ❌ Avoid
// Get the orders
const orders = getOrders();

// check if active
const flag = order.status === 'ACTIVE' && !order.isLocked;

// ✅ Prefer
const isEditable = order.status === 'ACTIVE' && !order.isLocked;

// The backend returns shipments unsorted when an order is reopened.
const shipments = sortBy(order.shipments, 'createdAt');
```

## UI
- Accessible by default: semantic HTML first, labelled controls, keyboard reachable, visible focus.
  Use a `<button>` for actions, never a clickable `<div>`.
- If the project has a design system, theme tokens or i18n, never bypass them: no hardcoded colors,
  spacing or user-facing strings.
- Handle loading, empty and error states, not only the happy path.

## Tests
- Test behaviour through the public interface (what the user sees and does), not implementation details.
- Query by role and label, not test ids or CSS classes, wherever you can.
- Domain packages are tested directly with their shared `fixtures/` (input + action + rules →
  expected result), with no React and no network.

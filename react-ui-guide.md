# React UI Build Guide (for AI coder agents)

Function components + hooks. Default to **Vite + TypeScript**. Keep components small, state local, and effects rare.

## Project setup
- Scaffold with Vite (`react-ts` template). Avoid Create React App (deprecated).
- Structure by feature, not by type:
```
src/
  components/    # shared, presentational
  features/      # <feature>/Component.tsx + hooks + api
  lib/           # utils, api client
  App.tsx  main.tsx
```

## Components
- Function components only. One component per file, named in `PascalCase`.
- Keep them small and focused; extract a child when a component does two jobs.
- Type props with an explicit `interface`/`type`; give optional props defaults.
- Presentational vs. container: push data-fetching/state to the edges, keep leaves pure.

## Hooks (follow the rules)
- Call hooks only at the top level, only in components/custom hooks — never in loops/conditions.
- `useState` for local UI state; lift state up only as far as needed; **don't** mirror props into state.
- `useEffect` is for syncing with external systems (subscriptions, DOM, non-React libs) — **not** for deriving data. Derive during render or with `useMemo`. Most "I need an effect" cases don't.
- Always give effect cleanup; specify the full dependency array.
- Extract reusable logic into `useX` custom hooks.

## State management (escalate only when needed)
1. Local `useState`/`useReducer`.
2. Lift to nearest common parent / pass props.
3. **Context** for low-frequency global state (theme, auth) — not for fast-changing data.
4. **Server state → TanStack Query** (caching, refetch, loading/error) instead of hand-rolled `useEffect` fetches.
5. Reach for Zustand/Redux only for genuinely complex client state.

## Data fetching
- Prefer TanStack Query. Always render three states explicitly: **loading, error, empty**, then data.
- Never set state after unmount without guarding; cancel/ignore stale requests.

## Styling (pick one, stay consistent)
- CSS Modules or Tailwind. Define design tokens (color/space/type) once as CSS variables or Tailwind config.
- Avoid deep inline `style={{}}` for anything beyond one-off dynamic values.

## Forms
- Controlled inputs for simple forms. For anything non-trivial use **react-hook-form** (less re-rendering) + a schema (Zod) for validation.
- Every input has a `<label htmlFor>`; show validation errors inline with `aria-describedby`.

## Lists & performance
- Stable, unique `key` (never array index for reorderable lists).
- Don't pre-optimize: add `useMemo`/`useCallback`/`memo` only when you measure a real problem (or pass them as deps).

## Accessibility & quality floor
- Semantic elements first (`<button>`, `<nav>`, `<main>`); use ARIA only to fill gaps.
- Visible keyboard focus, logical tab order, alt text, color-contrast AA.
- Responsive to mobile; respect `prefers-reduced-motion`.

## Anti-patterns
- ❌ `useEffect` to compute derived state or to fetch when Query is available.
- ❌ Index keys on dynamic lists; giant 500-line components.
- ❌ Storing props in state; prop-drilling 5 levels (use context/composition).
- ❌ Sprinkling `useMemo` everywhere "for performance."

## Pre-ship checklist
- [ ] Vite + TS, feature-based structure, small typed components
- [ ] No effects for derived data; full dep arrays + cleanup
- [ ] Server data via Query (or guarded fetch) with loading/error/empty states
- [ ] Labels + inline validation; keyboard focus visible
- [ ] Stable keys; tokens centralized; responsive + reduced-motion

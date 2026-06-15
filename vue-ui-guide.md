# Vue 3 UI Build Guide (for AI coder agents)

Single-File Components with `<script setup>` + Composition API. Default to **Vite + TypeScript**. Lean on built-in reactivity; reach for libraries late.

## Project setup
- Scaffold with `npm create vue@latest` (Vite under the hood). Pick TypeScript + Router; add Pinia only if you need shared state.
- Structure by feature:
```
src/
  components/      # shared, reusable
  features/        # <feature>/View.vue + composables + api
  composables/     # useX() shared logic
  stores/          # Pinia (only if needed)
  App.vue  main.ts
```

## Components (SFC)
- Always `<script setup lang="ts">`. One component per `.vue` file, `PascalCase` filename.
- Order: `<script setup>` → `<template>` → `<style scoped>`.
- Keep components small; split when a component handles two concerns.

## Reactivity (get this right)
- `ref()` for primitives and most state; `.value` in script, auto-unwrapped in template.
- `reactive()` only for objects you won't reassign; **don't destructure** it (breaks reactivity) — use `toRefs` if you must.
- `computed()` for derived values — never duplicate derived data into a separate `ref` kept in sync by a watcher.
- `watch`/`watchEffect` only for side effects (fetching on change, syncing external systems), not for deriving values.

## Props & events
- Typed `defineProps<{...}>()` with `withDefaults` for optional props. Treat props as read-only.
- Communicate up with typed `defineEmits<{...}>()`; don't mutate parent state directly.
- `v-model` on custom components via `defineModel()` for two-way binding.
- Use `<slot>`s for composition instead of prop-drilling.

## State management
1. Local `ref`/`reactive` in the component.
2. Lift to a parent + props/emits.
3. A **composable** (`useX`) for reusable stateful logic.
4. **Pinia** for app-wide state (auth, cart) — only when multiple unrelated views share it. Don't add it by default.

## Data fetching
- Encapsulate in a composable (`useUsers()`) or TanStack Query (Vue). Always expose and render **loading, error, empty**, then data.
- Trigger with `watch`/lifecycle; guard against stale responses.

## Templates
- Directives: `v-if` vs `v-show` (toggle frequency), `v-for` **always with `:key`** (stable, not index for reorderable lists).
- Never put `v-if` and `v-for` on the same element.
- Empty states explicit: render a fallback when a list is empty.

## Styling
- `<style scoped>` per component; design tokens (color/space/type) as global CSS variables in one place.
- Use `:deep()` sparingly to reach child internals.

## Forms
- `v-model` for bindings; validate on submit and show errors inline. Use VeeValidate + a schema (Zod/Yup) for complex forms.
- Every input has a `<label for>`; link errors with `aria-describedby`.

## Accessibility & quality floor
- Semantic HTML first (`<button>`, `<nav>`, `<main>`); ARIA only to fill gaps.
- Visible keyboard focus, alt text, contrast AA, logical tab order.
- Responsive to mobile; respect `prefers-reduced-motion`.

## Anti-patterns
- ❌ Destructuring `reactive()` / losing reactivity; mutating props.
- ❌ `watch` to compute what `computed` should derive.
- ❌ `v-if` + `v-for` together; index keys on dynamic lists.
- ❌ Pinia/Vuex for state that two sibling components could pass via props.

## Pre-ship checklist
- [ ] `<script setup lang="ts">`, feature-based structure, small components
- [ ] `computed` for derived data; watchers only for side effects
- [ ] Typed props (read-only) + emits; data states (loading/error/empty) handled
- [ ] `:key` on every `v-for`; labels + inline validation
- [ ] Scoped styles + central tokens; responsive + reduced-motion

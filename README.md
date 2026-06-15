# Web UI Build Guides for AI Coder Agents

Lightweight, opinionated markdown guides that tell an AI coder agent **how to build web application UI** correctly and consistently across stacks. Each guide is concise, current, and prescriptive — designed to be loaded directly into an agent's context before it writes code.

## What's inside

| Guide | Use it for |
|-------|------------|
| [`design-principles.md`](./design-principles.md) | **Shared visual + copy layer.** Look, feel, tokens, hierarchy, writing. Load this alongside *any* stack guide below. |
| [`vanilla-html-js-guide.md`](./vanilla-html-js-guide.md) | No framework. Modern standards-based HTML/CSS/JS, progressive enhancement, no build step. |
| [`flask-ui-guide.md`](./flask-ui-guide.md) | Server-rendered Python apps. Jinja2 templates, HTMX/Alpine for interactivity, CSRF + server-side validation. |
| [`react-ui-guide.md`](./react-ui-guide.md) | React SPAs. Vite + TS, hooks discipline, server state via TanStack Query. |
| [`vue-ui-guide.md`](./vue-ui-guide.md) | Vue 3 SPAs. `<script setup>` + Composition API, reactivity correctness, Pinia when warranted. |

## How an agent should use these

1. **Always load `design-principles.md`** — it covers look, feel, and copy regardless of stack.
2. **Load exactly one stack guide** that matches the project.
3. Follow the guide's structure, then run its **pre-ship checklist** before finishing.

```
design-principles.md  +  <one stack guide>  →  build  →  checklist
```

## Picking a stack

- **Content site, form, or simple interactivity, no build tooling wanted** → `vanilla-html-js-guide.md`
- **Python backend, mostly server-rendered pages** → `flask-ui-guide.md`
- **App-like client with heavy state / real-time / offline** → `react-ui-guide.md` or `vue-ui-guide.md`
- Reach for a framework only when plain HTML/JS or server rendering genuinely can't carry the UI — each guide flags that boundary.

## Shared conventions

Every stack guide follows the same shape so they're interchangeable:

> structure → conventions → state/data → forms → accessibility floor → anti-patterns → pre-ship checklist

And every guide enforces the same **quality floor**:

- Semantic HTML first; ARIA only to fill gaps
- Visible keyboard focus + logical tab order
- Labels on all inputs; loading / error / empty states handled
- Color contrast AA; responsive to mobile
- `prefers-reduced-motion` respected
- Design tokens centralized, never scattered

## Design goals

- **Lightweight** — short enough to load into an agent's context without bloat.
- **Accurate & current** — reflects 2026 best practices (Vite over CRA, Composition API, native `<dialog>`, TanStack Query for server state, HTMX over reflexive SPAs).
- **Prescriptive** — clear do/don't rules and checklists, not open-ended prose.

## Contributing

- Keep edits **concise** — if a guide grows past a quick read, trim before adding.
- Maintain the shared section order and the quality-floor block across all guides.
- Put cross-cutting visual/copy guidance in `design-principles.md`, not in individual stack guides, to avoid drift.
- Prefer stable, framework-idiomatic guidance over version-pinned specifics that go stale.

## License

Add your preferred license here (e.g. MIT).

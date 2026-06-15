# Flask UI Build Guide (for AI coder agents)

Server-rendered UI with Jinja2. Reach for HTMX/Alpine for interactivity before a JS framework — Flask's strength is HTML over the wire, not a SPA.

## Project structure
```
app/
  __init__.py        # app factory
  routes/            # blueprints, one per feature
  templates/         # Jinja2 (base.html + per-page)
  static/
    css/  js/  img/
```
- Use an **app factory** (`create_app()`) and **blueprints**; never one giant `app.py`.
- Register routes by feature, not by HTTP verb.

## Templates (Jinja2)
- One `base.html` with `{% block content %}`, `{% block title %}`, `{% block head %}`; every page does `{% extends "base.html" %}`.
- Autoescaping is ON by default — keep it. Only use `| safe` on content you generated, never on user input.
- Build URLs with `url_for('blueprint.view')` and assets with `url_for('static', filename='css/app.css')`. Never hardcode paths.
- Loop empty states explicitly: `{% for x in items %}…{% else %}<p>No items yet.</p>{% endfor %}`.
- Keep logic out of templates; compute in the view, pass clean data.

## Interactivity (pick the lightest that works)
1. **Plain forms + redirects** — default for create/update/delete.
2. **HTMX** — partial updates without a build step. Return template fragments from a view; swap with `hx-get`/`hx-post` + `hx-target`. Ideal for tables, modals, live search.
3. **Alpine.js** — small client-side state (dropdowns, toggles) inline in markup.
- Only introduce React/Vue if the UI is genuinely app-like (heavy client state, offline, real-time canvas).

## Forms & validation
- Use **Flask-WTF**; it gives CSRF for free. Render `{{ form.hidden_tag() }}` in every form.
- Validate server-side always (`form.validate_on_submit()`); client validation is a convenience, not a guard.
- On error, re-render the same template with field errors shown next to inputs.

## Feedback
- Use `flash()` for one-off messages; render the `get_flashed_messages()` block in `base.html` with category styling (success/error).

## Security (non-negotiable)
- CSRF on every state-changing form (Flask-WTF handles it).
- Never build SQL or HTML via string concat with user input.
- Set a real `SECRET_KEY` from env; never commit it.
- Set security headers (CSP, `X-Content-Type-Options`) — `flask-talisman` if available.

## Quality floor
- Semantic HTML (`<nav> <main> <button> <label for>`), one `<h1>` per page.
- Every input has an associated `<label>`; visible keyboard focus; `aria-live` for flashed/HTMX-swapped regions.
- Responsive to mobile; respect `prefers-reduced-motion`.
- One small `app.css` with CSS custom properties for color/spacing tokens — don't scatter inline styles.

## Anti-patterns
- ❌ Logic-heavy templates / N+1 queries inside loops.
- ❌ `| safe` on user data, missing CSRF, hardcoded URLs.
- ❌ Reaching for a SPA when HTMX would do.
- ❌ Returning full pages from HTMX endpoints (return fragments).

## Pre-ship checklist
- [ ] Factory + blueprints, templates extend `base.html`
- [ ] All forms have CSRF + server-side validation + error display
- [ ] `url_for` for every link and asset
- [ ] Labels, focus states, one `<h1>`, empty states handled
- [ ] `SECRET_KEY` from env, autoescape intact

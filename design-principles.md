# UI Design Principles (for AI coder agents)

Framework-agnostic. Applies on top of `flask-ui-guide.md`, `react-ui-guide.md`, `vue-ui-guide.md`. The framework guides cover *how to build*; this covers *what to make it look and read like*. Goal: intentional, specific design — not templated defaults.

## Ground every design in the subject
- Before styling, name three things: the **subject** (what this is), the **audience**, and the page's **single job**. State them.
- Pull distinctive choices from the subject's own world — its materials, vocabulary, artifacts. A finance tool and a children's reading app should not share a palette by accident.
- Use any known user context/preferences as input before inventing.

## Avoid the AI-default look
Current AI-generated UI clusters around three tells. Don't land on these unless the brief explicitly asks:
1. Cream background (~`#F4F1EA`) + high-contrast serif + terracotta accent.
2. Near-black background + one acid-green/vermilion accent.
3. Broadsheet layout: hairline rules, zero border-radius, dense columns.
These are legitimate *choices* for some briefs but become defaults when applied regardless of subject. If the brief leaves an axis free, don't spend that freedom on a default.

## Make a token system first
Decide these before writing component code, and derive every value from them:
- **Color** — 4–6 named hex values (background, surface, text, 1–2 accents). One accent does the heavy lifting.
- **Type** — 2+ roles: a characterful **display** face used with restraint, a readable **body** face, optionally a utility/mono face for data. Set a clear scale with deliberate weights and spacing.
- **Space** — one spacing scale (e.g. 4/8/12/16/24/32/48). Reuse it; don't free-hand margins.
- **Radius / borders / shadows** — pick a consistent language and stick to it.
Implement as CSS custom properties (or Tailwind config) in **one place**; never scatter raw hex/px through markup.

## Hierarchy & layout
- The hero is a **thesis**: open with the most characteristic thing in the subject's world (headline, image, live demo, interactive moment) — not a reflexive big-number-with-label.
- Typography carries the personality; make the type treatment itself memorable, not a neutral delivery vehicle.
- Structural devices (numbering, eyebrows, dividers, labels) must **encode something true** — only number `01/02/03` if the content is genuinely a sequence.
- Establish clear visual hierarchy: size, weight, and space should make the reading order obvious without thinking.

## Motion
- Deliberate, not decorative. Consider one orchestrated moment (page-load reveal, scroll trigger, hover micro-interaction) over scattered effects.
- Less is often more — excess animation reads as AI-generated. Always honor `prefers-reduced-motion`.

## Restraint (the one rule that saves most designs)
- Spend boldness in **one** place — a single signature element people remember. Keep everything around it quiet and disciplined.
- Chanel's rule: before shipping, remove one thing. Cut decoration that doesn't serve the brief.
- Match effort to vision: maximalist needs elaborate execution; minimal needs precision in spacing, type, and detail.

## Writing & copy (design material, not filler)
- Write from the user's side of the screen: name things by what people control (“Notifications”, not “Webhook config”).
- Active voice; the control says what happens — **“Save changes,” not “Submit.”** Keep an action's name consistent through the whole flow (button “Publish” → toast “Published”).
- Sentence case, plain verbs, no filler. Specific beats clever.
- Errors don't apologize and are never vague: say what went wrong and how to fix it. Empty states are an invitation to act, not dead space.

## Quality floor (always, regardless of brief)
- Responsive down to mobile.
- Visible keyboard focus + logical tab order.
- Semantic HTML first; ARIA only to fill gaps.
- Color contrast AA; alt text on meaningful images.
- `prefers-reduced-motion` respected.

## Pre-ship checklist
- [ ] Subject, audience, and page job named
- [ ] Not defaulting to a known AI look (unless briefed)
- [ ] Token system (color/type/space/radius) defined once and reused
- [ ] One clear signature element; everything else quiet
- [ ] Hierarchy obvious; structural devices actually mean something
- [ ] Copy is active-voice, consistent, user-facing; errors + empty states handled
- [ ] Quality floor met (responsive, focus, semantics, contrast, reduced-motion)

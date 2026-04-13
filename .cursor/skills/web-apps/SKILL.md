---
name: web-apps
description: Builds and maintains interactive web applications with routing, data loading, forms, state boundaries, accessibility, and production readiness. Use when developing SPAs, multi-page apps, dashboards, portals, authenticated UIs, or when the user mentions web apps, front-end architecture, or full-stack web features.
---

# Web apps

## When to apply

Use for **end-user web software**: navigation, screens, data entry, and persistence—not one-off scripts or static brochure sites unless they grow app-like behavior.

## Stack alignment

- Follow the repo’s **framework, router, and styling** choices; do not swap stacks in passing PRs.
- Prefer **existing** UI primitives, hooks, and server helpers over parallel patterns.

## Structure

- **Routes map to user tasks** (e.g. list → detail → edit), not to internal module names only.
- **Colocate** UI with its loaders/actions when the framework supports it; keep shared types in a neutral module to avoid circular imports.
- Separate **server-only** code (secrets, DB, privileged APIs) from **client** bundles; never import server secrets into client code.

## Data and state

- Distinguish **server state** (fetched, cacheable, authoritative) from **client UI state** (modals, selection, inputs).
- **Loading and error** states are part of the feature, not an afterthought—empty lists and failures need explicit UI.
- **Mutations**: optimistic updates only when rollback is feasible; otherwise show pending state until confirmation.

## Forms and validation

- Validate on **submit** and for critical fields on **blur**; align client rules with **server** validation messages.
- Preserve user input on **failed** submits; focus the first invalid field when possible.

## Accessibility and UX

- Keyboard **tab order** matches visual order; modals trap focus and restore it on close.
- Hit targets, labels, and errors are readable; don’t rely on color alone for status.
- Respect **`prefers-reduced-motion`** for non-essential animation.

## Performance

- **Split** large routes; lazy-load heavy widgets where it reduces initial cost without harming UX.
- Images: appropriate **format and dimensions**; avoid layout shift (reserve space).
- Avoid **waterfall** data fetching on critical paths when parallel or batched requests are available.

## Security

- Treat all rendered strings as **untrusted** unless proven safe; use framework escaping and safe patterns for HTML.
- **Cookie-based auth**: use CSRF protection as required by the stack; prefer **httpOnly** cookies for session tokens when applicable.
- Never expose **API keys** or private tokens in client bundles or public repos.

## Testing and quality

- Test **critical paths** (auth, pay, destructive actions) with integration or E2E coverage where the project already uses them.
- After behavior changes, run **typecheck/lint/test** commands the project documents—don’t skip failing suites.

## Definition of done

- [ ] Happy path works; empty, loading, and error paths are handled
- [ ] Accessible focus and semantics for new interactive UI
- [ ] No secrets or server-only imports in client code
- [ ] Matches existing patterns for routing, data, and styling

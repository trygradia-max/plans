---
name: website-design
description: Applies layout, typography, color, and accessibility patterns for polished marketing sites and web UIs. Use when designing or redesigning web pages, landing pages, dashboards, component libraries, or when the user mentions website design, UI polish, visual hierarchy, or front-end aesthetics.
---

# Website design

## When to apply

Use this skill for **new pages**, **visual refreshes**, or **tightening** existing UI—not generic coding tasks unrelated to look-and-feel.

## Design process (short)

1. **Clarify intent**: primary action (signup, read, buy), audience, and brand tone (minimal, playful, corporate).
2. **Structure first**: content hierarchy (H1 → sections → CTAs). Sketch in sections before styling details.
3. **System second**: spacing scale, type scale, and color roles (background, surface, text, accent, danger).
4. **Ship accessible defaults**: contrast, focus states, keyboard order, semantic HTML.

## Layout

- Use a **consistent max width** for reading (often ~65–80ch for body text; wider for dashboards).
- Prefer **8px spacing grid** (or 4px base) and repeat the same gaps between related items.
- **Vertical rhythm**: section padding should relate to the spacing scale (e.g. 3×–6× base gap between major sections).
- **Responsive**: define breakpoints by content, not device names; collapse side-by-side layouts when content feels cramped.

## Typography

- **One display / one body** family is enough; add a second only for clear contrast (e.g. serif headings + sans body).
- Establish a **modular scale** (e.g. 1.125 or 1.25) for `text-sm` through headings; limit distinct sizes.
- Body text: comfortable **line-height** (~1.5–1.7); headings: slightly tighter. Avoid long lines (> ~80 characters) without columns.

## Color

- Define **semantic tokens**: `bg`, `surface`, `text`, `text-muted`, `border`, `primary`, `primary-hover`, `danger`.
- Check **contrast** for text vs background (WCAG AA minimum for body; aim higher for small text).
- Use **one strong accent**; neutrals carry the UI. Reserve saturated color for actions and key emphasis.

## Components and patterns

- **Navigation**: current page visible; sticky only when it improves wayfinding without stealing vertical space.
- **Hero**: one headline, one supporting line, one primary CTA; optional secondary (ghost/outline) action.
- **Cards**: consistent padding, clear title, one primary action per card when clickable.
- **Forms**: labels associated with inputs, inline validation, clear error text, disabled styles distinct from idle.

## Motion

- Prefer **subtle** transitions (150–250ms) on hover/focus; respect `prefers-reduced-motion`.

## Accessibility (non-negotiable)

- Semantic landmarks: `header`, `main`, `nav`, `footer`; heading levels don’t skip.
- Visible **focus** styles; interactive elements keyboard-reachable in DOM order.
- Images: meaningful `alt`; decorative images: empty alt or `aria-hidden` as appropriate.

## Implementation alignment

- Match the project’s existing **design tokens, CSS variables, or component library** before introducing new patterns.
- After visual changes, sanity-check **mobile width**, **keyboard tab order**, and **contrast** on real content.

## Output expectations

When proposing or editing UI, briefly state **hierarchy decisions** (what is primary vs secondary) and tie styles to **tokens/spacing scale** so changes stay consistent.

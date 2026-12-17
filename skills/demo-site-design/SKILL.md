---
name: demo-site-design
description: Design standards for demo (and client) landing pages that look like paid work, not generic AI output. Use when building or reviewing a demo website, landing page, or small-business site — choosing a design system, tokens, typography, color, icons, and running the anti-slop check before delivery.
---

# Demo Site Design

Goal: the owner opens the demo and thinks "that's my shop, but better" —
not "an AI made this." No default purple-blue gradients, no cards inside
cards, no emoji as icons, no invented spacing or color numbers.

## Start from a real design system, never from vibes

Pick one route before writing CSS, and say which you used:

1. **Reference exists** (the business's branding, a site the user likes):
   extract its actual tokens — colors with semantic roles, typography,
   spacing scale, radii, shadows, motion. Tools like Dembrandt
   (github.com/dembrandt/dembrandt) read computed styles from a rendered
   page. Borrow the standards, never the logo, name, or licensed fonts.
2. **No reference, but a mood/industry**: take a matching DESIGN.md
   sample from a design-system library (e.g.
   github.com/VoltAgent/awesome-design-md, MIT) and rebrand it to the
   business. Follow its palette roles, type rules, and do's/don'ts.
3. **One brand color**: generate the palette computationally (chroma.js
   for scales/harmonies, Adobe Leonardo for contrast-driven colors).
   Verify WCAG contrast — 4.5:1 body text, 3:1 large text/UI — never
   pick text/background pairs by feel.

For a local business demo, the business's own colors, signage, and photo
style usually *are* the reference. Match them so the owner recognizes
their shop at first glance.

## Build with real components and tokens

- Define tokens once as CSS variables (color roles, type scale, spacing
  scale, radius, shadow, motion) and use them everywhere. A value that
  appears twice belongs in a token.
- React: shadcn/ui as the component foundation, Radix primitives under
  it, Tailwind mapped to your tokens (no scattered arbitrary values).
  Animated landing sections (e.g. Magic UI) sparingly — one or two
  signature moments per page, not everywhere.
- Plain HTML/CSS: Open Props variables for type, spacing, shadows,
  easing, and radii instead of invented numbers.
- Icons: Lucide inline SVG, consistent stroke width and size. Emoji are
  not icons.
- Motion: purposeful, token durations (~150–300ms UI), interruptible,
  respects `prefers-reduced-motion`.

## Demo page shape

Hero (name, benefit + place headline, primary CTA, real or clearly
concept imagery) → services/menu with verified prices → hook/story →
hours/location/directions → repeated primary CTA → "Demo concept — not
the official site" footer. One primary action, thumb-reachable on
mobile. Real content over lorem ipsum; every number true or omitted.

## Anti-slop checklist (run before delivering)

- [ ] No default purple/indigo gradient hero, no glow-everything, no
      glassmorphism by reflex. One accent color doing real work.
- [ ] No nested cards. Group with spacing, dividers, background shifts.
- [ ] Type hierarchy obvious at a glance; body 16px+, measure under
      ~75 characters.
- [ ] Spacing from one scale; sections breathe; alignment on a grid.
- [ ] Every interactive element has hover, focus-visible, active, and
      disabled states; touch targets at least 44px.
- [ ] Mobile checked at ~390px: no overflow, no cramped controls, CTA
      reachable without hunting. Screenshot it; don't eyeball code.
- [ ] Dark mode, if present, is designed — not inverted.
- [ ] Imagery is the business's own or clearly labeled concept. Nothing
      presented as their real space/product that isn't.
- [ ] Facts match the brief exactly: name, hours, phone, prices.

## Honesty rules

- Design tools give standards, not magic: still screenshot/audit the
  result and fix what the checklist catches before delivering.
- Tokens and layout standards are fair game; another company's identity
  is not.
- If a tool can't run in the current environment, fall back to a
  DESIGN.md sample and say so plainly.

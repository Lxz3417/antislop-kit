---
name: antislop-ui
description: Use when building, styling, or reviewing web UIs, landing pages, portfolios, or app interfaces to avoid generic AI-generated templates and maintain accessible, responsive, project-fit design.
license: MIT
---

# Anti-Slop UI

## Core Rule
Follow existing project design tokens, brand rules, or `DESIGN.md` first when present. Otherwise, commit to one restrained visual direction tailored to the domain instead of defaulting to a trendy template.

## Concrete Defaults (When No Design System Exists)
- Palette: 1 neutral canvas, 1 high-contrast ink, 1 muted secondary, and 1 primary accent, plus semantic error/warning/success tones.
- Typography: 1 legible body face (14–16px, line-height 1.5–1.65) plus an optional distinct display face for headings; keep to 2 font families max.
- Spacing and shape: follow one consistent spacing scale (4/8px grid) and one consistent border-radius family across cards and controls.

## Patterns to Avoid by Default
- Automatic purple-to-blue gradients, neon glow backgrounds, or heavy glassmorphism stacked on every card.
- Forced bento grids, meaningless floating badges, and decorative icons that add no clarity.
- Identical centered hero-plus-three-card layouts regardless of actual content.
- Generic CTA filler ("Get Started", "Unlock Potential") or fabricated stats, ratings, and testimonials.

## Layout, Accessibility, and States
- Establish clear typographic scale, consistent spacing rhythm, and one obvious primary action per view.
- Check narrow/mobile viewports and desktop: no horizontal overflow, clipped text, overlapping sticky bars, or cramped tap targets.
- Maintain readable contrast, semantic HTML, visible focus indicators, descriptive labels or alt text, and working keyboard navigation.
- Handle empty, loading, error, and long-text states cleanly instead of assuming ideal mock data.

- Avoid gratuitous motion (scroll-jacking, infinite bounce/glow loops); keep transitions subtle (150–250ms) and respect `prefers-reduced-motion`.

## Final Pass
Remove purely decorative layers that weaken scannability, mark temporary placeholder content clearly, and verify responsive behavior across viewports.
- If the prompt forbids creating files or asks for in-chat-only output, do not create temporary HTML, scripts, drivers, or screenshots to verify; inspect the code directly instead.
- Report only viewports/checks actually verified; if you could not render in a browser, say so plainly.

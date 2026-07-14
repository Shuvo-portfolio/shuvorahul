# Design System Master File

> **LOGIC:** When building a specific page, first check `design-system/pages/[page-name].md`.
> If that file exists, its rules **override** this Master file.
> If not, strictly follow the rules below.

> **Note:** The auto-generated match for this query (Claymorphism) was overridden — that style
> targets children's education apps, not an academic/professional audience.
>
> **v2 update:** the first rebuild (Swiss Modernism 2.0 + navy/gold Academic Journal palette)
> was reviewed against real academic/instructional-design portfolios (Devlin Peck ID showcase,
> Academic Pages/Jekyll academic sites, founderjar's academic site roundup) and read as a
> generic corporate-SaaS template — gradient avatar card, dashboard stat tiles, icon-badge
> cards. Rebuilt as an editorial, content-first design: warm paper/ink/brick palette, serif
> throughout (no sans body font), index-list layouts instead of card grids, typography-led
> hero with no decorative gradient card, numbered/roman-numeral lists instead of icon badges.
> Tokens and component classes below reflect this v2 direction.

---

**Project:** Learning Designer Portfolio
**Audience:** University / EdTech hiring committees, academic peers, L&D clients
**Stack:** Static HTML / CSS / JS (no framework, no build step)

---

## Global Rules

### Color Palette (Light mode — default)

| Role | Hex | CSS Variable |
|------|-----|--------------|
| Primary (Scholarly Navy) | `#1E3A5F` | `--color-primary` |
| On Primary | `#FFFFFF` | `--color-primary-foreground` |
| Secondary | `#334155` | `--color-secondary` |
| Accent/CTA (Citation Gold) | `#B45309` | `--color-accent` |
| On Accent | `#FFFFFF` | `--color-accent-foreground` |
| Background | `#F8FAFC` | `--color-background` |
| Foreground | `#0F172A` | `--color-foreground` |
| Card | `#FFFFFF` | `--color-card` |
| Muted | `#E9EEF5` | `--color-muted` |
| Muted Foreground | `#64748B` | `--color-muted-foreground` |
| Border | `#CBD5E1` | `--color-border` |
| Destructive | `#DC2626` | `--color-destructive` |
| Ring | `#1E3A5F` | `--color-ring` |

### Color Palette (Dark mode)

| Role | Hex |
|------|-----|
| Background | `#0B1220` |
| Foreground | `#E2E8F0` |
| Card | `#111A2C` |
| Muted | `#1E293B` |
| Muted Foreground | `#94A3B8` |
| Border | `#27344A` |
| Primary (lightened for contrast) | `#7FA8D9` |
| Accent (lightened for contrast) | `#E3A008` |

### Typography

- **Heading Font:** Crimson Pro (serif — scholarly, editorial)
- **Body Font:** Atkinson Hyperlegible (sans — designed for accessibility/readability)
- **Mood:** academic, research, scholarly, accessible, credible
- **Google Fonts:** [Crimson Pro + Atkinson Hyperlegible](https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible:wght@400;700&family=Crimson+Pro:wght@400;500;600;700&display=swap)

### Spacing Variables (4/8pt rhythm)

| Token | Value |
|-------|-------|
| `--space-xs` | `4px` |
| `--space-sm` | `8px` |
| `--space-md` | `16px` |
| `--space-lg` | `24px` |
| `--space-xl` | `32px` |
| `--space-2xl` | `48px` |
| `--space-3xl` | `64px` |
| `--space-4xl` | `96px` |

### Radius & Shadow

Low-complexity, restrained — professional not decorative. Radius 8–12px (soft, not clinical;
not clay/bubbly). Shadows subtle, single-layer, gray (not colored).

| Token | Value |
|-------|-------|
| `--radius-sm` | `6px` |
| `--radius-md` | `10px` |
| `--radius-lg` | `16px` |
| `--shadow-sm` | `0 1px 2px rgba(15,23,42,0.06)` |
| `--shadow-md` | `0 4px 10px rgba(15,23,42,0.08)` |
| `--shadow-lg` | `0 12px 24px rgba(15,23,42,0.10)` |

---

## Style Guidelines

**Base structural style:** Swiss Modernism 2.0 — 12-col grid, mathematical spacing, restrained
color (navy + single gold accent), clear hierarchy, no decoration for decoration's sake.

**Editorial accents (research/publications only):** drop caps, pull-quotes, serif long-form
type — borrowed from Editorial Grid/Magazine, used sparingly on the Research page.

**Explicitly avoided:** Claymorphism, skeuomorphism, neon/gradient CTAs, playful/bubbly motion,
mascots, emoji icons.

### Page Pattern

1. Hero (Name, role, one-line value prop)
2. Featured work grid (courses / projects / research previews)
3. Philosophy / approach (pedagogy stance — ADDIE, UDL, evidence-based design)
4. Footer contact CTA

Sections: Home, About, Courses, Projects, Research & Publications, Contact.

---

## Anti-Patterns (Do NOT Use)

- ❌ Emojis as icons — use the SVG sprite in `assets/icons.svg`
- ❌ Missing `cursor: pointer` on clickable elements
- ❌ Layout-shifting hover transforms
- ❌ Low contrast text (must hit 4.5:1 minimum body, 3:1 large text)
- ❌ Instant state changes — use 150–300ms transitions
- ❌ Invisible focus states — visible focus ring required for keyboard nav
- ❌ Gradients/neon accents, mascots, playful bounce easing

## Pre-Delivery Checklist

- [ ] No emojis used as icons (SVG sprite only)
- [ ] Consistent icon stroke width (1.5px) across the sprite
- [ ] `cursor: pointer` on all clickable elements
- [ ] Hover/focus states with 150–300ms transitions
- [ ] Text contrast ≥4.5:1 in both light and dark mode
- [ ] Focus states visible for keyboard navigation
- [ ] `prefers-reduced-motion` respected (disables scroll-reveal/parallax)
- [ ] Responsive at 375px, 768px, 1024px, 1440px — no horizontal scroll
- [ ] No content hidden behind the sticky navbar

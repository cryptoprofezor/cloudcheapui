---
name: claude-billing-design
description: Design system skill for claude-billing. Activate when building UI components, pages, or any visual elements. Provides exact color tokens, typography scale, spacing grid, component patterns, and craft rules. Read references/DESIGN.md before writing any CSS or JSX. Includes ultra-mode visual journey: read references/ANIMATIONS.md, references/LAYOUT.md, references/COMPONENTS.md, and references/INTERACTIONS.md for full motion and layout details.
---

# claude-billing Design System

You are building UI for **claude-billing**. Light-themed, cool palette, sans-serif typography (anthropicSans), compact density on a 4px grid, expressive motion.

## Visual Reference

**IMPORTANT**: Study ALL screenshots below before writing any UI. Match colors, typography, spacing, layout, and motion exactly as shown.

### Homepage

![claude-billing Homepage](screenshots/homepage.png)

### Scroll Journey (Cinematic Visual States)

> These screenshots capture the website at different scroll depths. The design changes dramatically as you scroll — each frame shows a different cinematic state. Replicate these exact visual transitions.

#### 0% — Hero / Above the fold

![Scroll 0%](screens/scroll/scroll-000.png)

#### 17% — Mid-page at 17% scroll

![Scroll 17%](screens/scroll/scroll-017.png)

#### 33% — Mid-page at 33% scroll

![Scroll 33%](screens/scroll/scroll-033.png)

#### 50% — Mid-page at 50% scroll

![Scroll 50%](screens/scroll/scroll-050.png)

#### 67% — Mid-page at 67% scroll

![Scroll 67%](screens/scroll/scroll-067.png)

#### 83% — Mid-page at 83% scroll

![Scroll 83%](screens/scroll/scroll-083.png)

#### 100% — Footer / End of page

![Scroll 100%](screens/scroll/scroll-100.png)

> Read `references/DESIGN.md` for full token details. Read `references/ANIMATIONS.md` for motion specs. Read `references/LAYOUT.md` for layout structure. Read `references/COMPONENTS.md` for component patterns.

## Ultra Reference Files

This package includes extended documentation. **Read these files before implementing:**

| File | Contents |
|------|----------|
| `references/DESIGN.md` | Full design system tokens, colors, typography, spacing |
| `references/VISUAL_GUIDE.md` | **START HERE** — Master visual guide with all screenshots embedded |
| `references/ANIMATIONS.md` | CSS keyframes, scroll triggers, motion library stack, video specs |
| `references/LAYOUT.md` | Flex/grid containers, page structure, spacing relationships |
| `references/COMPONENTS.md` | DOM component patterns, HTML structure, class fingerprints |
| `references/INTERACTIONS.md` | Hover/focus states with before/after style diffs |
| `screens/scroll/` | 7 scroll journey screenshots showing cinematic states |

### Animation Stack Detected

- **Web Animations API (6 active)** — animation

## Design Philosophy

- **Layered depth** — use shadow tokens to create a sense of physical layering. Each elevation level has a specific shadow.
- **Gradient accents** — gradients are used thoughtfully for emphasis, not decoration.
- **Type pairing** — anthropicSans for body/UI text, Anthropicons-Variable for headings/display. Never introduce a third typeface.
- **compact density** — 4px base grid. Every dimension is a multiple of 4.
- **cool palette** — the color temperature runs cool, matching the sans-serif typography.
- **Restrained accent** — `#2c84db` is the only pop of color. Used exclusively for CTAs, links, focus rings, and active states.
- **Expressive motion** — animations are an integral part of the experience. Use spring physics and layout animations.

## Color System

### Core Palette

| Role | Token | Hex | Use |
|------|-------|-----|-----|
| Background | `--background` | `#ffffff` | Page/app background |
| Text Primary | `--text-primary` | `#0b0b0b` | Headings, body text |
| Text Muted | `--text-muted` | `#898781` | Captions, placeholders |
| Accent | `--accent` | `#2c84db` | CTAs, links, focus rings |
| Border | `--border` | `#52514e` | Dividers, card borders |

### Status Colors

| Status | Hex | Use |
|--------|-----|-----|
| Warning | `#b17506` | Caution states, pending items |
| Danger | `#cf222e` | Errors, destructive actions |

### Extended Palette

- `#256bc1`
- **border-100:** `#1f1e1d` — Deep background layer or shadow color
- **border-100:** `#dedcd1`
- **text-200:** `#3d3d3a`
- **brand-000:** `#c6613f` — Core brand color
- **text-000:** `#141413` — Deep background layer or shadow color
- **brand-900:** `#000000` — Core brand color
- **text-200:** `#c2c0b6`

### CSS Variable Tokens

```css
--outline-color-accent: var(--cds-border-accent);
--accent-brand: 15 63.1% 59.6%;
--accent-000: 210 73.7% 40.2%;
--accent-100: 210 70.9% 51.6%;
--accent-200: 210 70.9% 51.6%;
--accent-900: 211 72% 90%;
--accent-pro-000: 251 34.2% 33.3%;
--accent-pro-100: 251 40% 45.1%;
--accent-pro-200: 251 61% 72.2%;
--accent-pro-900: 253 33.3% 91.8%;
--border-100: 30 3.3% 11.8%;
--border-200: 30 3.3% 11.8%;
--border-300: 30 3.3% 11.8%;
--border-400: 30 3.3% 11.8%;
--accent-brand: 15 63.1% 59.6%;
--accent-000: 210 65.5% 67.1%;
--accent-100: 210 70.9% 51.6%;
--accent-200: 210 70.9% 51.6%;
--accent-900: 210 55.9% 24.6%;
--accent-pro-000: 251 84.6% 74.5%;
```

## Typography

### Font Stack

- **anthropicSans** — Heading 1, Heading 2, Heading 3
- **Anthropicons-Variable** — Body, Caption
- **SFMono-Regular** — Code

### Font Sources

```css
@font-face {
  font-family: "Anthropicons-Variable";
  src: url("fonts/Anthropicons-Variable-Regular.woff2") format("woff2");
  font-weight: 400;
}
@font-face {
  font-family: "anthropicMono";
  src: url("fonts/anthropicMono-300.woff2") format("woff2");
  font-weight: 300;
}
@font-face {
  font-family: "anthropicSans";
  src: url("fonts/anthropicSans-300.woff2") format("woff2");
  font-weight: 300;
}
@font-face {
  font-family: "anthropicSerif";
  src: url("fonts/anthropicSerif-300.woff2") format("woff2");
  font-weight: 300;
}
```

### Type Scale

| Role | Family | Size | Weight |
|------|--------|------|--------|
| Heading 1 | anthropicSans | 52px | 700 |
| Heading 2 | anthropicSans | 48px | 700 |
| Heading 3 | anthropicSans | 40px | 700 |
| Body | Anthropicons-Variable | 1rem | 400 |
| Caption | Anthropicons-Variable | .9rem | 400 |
| Code | SFMono-Regular | 14px | 400 |

### Typography Rules

- Body/UI: **anthropicSans**, Headings: **Anthropicons-Variable** — these are the only display fonts
- Max 3-4 font sizes per screen
- Headings: weight 600-700, body: weight 400
- Use color and opacity for text hierarchy, not additional font sizes
- Line height: 1.5 for body, 1.2 for headings

## Spacing & Layout

### Base Grid: 4px

Every dimension (margin, padding, gap, width, height) must be a multiple of **4px**.

### Spacing Scale

`2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 24, 26` px

### Spacing as Meaning

| Spacing | Use |
|---------|-----|
| 4-8px | Tight: related items (icon + label, avatar + name) |
| 12-16px | Medium: between groups within a section |
| 24-32px | Wide: between distinct sections |
| 48px+ | Vast: major page section breaks |

### Border Radius

Scale: `.3rem, .4rem, .6rem, .625rem, 1px, 1em, 2px, 2rem, 2.4px, 3px, 4px, 5px, 6px, 8px, 8px 8px 0px 0px, 9.6px, 10px, 12px, 14px, 16px, inherit, …, 24px, 32px`
Default: `6px`

### Container

Max-width: `90rem`, centered with auto margins.

### Breakpoints

| Name | Value |
|------|-------|
| sm | 40rem |
| md | 48rem |
| lg | 62.5rem |
| lg | 64rem |
| xl | 69rem |
| xl | 80rem |
| 2xl | 82.5rem |
| 2xl | 96rem |
| sm | 500px |
| lg | 1000px |
| 2xl | 1400px |
| 2xl | 1470px |

Mobile-first: design for small screens, layer on responsive overrides.

## Component Patterns

### Card

```css
.card {
  background: #ffffff;
  border: 1px solid #52514e;
  border-radius: 6px;
  padding: 16px;
  box-shadow: var(--cds-focus-shadow);
}
```

```html
<div class="card">
  <h3>Card Title</h3>
  <p>Card content goes here.</p>
</div>
```

### Button

```css
/* Primary */
.btn-primary {
  background: #2c84db;
  color: #0b0b0b;
  border-radius: 6px;
  padding: 8px 16px;
  font-weight: 500;
  transition: opacity 150ms ease;
}
.btn-primary:hover { opacity: 0.9; }

/* Ghost */
.btn-ghost {
  background: transparent;
  border: 1px solid #52514e;
  color: #0b0b0b;
  border-radius: 6px;
  padding: 8px 16px;
}
```

```html
<button class="btn-primary">Get Started</button>
<button class="btn-ghost">Learn More</button>
```

### Input

```css
.input {
  background: #ffffff;
  border: 1px solid #52514e;
  border-radius: 6px;
  padding: 8px 12px;
  color: #0b0b0b;
  font-size: 14px;
}
.input:focus { border-color: #2c84db; outline: none; }
```

```html
<input class="input" type="text" placeholder="Search..." />
```

### Badge / Chip

```css
.badge {
  display: inline-flex;
  align-items: center;
  padding: 4px 8px;
  border-radius: 9999px;
  font-size: 12px;
  font-weight: 500;
  background: #ffffff;
  color: #898781;
}
```

```html
<span class="badge">New</span>
<span class="badge">Beta</span>
```

### Modal / Dialog

```css
.modal-backdrop { background: rgba(0, 0, 0, 0.6); }
.modal {
  background: #ffffff;
  border: 1px solid #52514e;
  border-radius: 32px;
  padding: 24px;
  max-width: 480px;
  width: 90vw;
  box-shadow: rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.04) 0px 4px 20px 0px;
}
```

```html
<div class="modal-backdrop">
  <div class="modal">
    <h2>Dialog Title</h2>
    <p>Dialog content.</p>
    <button class="btn-primary">Confirm</button>
    <button class="btn-ghost">Cancel</button>
  </div>
</div>
```

### Table

```css
.table { width: 100%; border-collapse: collapse; }
.table th {
  text-align: left;
  padding: 8px 12px;
  font-weight: 500;
  font-size: 12px;
  color: #898781;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  border-bottom: 1px solid #52514e;
}
.table td {
  padding: 12px;
  border-bottom: 1px solid #52514e;
}
```

```html
<table class="table">
  <thead><tr><th>Name</th><th>Status</th><th>Date</th></tr></thead>
  <tbody>
    <tr><td>Item One</td><td>Active</td><td>Jan 1</td></tr>
    <tr><td>Item Two</td><td>Pending</td><td>Jan 2</td></tr>
  </tbody>
</table>
```

### Navigation

```css
.nav {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 16px;
  border-bottom: 1px solid #52514e;
}
.nav-link {
  color: #898781;
  padding: 8px 12px;
  border-radius: 6px;
  transition: color 150ms;
}
.nav-link:hover { color: #0b0b0b; }
.nav-link.active { color: #2c84db; }
```

```html
<nav class="nav">
  <a href="/" class="nav-link active">Home</a>
  <a href="/about" class="nav-link">About</a>
  <a href="/pricing" class="nav-link">Pricing</a>
  <button class="btn-primary" style="margin-left: auto">Get Started</button>
</nav>
```

### Extracted Components

These components were found in the codebase:

**Button** (`html`)

## Page Structure

The following page sections were detected:

- **Faq** — FAQ/accordion section

When building pages, follow this section order and structure.

## Animation & Motion

This project uses **expressive motion**. Animations are part of the design language.

### CSS Animations

- `cds-dot-pulse`
- `cds-shimmer`
- `cds-shimmer-text-shine`
- `cds-reveal-in`
- `cds-scroll-fade-top`

### Motion Tokens

- **Duration scale:** `0s`, `.01ms`, `.1s`, `.15s`, `.2s`, `.25s`, `.28s`, `.3s`, `.4s`, `.5s`, `.6s`, `.7s`, `50ms`, `60ms`, `75ms`, `100ms`, `150ms`, `200ms`, `300ms`, `450ms`, `600ms`
- **Easing functions:** `cubic-bezier(0,.7,.4,1)`, `linear`, `cubic-bezier(.22,1,.36,1)`, `cubic-bezier(.25,.9,.3,1)`, `cubic-bezier(.32,.72,0,1)`, `cubic-bezier(.165,.85,.45,1)`, `cubic-bezier(.19,1,.22,1)`, `cubic-bezier(0,.9,.5,1.35)`, `ease-out`, `cubic-bezier(.165,.84,.44,1)`, `cubic-bezier(.8,0,1,1)`, `cubic-bezier(0,0,.2,1)`
- **Animated properties:** `outline`

### Motion Guidelines

- **Duration:** Use values from the duration scale above. Short (0s) for micro-interactions, long (600ms) for page transitions
- **Easing:** Use `cubic-bezier(0,.7,.4,1)` as the default easing curve
- **Direction:** Elements enter from bottom/right, exit to top/left
- **Reduced motion:** Always respect `prefers-reduced-motion` — disable animations when set

## Dark Mode

This project supports **light and dark mode** via CSS variables.

### Token Mapping

| Variable | Light | Dark |
|----------|-------|------|
| `--cds-pictogram-highlight-default` | `var(--cds-gray-80)` | `var(--cds-gray-650)` |
| `--cds-pictogram-highlight-heather` | `var(--cds-heather)` | `var(--cds-plum)` |
| `--cds-pictogram-highlight-cactus` | `var(--cds-cactus)` | `var(--cds-mineral)` |

### Implementation

- Toggle via `.dark` class on `<html>` or `[data-theme="dark"]`
- Always use CSS variables for colors — never hardcode hex values
- Test both modes for contrast and readability

## Depth & Elevation

### Shadow Tokens

- Subtle: `0 0 0 2px var(--cds-page-bg)`
- Subtle: `inset 0 0 0 1px var(--cds-border),0 1px 2px 0#0000000d`
- Subtle: `inset 0 0 0 1px var(--cds-border)`
- Subtle: `inset 0 0 0 1px var(--cds-fill-secondary-ring)`
- Subtle: `inset 0 0 0 1px var(--cds-fill-accent)`
- Subtle: `0 0 0 1px rgb(from var(--tw-ring-color) r g b/.5)`

### Z-Index Scale

`0, 1, 2, 3, 5, 9, 10, 20, 30, 40, 42, 45, 50, 55, 59, 60, 70, 100`

Use these exact values — never invent z-index values.

## Anti-Patterns (Never Do)

- **No blur effects** — no backdrop-blur, no filter: blur()
- **No zebra striping** — tables and lists use borders for separation
- **No invented colors** — every hex value must come from the palette above
- **No arbitrary spacing** — every dimension is a multiple of 4px
- **No extra fonts** — only anthropicSans and Anthropicons-Variable and SFMono-Regular are allowed
- **No arbitrary border-radius** — use the scale: .3rem, .4rem, .6rem, .625rem, 1px, 1em, 2px, 2rem, 2.4px, 3px
- **No opacity for disabled states** — use muted colors instead

## Workflow

1. **Read** `references/DESIGN.md` before writing any UI code
2. **Pick colors** from the Color System section — never invent new ones
3. **Set typography** — anthropicSans, Anthropicons-Variable, SFMono-Regular only, using the type scale
4. **Build layout** on the 4px grid — check every margin, padding, gap
5. **Match components** to patterns above before creating new ones
6. **Apply elevation** — use shadow tokens
7. **Validate** — every value traces back to a design token. No magic numbers.

## Brand Spec

- **Favicon:** `/favicon.ico`
- **Site URL:** `https://platform.claude.com/settings/billing`
- **Brand color:** `#2c84db`
- **Brand typeface:** anthropicSans

## Quick Reference

```
Background:     #ffffff
Surface:        (not extracted)
Text:           #0b0b0b / #898781
Accent:         #2c84db
Border:         #52514e
Font:           anthropicSans
Spacing:        4px grid
Radius:         6px
Components:     2 detected
```

## When to Trigger

Activate this skill when:
- Creating new components, pages, or visual elements for claude-billing
- Writing CSS, Tailwind classes, styled-components, or inline styles
- Building page layouts, templates, or responsive designs
- Reviewing UI code for design consistency
- The user mentions "claude-billing" design, style, UI, or theme
- Generating mockups, wireframes, or visual prototypes

---

# Full Reference Files

> Every output file is embedded below. Claude has full design system context from /skills alone.

## Design System Tokens (DESIGN.md)

# claude-billing DESIGN.md

> Auto-generated design system — reverse-engineered via static analysis by skillui.
> Frameworks: None detected
> Colors: 20 · Fonts: 3 · Components: 2
> Icon library: not detected · State: not detected
> Primary theme: light · Dark mode toggle: yes · Motion: expressive

## Visual Reference

**Match this design exactly** — study colors, fonts, spacing, and component shapes before writing any UI code.

![claude-billing Homepage](../screenshots/homepage.png)

---

## 1. Visual Theme & Atmosphere

This is a **light-themed** interface with a cool, approachable feel. The light background emphasizes content clarity. Typography pairs **Anthropicons-Variable** for display/headings with **anthropicSans** for body text, creating clear visual hierarchy through type contrast. Spacing follows a **4px base grid** (compact density), with scale: 2, 4, 6, 8, 10, 12, 14, 16px. The accent color **#2c84db** anchors interactive elements (buttons, links, focus rings). Motion is expressive — spring physics, layout animations, and staggered reveals are part of the visual language.

---

## 2. Color Palette & Roles

| Token | Hex | Role | Use |
|---|---|---|---|
| tw-ring-offset-color | `#ffffff` | background | Page background, darkest surface |
| text-primary | `#0b0b0b` | text-primary | Headings and body text |
| text-muted | `#898781` | text-muted | Captions, placeholders, secondary info |
| border | `#52514e` | border | Dividers, card borders, outlines |
| accent-100 | `#2c84db` | accent | CTAs, links, focus rings, active states |
| accent-pro-900 | `#282c34` | accent | CTAs, links, focus rings, active states |
| accent-brand | `#d97757` | accent | CTAs, links, focus rings, active states |
| accent-pro-100 | `#5645a1` | accent | CTAs, links, focus rings, active states |
| danger | `#cf222e` | danger | Error states, destructive actions |
| warning-100 | `#b17506` | warning | Warning states, caution indicators |
| info | `#256bc1` | info | Informational highlights |
| border-100 | `#1f1e1d` | unknown | Palette color |
| border-100 | `#dedcd1` | unknown | Palette color |
| text-200 | `#3d3d3a` | unknown | Palette color |
| brand-000 | `#c6613f` | unknown | Palette color |
| text-000 | `#141413` | unknown | Palette color |
| brand-900 | `#000000` | unknown | Palette color |
| text-200 | `#c2c0b6` | unknown | Palette color |
| unknown | `#0a3069` | unknown | Palette color |
| text-400 | `#73726c` | unknown | Palette color |

### Dark Mode Token Mapping

| Variable | Light | Dark |
|---|---|---|
| `--cds-pictogram-highlight-default` | `var(--cds-gray-80)` | `var(--cds-gray-650)` |
| `--cds-pictogram-highlight-heather` | `var(--cds-heather)` | `var(--cds-plum)` |
| `--cds-pictogram-highlight-cactus` | `var(--cds-cactus)` | `var(--cds-mineral)` |

### CSS Variable Tokens

```css
--tw-border-spacing-x: 0;
--tw-border-spacing-y: 0;
--tw-border-style: solid;
--outline-color-accent: var(--cds-border-accent);
--accent-brand: 15 63.1% 59.6%;
--accent-000: 210 73.7% 40.2%;
--accent-100: 210 70.9% 51.6%;
--accent-200: 210 70.9% 51.6%;
--accent-900: 211 72% 90%;
--accent-pro-000: 251 34.2% 33.3%;
--accent-pro-100: 251 40% 45.1%;
--accent-pro-200: 251 61% 72.2%;
--accent-pro-900: 253 33.3% 91.8%;
--border-100: 30 3.3% 11.8%;
--border-200: 30 3.3% 11.8%;
--border-300: 30 3.3% 11.8%;
--border-400: 30 3.3% 11.8%;
--accent-brand: 15 63.1% 59.6%;
--accent-000: 210 65.5% 67.1%;
--accent-100: 210 70.9% 51.6%;
```


---

## 3. Typography Rules

**Font Stack:**
- **anthropicSans** — Heading 1, Heading 2, Heading 3
- **Anthropicons-Variable** — Body, Caption
- **SFMono-Regular** — Code

**Font Sources:**

```css
@font-face {
  font-family: "Anthropicons-Variable";
  src: url("fonts/Anthropicons-Variable-Regular.woff2") format("woff2");
  font-weight: 400;
}
@font-face {
  font-family: "anthropicMono";
  src: url("fonts/anthropicMono-300.woff2") format("woff2");
  font-weight: 300;
}
@font-face {
  font-family: "anthropicSans";
  src: url("fonts/anthropicSans-300.woff2") format("woff2");
  font-weight: 300;
}
@font-face {
  font-family: "anthropicSerif";
  src: url("fonts/anthropicSerif-300.woff2") format("woff2");
  font-weight: 300;
}
```

| Role | Font | Size | Weight |
|---|---|---|---|
| Heading 1 | anthropicSans | 52px | 700 |
| Heading 2 | anthropicSans | 48px | 700 |
| Heading 3 | anthropicSans | 40px | 700 |
| Body | Anthropicons-Variable | 1rem | 400 |
| Caption | Anthropicons-Variable | .9rem | 400 |
| Code | SFMono-Regular | 14px | 400 |

**Typographic Rules:**
- Limit to 3 font families max per screen
- Use **anthropicSans** for body/UI text, **Anthropicons-Variable** for display/headings
- Maintain consistent hierarchy: no more than 3-4 font sizes per screen
- Headings use bold (600-700), body uses regular (400)
- Line height: 1.5 for body text, 1.2 for headings
- Use color and opacity for secondary hierarchy, not additional font sizes


---

## 4. Component Stylings

### Data Input (1)

**Button** — `html`
- Animation: 

### Media (1)

**Map/Canvas** — `html`



---

## 5. Layout Principles

- **Base spacing unit:** 4px
- **Spacing scale:** 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 24, 26
- **Border radius:** .3rem, .4rem, .6rem, .625rem, 1px, 1em, 2px, 2rem, 2.4px, 3px, 4px, 5px, 6px, 8px, 8px 8px 0px 0px, 9.6px, 10px, 12px, 14px, 16px, inherit, …, 24px, 32px
- **Max content width:** 90rem

**Spacing as Meaning:**
| Spacing | Use |
|---|---|
| 4-8px | Tight: related items within a group |
| 12-16px | Medium: between groups |
| 24-32px | Wide: between sections |
| 48px+ | Vast: major section breaks |


---

## 6. Depth & Elevation

### Flat — subtle depth hints

- `0 0 0 2px var(--cds-page-bg)`
- `inset 0 0 0 1px var(--cds-border),0 1px 2px 0#0000000d`
- `inset 0 0 0 1px var(--cds-border)`

### Raised — cards, buttons, interactive elements

- `var(--cds-focus-shadow)`
- `var(--view-tab-selected-ring)`
- `0 0 0 3px rgb(from var(--tw-ring-color) r g b/.5)`

### Floating — dropdowns, popovers, modals

- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.04) 0px 4px 20px 0px`

### Overlay — full-screen overlays, top-level dialogs

- `-80px 200px 120px #0000001a,-8px 20px 48px #00000026`
- `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.016) 0px 4px 24px 0px, rgba(0, 0, 0, 0.016) 0px 4px 32px 0px, rgba(0, 0, 0, 0.01) 0px 2px 64px 0px, rgba(0, 0, 0, 0.01) 0px 16px 32px 0px`

### Z-Index Scale

`0, 1, 2, 3, 5, 9, 10, 20, 30, 40, 42, 45, 50, 55, 59, 60, 70, 100`



---

## 7. Animation & Motion

This project uses **expressive motion**. Animations are an integral part of the experience.

### CSS Animations

- `@keyframes cds-dot-pulse`
- `@keyframes cds-shimmer`
- `@keyframes cds-shimmer-text-shine`
- `@keyframes cds-reveal-in`
- `@keyframes cds-scroll-fade-top`
- `@keyframes cds-scroll-fade-bottom`
- `@keyframes cds-scroll-fade-left`
- `@keyframes cds-scroll-fade-right`

### Animated Components

- **Button**: 

### Motion Guidelines

- Duration: 150-300ms for micro-interactions, 300-500ms for page transitions
- Easing: `ease-out` for enters, `ease-in` for exits
- Always respect `prefers-reduced-motion`


---

## 8. Do's and Don'ts

### Do's

- Use `#2c84db` for interactive elements (buttons, links, focus rings)
- Use `#ffffff` as the primary page background
- Pair **anthropicSans** (body) with **Anthropicons-Variable** (display) — these are the only allowed fonts
- Follow the **4px** spacing grid for all margins, padding, and gaps
- Use the defined shadow tokens for elevation — see Section 6
- Use border-radius from the scale: .3rem, .4rem, .6rem, .625rem, 1px
- Reuse existing components from Section 4 before creating new ones
- Always use CSS variables for colors — never hardcode hex
- Test both light and dark modes for contrast

### Don'ts

- Don't introduce colors outside this palette — extend the design tokens first
- Don't introduce additional font families beyond anthropicSans and Anthropicons-Variable and SFMono-Regular
- Don't use arbitrary spacing values — stick to multiples of 4px
- Don't create custom box-shadow values outside the system tokens
- Don't use arbitrary border-radius values — pick from the defined scale
- Don't duplicate component patterns — check Section 4 first
- Don't use backdrop-blur or blur effects

### Anti-Patterns (detected from codebase)

- No blur or backdrop-blur effects
- No zebra striping on tables/lists


---

## 9. Responsive Behavior

| Name | Value | Source |
|---|---|---|
| sm | 40rem | css |
| md | 48rem | css |
| lg | 62.5rem | css |
| lg | 64rem | css |
| xl | 69rem | css |
| xl | 80rem | css |
| 2xl | 82.5rem | css |
| 2xl | 96rem | css |
| sm | 500px | css |
| lg | 1000px | css |
| 2xl | 1400px | css |
| 2xl | 1470px | css |

**Approach:** Use `@media (min-width: ...)` queries matching the breakpoints above.


---

## 10. Agent Prompt Guide

Use these as starting points when building new UI:

### Build a Card

```
Background: #ffffff
Border: 1px solid #52514e
Radius: 6px
Padding: 16px
Font: anthropicSans
Use shadow tokens from Section 6.
```

### Build a Button

```
Primary: bg #2c84db, text white
Ghost: bg transparent, border #52514e
Padding: 8px 16px
Radius: 6px
Hover: opacity 0.9 or lighter shade
Focus: ring with #2c84db
```

### Build a Page Layout

```
Background: #ffffff
Max-width: 90rem, centered
Grid: 4px base
Responsive: mobile-first, breakpoints from Section 9
```

### Build a Stats Card

```
Surface: #ffffff
Label: #898781 (muted, 12px, uppercase)
Value: #0b0b0b (primary, 24-32px, bold)
Status: use success/warning/danger from Section 2
```

### Build a Form

```
Input bg: #ffffff
Input border: 1px solid #52514e
Focus: border-color #2c84db
Label: #898781 12px
Spacing: 16px between fields
Radius: 6px
```

### General Component

```
1. Read DESIGN.md Sections 2-6 for tokens
2. Colors: only from palette
3. Font: anthropicSans, type scale from Section 3
4. Spacing: 4px grid
5. Components: match patterns from Section 4
6. Elevation: shadow tokens
```

## Visual Guide — Screenshots (VISUAL_GUIDE.md)

# claude-billing — Visual Guide

> Master visual reference. Study every screenshot carefully before implementing any UI.
> Match colors, layout, typography, spacing, and motion states exactly.

**Motion Stack:** **Web Animations API (6 active)**

## Scroll Journey

The page has cinematic scroll animations. Each screenshot below shows the exact visual state at that scroll depth.
**Replicate these transitions precisely** — the design changes dramatically as you scroll.

### Hero — Above the fold

*Scroll position: 0px of 1710px total*

![Hero — Above the fold](../screens/scroll/scroll-000.png)

### 17% scroll depth

*Scroll position: 138px of 1710px total*

![17% scroll depth](../screens/scroll/scroll-017.png)

### 33% scroll depth

*Scroll position: 267px of 1710px total*

![33% scroll depth](../screens/scroll/scroll-033.png)

### 50% scroll depth

*Scroll position: 405px of 1710px total*

![50% scroll depth](../screens/scroll/scroll-050.png)

### 67% scroll depth

*Scroll position: 543px of 1710px total*

![67% scroll depth](../screens/scroll/scroll-067.png)

### 83% scroll depth

*Scroll position: 672px of 1710px total*

![83% scroll depth](../screens/scroll/scroll-083.png)

### Footer — End of page

*Scroll position: 810px of 1710px total*

![Footer — End of page](../screens/scroll/scroll-100.png)

## Full Page Screenshots

### Sign In | Claude Platform

*URL: `https://platform.claude.com/settings/billing`*

![Sign In | Claude Platform](../screens/pages/settings-billing.png)

## Section Screenshots

Clipped sections showing individual components in context.

### Section 1 — `section`

*1440×616px*

![Section 1](../screens/sections/settings-billing-section-1.png)

### Section 3 — `main > div`

*1312×204px*

![Section 3](../screens/sections/settings-billing-section-3.png)

## Animations & Motion (ANIMATIONS.md)

# Animation Reference

> Cinematic motion design extracted from live DOM. Follow these specs exactly to recreate the experience.

## Motion Technology Stack

| Library | Type | Notes |
|---------|------|-------|
| **Web Animations API (6 active)** | animation |  |

## Scroll Journey

The page is **1,710px** tall. Each frame below shows what the user sees at that scroll depth.

> **Use these screenshots to understand WHAT animates, WHEN it animates, and HOW it moves.**

### 0% — Top / Hero
Scroll position: 0px

![Scroll 0%](../screens/scroll/scroll-000.png)

### 17% — Opening Section
Scroll position: 138px

![Scroll 17%](../screens/scroll/scroll-017.png)

### 33% — First Feature Section
Scroll position: 267px

![Scroll 33%](../screens/scroll/scroll-033.png)

### 50% — Mid-Page
Scroll position: 405px

![Scroll 50%](../screens/scroll/scroll-050.png)

### 67% — Lower Content
Scroll position: 543px

![Scroll 67%](../screens/scroll/scroll-067.png)

### 83% — Near Footer
Scroll position: 672px

![Scroll 83%](../screens/scroll/scroll-083.png)

### 100% — Bottom / Footer
Scroll position: 810px

![Scroll 100%](../screens/scroll/scroll-100.png)

## CSS Keyframes (33 extracted)

### `@keyframes NavbarMobile_navItemEnter__lsxFX`

Duration: `0.3s` · Easing: `cubic-bezier(0.22, 1, 0.36, 1)` · Delay: `calc(.2s + var(--i, 0) * 40ms)` · Iteration: `1` · Fill: `backwards`

Used by: `.NavbarMobile_section__vN1Zs`, `.NavbarMobile_footer__EbdvH`

```css
@keyframes NavbarMobile_navItemEnter__lsxFX {
  0% {
    opacity: 0;
    transform: translateY(20px);
  }
  100% {
    opacity: 1;
    transform: translateY(0px);
  }
}
```

> Fade + motion enter animation

### `@keyframes cds-dot-pulse`

Duration: `1.8s` · Easing: `linear` · Delay: `0s` · Iteration: `infinite` · Fill: `none`

Used by: `.cds-root .cds-dot`

```css
@keyframes cds-dot-pulse {
  0%, 5% {
    animation-timing-function: cubic-bezier(0.165, 0.84, 0.44, 1);
  }
  15%, 25% {
    animation-timing-function: cubic-bezier(0.165, 0.84, 0.44, 1);
  }
  65%, 100% {
  }
}
```

> Background color/gradient shift · Background position (shimmer/scroll)

### `@keyframes curtainDown`

Duration: `0.6s` · Easing: `cubic-bezier(0.22, 1, 0.36, 1)` · Delay: `0s` · Iteration: `1` · Fill: `none`

Used by: `.navbar-dropdown-content`

```css
@keyframes curtainDown {
  0% {
    clip-path: inset(0px 0px 100%);
    opacity: 0;
  }
  100% {
    clip-path: inset(0px);
    opacity: 1;
  }
}
```

> Opacity fade · Clip-path reveal

### `@keyframes curtainUp`

Duration: `0.6s` · Easing: `cubic-bezier(0.22, 1, 0.36, 1)` · Delay: `0s` · Iteration: `1` · Fill: `none`

Used by: `.navbar-dropdown-content[data-state="closed"]`

```css
@keyframes curtainUp {
  0% {
    clip-path: inset(0px);
    opacity: 1;
  }
  100% {
    clip-path: inset(0px 0px 100%);
    opacity: 0;
  }
}
```

> Opacity fade · Clip-path reveal

### `@keyframes CompanyLogos_logoEnter__vCY_j`

Duration: `0.75s` · Easing: `cubic-bezier(0.33, 1, 0.68, 1)` · Delay: `calc(var(--slot) * .1s)` · Iteration: `1` · Fill: `forwards`

Used by: `.CompanyLogos_slot__kJgn5`

```css
@keyframes CompanyLogos_logoEnter__vCY_j {
  0% {
    opacity: 0;
    transform: translateY(20px);
  }
  100% {
    opacity: 1;
    transform: translateY(0px);
  }
}
```

> Fade + motion enter animation

### `@keyframes CompanyLogos_logoFadeOut__PRnOe`

Duration: `0.9s` · Easing: `cubic-bezier(0.87, 0, 0.13, 1)` · Delay: `0s` · Iteration: `1` · Fill: `forwards`

Used by: `.CompanyLogos_fadeOut__AIdQq`

```css
@keyframes CompanyLogos_logoFadeOut__PRnOe {
  0% {
    opacity: 1;
    transform: translateY(0px);
  }
  100% {
    opacity: 0;
    transform: translateY(-50%);
  }
}
```

> Fade + motion enter animation

### `@keyframes CompanyLogos_logoFadeIn__BcdpP`

Duration: `0.9s` · Easing: `cubic-bezier(0.87, 0, 0.13, 1)` · Delay: `0.1s` · Iteration: `1` · Fill: `backwards`

Used by: `.CompanyLogos_fadeIn__b7JeP`

```css
@keyframes CompanyLogos_logoFadeIn__BcdpP {
  0% {
    opacity: 0;
    transform: translateY(50%);
  }
  100% {
    opacity: 1;
    transform: translateY(0px);
  }
}
```

> Fade + motion enter animation

### `@keyframes cds-shimmer`

```css
@keyframes cds-shimmer {
  0% {
    transform: translate(-100%);
  }
  100% {
    transform: translate(100%);
  }
}
```

> Transform/motion animation

### `@keyframes cds-shimmer-text-shine`

```css
@keyframes cds-shimmer-text-shine {
  0% {
    background-position-x: 150%;
    background-position-y: 0px;
  }
  100% {
    background-position-x: -50%;
    background-position-y: 0px;
  }
}
```

> Background color/gradient shift · Background position (shimmer/scroll)

### `@keyframes cds-reveal-in`

```css
@keyframes cds-reveal-in {
  0% {
    opacity: 0;
    transform: translateY(4px);
  }
  100% {
    opacity: 1;
    transform: none;
  }
}
```

> Fade + motion enter animation

### `@keyframes cds-scroll-fade-top`

```css
@keyframes cds-scroll-fade-top {
  0% {
    --cds-scroll-fade-top-raw: 0px;
  }
  100% {
    --cds-scroll-fade-top-raw: var(--cds-scroll-fade-size);
  }
}
```

### `@keyframes cds-scroll-fade-bottom`

```css
@keyframes cds-scroll-fade-bottom {
  0% {
    --cds-scroll-fade-bottom-raw: var(--cds-scroll-fade-size);
  }
  100% {
    --cds-scroll-fade-bottom-raw: 0px;
  }
}
```

### `@keyframes cds-scroll-fade-left`

```css
@keyframes cds-scroll-fade-left {
  0% {
    --cds-scroll-fade-left-raw: 0px;
  }
  100% {
    --cds-scroll-fade-left-raw: var(--cds-scroll-fade-size);
  }
}
```

### `@keyframes cds-scroll-fade-right`

```css
@keyframes cds-scroll-fade-right {
  0% {
    --cds-scroll-fade-right-raw: var(--cds-scroll-fade-size);
  }
  100% {
    --cds-scroll-fade-right-raw: 0px;
  }
}
```

### `@keyframes cds-scroll-fade-y-active`

```css
@keyframes cds-scroll-fade-y-active {
  0%, 100% {
    --cds-scroll-fade-y-active: 1;
  }
}
```

### `@keyframes cds-scroll-fade-x-active`

```css
@keyframes cds-scroll-fade-x-active {
  0%, 100% {
    --cds-scroll-fade-x-active: 1;
  }
}
```

### `@keyframes cds-scroll-fade-strip-in`

```css
@keyframes cds-scroll-fade-strip-in {
  0% {
    --cds-scroll-fade-strip-raw: 0;
  }
  100% {
    --cds-scroll-fade-strip-raw: 1;
  }
}
```

### `@keyframes cds-scroll-fade-strip-out`

```css
@keyframes cds-scroll-fade-strip-out {
  0% {
    --cds-scroll-fade-strip-raw: 1;
  }
  100% {
    --cds-scroll-fade-strip-raw: 0;
  }
}
```

### `@keyframes cds-scroll-fade-strip-active`

```css
@keyframes cds-scroll-fade-strip-active {
  0%, 100% {
    --cds-scroll-fade-strip-active: 1;
  }
}
```

### `@keyframes loading-background`

```css
@keyframes loading-background {
  0%, 100% {
    background-position-x: 0px;
    background-position-y: 0px;
  }
  25% {
    background-position-x: 100%;
    background-position-y: 0px;
  }
  50% {
    background-position-x: 100%;
    background-position-y: 100%;
  }
  75% {
    background-position-x: 0px;
    background-position-y: 100%;
  }
}
```

> Background color/gradient shift · Background position (shimmer/scroll)

### `@keyframes spin`

```css
@keyframes spin {
  100% {
    transform: rotate(1turn);
  }
}
```

> Transform/motion animation

### `@keyframes ping`

```css
@keyframes ping {
  75%, 100% {
    opacity: 0;
    transform: scale(2);
  }
}
```

> Fade + motion enter animation

### `@keyframes pulse`

```css
@keyframes pulse {
  50% {
    opacity: 0.5;
  }
}
```

> Opacity fade

### `@keyframes bounce`

```css
@keyframes bounce {
  0%, 100% {
    animation-timing-function: cubic-bezier(0.8, 0, 1, 1);
    transform: translateY(-25%);
  }
  50% {
    animation-timing-function: cubic-bezier(0, 0, 0.2, 1);
    transform: none;
  }
}
```

> Transform/motion animation

### `@keyframes fade`

```css
@keyframes fade {
  0% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
}
```

> Opacity fade

### `@keyframes zoom`

```css
@keyframes zoom {
  0% {
    transform: scale(0.95);
  }
  100% {
    transform: scale(1);
  }
}
```

> Transform/motion animation

### `@keyframes shimmer`

```css
@keyframes shimmer {
  0% {
    transform: translate(-100%);
  }
  60%, 100% {
    transform: translate(100%);
  }
  60% {
    transform: translate(100%);
  }
  100% {
    transform: translate(100%);
  }
}
```

> Transform/motion animation

### `@keyframes shimmertext`

```css
@keyframes shimmertext {
  0% {
    background-position-x: 100%;
    background-position-y: 0px;
  }
  65%, 100% {
    background-position-x: 0px;
    background-position-y: 0px;
  }
  65% {
    background-position-x: 0px;
    background-position-y: 0px;
  }
  100% {
    background-position-x: 0px;
    background-position-y: 0px;
  }
}
```

> Background color/gradient shift · Background position (shimmer/scroll)

### `@keyframes blink`

```css
@keyframes blink {
  50% {
    opacity: 0;
  }
  0%, 100% {
    opacity: 1;
  }
}
```

> Opacity fade

### `@keyframes accordion-open`

```css
@keyframes accordion-open {
  0% {
    opacity: 0;
    height: 0px;
  }
  100% {
    height: var(--radix-accordion-content-height);
    opacity: 1;
  }
}
```

> Opacity fade · Dimension expand/collapse

### `@keyframes accordion-close`

```css
@keyframes accordion-close {
  0% {
    height: var(--radix-accordion-content-height);
    opacity: 1;
  }
  100% {
    opacity: 0;
    height: 0px;
  }
}
```

> Opacity fade · Dimension expand/collapse

### `@keyframes outline-pulse`

```css
@keyframes outline-pulse {
  0%, 100% {
    box-shadow: 0 0 0 1px rgb(from var(--tw-ring-color) r g b/.5);
  }
  50% {
    box-shadow: 0 0 0 3px rgb(from var(--tw-ring-color) r g b/.5);
  }
}
```

> Shadow pulse/glow effect

### `@keyframes fade_fadeInText__6OvJ0`

```css
@keyframes fade_fadeInText__6OvJ0 {
  0% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
}
```

> Opacity fade

## Motion Tokens (CSS Variables)

### Duration Tokens

```css
--default-transition-duration: .15s;
```

### Easing Tokens

```css
--cds-ease-out: cubic-bezier(0,0,.2,1);
--ease-in: cubic-bezier(.4,0,1,1);
--default-transition-timing-function: cubic-bezier(.4,0,.2,1);
--cds-ease-snap: cubic-bezier(.32,.72,0,1);
--cds-ease-overshoot: cubic-bezier(.34,1.3,.64,1);
--ease-in-out: cubic-bezier(.4,0,.2,1);
```

### Other Tokens

```css
--cds-btn-spring: linear(0,.2459,.6526,.9468,1.0764,1.0915,1.0585,1.0219,.9993,.9914,.9921,.9957,.9988,1.0004,1);
--animate-bounce: bounce 1s infinite;
```

## Global Transition Declarations

These `transition` values were extracted from CSS rules across the site:

```css
transition: transform .45s var(--cds-btn-spring);
transition: transform 60ms ease-out;
transition: clip-path .45s var(--cds-btn-spring);
transition: clip-path 60ms ease-out;
transition: transform 0.3s linear(0 0%, 0.3505 11.1111%, 0.7432 22.2222%, 0.9336 33.3333%, 0.9951 44.4444%, 1.0062 55.5556%, 1.0045 66.6667%, 1.0019 77.7778%, 1.0005 88.8889%, 1 100%), background-color 0.15s ease-out;
transition: height 0.2s linear;
transition: width 0.3s linear;
transition: background-color 0.218s, border-color 0.218s;
transition: background-color 0.218s;
```

## How to Recreate This Motion Design

### Step 1 — Install Dependencies

```bash
```

### Step 2 — Scroll-Reveal Pattern

Elements that animate into view follow this pattern:

```css
/* Initial hidden state */
.reveal {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity .15s cubic-bezier(0,0,.2,1),
              transform .15s cubic-bezier(0,0,.2,1);
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}
```

### Step 3 — Key Motion Principles

- **Duration scale:** `.15s` · `45s` · `60ms` · `0.3s` — use these values, never invent new durations
- **Always add** `@media (prefers-reduced-motion: reduce) { * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; } }`

### Step 4 — Scroll Journey Reference

Match what happens at each scroll position:

- **0%** (`0px`) → `screens/scroll/scroll-000.png`
- **17%** (`138px`) → `screens/scroll/scroll-017.png`
- **33%** (`267px`) → `screens/scroll/scroll-033.png`
- **50%** (`405px`) → `screens/scroll/scroll-050.png`
- **67%** (`543px`) → `screens/scroll/scroll-067.png`
- **83%** (`672px`) → `screens/scroll/scroll-083.png`
- **100%** (`810px`) → `screens/scroll/scroll-100.png`

## Layout & Grid (LAYOUT.md)

# Layout Reference

> Auto-extracted from live DOM. Use this to understand how the site is structured spatially.

## Spacing System

**Base grid:** 4px

**Scale:** `2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 24, 26, 28, 32, 34` px

| Spacing | Semantic Use |
|---------|-------------|
| 4px | Tight — within a component |
| 8px | Medium — between sibling items |
| 16px | Wide — between sections |
| 32px | Vast — major section breaks |

## Flex Layouts

| Element | Direction | Justify | Align | Gap | Children |
|---------|-----------|---------|-------|-----|----------|
| `div.bg-bg-100.dark:bg-bg-300` | column | — | — | — | 6 |
| `main.flex.flex-col` | column | — | — | — | 2 |
| `section.relative.isolate` | column | center | center | — | 3 |
| `div.flex.items-center` | row | space-between | center | normal 12px | 2 |
| `div.flex.w-full` | column | — | center | 24px | 2 |
| `section.mt-8.mx-4` | column | — | — | 12px | 5 |
| `button.inline-flex.items-center` | row | center | center | — | 1 |
| `button.inline-flex.items-center` | row | center | center | — | 2 |
| `button.inline-flex.items-center` | row | center | center | — | 2 |
| `a.flex.items-center` | row | — | center | — | 1 |
| `div.flex.items-center` | row | — | center | 24px | 2 |
| `div.flex.flex-col` | column | — | — | 12px | 2 |
| `div.flex.w-full` | row | space-between | center | 16px 8px | 6 |
| `div.hidden.sm:flex` | row | — | center | 24px | 5 |
| `button.inline-flex.items-center` | row | center | center | 8px | 1 |

## Grid Layouts

| Element | Template Columns | Gap | Children |
|---------|-----------------|-----|----------|
| `div.flex.grid-cols-3` | `188px 188px` | 8px | 3 |
| `div.grid.grid-cols-1` | `80px 80px 80px 80px 80px 80px 80px 80px 80px 80px ` | 32px | 2 |
| `span.grid.overflow-hidden` | `194.25px` | — | 1 |
| `span.grid.overflow-hidden` | `194.25px` | — | 1 |
| `span.grid.overflow-hidden` | `194.25px` | — | 1 |
| `span.grid.overflow-hidden` | `194.25px` | — | 1 |
| `span.grid.overflow-hidden` | `194.25px` | — | 1 |
| `span.grid.overflow-hidden` | `194.25px` | — | 1 |
| `div.hidden.grid-cols-4` | `192px 192px 192px 192px` | normal 32px | 4 |

## Structural Containers

### `<nav>` (`nav.fixed.left-0`)

```
display:          block
children:         1
```

### `<main>` (`main.flex.flex-col`)

```
display:          flex
flex-direction:   column
justify-content:  —
align-items:      —
children:         2
```

### `<footer>` (`footer.bg-surface-2.py-16`)

```
display:          block
padding:          64px 0px
children:         2
```

### `<section>` (`section.relative.isolate`)

```
display:          flex
flex-direction:   column
justify-content:  center
align-items:      center
padding:          32px 24px
children:         3
```

### `<section>` (`section.mt-8.mx-4`)

```
display:          flex
flex-direction:   column
justify-content:  —
align-items:      —
gap:              12px
padding:          28px
max-width:        448px
children:         5
```

## Layout Rules

- **Container max-width:** `1440px` — always center with `margin: auto`
- Primary layout system: **Flexbox**
- Secondary layout system: **CSS Grid** (used for card grids and multi-column layouts)
- Every spacing value must be a multiple of **4px**
- Never use arbitrary margin/padding values outside the spacing scale

## Component Patterns (COMPONENTS.md)

# Component Reference

> Repeated DOM patterns detected by structural analysis. Each component appeared 3+ times.

## Detected Components

| Component | Category | Instances | Key Classes |
|-----------|----------|-----------|-------------|
| **Focus Visible:Outline Hidden** | unknown | 62× | `.focus-visible:outline-hidden`, `.focus-visible:shadow-focus`, `.inline-block` |
| **Flex** | unknown | 9× | `.flex`, `.flex-col`, `.gap-xs` |
| **Footer Column** | unknown | 8× | `.footer-column`, `.text-footnote` |
| **CompanyLogos Slot  KJgn5** | unknown | 6× | `.CompanyLogos_slot__kJgn5`, `.grid`, `.overflow-hidden` |
| **Col Start 1** | unknown | 6× | `.col-start-1`, `.row-start-1` |
| **Dark:Hidden** | unknown | 5× | `.dark:hidden` |
| **Hidden** | unknown | 4× | `.hidden`, `.min-[62.5rem]:inline`, `.text-body` |
| **Hidden** | unknown | 3× | `.hidden` |
| **Gap 1** | card | 3× | `.gap-1`, `.inline-flex`, `.items-center` |
| **Flex** | unknown | 3× | `.flex`, `.flex-col`, `.gap-xl` |

## Cards

### Gap 1

**Instances found:** 3

**CSS classes:** `.gap-1` `.inline-flex` `.items-center` `.min-w-0`

**HTML structure:**

```html
<span class="inline-flex min-w-0 items-center gap-1 ">Contact sales</span>
```

**Base styles (from design tokens):**

```css
.gap-1 {
  border: 1px solid #52514e;
  border-radius: 6px;
  padding: 8px;
}```

## Other Components

### Focus Visible:Outline Hidden

**Instances found:** 62

**CSS classes:** `.focus-visible:outline-hidden` `.focus-visible:shadow-focus` `.inline-block` `.min-h-control` `.outline-none` `.py-xs`

**HTML structure:**

```html
<a href="https://claude.com/product/overview" class="inline-block min-h-control rounded py-xs text-left text-primary outline-none focus-visible:outline-hidden focus-visible:shadow-focus">Claude</a>
```

**Base styles (from design tokens):**

```css
.focus-visible:outline-hidden {
  padding: 4px;
}```

### Flex

**Instances found:** 9

**CSS classes:** `.flex` `.flex-col` `.gap-xs`

**HTML structure:**

```html
<div class="flex flex-col gap-xs"><h3 class="text-caption-medium text-secondary">Products</h3><ul role="list" class="footer-column text-footnote"><li><a href="https://claude.com/product/overview" class="inline-block min-h-control rounded py-xs text-left text-primary outline-none focus-visible:outline-hidden focus-visible:shadow-focus">Claude</a></li><li><a href="https://claude.com/product/claude-code" class="inline-block min-h-control rounded py-xs text-left text-primary outline-none focus-visible:outline-hidden focus-visible:shadow-focus">Claude Code</a></li><li><a href="https://claude.com/pr
```

**Base styles (from design tokens):**

```css
.flex {
  padding: 4px;
}```

### Footer Column

**Instances found:** 8

**CSS classes:** `.footer-column` `.text-footnote`

**HTML structure:**

```html
<ul role="list" class="footer-column text-footnote"><li><a href="https://claude.com/product/overview" class="inline-block min-h-control rounded py-xs text-left text-primary outline-none focus-visible:outline-hidden focus-visible:shadow-focus">Claude</a></li><li><a href="https://claude.com/product/claude-code" class="inline-block min-h-control rounded py-xs text-left text-primary outline-none focus-visible:outline-hidden focus-visible:shadow-focus">Claude Code</a></li><li><a href="https://claude.com/product/claude-code/enterprise" class="inline-block min-h-control rounded py-xs text-left text-p
```

**Base styles (from design tokens):**

```css
.footer-column {
  padding: 4px;
}```

### CompanyLogos Slot  KJgn5

**Instances found:** 6

**CSS classes:** `.CompanyLogos_slot__kJgn5` `.grid` `.overflow-hidden`

**HTML structure:**

```html
<span class="grid overflow-hidden CompanyLogos_slot__kJgn5" style="--slot:0;width:194px;height:56px"><span class="col-start-1 row-start-1 "><svg viewBox="0 0 222 64" height="56" fill="none" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" class="dark:hidden" aria-hidden="true" style="height: 56px; width: auto;"><g clip-path="url(#clip0_10709_29261)"><path d="M143.331 42.5341H79.2009L84.3105 47.6583L143.331 42.5341ZM85.1427 21.7965V22.5529C84.0536 21.7761 82.7523 21.3552 81.4162 21.3477C76.9236 21.3477 73.5117 25.4619 73.5117 30.5113C73.5117 35.5606 76.9236 39.6749 
```

**Base styles (from design tokens):**

```css
.CompanyLogos_slot__kJgn5 {
  padding: 4px;
}```

### Col Start 1

**Instances found:** 6

**CSS classes:** `.col-start-1` `.row-start-1`

**HTML structure:**

```html
<span class="col-start-1 row-start-1 "><svg viewBox="0 0 222 64" height="56" fill="none" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" class="dark:hidden" aria-hidden="true" style="height: 56px; width: auto;"><g clip-path="url(#clip0_10709_29261)"><path d="M143.331 42.5341H79.2009L84.3105 47.6583L143.331 42.5341ZM85.1427 21.7965V22.5529C84.0536 21.7761 82.7523 21.3552 81.4162 21.3477C76.9236 21.3477 73.5117 25.4619 73.5117 30.5113C73.5117 35.5606 76.9236 39.6749 81.4162 39.6749C82.7523 39.6674 84.0536 39.2465 85.1427 38.4697V39.2427H89.0929V21.7882L85.1427 21.79
```

**Base styles (from design tokens):**

```css
.col-start-1 {
  padding: 4px;
}```

### Dark:Hidden

**Instances found:** 5

**CSS classes:** `.dark:hidden`

**HTML structure:**

```html
<svg viewBox="0 0 222 64" height="56" fill="none" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" class="dark:hidden" aria-hidden="true" style="height: 56px; width: auto;"><g clip-path="url(#clip0_10709_29261)"><path d="M143.331 42.5341H79.2009L84.3105 47.6583L143.331 42.5341ZM85.1427 21.7965V22.5529C84.0536 21.7761 82.7523 21.3552 81.4162 21.3477C76.9236 21.3477 73.5117 25.4619 73.5117 30.5113C73.5117 35.5606 76.9236 39.6749 81.4162 39.6749C82.7523 39.6674 84.0536 39.2465 85.1427 38.4697V39.2427H89.0929V21.7882L85.1427 21.7965ZM81.4162 35.4817C79.2009 35.4817 77.
```

**Base styles (from design tokens):**

```css
.dark:hidden {
  padding: 4px;
}```

### Hidden

**Instances found:** 4

**CSS classes:** `.hidden` `.min-[62.5rem]:inline` `.text-body` `.text-text-300` `.transition-colors`

**HTML structure:**

```html
<a href="/docs" class="hidden text-body text-text-300 transition-colors hover:text-text-100 min-[62.5rem]:inline">Developer Docs</a>
```

**Base styles (from design tokens):**

```css
.hidden {
  padding: 4px;
}```

### Hidden

**Instances found:** 3

**CSS classes:** `.hidden`

**HTML structure:**

```html
<span class="hidden sm:inline">Customize Cookie Settings</span>
```

**Base styles (from design tokens):**

```css
.hidden {
  padding: 4px;
}```

### Flex

**Instances found:** 3

**CSS classes:** `.flex` `.flex-col` `.gap-xl`

**HTML structure:**

```html
<div class="flex flex-col gap-xl"><div class="flex flex-col gap-xs"><h3 class="text-caption-medium text-secondary">Solutions</h3><ul role="list" class="footer-column text-footnote"><li><a href="https://claude.com/solutions/agents" class="inline-block min-h-control rounded py-xs text-left text-primary outline-none focus-visible:outline-hidden focus-visible:shadow-focus">AI agents</a></li><li><a href="https://claude.com/solutions/code-modernization" class="inline-block min-h-control rounded py-xs text-left text-primary outline-none focus-visible:outline-hidden focus-visible:shadow-focus">Code mo
```

**Base styles (from design tokens):**

```css
.flex {
  padding: 4px;
}```

## Component Rules

- Match class names exactly from the patterns above
- Each component instance must be visually identical to others of its type
- Do not add extra wrappers or change the DOM structure
- Use `#52514e` for all dividers within components
- Use `#2c84db` for all interactive/active states

## Interactions & States (INTERACTIONS.md)

# Interaction Reference

> Micro-interactions extracted from live DOM. Recreate these exactly for authentic feel.

## Coverage

| Component Type | Count | States Captured |
|----------------|-------|----------------|
| Button | 3 | default, hover, focus |
| Link | 3 | default, hover, focus |
| Input | 1 | default, hover, focus |

## Transition System

These transition declarations were extracted from interactive elements:

```css
transition: color 0.1s cubic-bezier(0.4, 0, 0.2, 1), background-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), border-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), outline-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), text-decoration-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), fill 0.1s cubic-bezier(0.4, 0, 0.2, 1), stroke 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-from 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-via 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-to 0.1s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.1s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.1s cubic-bezier(0.4, 0, 0.2, 1), transform 0.1s cubic-bezier(0.4, 0, 0.2, 1), translate 0.1s cubic-bezier(0.4, 0, 0.2, 1), scale 0.1s cubic-bezier(0.4, 0, 0.2, 1), rotate 0.1s cubic-bezier(0.4, 0, 0.2, 1), filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), -webkit-backdrop-filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), backdrop-filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), display 0.1s cubic-bezier(0.4, 0, 0.2, 1), content-visibility 0.1s cubic-bezier(0.4, 0, 0.2, 1), overlay 0.1s cubic-bezier(0.4, 0, 0.2, 1), pointer-events 0.1s cubic-bezier(0.4, 0, 0.2, 1);
transition: transform 0.15s cubic-bezier(0.165, 0.85, 0.45, 1), translate 0.15s cubic-bezier(0.165, 0.85, 0.45, 1), scale 0.15s cubic-bezier(0.165, 0.85, 0.45, 1), rotate 0.15s cubic-bezier(0.165, 0.85, 0.45, 1);
transition: all;
transition: color 0.15s cubic-bezier(0.4, 0, 0.2, 1), background-color 0.15s cubic-bezier(0.4, 0, 0.2, 1), border-color 0.15s cubic-bezier(0.4, 0, 0.2, 1), outline-color 0.15s cubic-bezier(0.4, 0, 0.2, 1), text-decoration-color 0.15s cubic-bezier(0.4, 0, 0.2, 1), fill 0.15s cubic-bezier(0.4, 0, 0.2, 1), stroke 0.15s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-from 0.15s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-via 0.15s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-to 0.15s cubic-bezier(0.4, 0, 0.2, 1);
transition: color 0.06s cubic-bezier(0.4, 0, 0.2, 1), background-color 0.06s cubic-bezier(0.4, 0, 0.2, 1), border-color 0.06s cubic-bezier(0.4, 0, 0.2, 1), outline-color 0.06s cubic-bezier(0.4, 0, 0.2, 1), text-decoration-color 0.06s cubic-bezier(0.4, 0, 0.2, 1), fill 0.06s cubic-bezier(0.4, 0, 0.2, 1), stroke 0.06s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-from 0.06s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-via 0.06s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-to 0.06s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.06s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.06s cubic-bezier(0.4, 0, 0.2, 1), transform 0.06s cubic-bezier(0.4, 0, 0.2, 1), translate 0.06s cubic-bezier(0.4, 0, 0.2, 1), scale 0.06s cubic-bezier(0.4, 0, 0.2, 1), rotate 0.06s cubic-bezier(0.4, 0, 0.2, 1), filter 0.06s cubic-bezier(0.4, 0, 0.2, 1), -webkit-backdrop-filter 0.06s cubic-bezier(0.4, 0, 0.2, 1), backdrop-filter 0.06s cubic-bezier(0.4, 0, 0.2, 1), display 0.06s cubic-bezier(0.4, 0, 0.2, 1), content-visibility 0.06s cubic-bezier(0.4, 0, 0.2, 1), overlay 0.06s cubic-bezier(0.4, 0, 0.2, 1), pointer-events 0.06s cubic-bezier(0.4, 0, 0.2, 1);
```

Apply these to all interactive elements. Never invent new durations or easings.

## Button Interactions

### Button 1 — `Customize Cookie Settings`

**States:**

- Default: `../screens/states/button-1-default.png`
- Hover: `../screens/states/button-1-hover.png`
- Focus: `../screens/states/button-1-focus.png`

**On hover:**

```css
/* border-color: rgba(222, 220, 209, 0.3) → */ border-color: rgba(0, 0, 0, 0);
```

**On focus:**

```css
/* box-shadow: none → */ box-shadow: rgb(26, 26, 25) 0px 0px 0px 1px inset, rgb(42, 120, 214) 0px 0px 0px 1px, color(srgb 0.0941176 0.309804 0.584314 / 0.6) 0px 0px 6px 1px;
/* transition: color 0.1s cubic-bezier(0.4, 0, 0.2, 1), background-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), border-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), outline-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), text-decoration-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), fill 0.1s cubic-bezier(0.4, 0, 0.2, 1), stroke 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-from 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-via 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-to 0.1s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.1s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.1s cubic-bezier(0.4, 0, 0.2, 1), transform 0.1s cubic-bezier(0.4, 0, 0.2, 1), translate 0.1s cubic-bezier(0.4, 0, 0.2, 1), scale 0.1s cubic-bezier(0.4, 0, 0.2, 1), rotate 0.1s cubic-bezier(0.4, 0, 0.2, 1), filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), -webkit-backdrop-filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), backdrop-filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), display 0.1s cubic-bezier(0.4, 0, 0.2, 1), content-visibility 0.1s cubic-bezier(0.4, 0, 0.2, 1), overlay 0.1s cubic-bezier(0.4, 0, 0.2, 1), pointer-events 0.1s cubic-bezier(0.4, 0, 0.2, 1) → */ transition: outline 0.2s;
```

**Transition:** `color 0.1s cubic-bezier(0.4, 0, 0.2, 1), background-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), border-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), outline-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), text-decoration-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), fill 0.1s cubic-bezier(0.4, 0, 0.2, 1), stroke 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-from 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-via 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-to 0.1s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.1s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.1s cubic-bezier(0.4, 0, 0.2, 1), transform 0.1s cubic-bezier(0.4, 0, 0.2, 1), translate 0.1s cubic-bezier(0.4, 0, 0.2, 1), scale 0.1s cubic-bezier(0.4, 0, 0.2, 1), rotate 0.1s cubic-bezier(0.4, 0, 0.2, 1), filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), -webkit-backdrop-filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), backdrop-filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), display 0.1s cubic-bezier(0.4, 0, 0.2, 1), content-visibility 0.1s cubic-bezier(0.4, 0, 0.2, 1), overlay 0.1s cubic-bezier(0.4, 0, 0.2, 1), pointer-events 0.1s cubic-bezier(0.4, 0, 0.2, 1)`

### Button 2 — `Reject All Cookies`

**States:**

- Default: `../screens/states/button-2-default.png`
- Hover: `../screens/states/button-2-hover.png`
- Focus: `../screens/states/button-2-focus.png`

**On hover:**

```css
/* border-color: rgba(222, 220, 209, 0.3) → */ border-color: rgba(0, 0, 0, 0);
```

**On focus:**

```css
/* box-shadow: none → */ box-shadow: rgb(26, 26, 25) 0px 0px 0px 1px inset, rgb(42, 120, 214) 0px 0px 0px 1px, color(srgb 0.0941176 0.309804 0.584314 / 0.6) 0px 0px 6px 1px;
/* transition: color 0.1s cubic-bezier(0.4, 0, 0.2, 1), background-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), border-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), outline-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), text-decoration-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), fill 0.1s cubic-bezier(0.4, 0, 0.2, 1), stroke 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-from 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-via 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-to 0.1s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.1s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.1s cubic-bezier(0.4, 0, 0.2, 1), transform 0.1s cubic-bezier(0.4, 0, 0.2, 1), translate 0.1s cubic-bezier(0.4, 0, 0.2, 1), scale 0.1s cubic-bezier(0.4, 0, 0.2, 1), rotate 0.1s cubic-bezier(0.4, 0, 0.2, 1), filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), -webkit-backdrop-filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), backdrop-filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), display 0.1s cubic-bezier(0.4, 0, 0.2, 1), content-visibility 0.1s cubic-bezier(0.4, 0, 0.2, 1), overlay 0.1s cubic-bezier(0.4, 0, 0.2, 1), pointer-events 0.1s cubic-bezier(0.4, 0, 0.2, 1) → */ transition: outline 0.2s;
```

**Transition:** `color 0.1s cubic-bezier(0.4, 0, 0.2, 1), background-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), border-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), outline-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), text-decoration-color 0.1s cubic-bezier(0.4, 0, 0.2, 1), fill 0.1s cubic-bezier(0.4, 0, 0.2, 1), stroke 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-from 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-via 0.1s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-to 0.1s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.1s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.1s cubic-bezier(0.4, 0, 0.2, 1), transform 0.1s cubic-bezier(0.4, 0, 0.2, 1), translate 0.1s cubic-bezier(0.4, 0, 0.2, 1), scale 0.1s cubic-bezier(0.4, 0, 0.2, 1), rotate 0.1s cubic-bezier(0.4, 0, 0.2, 1), filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), -webkit-backdrop-filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), backdrop-filter 0.1s cubic-bezier(0.4, 0, 0.2, 1), display 0.1s cubic-bezier(0.4, 0, 0.2, 1), content-visibility 0.1s cubic-bezier(0.4, 0, 0.2, 1), overlay 0.1s cubic-bezier(0.4, 0, 0.2, 1), pointer-events 0.1s cubic-bezier(0.4, 0, 0.2, 1)`

### Button 3 — `Accept All Cookies`

**States:**

- Default: `../screens/states/button-3-default.png`
- Hover: `../screens/states/button-3-hover.png`
- Focus: `../screens/states/button-3-focus.png`

**On focus:**

```css
/* box-shadow: none → */ box-shadow: rgb(26, 26, 25) 0px 0px 0px 1px inset, rgb(42, 120, 214) 0px 0px 0px 1px, color(srgb 0.0941176 0.309804 0.584314 / 0.6) 0px 0px 6px 1px;
/* outline: rgb(48, 48, 46) none 3px → */ outline: rgba(250, 249, 245, 0.75) none 3px;
/* outline-color: rgb(48, 48, 46) → */ outline-color: rgba(250, 249, 245, 0.75);
/* transition: transform 0.15s cubic-bezier(0.165, 0.85, 0.45, 1), translate 0.15s cubic-bezier(0.165, 0.85, 0.45, 1), scale 0.15s cubic-bezier(0.165, 0.85, 0.45, 1), rotate 0.15s cubic-bezier(0.165, 0.85, 0.45, 1) → */ transition: outline 0.2s;
```

**Transition:** `transform 0.15s cubic-bezier(0.165, 0.85, 0.45, 1), translate 0.15s cubic-bezier(0.165, 0.85, 0.45, 1), scale 0.15s cubic-bezier(0.165, 0.85, 0.45, 1), rotate 0.15s cubic-bezier(0.165, 0.85, 0.45, 1)`

## Link Interactions

### Link 1 — `here`

**States:**

- Default: `../screens/states/link-1-default.png`
- Hover: `../screens/states/link-1-hover.png`
- Focus: `../screens/states/link-1-focus.png`

**On focus:**

```css
/* outline: rgba(44, 132, 219, 0) solid 2px → */ outline: rgb(44, 132, 219) solid 2px;
/* outline-color: rgba(44, 132, 219, 0) → */ outline-color: rgb(44, 132, 219);
/* transition: all → */ transition: outline 0.2s;
```

**Transition:** `all`

### Link 2 — `Claude Console`

**States:**

- Default: `../screens/states/link-2-default.png`
- Hover: `../screens/states/link-2-hover.png`
- Focus: `../screens/states/link-2-focus.png`

**On focus:**

```css
/* outline: rgba(37, 106, 191, 0) solid 2px → */ outline: rgb(37, 106, 191) solid 2px;
/* outline-color: rgba(37, 106, 191, 0) → */ outline-color: rgb(37, 106, 191);
/* transition: all → */ transition: outline 0.2s;
```

**Transition:** `all`

### Link 3 — `Developer Docs`

**States:**

- Default: `../screens/states/link-3-default.png`
- Hover: `../screens/states/link-3-hover.png`
- Focus: `../screens/states/link-3-focus.png`

**On hover:**

```css
/* color: color(srgb 0.321569 0.317647 0.305882) → */ color: color(srgb 0.0431373 0.0431373 0.0431373);
```

**On focus:**

```css
/* outline: rgba(37, 106, 191, 0) solid 2px → */ outline: rgb(37, 106, 191) solid 2px;
/* outline-color: rgba(37, 106, 191, 0) → */ outline-color: rgb(37, 106, 191);
/* transition: color 0.15s cubic-bezier(0.4, 0, 0.2, 1), background-color 0.15s cubic-bezier(0.4, 0, 0.2, 1), border-color 0.15s cubic-bezier(0.4, 0, 0.2, 1), outline-color 0.15s cubic-bezier(0.4, 0, 0.2, 1), text-decoration-color 0.15s cubic-bezier(0.4, 0, 0.2, 1), fill 0.15s cubic-bezier(0.4, 0, 0.2, 1), stroke 0.15s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-from 0.15s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-via 0.15s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-to 0.15s cubic-bezier(0.4, 0, 0.2, 1) → */ transition: outline 0.2s;
```

**Transition:** `color 0.15s cubic-bezier(0.4, 0, 0.2, 1), background-color 0.15s cubic-bezier(0.4, 0, 0.2, 1), border-color 0.15s cubic-bezier(0.4, 0, 0.2, 1), outline-color 0.15s cubic-bezier(0.4, 0, 0.2, 1), text-decoration-color 0.15s cubic-bezier(0.4, 0, 0.2, 1), fill 0.15s cubic-bezier(0.4, 0, 0.2, 1), stroke 0.15s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-from 0.15s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-via 0.15s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-to 0.15s cubic-bezier(0.4, 0, 0.2, 1)`

## Input Interactions

### Input 1 — `Email`

**States:**

- Default: `../screens/states/input-1-default.png`
- Hover: `../screens/states/input-1-hover.png`
- Focus: `../screens/states/input-1-focus.png`

**On hover:**

```css
/* box-shadow: rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, color(srgb 0.0431373 0.0431373 0.0431373 / 0.1) 0px 0px 0px 1px inset → */ box-shadow: rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, color(srgb 0.0431373 0.0431373 0.0431373 / 0.2) 0px 0px 0px 1px inset;
```

**On focus:**

```css
/* border-color: rgb(11, 11, 11) → */ border-color: color(srgb 0.0431373 0.0431373 0.0431373 / 0.1);
/* box-shadow: rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, color(srgb 0.0431373 0.0431373 0.0431373 / 0.1) 0px 0px 0px 1px inset → */ box-shadow: rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgb(252, 252, 251) 0px 0px 0px 1px inset, rgb(42, 120, 214) 0px 0px 0px 1px, rgb(205, 226, 251) 0px 0px 6px 1px;
/* outline: rgb(11, 11, 11) none 3px → */ outline: rgba(0, 0, 0, 0) none 2px;
/* outline-color: rgb(11, 11, 11) → */ outline-color: rgba(0, 0, 0, 0);
/* transition: color 0.06s cubic-bezier(0.4, 0, 0.2, 1), background-color 0.06s cubic-bezier(0.4, 0, 0.2, 1), border-color 0.06s cubic-bezier(0.4, 0, 0.2, 1), outline-color 0.06s cubic-bezier(0.4, 0, 0.2, 1), text-decoration-color 0.06s cubic-bezier(0.4, 0, 0.2, 1), fill 0.06s cubic-bezier(0.4, 0, 0.2, 1), stroke 0.06s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-from 0.06s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-via 0.06s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-to 0.06s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.06s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.06s cubic-bezier(0.4, 0, 0.2, 1), transform 0.06s cubic-bezier(0.4, 0, 0.2, 1), translate 0.06s cubic-bezier(0.4, 0, 0.2, 1), scale 0.06s cubic-bezier(0.4, 0, 0.2, 1), rotate 0.06s cubic-bezier(0.4, 0, 0.2, 1), filter 0.06s cubic-bezier(0.4, 0, 0.2, 1), -webkit-backdrop-filter 0.06s cubic-bezier(0.4, 0, 0.2, 1), backdrop-filter 0.06s cubic-bezier(0.4, 0, 0.2, 1), display 0.06s cubic-bezier(0.4, 0, 0.2, 1), content-visibility 0.06s cubic-bezier(0.4, 0, 0.2, 1), overlay 0.06s cubic-bezier(0.4, 0, 0.2, 1), pointer-events 0.06s cubic-bezier(0.4, 0, 0.2, 1) → */ transition: outline 0.2s;
```

**Transition:** `color 0.06s cubic-bezier(0.4, 0, 0.2, 1), background-color 0.06s cubic-bezier(0.4, 0, 0.2, 1), border-color 0.06s cubic-bezier(0.4, 0, 0.2, 1), outline-color 0.06s cubic-bezier(0.4, 0, 0.2, 1), text-decoration-color 0.06s cubic-bezier(0.4, 0, 0.2, 1), fill 0.06s cubic-bezier(0.4, 0, 0.2, 1), stroke 0.06s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-from 0.06s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-via 0.06s cubic-bezier(0.4, 0, 0.2, 1), --tw-gradient-to 0.06s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.06s cubic-bezier(0.4, 0, 0.2, 1), box-shadow 0.06s cubic-bezier(0.4, 0, 0.2, 1), transform 0.06s cubic-bezier(0.4, 0, 0.2, 1), translate 0.06s cubic-bezier(0.4, 0, 0.2, 1), scale 0.06s cubic-bezier(0.4, 0, 0.2, 1), rotate 0.06s cubic-bezier(0.4, 0, 0.2, 1), filter 0.06s cubic-bezier(0.4, 0, 0.2, 1), -webkit-backdrop-filter 0.06s cubic-bezier(0.4, 0, 0.2, 1), backdrop-filter 0.06s cubic-bezier(0.4, 0, 0.2, 1), display 0.06s cubic-bezier(0.4, 0, 0.2, 1), content-visibility 0.06s cubic-bezier(0.4, 0, 0.2, 1), overlay 0.06s cubic-bezier(0.4, 0, 0.2, 1), pointer-events 0.06s cubic-bezier(0.4, 0, 0.2, 1)`

## Interaction Rules

- Accent color `#2c84db` is used for focus rings, active states, and hover highlights
- Hover effects include **color transitions** — use the extracted values, not approximations
- Focus states use **outline** (not box-shadow) — always match the extracted focus ring
- Transition durations in use: `0.1s`, `0.15s`, `0.06s`
- Always respect `prefers-reduced-motion` — set all transitions to `0s` when enabled

## Design Tokens — JSON Files

### tokens/colors.json
```json
{
  "$schema": "https://design-tokens.github.io/community-group/format/",
  "core": {
    "text-primary": {
      "value": "#0b0b0b",
      "role": "text-primary"
    },
    "text-muted": {
      "value": "#898781",
      "role": "text-muted"
    },
    "background": {
      "value": "#ffffff",
      "role": "background",
      "name": "tw-ring-offset-color"
    },
    "border": {
      "value": "#52514e",
      "role": "border"
    },
    "accent": {
      "value": "#5645a1",
      "role": "accent",
      "name": "accent-pro-100"
    }
  },
  "status": {
    "danger": {
      "value": "#cf222e",
      "role": "danger"
    },
    "warning": {
      "value": "#b17506",
      "role": "warning",
      "name": "warning-100"
    }
  },
  "extended": {
    "color-256bc1": {
      "value": "#256bc1",
      "role": "info"
    },
    "border-100": {
      "value": "#dedcd1",
      "role": "unknown",
      "name": "border-100"
    },
    "text-200": {
      "value": "#c2c0b6",
      "role": "unknown",
      "name": "text-200"
    },
    "brand-000": {
      "value": "#c6613f",
      "role": "unknown",
      "name": "brand-000"
    },
    "text-000": {
      "value": "#141413",
      "role": "unknown",
      "name": "text-000"
    },
    "brand-900": {
      "value": "#000000",
      "role": "unknown",
      "name": "brand-900"
    },
    "color-0a3069": {
      "value": "#0a3069",
      "role": "unknown"
    },
    "text-400": {
      "value": "#73726c",
      "role": "unknown",
      "name": "text-400"
    }
  },
  "meta": {
    "theme": "light",
    "extracted": "2026-07-30"
  }
}
```

### tokens/spacing.json
```json
{
  "base": {
    "value": "4px",
    "description": "Grid unit — all spacing must be multiples of this"
  },
  "unit": "px",
  "scale": {
    "xs": {
      "value": "2px",
      "px": 2
    },
    "sm": {
      "value": "4px",
      "px": 4
    },
    "md": {
      "value": "6px",
      "px": 6
    },
    "lg": {
      "value": "8px",
      "px": 8
    },
    "xl": {
      "value": "10px",
      "px": 10
    },
    "2xl": {
      "value": "12px",
      "px": 12
    },
    "3xl": {
      "value": "14px",
      "px": 14
    },
    "4xl": {
      "value": "16px",
      "px": 16
    },
    "5xl": {
      "value": "18px",
      "px": 18
    },
    "6xl": {
      "value": "20px",
      "px": 20
    }
  },
  "multipliers": {
    "1x": {
      "value": "4px",
      "raw": 4
    },
    "2x": {
      "value": "8px",
      "raw": 8
    },
    "3x": {
      "value": "12px",
      "raw": 12
    },
    "4x": {
      "value": "16px",
      "raw": 16
    },
    "5x": {
      "value": "20px",
      "raw": 20
    },
    "6x": {
      "value": "24px",
      "raw": 24
    },
    "7x": {
      "value": "28px",
      "raw": 28
    },
    "8x": {
      "value": "32px",
      "raw": 32
    },
    "9x": {
      "value": "36px",
      "raw": 36
    },
    "10x": {
      "value": "40px",
      "raw": 40
    },
    "11x": {
      "value": "44px",
      "raw": 44
    },
    "12x": {
      "value": "48px",
      "raw": 48
    },
    "13x": {
      "value": "52px",
      "raw": 52
    },
    "14x": {
      "value": "56px",
      "raw": 56
    },
    "15x": {
      "value": "60px",
      "raw": 60
    },
    "16x": {
      "value": "64px",
      "raw": 64
    }
  },
  "meta": {
    "totalValues": 15,
    "min": 2,
    "max": 34
  }
}
```

### tokens/typography.json
```json
{
  "families": [
    "anthropicSans",
    "Anthropicons-Variable",
    "SFMono-Regular"
  ],
  "scale": {
    "heading-1": {
      "fontFamily": "anthropicSans",
      "fontSize": "52px",
      "fontWeight": "700",
      "lineHeight": null,
      "source": "css"
    },
    "heading-2": {
      "fontFamily": "anthropicSans",
      "fontSize": "48px",
      "fontWeight": "700",
      "lineHeight": null,
      "source": "css"
    },
    "heading-3": {
      "fontFamily": "anthropicSans",
      "fontSize": "40px",
      "fontWeight": "700",
      "lineHeight": null,
      "source": "css"
    },
    "body": {
      "fontFamily": "Anthropicons-Variable",
      "fontSize": "1rem",
      "fontWeight": "400",
      "lineHeight": null,
      "source": "css"
    },
    "caption": {
      "fontFamily": "Anthropicons-Variable",
      "fontSize": ".9rem",
      "fontWeight": "400",
      "lineHeight": null,
      "source": "css"
    },
    "code": {
      "fontFamily": "SFMono-Regular",
      "fontSize": "14px",
      "fontWeight": "400",
      "lineHeight": null,
      "source": "css"
    }
  },
  "fontFaces": [
    {
      "family": "Anthropicons-Variable",
      "src": "https://platform.claude.com/_next/static/media/anthropicons-variable.bd53aeed.woff2",
      "format": "woff2",
      "weight": "400"
    },
    {
      "family": "anthropicMono",
      "src": "https://platform.claude.com/_next/static/media/523cf6af84f7ca30-s.p.woff2",
      "format": "woff2",
      "weight": "300"
    },
    {
      "family": "anthropicMono",
      "src": "https://platform.claude.com/_next/static/media/53ec8e87eac70a53-s.p.woff2",
      "format": "woff2",
      "weight": "300"
    },
    {
      "family": "anthropicSans",
      "src": "https://platform.claude.com/_next/static/media/ab687e273440351c-s.p.woff2",
      "format": "woff2",
      "weight": "300"
    },
    {
      "family": "anthropicSans",
      "src": "https://platform.claude.com/_next/static/media/5803e49480b4c0aa-s.p.woff2",
      "format": "woff2",
      "weight": "300"
    },
    {
      "family": "anthropicSerif",
      "src": "https://platform.claude.com/_next/static/media/b13ce8d734b75fb0-s.p.woff2",
      "format": "woff2",
      "weight": "300"
    },
    {
      "family": "anthropicSerif",
      "src": "https://platform.claude.com/_next/static/media/fd1ce34334acb006-s.p.woff2",
      "format": "woff2",
      "weight": "300"
    }
  ],
  "rules": {
    "maxSizesPerScreen": 4,
    "headingWeightRange": "600-700",
    "bodyWeight": 400,
    "lineHeightBody": 1.5,
    "lineHeightHeading": 1.2
  }
}
```

## Bundled Fonts (fonts/)

The following font files are bundled in the `fonts/` directory:

- `fonts/Anthropicons-Variable-Regular.woff2`
- `fonts/anthropicMono-300.woff2`
- `fonts/anthropicSans-300.woff2`
- `fonts/anthropicSerif-300.woff2`

Use these local font files in `@font-face` declarations instead of fetching from Google Fonts.

## Screenshots Inventory (screens/)

> Study all screenshots carefully before implementing any UI. Match every visual detail exactly.

### Scroll Journey (screens/scroll/)

*Cinematic scroll states — page visual at each scroll depth*

![scroll-000.png](screens/scroll/scroll-000.png)

![scroll-017.png](screens/scroll/scroll-017.png)

![scroll-033.png](screens/scroll/scroll-033.png)

![scroll-050.png](screens/scroll/scroll-050.png)

![scroll-067.png](screens/scroll/scroll-067.png)

![scroll-083.png](screens/scroll/scroll-083.png)

![scroll-100.png](screens/scroll/scroll-100.png)

### Full Page Screenshots (screens/pages/)

*Full-page screenshots of each crawled URL*

![settings-billing.png](screens/pages/settings-billing.png)

### Section Clips (screens/sections/)

*Clipped individual sections and components*

![settings-billing-section-1.png](screens/sections/settings-billing-section-1.png)

![settings-billing-section-3.png](screens/sections/settings-billing-section-3.png)

### Interaction States (screens/states/)

*Hover, focus, and active state captures*

![button-1-default.png](screens/states/button-1-default.png)

![button-1-focus.png](screens/states/button-1-focus.png)

![button-1-hover.png](screens/states/button-1-hover.png)

![button-2-default.png](screens/states/button-2-default.png)

![button-2-focus.png](screens/states/button-2-focus.png)

![button-2-hover.png](screens/states/button-2-hover.png)

![button-3-default.png](screens/states/button-3-default.png)

![button-3-focus.png](screens/states/button-3-focus.png)

![button-3-hover.png](screens/states/button-3-hover.png)

![input-1-default.png](screens/states/input-1-default.png)

![input-1-focus.png](screens/states/input-1-focus.png)

![input-1-hover.png](screens/states/input-1-hover.png)

![link-1-default.png](screens/states/link-1-default.png)

![link-1-focus.png](screens/states/link-1-focus.png)

![link-1-hover.png](screens/states/link-1-hover.png)

![link-2-default.png](screens/states/link-2-default.png)

![link-2-focus.png](screens/states/link-2-focus.png)

![link-2-hover.png](screens/states/link-2-hover.png)

![link-3-default.png](screens/states/link-3-default.png)

![link-3-focus.png](screens/states/link-3-focus.png)

![link-3-hover.png](screens/states/link-3-hover.png)

### Screenshot Index (screens/INDEX.md)

# Screenshot Index

## Scroll Journey

> Shows the cinematic state at each point of the page

| Scroll | Y Position | File |
|--------|-----------|------|
| 0% | 0px | `screens/scroll/scroll-000.png` |
| 17% | 138px | `screens/scroll/scroll-017.png` |
| 33% | 267px | `screens/scroll/scroll-033.png` |
| 50% | 405px | `screens/scroll/scroll-050.png` |
| 67% | 543px | `screens/scroll/scroll-067.png` |
| 83% | 672px | `screens/scroll/scroll-083.png` |
| 100% | 810px | `screens/scroll/scroll-100.png` |

## Pages

| Page | URL | File |
|------|-----|------|
| Sign In | Claude Platform | `https://platform.claude.com/settings/billing` | `screens/pages/settings-billing.png` |

## Sections

| Page | Section | File |
|------|---------|------|
| settings-billing | #1 (section) | `screens/sections/settings-billing-section-1.png` |
| settings-billing | #3 (main > div) | `screens/sections/settings-billing-section-3.png` |

## Homepage Screenshots (screenshots/)

![homepage.png](screenshots/homepage.png)


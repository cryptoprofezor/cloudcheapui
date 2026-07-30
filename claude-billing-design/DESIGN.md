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
  src: url("https://platform.claude.com/_next/static/media/anthropicons-variable.bd53aeed.woff2") format("woff2");
  font-weight: 400;
}
@font-face {
  font-family: "anthropicMono";
  src: url("https://platform.claude.com/_next/static/media/523cf6af84f7ca30-s.p.woff2") format("woff2");
  font-weight: 300;
}
@font-face {
  font-family: "anthropicSans";
  src: url("https://platform.claude.com/_next/static/media/ab687e273440351c-s.p.woff2") format("woff2");
  font-weight: 300;
}
@font-face {
  font-family: "anthropicSerif";
  src: url("https://platform.claude.com/_next/static/media/b13ce8d734b75fb0-s.p.woff2") format("woff2");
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

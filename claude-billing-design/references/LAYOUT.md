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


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


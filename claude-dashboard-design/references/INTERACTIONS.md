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


---
name: "MichiGuau"
description: "A vibrant, Instagram-inspired mobile social feed design system for endless cat and dog doomscrolling with a playful CatDog brand identity."
---

## Overview

MichiGuau is a playful, high-energy mobile social feed built for joyful, effortless doomscrolling between two worlds: **Gatos** and **Perros**. Inspired by Instagram's clean white-canvas photography showcase paired with its iconic magenta-purple-amber gradient energy, the interface keeps feeds crisp and distraction-free so pet photos and videos take center stage, while brand moments—story rings, like bursts, active mode pills, and the simplified CatDog emblem—pop with vibrant warmth.

## Colors

The palette pairs a crisp light-mode photography canvas (`surface-container-lowest: #FFFFFF`, `surface: #FFF8F7`) with accessible, high-contrast role tokens derived from Instagram's signature magenta (`#E1306C`), royal purple (`#833AB4`), and warm tangerine (`#F77737`). Decorative brand gradient stops (`ig-purple`, `ig-magenta`, `ig-orange`, `ig-amber`) are used exclusively for avatar rings, brand accents, and swipe-mode indicators, while all interactive text and buttons use contrast-verified semantic roles.

```yaml
colors:
  ig-purple: "#833AB4"
  ig-magenta: "#E1306C"
  ig-orange: "#F77737"
  ig-amber: "#FCAF45"
  light:
    primary: "#B7004F"
    on-primary: "#FFFFFF"
    primary-container: "#DA2A67"
    on-primary-container: "#FFFBFF"
    secondary: "#833AB4"
    on-secondary: "#FFFFFF"
    secondary-container: "#F4DAFF"
    on-secondary-container: "#4E0079"
    tertiary: "#9F3D00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFDBCD"
    on-tertiary-container: "#581E00"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    background: "#FFF8F7"
    on-background: "#26171A"
    surface: "#FFF8F7"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF0F1"
    surface-container: "#FFE9EB"
    surface-container-high: "#FEE1E5"
    on-surface: "#26171A"
    on-surface-variant: "#5A4045"
    outline: "#8E6F74"
    outline-variant: "#E2BEC3"
  dark:
    primary: "#FFB1C0"
    on-primary: "#660029"
    primary-container: "#FF4C83"
    on-primary-container: "#210008"
    secondary: "#E3B5FF"
    on-secondary: "#4E0079"
    secondary-container: "#6A1C9B"
    on-secondary-container: "#F4DAFF"
    tertiary: "#FFB596"
    on-tertiary: "#581E00"
    tertiary-container: "#C75413"
    on-tertiary-container: "#080707"
    error: "#FFB4AB"
    on-error: "#690005"
    background: "#1D0F12"
    on-background: "#F8DCDF"
    surface: "#1D0F12"
    surface-container-lowest: "#180A0D"
    surface-container-low: "#26171A"
    surface-container: "#2B1B1E"
    surface-container-high: "#362629"
    on-surface: "#F8DCDF"
    on-surface-variant: "#E2BEC3"
    outline: "#A9898E"
    outline-variant: "#5A4045"
```

## Typography

Expressive, friendly typography balances cartoon charm with fast-scanning mobile legibility. **Kavoon** brings a playful, rounded brand character to the app title and section headers, **Truculenta** delivers clean, compact readability for handles, captions, and comments, and **Spline Sans Mono** handles tabular like counts, timestamps, and feed counters.

```yaml
typography:
  display-lg:
    fontFamily: "Kavoon"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Kavoon"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Kavoon"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Truculenta"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Truculenta"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Truculenta"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

A mobile-first **Fluid Grid** tailored for 390px viewports keeps edge-to-edge full-bleed pet media in focus while maintaining clean 16px horizontal breathing room for headers, captions, and action bars. An 8px base spacing scale (with a 4px micro step) governs every gap and padding value.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 16px
```

## Elevation & Depth

Flat photography-first layering relies on crisp 1px `outline-variant` hairline dividers between feed posts and subtle tonal steps (`surface-container-lowest` cards over `surface`) rather than heavy drop shadows. Sticky top navigation bars use solid high-opacity surfaces without glassmorphic blur so scrolling photos never bleed muddily behind text.

## Shapes

Generous, friendly pill shapes (`rounded-full`) define avatars, story rings, and the Gatos/Perros mode switcher, while feed media uses clean edge-to-edge framing or soft `rounded-lg` (`16px`) cards for preview banners.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Snappy, tactile feedback makes doomscrolling and horizontal swiping feel alive. Like hearts pop with a quick spring-like scale (`150ms`), horizontal screen transitions between Gatos and Perros glide smoothly (`250ms`), and all animations respect `prefers-reduced-motion` using `transform` and `opacity` only.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  heart-pop:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0.8, 0.2, 1)
  swipe-transition:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, witty, and playfully affectionate in Spanish—never corporate or robotic. Captions sound like real pet owners bragging about their cats ("michi") and dogs ("lomito").
- **Capitalisation:** Sentence case across all buttons, tabs, and captions.
- **Terminology:** Use "Gatos" / "Michis" and "Perros" / "Lomitos" consistently; avoid generic "Mascotas" in primary tabs.
- **Numbers & timestamps:** Compact relative times (`Hace 2 h`, `Hace 14 min`) and formatted counts (`12.4 k me gusta`) using tabular monospace figures.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Avatar** → `@components/avatar.html` — `avatar-image`, `avatar-editable`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

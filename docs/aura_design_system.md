---
name: "AURA Gamified Fragrance"
description: "Playful, cartoon-inspired, Duolingo-style gamified market research design system for AURA Automated Luxury Fragrance Vending."
---

## Overview

AURA blends the tactile, joyful energy of gamified learning apps with the allure of modern luxury fragrance discovery. Designed for curious shoppers and fragrance enthusiasts, the interface feels friendly, colorful, and immediately rewarding—turning a 15-question market research survey into a bite-sized interactive adventure guided by **Aura**, our crowned cartoon perfume bottle mascot.

The visual style is **Tactile & Playful Cartoon UI**: chunky rounded cards with crisp 2px borders and 3D bottom-lip press shadows (`border-b-4`), bouncy micro-interactions, generous whitespace, and clear visual hierarchy on a soft lavender-cream canvas.

## Colors

The palette pairs a **Vibrant Purple** primary with **Soft Lavender** containers, a **Bright Yellow** accent for points, crowns, and celebration moments, and **Dark Purple-Charcoal** ink on a **Very Light Lavender** background.

- **Primary (`#6D28D9`):** Vibrant purple for primary CTAs, active progress bars, and selected answer states.
- **Secondary / Lavender (`#E7DEFF` / `#C4B5FD`):** Soft lavender for card surfaces, progress tracks, and playful secondary badges.
- **Accent / Bright Yellow (`#FACC15`):** High-energy golden yellow for XP points, mascot crown highlights, and achievement badges.
- **Surface (`#FBF8FF`):** Very light lavender-cream background that keeps the interface airy and welcoming.
- **On-Surface (`#1E1928`):** Deep purple-charcoal for crisp, high-contrast readability.

```yaml
colors:
  accent: "#FACC15"
  on-accent: "#231B00"
  brand-lavender: "#C4B5FD"
  brand-purple-bright: "#7C3AED"
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  light:
    primary: "#6D28D9"
    on-primary: "#FFFFFF"
    primary-container: "#EBDDFF"
    on-primary-container: "#250059"
    secondary: "#625595"
    on-secondary: "#FFFFFF"
    secondary-container: "#E7DEFF"
    on-secondary-container: "#332664"
    tertiary: "#735C00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FACC15"
    on-tertiary-container: "#231B00"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FBF8FF"
    on-background: "#1E1928"
    surface: "#FBF8FF"
    surface-dim: "#DBD9E1"
    surface-bright: "#FBF8FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F2FA"
    surface-container: "#EFEDF4"
    surface-container-high: "#E7DEFF"
    surface-container-highest: "#E4E1E9"
    on-surface: "#1E1928"
    surface-variant: "#E9DFF4"
    on-surface-variant: "#4A4455"
    outline: "#7B7486"
    outline-variant: "#D3BBFF"
    inverse-surface: "#303036"
    inverse-on-surface: "#F2EFF7"
    inverse-primary: "#D3BBFF"
    shadow: "#250059"
    scrim: "#1E1928"
  dark:
    primary: "#D3BBFF"
    on-primary: "#3F008D"
    primary-container: "#6D28D9"
    on-primary-container: "#DAC5FF"
    secondary: "#CCBEFF"
    on-secondary: "#332664"
    secondary-container: "#4A3D7C"
    on-secondary-container: "#E7DEFF"
    tertiary: "#EEC200"
    on-tertiary: "#3C2F00"
    tertiary-container: "#CEA700"
    on-tertiary-container: "#231B00"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#131318"
    on-background: "#E4E1E9"
    surface: "#131318"
    surface-dim: "#131318"
    surface-bright: "#39393F"
    surface-container-lowest: "#0D0E13"
    surface-container-low: "#1B1B21"
    surface-container: "#1F1F25"
    surface-container-high: "#29292F"
    surface-container-highest: "#34343A"
    on-surface: "#E4E1E9"
    surface-variant: "#4A4455"
    on-surface-variant: "#CCC3D7"
    outline: "#958DA1"
    outline-variant: "#4A4455"
    inverse-surface: "#E4E1E9"
    inverse-on-surface: "#303036"
    inverse-primary: "#7331DF"
    shadow: "#000000"
    scrim: "#000000"
```

## Typography

AURA pairs **Boogaloo** for expressive, friendly cartoon headlines with **Capriola** for rounded, highly legible UI body copy and **Sono** for tabular point counters and progress metrics.

```yaml
typography:
  display-lg:
    fontFamily: "Boogaloo"
    fontSize: 52px
    fontWeight: 400
    lineHeight: 58px
    letterSpacing: 0.2px
  display-lg-mobile:
    fontFamily: "Boogaloo"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 38px
    letterSpacing: 0px
  display-md:
    fontFamily: "Boogaloo"
    fontSize: 40px
    fontWeight: 400
    lineHeight: 46px
    letterSpacing: 0px
  display-md-mobile:
    fontFamily: "Boogaloo"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "Boogaloo"
    fontSize: 34px
    fontWeight: 400
    lineHeight: 40px
    letterSpacing: 0px
  headline-lg-mobile:
    fontFamily: "Boogaloo"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Boogaloo"
    fontSize: 26px
    fontWeight: 400
    lineHeight: 32px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Capriola"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Capriola"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Capriola"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Capriola"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Capriola"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.2px
  label-md:
    fontFamily: "Capriola"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Capriola"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-lg:
    fontFamily: "Sono"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  mono-md:
    fontFamily: "Sono"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

The layout uses a responsive **Max-Width Centered Grid** (`max-w-6xl` / `1152px` on desktop, fluid single-column on mobile and tablet) built on an 8px spacing rhythm. Generous breathing room keeps one clear focal point per view—especially in the single-question-at-a-time Survey flow.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Instead of blurry drop shadows, AURA uses **Tactile Cartoon 3D Lips**: interactive buttons and answer cards sit on crisp 2px borders with a solid 4px bottom border (`border-2 border-b-4`) that depresses on click (`active:translate-y-0.5 active:border-b-2`). Static content cards use clean 2px lavender borders over `#FFFFFF` surfaces.

## Shapes

Playful, pillowy geometry with generous corner radii so every button, answer card, badge, and progress bar feels friendly and approachable.

```yaml
rounded:
  sm: 8px
  DEFAULT: 16px
  md: 20px
  lg: 24px
  xl: 32px
  full: 9999px
```

## Motion & Micro-interaction

Interactions feel snappy and bouncy like a game: buttons press down smoothly, survey cards slide and fade in cleanly between questions, and the mascot reacts with gentle bounce and sparkle animations.

```yaml
motion:
  press:
    duration: 100ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0.8, 0.2, 1)
  card-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  mascot-bounce:
    duration: 450ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, enthusiastic, and encouraging—like a cheerful fragrance guide cheering you on. Avoid corporate survey jargon ("respondent", "data collection") and never invent monetary rewards or cash-out promises.
- **Capitalisation:** Sentence case for questions, body copy, and helper text; Title Case for major headings, badge names, and primary action buttons.
- **Terminology:** Always call points **AURA Points** (or **Pts**), badges **Fragrance Badges**, and the mascot **Aura**.
- **Button labels:** Action-oriented verbs ("Start Survey", "Next Question", "Join & Earn Points", "View My Dashboard", "Back to Home").

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`

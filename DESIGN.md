---
name: Obsidian Amber
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#e4beb1'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#ab897d'
  outline-variant: '#5b4137'
  surface-tint: '#ffb59a'
  primary: '#ffb59a'
  on-primary: '#5a1b00'
  primary-container: '#ff5c00'
  on-primary-container: '#521800'
  inverse-primary: '#a73a00'
  secondary: '#ffdb9d'
  on-secondary: '#412d00'
  secondary-container: '#feb700'
  on-secondary-container: '#6b4b00'
  tertiary: '#c8c6c5'
  on-tertiary: '#303030'
  tertiary-container: '#949292'
  on-tertiary-container: '#2b2b2b'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdbce'
  primary-fixed-dim: '#ffb59a'
  on-primary-fixed: '#370e00'
  on-primary-fixed-variant: '#802a00'
  secondary-fixed: '#ffdea8'
  secondary-fixed-dim: '#ffba20'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5e4200'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1b1c1c'
  on-tertiary-fixed-variant: '#474746'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  headline-xl:
    fontFamily: Montserrat
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

The design system is defined by a high-octane, "dark mode first" aesthetic that bridges the gap between cinematic luxury and high-performance engineering. It targets a sophisticated developer and enterprise audience, evoking a sense of precision, intelligence, and speed.

The visual style is a fusion of **Minimalism** and **Glassmorphism**. It utilizes expansive black voids to create focus, punctuated by vibrant orange light leaks and translucent surfaces that suggest depth and digital layering. The mood is intentionally quiet but powerful, favoring "breathing room" over clutter to reflect the efficiency of the software it represents.

## Colors

The palette is rooted in a deep, "True Black" foundation to ensure maximum contrast and energy efficiency on modern displays. 

- **Primary:** A vibrant, high-saturation orange (#FF5C00) used for critical calls to action and branding.
- **Secondary:** A warm amber (#FFB800) used for accents, secondary highlights, and success indicators.
- **Neutral:** A range of monochromatic greys. The base surface starts at #0A0A0A, with elevated containers using a dark charcoal (#161616) to maintain a low-light, premium feel.
- **Gradients:** Use "Glow" gradients—radial blurs transitioning from Primary Orange to transparent—to simulate light emitting from behind UI surfaces.

## Typography

Typography centers on clarity and geometric precision. **Montserrat** is reserved for headlines to provide a bold, architectural presence. **Inter** handles the bulk of body copy for its superior legibility in dense technical environments. **Geist** is introduced for labels and monospaced data to lean into the "built for developers" ethos.

Headlines should utilize tight letter-spacing to feel "impactful," while labels and small captions should have increased tracking (letter-spacing) to ensure readability against dark backgrounds.

## Layout & Spacing

This design system employs a **Fluid Grid** model built on an 8px base unit. The layout philosophy emphasizes extreme vertical white space to create a "gallery" feel for the content.

- **Desktop:** A 12-column grid with 24px gutters. Content is typically centered within a 1280px max-width container.
- **Mobile:** A 4-column grid with 16px margins. 
- **Reflow:** Components should stack vertically on mobile, with padding increasing by 1.5x on desktop to maintain the sense of "premium space."

## Elevation & Depth

Hierarchy is established through **Tonal Layers** and **Glassmorphism**. In a dark environment, depth is not created with shadows (which are invisible), but with "inner glows" and rising brightness.

- **Level 0 (Base):** #0A0A0A.
- **Level 1 (Cards):** #161616 with a subtle 1px border at 10% white opacity.
- **Level 2 (Modals):** Glassmorphism effect. Backdrop-filter: blur(20px); background: rgba(255, 255, 255, 0.05).
- **Accents:** Use a soft "Orange Bloom" (a 200px radial blur of #FF5C00 at 5% opacity) behind primary content sections to guide the eye.

## Shapes

The shape language is "Technical-Soft." Elements use a **Soft (0.25rem)** base radius to feel modern and engineered without becoming overly "bubbly." Larger containers and cards use **rounded-lg (0.5rem)** to distinguish themselves from smaller interactive components. 

Buttons should maintain the soft-square aesthetic rather than full pills to preserve the professional, high-tech silhouette.

## Components

- **Buttons:** Primary buttons use a solid #FF5C00 background with white text. Secondary buttons use a ghost style (transparent background, 1px white border at 20% opacity).
- **Inputs:** Fields are dark (#111111) with an orange 2px bottom-border or glow focus state. 
- **Cards:** Utilize the Level 1 elevation. On hover, the 1px border should transition to a subtle orange glow.
- **Chips:** Small, high-contrast badges with #FFB800 text on a 10% opacity amber background.
- **Progress Indicators:** Use thin, 2px lines with a primary-to-secondary gradient to represent data flow or loading states.
- **Lists:** Clean, borderless rows separated by subtle 1px lines (#FFFFFF at 5% opacity), utilizing Geist for any metadata.
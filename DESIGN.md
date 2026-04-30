---
name: Lumina Learning
colors:
  surface: '#f8f9ff'
  surface-dim: '#d0dbed'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e6eeff'
  surface-container-high: '#dee9fc'
  surface-container-highest: '#d9e3f6'
  on-surface: '#121c2a'
  on-surface-variant: '#4d4354'
  inverse-surface: '#27313f'
  inverse-on-surface: '#eaf1ff'
  outline: '#7e7385'
  outline-variant: '#cfc2d6'
  surface-tint: '#842bd2'
  primary: '#8127cf'
  on-primary: '#ffffff'
  primary-container: '#9c48ea'
  on-primary-container: '#fffbff'
  inverse-primary: '#ddb7ff'
  secondary: '#a43073'
  on-secondary: '#ffffff'
  secondary-container: '#fc79bd'
  on-secondary-container: '#76014e'
  tertiary: '#655579'
  on-tertiary: '#ffffff'
  tertiary-container: '#7e6e92'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#f0dbff'
  primary-fixed-dim: '#ddb7ff'
  on-primary-fixed: '#2c0051'
  on-primary-fixed-variant: '#6900b3'
  secondary-fixed: '#ffd8e7'
  secondary-fixed-dim: '#ffafd3'
  on-secondary-fixed: '#3d0026'
  on-secondary-fixed-variant: '#85145a'
  tertiary-fixed: '#eddcff'
  tertiary-fixed-dim: '#d2bfe8'
  on-tertiary-fixed: '#221534'
  on-tertiary-fixed-variant: '#4f4062'
  background: '#f8f9ff'
  on-background: '#121c2a'
  surface-variant: '#d9e3f6'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.2'
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-bold:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.02em
  button:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '600'
    lineHeight: '1'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max-width: 1280px
  gutter: 24px
  section-padding: 80px
  card-padding: 24px
---

## Brand & Style

The design system is engineered for a modern educational platform that bridges the gap between professional growth and an approachable learning environment. The target audience includes lifelong learners, students, and educators who value efficiency without sacrificing a sense of community and warmth.

The visual style is **Corporate / Modern** with a infusion of **Glassmorphism**. It prioritizes a clean, structured interface to manage cognitive load, while utilizing soft gradients and translucent layers to maintain a friendly, forward-thinking aesthetic. The result is a high-trust platform that feels both innovative and reliable.

## Colors

The palette is centered around a vibrant **Amethyst Purple** (#A855F7), serving as the primary driver for brand recognition and primary actions. To contrast this, a **Rose Pink** to **Lavender** gradient system is used for secondary accents, background decorative elements, and high-impact sections. 

- **Primary:** Used for main CTAs, active states, and key branding elements.
- **Secondary Gradients:** A mix of `#F472B6` and `#E9D5FF` used for background "blobs," hero section depth, and badge backgrounds.
- **Neutrals:** Deep slates are used for text to ensure high readability, while off-whites and cool grays define container backgrounds and borders.

## Typography

This design system utilizes a dual-font strategy to balance personality with utility. 

**Plus Jakarta Sans** is used for all headlines. Its geometric yet soft construction provides an optimistic and contemporary feel that differentiates the brand.

**Inter** is the workhorse for body copy, labels, and UI elements. It is chosen for its exceptional legibility at small sizes and its neutral, systematic appearance, which ensures that educational content remains the focus.

## Layout & Spacing

The design system employs a **Fixed Grid** model for desktop, centered within a 1280px container, transitioning to a fluid model for tablet and mobile devices. 

A 12-column grid is the standard for complex views (like course catalogs), while simpler marketing sections utilize a 4-column or 2-column split. The spacing rhythm is strictly based on an 8px baseline, ensuring vertical and horizontal consistency across all components. Generous section padding (80px+) is encouraged to maintain a "clean" and "uncluttered" feel.

## Elevation & Depth

Hierarchy is established through a combination of **Ambient Shadows** and **Tonal Layering**. 

1. **Surface 0 (Background):** Solid off-white (#FAFAFA).
2. **Surface 1 (Cards/Panels):** Pure white with a subtle, highly-diffused shadow (0px 4px 20px rgba(168, 85, 247, 0.08)). The shadow should have a slight purple tint to integrate with the brand palette.
3. **Surface 2 (Floating elements):** Used for navigation bars and dropdowns, featuring a backdrop-blur (12px) and 80% opacity to create a glassmorphic effect.

Avoid heavy black shadows; depth should feel light and airy.

## Shapes

The shape language is consistently **Rounded**. This softens the professional layout and makes the platform feel more approachable to students. 

Standard components (buttons, small inputs) use a 0.5rem radius. Larger containers, such as course cards and featured banners, utilize `rounded-xl` (1.5rem) to emphasize the friendly aesthetic. Profile pictures and specific decorative icons may use a full circle (pill-shape) to create visual variety.

## Components

### Buttons
Primary buttons are solid Purple (#A855F7) with white text and a subtle drop shadow. Secondary buttons use a light lavender background with purple text. All buttons feature high-contrast states and a 0.5rem corner radius.

### Cards
Course cards must include a generous 1.5rem corner radius, a subtle 1px border (#F3F4F6), and an image header. Content within cards should follow the 24px padding rule.

### Navigation Bar
The navigation bar is fixed to the top with a glassmorphic blur effect. Navigation links use Inter Medium (14px) with the primary purple used only for the "Active" state and CTA buttons.

### Input Fields
Inputs are clean with a light gray border (#E5E7EB) that transforms to the primary purple on focus. Labels should always be visible above the input field for accessibility.

### Progress Bars
Specifically for the educational context, progress bars should use a rounded track with the primary purple for the fill and a light lavender for the background track.
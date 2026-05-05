---
name: Cyber-Premium Minimalist
colors:
  surface: '#031427'
  surface-dim: '#031427'
  surface-bright: '#2a3a4f'
  surface-container-lowest: '#000f21'
  surface-container-low: '#0b1c30'
  surface-container: '#102034'
  surface-container-high: '#1b2b3f'
  surface-container-highest: '#26364a'
  on-surface: '#d3e4fe'
  on-surface-variant: '#bbc9cf'
  inverse-surface: '#d3e4fe'
  inverse-on-surface: '#213145'
  outline: '#859398'
  outline-variant: '#3c494e'
  surface-tint: '#3cd7ff'
  primary: '#a8e8ff'
  on-primary: '#003642'
  primary-container: '#00d4ff'
  on-primary-container: '#00586b'
  inverse-primary: '#00677e'
  secondary: '#d2bbff'
  on-secondary: '#3f008e'
  secondary-container: '#6001d1'
  on-secondary-container: '#c9aeff'
  tertiary: '#ffd9a1'
  on-tertiary: '#432c00'
  tertiary-container: '#feb528'
  on-tertiary-container: '#6c4900'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#b4ebff'
  primary-fixed-dim: '#3cd7ff'
  on-primary-fixed: '#001f27'
  on-primary-fixed-variant: '#004e5f'
  secondary-fixed: '#eaddff'
  secondary-fixed-dim: '#d2bbff'
  on-secondary-fixed: '#25005a'
  on-secondary-fixed-variant: '#5a00c6'
  tertiary-fixed: '#ffdeae'
  tertiary-fixed-dim: '#ffba3d'
  on-tertiary-fixed: '#281900'
  on-tertiary-fixed-variant: '#604100'
  background: '#031427'
  on-background: '#d3e4fe'
  surface-variant: '#26364a'
typography:
  h1:
    fontFamily: Inter
    fontSize: 64px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  h2:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h3:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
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
  label-caps:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 2rem
  margin-page: clamp(1rem, 5vw, 4rem)
  stack-sm: 0.5rem
  stack-md: 1.5rem
  stack-lg: 4rem
---

## Brand & Style

This design system is built to convey a high-end, technical authority for an AI & Web Developer. The brand personality is "Futuristic Sophistication"—it balances the raw energy of neon aesthetics with the disciplined restraint of a premium SaaS product. 

The visual style is a refined **Glassmorphism** hybrid. By placing translucent, frosted layers over a pitch-black void, we create a sense of infinite depth. The user should feel as though they are interacting with a high-tech terminal or a luxury software interface. Key emotional drivers include precision, innovation, and "deep-work" focus.

## Colors

The palette is anchored by a true black (#000000) base to maximize contrast and screen depth. 

- **Primary (Neon Blue):** Used for primary actions, success states, and high-energy highlights. It serves as the "active" circuitry color.
- **Secondary (Deep Purple):** Used for depth, creative accents, and gradients. It softens the neon blue and adds a premium, "AI-infused" feel.
- **Text Hierarchy:** We use Slate Grays to maintain readability without overwhelming the dark background. 
    - **Slate-200:** Primary headings and body text.
    - **Slate-400:** Secondary info and descriptions.
    - **Slate-600/700:** Disabled states and subtle borders.

## Typography

This design system utilizes **Inter** for its systematic, neutral, and highly legible characteristics, ensuring technical clarity across all content. 

To introduce a "developer" aesthetic, **Space Grotesk** is used sparingly for labels, tags, and small technical metadata. This geometric typeface reinforces the scientific and innovative nature of the work. Headlines should utilize tight letter-spacing to create a "dense" and impactful look, while body text remains spacious for maximum readability against the dark background.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy within a max-width container, transitioning to a fluid single-column for mobile devices. 

A 12-column system is used for desktop layouts, but with significant internal padding within cards to maintain the "Glassmorphism" feel. Sections are separated by large vertical gaps (`stack-lg`) to allow the pitch-black background to provide "breathing room" between complex glass elements. Use asymmetrical layouts for the education timeline to create visual interest.

## Elevation & Depth

Depth is not achieved through shadows, but through **Backdrop Blurs and Opacity**.

1.  **Level 0 (Floor):** Pure #000000 background.
2.  **Level 1 (Surface):** Glass containers with `backdrop-filter: blur(12px)` and a 1px border at 10% white opacity.
3.  **Level 2 (Overlay):** Navigation bars and modals with `backdrop-filter: blur(24px)` and higher opacity borders.
4.  **Accents:** Background "blobs" of Neon Blue and Deep Purple are placed behind the glass layers at low opacity (10-20%) to create a soft, ambient glow that defines the space without distracting from the content.

## Shapes

The shape language is consistently **Rounded**. We use a 0.5rem (8px) base radius for small elements like buttons and inputs, and 1rem to 1.5rem for larger card containers. This softens the "cyberpunk" edge, making the UI feel more like a premium consumer product (like Linear or Vercel) rather than a raw terminal.

## Components

- **Buttons:** Primary buttons feature a solid Neon Blue to Deep Purple gradient. On hover, apply a `box-shadow` using the primary color with a 20px blur to create a "glowing" effect.
- **Glass Cards:** Cards must have a 1px gradient border (Neon Blue to Deep Purple at 30% opacity). On hover, the border opacity should increase to 100%.
- **Sticky Navigation:** A top-bar with a 1px bottom border and a heavy backdrop blur (`blur(20px)`). Links use Space Grotesk in all-caps.
- **Timeline Elements:** A vertical 2px dashed line in Slate-800. Timeline nodes are glowing Neon Blue circles.
- **Chips/Tags:** Small, pill-shaped elements with a Slate-900 background and a subtle Slate-400 text color.
- **Input Fields:** Darker than the surface glass, using a 1px Slate-800 border that glows Neon Blue on focus.
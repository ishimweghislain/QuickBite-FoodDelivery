---
name: Vivid Velocity
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#37393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#e1bfb5'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#a98a80'
  outline-variant: '#594139'
  surface-tint: '#ffb59d'
  primary: '#ffb59d'
  on-primary: '#5d1900'
  primary-container: '#ff6b35'
  on-primary-container: '#5f1900'
  inverse-primary: '#ab3500'
  secondary: '#c6c4da'
  on-secondary: '#2f2f40'
  secondary-container: '#464557'
  on-secondary-container: '#b5b3c8'
  tertiary: '#78dc77'
  on-tertiary: '#00390a'
  tertiary-container: '#4aad4e'
  on-tertiary-container: '#003a0b'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdbd0'
  primary-fixed-dim: '#ffb59d'
  on-primary-fixed: '#390c00'
  on-primary-fixed-variant: '#832600'
  secondary-fixed: '#e3e0f7'
  secondary-fixed-dim: '#c6c4da'
  on-secondary-fixed: '#1a1a2a'
  on-secondary-fixed-variant: '#464557'
  tertiary-fixed: '#94f990'
  tertiary-fixed-dim: '#78dc77'
  on-tertiary-fixed: '#002204'
  on-tertiary-fixed-variant: '#005313'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  display-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Be Vietnam Pro
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  title-md:
    fontFamily: Be Vietnam Pro
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  container-margin: 20px
  gutter: 12px
---

## Brand & Style

The design system is engineered for a premium food delivery experience that balances high-energy urgency with sophisticated, clean aesthetics. It targets urban professionals and food enthusiasts who value speed without sacrificing the "gourmet" feel of their dining choices.

The visual style is **High-Contrast Modern**, utilizing a deep, immersive background to make content pop. It borrows from **Glassmorphism** for navigational overlays and **Minimalism** for information density. The emotional response is one of excitement and reliability—using vibrant saturation to stimulate appetite while maintaining a structured, professional layout to instill trust in the logistics.

## Colors

This design system utilizes a high-contrast dark-mode foundation to provide a cinematic backdrop for food photography. 

- **Primary (Orange):** Used for calls to action, brand identifiers, and interactive states. It is the "heat" of the application.
- **Background (Dark Navy):** The primary canvas. It reduces eye strain and provides a premium, "night-out" feel.
- **Surface (White):** Specifically reserved for content cards (restaurants, menu items) to ensure maximum legibility and a clean "plate" for food imagery.
- **Success (Green):** Reserved for "Order Delivered," "Payment Successful," and "Fresh" indicators.
- **Warning (Yellow):** Used for "Preparing," "Driver Busy," or "Limited Time" alerts.

## Typography

The design system uses **Be Vietnam Pro** (as a high-quality contemporary alternative to Poppins) to maintain a friendly yet professional tone. The typographic scale prioritizes clear hierarchy for quick scanning of restaurant names and prices.

- **Headlines:** Use heavy weights (Bold/700) with slight negative letter spacing to feel compact and energetic.
- **Body:** Uses a generous line height for readability during movement (e.g., walking while checking order status).
- **Labels:** Uppercase styles are used for utility information like "ESTIMATED TIME" or "CATEGORY" to distinguish them from editorial content.

## Layout & Spacing

This design system follows a **Fluid Grid** model optimized for mobile-first interaction. 

- **Safe Zones:** A 20px horizontal margin is maintained globally to prevent content from hitting screen edges.
- **Vertical Rhythm:** Elements are spaced in multiples of 4px. Use 16px (md) for standard element separation and 24px (lg) for distinct section breaks.
- **Horizontal Scrolling:** Used for categories and "Featured" sections to maximize vertical real estate. Ensure the second card in a horizontal row is partially visible to signal overflow.

## Elevation & Depth

Hierarchy is established through a combination of contrast and depth:

- **Level 0 (Background):** The Dark Navy (#1E1E2E) base.
- **Level 1 (Cards):** Pure White (#FFFFFF) surfaces. These use a "Soft Glow" shadow: `0px 10px 30px rgba(0, 0, 0, 0.15)`. This lifts the food content off the dark background.
- **Level 2 (Floating/Interactive):** Primary Orange elements (buttons) and Navigation Bars. The bottom navigation bar uses a backdrop-blur (Glassmorphism) effect with 20% opacity of the background color to maintain a sense of space.
- **Overlays:** Full-screen modals for "Filters" or "Cart" use a 40% dimmed background to focus attention on the white surface container.

## Shapes

The shape language is defined by **large, friendly radii**. 

- **Container Cards:** Use `rounded-xl` (1.5rem / 24px) to create a soft, premium feel that frames food photography beautifully.
- **Buttons & Inputs:** Use `rounded-lg` (1rem / 16px) for a comfortable touch target that remains consistent with the card language.
- **Search Bars:** Use "Pill-shaped" (Full rounded) to distinguish global actions from content-specific cards.
- **Images:** All food imagery must inherit the border radius of its parent container.

## Components

### Buttons
- **Primary:** Solid Orange (#FF6B35) with White text. Heavy weight, 16px radius.
- **Secondary:** Transparent with an Orange border (2px) or a subtle Navy tint for "Cancel" actions.

### Cards (Restaurant/Food)
- **Style:** White background, 24px radius, soft shadow.
- **Content:** Large image at the top (top-rounded only), followed by 16px padding for text details.
- **Badges:** Success Green (#4CAF50) pill badges for "Free Delivery" or "Top Rated."

### Input Fields
- **Style:** On Navy background, use a semi-transparent white (10% opacity) with a thin 1px border. 
- **Active State:** Border transitions to Primary Orange.

### Navigation
- **Bottom Bar:** Glassmorphic effect with blur (20px). Active icons are Primary Orange; inactive icons are White (60% opacity).

### Chips & Categories
- **Style:** Small 12px rounded containers. Inactive: Dark Navy with white border. Active: Solid Orange.
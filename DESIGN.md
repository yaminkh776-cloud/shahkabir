---
name: Shah Kabir Freshness System
colors:
  surface: '#f8faf8'
  surface-dim: '#d8dad9'
  surface-bright: '#f8faf8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f2'
  surface-container: '#eceeec'
  surface-container-high: '#e6e9e7'
  surface-container-highest: '#e1e3e1'
  on-surface: '#191c1b'
  on-surface-variant: '#42493e'
  inverse-surface: '#2e3130'
  inverse-on-surface: '#eff1ef'
  outline: '#72796e'
  outline-variant: '#c2c9bb'
  surface-tint: '#3b6934'
  primary: '#154212'
  on-primary: '#ffffff'
  primary-container: '#2d5a27'
  on-primary-container: '#9dd090'
  inverse-primary: '#a1d494'
  secondary: '#556158'
  on-secondary: '#ffffff'
  secondary-container: '#d9e6da'
  on-secondary-container: '#5b675e'
  tertiary: '#493517'
  on-tertiary: '#ffffff'
  tertiary-container: '#624c2c'
  on-tertiary-container: '#dcbd95'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#bcf0ae'
  primary-fixed-dim: '#a1d494'
  on-primary-fixed: '#002201'
  on-primary-fixed-variant: '#23501e'
  secondary-fixed: '#d9e6da'
  secondary-fixed-dim: '#bdcabe'
  on-secondary-fixed: '#131e17'
  on-secondary-fixed-variant: '#3e4a41'
  tertiary-fixed: '#feddb3'
  tertiary-fixed-dim: '#e1c299'
  on-tertiary-fixed: '#281801'
  on-tertiary-fixed-variant: '#584324'
  background: '#f8faf8'
  on-background: '#191c1b'
  surface-variant: '#e1e3e1'
typography:
  h1:
    fontFamily: Epilogue
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  h2:
    fontFamily: Epilogue
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  h3:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  body-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.4'
  label-caps:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.05em
  button:
    fontFamily: Be Vietnam Pro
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
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  container-max: 1280px
---

## Brand & Style

The design system for Shah Kabir is anchored in the concept of "The Modern Marketplace." It blends organic warmth with digital precision to evoke a sense of freshness, health, and efficiency. The style is **Modern Minimalism** with a focus on high-quality whitespace and a limited, nature-inspired palette. 

The UI should feel transparent and airy, removing all visual clutter to let the vibrant colors of the produce take center stage. The target audience values quality and speed; thus, the interface avoids decorative flourishes in favor of functional clarity and a trustworthy, professional aesthetic.

## Colors

This color palette is designed to reflect an organic, farm-to-table experience. 
- **Primary Green (#2D5A27):** A deep, leafy green used for key brand moments and primary actions to signal vitality and health.
- **Secondary Mint (#E8F5E9):** A soft, cooling wash used for large background sections or highlight containers.
- **Earthy Tones (#D2B48C & #8B7355):** Beige and soft brown used sparingly for borders, dividers, or secondary tags to ground the design in "the earth."
- **Functional Neutrals:** A crisp white base with a very slight green-tinted neutral for surface depths, ensuring the "clean" feeling is maintained without feeling clinical.

## Typography

The typography strategy pairs **Epilogue** for headings and **Be Vietnam Pro** for body and interface elements. 

Epilogue provides a modern, slightly geometric character that feels premium and editorial, perfect for hero banners and product categories. Be Vietnam Pro is chosen for its exceptional readability and friendly, approachable curves, ensuring that long ingredient lists or checkout forms remain legible and stress-free. All headlines use tighter letter-spacing to appear more cohesive, while labels use uppercase tracking for a systematic, organized feel.

## Layout & Spacing

The design system utilizes a **12-column fixed grid** for desktop, transitioning to a fluid single-column layout for mobile. 

A strict 8pt spacing system (with a 4px half-step for micro-adjustments) governs the rhythm. Whitespace is used aggressively to separate product categories and create a "breathable" shopping experience. Hero banners should always occupy the full width of the container, while product cards are organized in a 4-column (desktop) or 2-column (mobile) grid with a 24px gutter.

## Elevation & Depth

This system avoids heavy shadows to maintain its "clean and minimal" identity. Instead, it uses **Tonal Layering** and **Soft Ambient Shadows**. 

Depth is primarily communicated through subtle shifts in background color (e.g., a white card on a soft beige background). Where shadows are necessary—such as for floating carts or active product cards—they should be highly diffused: `0px 10px 30px rgba(45, 90, 39, 0.05)`. This slight green tint in the shadow keeps the elevation feeling organic rather than synthetic.

## Shapes

The shape language is defined as **Rounded**, utilizing a base 8px (0.5rem) radius for standard elements. This creates a balance between the precision of a modern tech product and the softness of natural shapes found in food and nature. 

- Large containers (Hero banners, large cards) use **16px (1rem)**.
- Standard buttons and input fields use **8px (0.5rem)**.
- Category icons and small tags use a **Full Pill** radius to differentiate them as interactive, clickable elements.

## Components

### Product Cards
Cards feature a high-resolution product image on a white background with a subtle 1px border in soft earth-tone. The 'Add to Cart' button is a primary green icon-button (plus symbol) or a full-width button that appears on hover/focus to minimize visual noise during browsing.

### Category Icons
Icons should be minimalist line drawings with a consistent stroke weight. They are housed within circular backgrounds of the Secondary Mint color. Icons should appear slightly larger than standard UI icons to emphasize the visual nature of food categories.

### Form Elements
Checkout and contact forms use a "Minimal Inset" style. Labels sit above the field in `label-caps`. The input itself has a 1px border in soft brown which thickens and turns primary green upon focus. Success states for validation should use the primary brand green.

### Hero Banners
Banners use high-contrast photography of fresh produce. Typography should be left-aligned on a semi-transparent white wash or a solid earth-toned block to ensure legibility. The primary CTA button in the hero should be Primary Green with white text.

### Navigation & Footer
The header is sticky with a white background and a very thin Earth-tone bottom border. Navigation links use `body-sm` weight and transition to primary green on hover. The footer utilizes a soft beige background with links organized in clean columns, using the `accent_earth` color for secondary info like copyright and legal links.
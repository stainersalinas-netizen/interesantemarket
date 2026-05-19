---
name: Social Marketplace Design System
colors:
  surface: '#f9f9fd'
  surface-dim: '#d9dade'
  surface-bright: '#f9f9fd'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f7'
  surface-container: '#ededf1'
  surface-container-high: '#e8e8ec'
  surface-container-highest: '#e2e2e6'
  on-surface: '#1a1c1f'
  on-surface-variant: '#424754'
  inverse-surface: '#2f3034'
  inverse-on-surface: '#f0f0f4'
  outline: '#727786'
  outline-variant: '#c2c6d6'
  surface-tint: '#0059c8'
  primary: '#004db0'
  on-primary: '#ffffff'
  primary-container: '#0064e0'
  on-primary-container: '#e6ebff'
  inverse-primary: '#afc6ff'
  secondary: '#5c5f61'
  on-secondary: '#ffffff'
  secondary-container: '#e0e3e6'
  on-secondary-container: '#626567'
  tertiary: '#515353'
  on-tertiary: '#ffffff'
  tertiary-container: '#696b6b'
  on-tertiary-container: '#ececec'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d9e2ff'
  primary-fixed-dim: '#afc6ff'
  on-primary-fixed: '#001944'
  on-primary-fixed-variant: '#004299'
  secondary-fixed: '#e0e3e6'
  secondary-fixed-dim: '#c4c7ca'
  on-secondary-fixed: '#191c1e'
  on-secondary-fixed-variant: '#44474a'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#f9f9fd'
  on-background: '#1a1c1f'
  surface-variant: '#e2e2e6'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 17px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  container-max: 1280px
  gutter: 16px
---

## Brand & Style

The design system centers on a "Social Marketplace" aesthetic—a blend of high-utility e-commerce and approachable social networking. The goal is to create a high-trust environment where the interface recedes to let product imagery and community interactions take center stage. 

The style is **Corporate / Modern**, leaning heavily into the clarity and familiarity of modern social platforms. It prioritizes rapid scannability, clear action-oriented hierarchies, and a sense of cleanliness. The UI should evoke a feeling of safety, efficiency, and freshness, making the act of browsing thousands of items feel organized rather than overwhelming.

## Colors

The palette is designed for maximum clarity and brand recognition. 

- **Primary Blue (#0064E0):** Used strictly for primary actions, links, and active states. It represents trust and authority.
- **Surface Layering:** The main application background uses a cool, very light gray (#F0F2F5). Interactive elements, feed items, and content containers are set in pure white (#FFFFFF) to create a clear visual distinction between the "floor" of the app and the "content" layer.
- **Typography:** Deep charcoal (#1C1E21) provides high-contrast legibility for titles, while soft gray (#65676B) is reserved for metadata, secondary descriptions, and icons that don't require immediate attention.
- **Semantic Accents:** Success Green is used for "New" condition tags and "Available" statuses. Warning Amber is used for "Used" condition tags and price drops.

## Typography

This design system utilizes **Inter** for its neutral, highly legible characteristics that excel at both small metadata sizes and large headers. 

Hierarchy is achieved primarily through weight (SemiBold/Bold for titles) and color (Charcoal vs. Soft Gray). For marketplace listings, the price is often treated with the same weight as headlines to ensure it is the first piece of information processed. 

- Use `display-lg` for major category landing pages.
- Use `body-md` as the standard size for listing descriptions and user comments.
- Use `label-md` for badges (New/Used) and navigation tabs.

## Layout & Spacing

The layout is built on a strict **8px grid system**, ensuring consistent vertical and horizontal rhythm. 

- **Desktop:** 12-column fluid grid with a maximum container width of 1280px. Standard gutters are 16px. Marketplace feeds typically use a 4 or 5-column card layout.
- **Tablet:** 8-column grid with 16px margins. Cards reflow to 3 columns.
- **Mobile:** 4-column grid with 12px or 16px side margins. Most content is stacked vertically, or utilizes a 2-column "masonry-lite" grid for product discovery.

Spacing should be "tight but breathable"—use 8px (`sm`) for internal card padding and 16px (`md`) for spacing between distinct sections or cards.

## Elevation & Depth

The design system uses **Ambient Shadows** and **Tonal Layers** to define depth. The primary background (#F0F2F5) acts as the base canvas. 

- **Level 0 (Flat):** Used for the main background.
- **Level 1 (Card):** White surfaces with a very soft, diffused shadow (`0px 2px 4px rgba(0, 0, 0, 0.08)`). This is the standard for product cards and feed items.
- **Level 2 (Active/Hover):** A slightly more pronounced shadow (`0px 4px 12px rgba(0, 0, 0, 0.12)`) to indicate interactivity or focus.
- **Level 3 (Sticky/Overlay):** Used for navigation bars and floating action buttons, featuring a subtle border-bottom (`1px solid #DEE0E1`) rather than a heavy shadow to maintain the clean aesthetic.

## Shapes

The shape language is friendly and modern, utilizing **Rounded (Level 2)** settings. 

- **Standard Components:** Buttons, input fields, and small cards use a **8px** (`rounded`) corner radius.
- **Containers:** Large listing cards and modal dialogs use a **12px** (`rounded-lg`) corner radius.
- **Search Bars:** The primary global search bar should use a **24px** or pill-shaped radius to distinguish it as a core navigational utility.
- **Avatars:** User profiles are always circular (full-round) to maintain the social-network feel.

## Components

### Buttons
- **Primary:** High-contrast Blue (#0064E0) with White text. Bold weight.
- **Secondary:** Light Gray background (#E4E6EB) with Charcoal text for "Message Seller" or "Cancel" actions.
- **Tertiary:** Ghost style (transparent background) for low-emphasis actions like "Share" or "Save for Later".

### Cards
Product cards are the heart of the system. They feature a 1:1 aspect ratio image at the top, followed by a bottom-aligned container with 12px padding. The price should be prominent in `headline-sm`, followed by the item title in `body-md`.

### Input Fields
Inputs use a light gray border (#CED0D4) that shifts to Primary Blue on focus. Labels are placed above the field in `label-sm` with Soft Gray coloring.

### Search Bar
The global search bar is prominent, featuring a light gray background (#F0F2F5) and a magnifying glass icon. It should span the majority of the header on mobile to encourage discovery.

### Chips & Badges
- **Condition Badges:** Small capsules with a light tint of the status color (e.g., light green background with dark green text for "New").
- **Category Chips:** Horizontal scrolling pills used at the top of feeds for quick filtering.
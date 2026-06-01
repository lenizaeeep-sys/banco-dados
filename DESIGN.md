---
name: Precision Data Architecture
colors:
  surface: '#051424'
  surface-dim: '#051424'
  surface-bright: '#2c3a4c'
  surface-container-lowest: '#010f1f'
  surface-container-low: '#0d1c2d'
  surface-container: '#122131'
  surface-container-high: '#1c2b3c'
  surface-container-highest: '#273647'
  on-surface: '#d4e4fa'
  on-surface-variant: '#c6c6cd'
  inverse-surface: '#d4e4fa'
  inverse-on-surface: '#233143'
  outline: '#909097'
  outline-variant: '#45464d'
  surface-tint: '#bec6e0'
  primary: '#bec6e0'
  on-primary: '#283044'
  primary-container: '#0f172a'
  on-primary-container: '#798098'
  inverse-primary: '#565e74'
  secondary: '#4cd7f6'
  on-secondary: '#003640'
  secondary-container: '#03b5d3'
  on-secondary-container: '#00424e'
  tertiary: '#b9c7e0'
  on-tertiary: '#233144'
  tertiary-container: '#09182a'
  on-tertiary-container: '#738298'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#acedff'
  secondary-fixed-dim: '#4cd7f6'
  on-secondary-fixed: '#001f26'
  on-secondary-fixed-variant: '#004e5c'
  tertiary-fixed: '#d5e3fd'
  tertiary-fixed-dim: '#b9c7e0'
  on-tertiary-fixed: '#0d1c2f'
  on-tertiary-fixed-variant: '#3a485c'
  background: '#051424'
  on-background: '#d4e4fa'
  surface-variant: '#273647'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.02em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  gutter: 20px
  margin-mobile: 16px
  margin-desktop: 32px
---

## Brand & Style
The design system is engineered for high-performance database management and technical infrastructure. The brand personality is **authoritative, surgical, and resilient**. It avoids unnecessary ornamentation in favor of clarity and information density, signaling to users that the platform is a robust tool for serious engineering tasks.

The visual style is **Corporate Modern with a Technical Edge**. It utilizes a sophisticated dark-mode-first approach to reduce eye strain during long sessions of data analysis. The aesthetic relies on precise alignment, subtle geometric accents, and a clear visual hierarchy that prioritizes data legibility above all else.

## Colors
The palette is rooted in deep obsidian and slate tones to provide a stable, low-distraction environment. 

- **Primary (#0f172a):** Used for the deepest surface levels, sidebars, and primary backgrounds.
- **Secondary (#06b6d4):** A vibrant cyan reserved for high-value actions, active states, and data visualizations. It serves as the "pulse" of the interface.
- **Tertiary (#334155):** Used for borders, inactive tabs, and secondary UI elements to provide subtle structure.
- **Neutrals:** A range of Slate grays (from #f8fafc to #0f172a) ensures that text contrast meets AA accessibility standards while maintaining a cohesive "cool" temperature across the interface.

## Typography
This design system employs **Inter** for all UI and prose elements due to its exceptional legibility at small sizes and its neutral, systematic character. To reinforce the technical nature of the product, **JetBrains Mono** is used for labels, code snippets, and metadata—providing a distinct visual shorthand for "technical data."

Headlines use tighter letter-spacing and heavier weights to feel grounded and impactful. Body text is optimized for long-form reading of logs and documentation, while monospaced labels are used for status chips and table headers to ensure characters align vertically for better scanning.

## Layout & Spacing
The layout follows a **Rigid Grid System** based on a 4px baseline to ensure precision. 

- **Desktop:** A 12-column fluid grid with 20px gutters. Content is often organized into functional "panes" (e.g., Left Navigation, Center Content, Right Inspector).
- **Density:** The design system prioritizes "Compact" density for data-rich views and "Default" density for settings and marketing pages.
- **Breakpoints:** 
    - Mobile (< 640px): Single column, full-width cards.
    - Tablet (640px - 1024px): 8-column grid, collapsible sidebars.
    - Desktop (> 1024px): 12-column grid, permanent sidebar navigation.

## Elevation & Depth
Depth is conveyed through **Tonal Layering** rather than traditional heavy shadows. In a dark environment, elevation is achieved by lightening the surface color of the element.

- **Level 0 (Background):** #0f172a — The lowest layer.
- **Level 1 (Cards/Panels):** #1e293b — Slightly elevated above the background.
- **Level 2 (Popovers/Modals):** #334155 — The highest surface level.
- **Glows:** Subtle, low-opacity cyan (#06b6d4) outer glows (blur: 15px, opacity: 10%) are used exclusively for active states or critical system alerts to draw immediate visual focus without breaking the flat architectural feel.
- **Borders:** Every card and container uses a 1px solid border (#334155) to provide definition against the dark background.

## Shapes
The shape language is **Soft and Structural**. A 0.25rem (4px) base radius is applied to standard UI elements like buttons and input fields, communicating a "precision-milled" feel. 

Larger containers like cards use 0.5rem (8px) to soften the overall interface, while interactive chips and tags remain slightly more angular to maintain the technical aesthetic. Avoid pill-shaped buttons; use rectangular forms with the defined corner radii to maintain the professional, engineered look.

## Components
- **Buttons:** Primary buttons use a solid Cyan (#06b6d4) fill with dark text. Secondary buttons use a ghost style with a Slate border and white text.
- **Data Tables:** Headers are JetBrains Mono, uppercase, with a #334155 bottom border. Rows use zebra-striping on hover to help the eye track across large datasets.
- **Navigation:** A vertical sidebar on the left with a semi-transparent background. Active states are indicated by a 2px Cyan vertical bar on the left edge of the menu item.
- **Input Fields:** Darker than the card surface (#0f172a) with a subtle 1px border. Focus states transition the border color to Cyan.
- **Status Indicators:** Use small, high-saturation circular dots (Green for 'Healthy', Amber for 'Warning', Red for 'Critical') accompanied by monospaced labels.
- **Code Blocks:** Encapsulated in Level 2 surfaces with syntax highlighting that utilizes the Cyan accent and complementary neon purples/pinks.
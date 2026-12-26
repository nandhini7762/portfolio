---
name: Kinetic Lab / Cyber-Precision
colors:
  surface: '#12131a'
  surface-dim: '#12131a'
  surface-bright: '#383941'
  surface-container-lowest: '#0d0e15'
  surface-container-low: '#1a1b22'
  surface-container: '#1e1f26'
  surface-container-high: '#292931'
  surface-container-highest: '#33343c'
  on-surface: '#e3e1ec'
  on-surface-variant: '#c3c9af'
  inverse-surface: '#e3e1ec'
  inverse-on-surface: '#2f3038'
  outline: '#8d937b'
  outline-variant: '#434935'
  surface-tint: '#a1d80e'
  primary: '#ffffff'
  on-primary: '#253500'
  primary-container: '#bcf537'
  on-primary-container: '#506e00'
  inverse-primary: '#4b6700'
  secondary: '#9ddf2e'
  on-secondary: '#213600'
  secondary-container: '#83c300'
  on-secondary-container: '#304b00'
  tertiary: '#ffffff'
  on-tertiary: '#303033'
  tertiary-container: '#e4e1e5'
  on-tertiary-container: '#656467'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#bcf537'
  primary-fixed-dim: '#a1d80e'
  on-primary-fixed: '#141f00'
  on-primary-fixed-variant: '#384e00'
  secondary-fixed: '#b2f746'
  secondary-fixed-dim: '#98da27'
  on-secondary-fixed: '#121f00'
  on-secondary-fixed-variant: '#334f00'
  tertiary-fixed: '#e4e1e5'
  tertiary-fixed-dim: '#c8c6c9'
  on-tertiary-fixed: '#1b1b1e'
  on-tertiary-fixed-variant: '#47464a'
  background: '#12131a'
  on-background: '#e3e1ec'
  surface-variant: '#33343c'
typography:
  display-hero:
    fontFamily: Space Grotesk
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.03em
  display-hero-mobile:
    fontFamily: Space Grotesk
    fontSize: 38px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-xl:
    fontFamily: Space Grotesk
    fontSize: 44px
    fontWeight: '600'
    lineHeight: 52px
    letterSpacing: -0.025em
  headline-xl-mobile:
    fontFamily: Space Grotesk
    fontSize: 30px
    fontWeight: '600'
    lineHeight: 38px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 30px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 20px
  label-code:
    fontFamily: Space Grotesk
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.06em
  label-sm:
    fontFamily: Space Grotesk
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.08em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 3rem
  margin-mobile: 1.25rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system establishes a high-performance, futuristic portfolio aesthetic tailored for a Software QA & R&D specialist. It balances scientific rigor with avant-garde engineering prestige. The visual language conveys methodical execution, deep system observability, and high-velocity shipping.

Drawing inspiration from technical HUDs, aerospace telemetry interfaces, and luxury modern tech styling, the aesthetic centers around:
- **Atmospheric Depth:** True deep-space black canvases punctuated by subtle, calibrated charcoal card tiers.
- **Electric Telemetry:** Vibrant neon electric lime accents functioning as targeted focal points and state indicators rather than overwhelming washes.
- **Glass & Micro-Structure:** Translucent backing panels with razor-thin 1px border highlights, creating layered modularity without visual weight.
- **Data-Dense Micro-Interactions:** Technical badges, monospace telemetry labels, and quantified performance indicators that celebrate verification, test automation, and code confidence.

## Colors

The palette operates in strict dark-mode-first hierarchy, leveraging luminous phosphor-lime wavelengths set against void-level blacks.

### Color Roles & Hierarchy
- **Canvas Base (`#0A0A0A`):** The foundational substrate across all viewports.
- **Primary Accent (`#C5FF41`):** Electric Lime. Used exclusively for high-priority interactive states, key performance metric callouts, active state indicators, and primary CTA triggers.
- **Secondary Accent (`#A3E635`):** Calibrated Leaf Lime. Deployed for subtle state changes, verified pass states, and secondary interactive telemetry.
- **Surface Foundations:**
  - `Surface 1 (#121214)`: Primary cards, modular display plates, sticky navigation rails.
  - `Surface 2 (#18181B)`: Elevated interactive cards, flyouts, code snippets, and active chip containers.
- **Borders & Micro-Structure:**
  - Subtle Structural Borders: `#27272A`
  - Active / Hover Radiance Borders: `rgba(197, 255, 65, 0.35)`
- **Typography & Glyphs:**
  - High Contrast / Headings: `#F4F4F5` (Zinc 100)
  - Primary Body & Metadata: `#A1A1AA` (Zinc 400)
  - Secondary Detail & Labels: `#71717A` (Zinc 500)

## Typography

The typographic system contrasts the structural, geometric presence of Space Grotesk with the utilitarian legibility of Inter.

- **Headlines & Display:** Space Grotesk delivers an industrial, aerospace-inspired edge. Set with tight tracking to anchor case study titles, impact numbers, and section headers.
- **Narrative & Technical Body:** Inter provides neutral clarity for complex QA documentation, test automation workflow writeups, and technical research digests.
- **Telemetry & Labels:** Monospaced, uppercase micro-labels utilize Space Grotesk with widened letter spacing (`+0.06em` to `+0.08em`) to mirror developer terminal output and lab instruments.

## Layout & Spacing

Layouts adhere to an 8pt architectural rhythm, deploying a 12-column responsive fluid grid designed to surface rich data dashboards alongside long-form research narratives.

### Grid & Breakpoints
- **Desktop (>= 1200px):** 12-column grid, max content width `1280px`, `gutter: 1.5rem`, `margin: 3rem`. Permits split architectural layouts (e.g., 5-column sticky bio/index paired with 7-column scrollable research logs).
- **Tablet (768px – 1199px):** 8-column grid, `gutter: 1.25rem`, `margin: 2rem`. Secondary cards reflow into 2-up grids.
- **Mobile (< 768px):** 4-column grid, `gutter: 1rem`, `margin: 1.25rem`. Layout collapses into a single vertical technical stream with persistent pinned telemetry.

### Spacing Intent
- `space-xs` (4px) & `space-sm` (8px): Micro-spacing within badges, tag icons, and metrics value-to-unit pairs.
- `space-md` (16px): Internal padding for compact modular chips, button horizontal padding, and stack intervals.
- `space-lg` (24px): Standard internal padding for cards and technical insight panels.
- `space-xl` (40px): Section breaks, headline-to-content separation, and major block clustering.

## Elevation & Depth

Visual hierarchy does not use simulated drop shadows or skeuomorphic bevels. Instead, elevation relies on **tonal layered glassmorphism, surface translucency, and edge illumination**.

### Atmospheric Stacking
- **Floor Level (`#0A0A0A`):** The non-reflective canvas. Subtle radial noise or 2% opacity technical dot grids may exist here.
- **Level 1 (Card & Module Layer):** Background `#121214` rendered at 80% opacity with `backdrop-filter: blur(16px)`. Border is a crisp `1px solid #27272A`.
- **Level 2 (Interactive & Active Focus):** Background `#18181B` rendered at 90% opacity with `backdrop-filter: blur(24px)`. Border shifts to `1px solid rgba(197, 255, 65, 0.4)` upon focus or hover, accompanied by an ultra-diffused atmospheric glow: `0 0 24px -4px rgba(197, 255, 65, 0.12)`.
- **Level 3 (Floating HUD / Pinned Controls):** Background `rgba(18, 18, 20, 0.85)` with `backdrop-filter: blur(20px)`, top-lit edge border using `rgba(244, 244, 245, 0.12)`.

## Shapes

The design system adopts a **Soft (Level 1)** geometric language. Radii remain measured and disciplined (4px base, 8px for cards, 12px for modal surfaces) to maintain the aesthetic of professional hardware consoles, chip packaging, and diagnostic instrument viewports. Full pills are reserved solely for terminal micro-badges and status beads.

## Components

### Buttons
- **Primary CTA:** Background `#C5FF41`, foreground `#0A0A0A`, font `Space Grotesk` 14px bold uppercase. 4px rounded corner (`rounded-sm`). Padding: 12px 24px. Micro-glow hover: box-shadow `0 0 20px rgba(197, 255, 65, 0.35)`.
- **Secondary / Ghost Action:** Translucent fill `rgba(39, 39, 42, 0.4)`, text `#F4F4F5`, 1px border `#27272A`. Hover: border `#C5FF41`, text `#C5FF41`.

### Micro-Badges & Telemetry Chips
- Compact, uppercase status trackers. Background `rgba(24, 24, 27, 0.9)`, border `1px solid #27272A`, text `Space Grotesk` 11px.
- Verified test/automation tags feature a trailing pulse dot: 6px circular indicator filled with `#C5FF41` carrying a radiating soft ping animation.

### Metrics Counters (QA & R&D Display)
- Display units for test velocity, coverage percentages, and bug reduction ratios.
- Numeric value rendered in `headline-xl` (Space Grotesk) colored in `#F4F4F5`, with the metric unit/multiplier (e.g., `%`, `ms`, `k+`) styled in `#C5FF41`. Sub-label rendered in `label-sm` with `#71717A`.

### Document & Artifact Action Badges
- Used for test suites, QA documentation links, whitepapers, and GitHub repository links.
- Sleek interactive tags featuring an icon prefix (terminal, code-branch, or sheet), uppercase title, and an angled arrow (`↗`). Hover initiates a horizontal 2px transform and color switch to `#C5FF41`.

### Cards & Case Studies
- Multi-layered layout: header metadata rail (timestamp + status chip), followed by project title, technical stack badges, narrative impact body, and interactive artifacts.
- Baseline 1px border `#27272A` transitions on hover to high-spec `#A3E635` edge accent with a slight background luminance step.

### Form Inputs & Query Fields
- Base background `#121214`, border `1px solid #27272A`, text `#F4F4F5`, placeholder text `#71717A`. 
- Focus state activates a distinct 1px outline in `#C5FF41` with zero fuzzy focus rings, honoring geometric precision.
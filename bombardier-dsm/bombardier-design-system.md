# Bombardier Design System
## Figma Token & Component Specification
**Version:** 1.0  
**Project:** Bombardier.com Global Website Redesign  
**Status:** Ready for Figma implementation

---

## 1. Design Principles

| Principle | Application |
|-----------|-------------|
| **Sharp** | Zero border-radius on all interactive elements — buttons, inputs, cards, modals |
| **Restrained** | No gradients, no drop shadows on UI elements, no decorative effects |
| **Light-weight type** | Headlines always weight 300. Never bold a hero heading |
| **Full-bleed imagery** | Aircraft never cropped at wingtips. Prefer sky or hangar context |
| **Deliberate motion** | Deceleration-first easing. Nothing bounces |

---

## 2. Color Tokens

### 2.1 Primitive Colors

Define these as Figma color styles (local styles → color).

```
// Neutrals — Core
color/black/primary          #12110F
color/black/charcoal         #1B1D20
color/black/graphite         #2F343A

// Neutrals — Light
color/stone/background       #F3EFE7
color/stone/soft             #DDD4C8

// Accent — Warm
color/accent/brown           #6A4A33
color/accent/brown-dark      #3A2E25

// Neutral — Mid
color/gray/cool              #7B828A

// Semantic — Regional
color/red/deep               #5A2029
color/teal/deep              #033848
```

### 2.2 Semantic Aliases

Map these to the primitives above. Use aliases in all components — never raw hex values.

```
// Backgrounds
bg/page                      → color/stone/background     (#F3EFE7)
bg/section-dark              → color/black/charcoal        (#1B1D20)
bg/section-mid               → color/black/graphite        (#2F343A)
bg/surface                   → #FFFFFF
bg/surface-warm              → color/stone/background      (#F3EFE7)

// Text
text/primary                 → color/black/primary         (#12110F)
text/body                    → color/black/graphite        (#2F343A)
text/muted                   → color/gray/cool             (#7B828A)
text/on-dark                 → color/stone/background      (#F3EFE7)
text/on-dark-muted           → color/gray/cool             (#7B828A)
text/accent                  → color/accent/brown          (#6A4A33)

// Borders
border/default               → color/stone/soft            (#DDD4C8)
border/strong                → color/black/graphite        (#2F343A)
border/accent                → color/accent/brown          (#6A4A33)

// Interactive
interactive/primary-bg       → color/black/primary         (#12110F)
interactive/primary-text     → color/stone/background      (#F3EFE7)
interactive/accent-bg        → color/accent/brown          (#6A4A33)
interactive/accent-text      → color/stone/background      (#F3EFE7)
interactive/focus            → color/accent/brown          (#6A4A33)

// Status / Regional accents (contextual use only)
status/alert                 → color/red/deep              (#5A2029)
status/info                  → color/teal/deep             (#033848)
```

### 2.3 Color Usage Rules

- `bg/page` (#F3EFE7) is the default page background — never pure white at page level
- `bg/section-dark` (#1B1D20) for hero blocks, spec sections, CTA modules
- Deep Teal (#033848) is available **site-wide** — suitable for CTAs, section backgrounds, and interactive highlights
- Deep Red (#5A2029) is **alert and error states only** — regional campaign use TBD, do not deploy until confirmed
- Warm accent (#6A4A33) remains the primary interactive and link color across all contexts

---

## 3. Typography Tokens

### 3.1 Font Families

```
font/display       Trust
font/body          Inter
font/mono          System monospace (code/specs only)
```

> **Implementation note:** Trust for all display and heading styles. Inter for all body and UI text. Both must be installed in Figma before running tokens.

### 3.2 Type Scale

Create as Figma text styles.

```
// Display
type/display/hero
  size: 64px | weight: 300 | line-height: 1.05 | letter-spacing: -0.03em
  usage: Hero headlines, full-bleed landing sections

type/display/large
  size: 52px | weight: 300 | line-height: 1.1 | letter-spacing: -0.03em
  usage: Major section headers

// Headings
type/heading/h1
  size: 36px | weight: 300 | line-height: 1.15 | letter-spacing: -0.02em
  usage: Page titles, product names

type/heading/h2
  size: 24px | weight: 400 | line-height: 1.3 | letter-spacing: -0.01em
  usage: Section titles

type/heading/h3
  size: 18px | weight: 500 | line-height: 1.4 | letter-spacing: 0
  usage: Sub-section titles, card headers

// Body
type/body/large
  size: 18px | weight: 400 | line-height: 1.7 | letter-spacing: 0
  usage: Lead paragraphs, editorial body

type/body/default
  size: 15px | weight: 400 | line-height: 1.65 | letter-spacing: 0
  usage: Standard body copy

type/body/small
  size: 13px | weight: 400 | line-height: 1.6 | letter-spacing: 0
  usage: Captions, meta text, footnotes

// UI
type/ui/label
  size: 11px | weight: 500 | line-height: 1.4 | letter-spacing: 0.1em | transform: uppercase
  usage: Form labels, section eyebrows, taxonomy tags

type/ui/button
  size: 13px | weight: 500 | line-height: 1 | letter-spacing: 0.06em | transform: uppercase
  usage: All button text

type/ui/nav
  size: 12px | weight: 400 | line-height: 1 | letter-spacing: 0.08em | transform: uppercase
  usage: Navigation items

// Data
type/data/stat
  size: 48px | weight: 300 | line-height: 1 | letter-spacing: -0.04em
  usage: Large numbers, KPIs, aircraft specs

type/data/stat-unit
  size: 14px | weight: 400 | line-height: 1 | letter-spacing: 0
  usage: Units accompanying stat values (nm, hrs, lbs)
```

### 3.3 Typography Rules

- Headlines: always weight 300. No exceptions at display/h1/h2 level
- Weight 500 is reserved for UI labels, button text, h3, and data emphasis only
- Never use weight 600 or 700
- Sentence case everywhere — no title case in body, no all-caps except `type/ui/label` and `type/ui/button`

---

## 4. Spacing & Grid Tokens

### 4.1 Base Spacing Scale

```
space/1    4px
space/2    8px
space/3    12px
space/4    16px
space/6    24px
space/8    32px
space/12   48px
space/16   64px
space/24   96px
space/32   128px
```

### 4.2 Layout Grid

```
// Desktop (1280px+)
columns:      12
gutter:       24px
margin:       80px
max-width:    1280px

// Tablet (768–1279px)
columns:      8
gutter:       20px
margin:       40px

// Mobile (< 768px)
columns:      4
gutter:       16px
margin:       20px
```

### 4.3 Section Padding

```
section/padding-vertical/desktop   80px (space/20)
section/padding-vertical/mobile    48px (space/12)
section/padding-vertical/tight     48px desktop / 32px mobile
```

---

## 5. Border & Radius Tokens

```
// Border radius — ALL ZERO
radius/none        0px    ← default for ALL UI elements
radius/image       4px    ← image containers only, never UI

// Border widths
border/hairline    0.5px  ← default card/surface borders
border/default     1px    ← input fields, secondary buttons
border/accent      2px    ← featured card highlight only

// Border styles
border/color/default    → border/default  (#DDD4C8)
border/color/strong     → border/strong   (#2F343A)
border/color/accent     → border/accent   (#6A4A33)
```

---

## 6. Elevation & Effects

```
// No drop shadows on UI elements
// No gradients on UI elements
// No blur effects

// Exception: Photography overlays
overlay/dark/light    rgba(18, 17, 15, 0.3)   ← image text legibility
overlay/dark/medium   rgba(18, 17, 15, 0.55)  ← hero overlay
overlay/dark/heavy    rgba(18, 17, 15, 0.75)  ← full dark treatment
```

---

## 7. Motion Tokens

```
// Durations
motion/duration/fast       150ms   ← hover states, micro-interactions
motion/duration/default    250ms   ← button transitions, reveals
motion/duration/slow       400ms   ← page transitions, modals

// Easing
motion/ease/default        cubic-bezier(0.25, 0, 0, 1)   ← all standard transitions
motion/ease/out            ease-out                       ← scroll reveals, entrances
motion/ease/in-out         ease-in-out                    ← modal open/close

// Scroll reveal
motion/reveal/translate    translateY(24px → 0)
motion/reveal/opacity      0 → 1
motion/reveal/stagger      80ms per element
motion/reveal/duration     400ms

// Parallax (hero sections only)
motion/parallax/ratio      0.15   ← 15% of scroll delta
```

---

## 8. Components

### 8.1 Button

Create as a Figma component with variants.

**Variants:**
- `variant`: primary | secondary | accent | cta | ghost
- `size`: sm | md | lg
- `state`: default | hover | active | disabled

```
// Primary
background:        interactive/primary-bg    (#12110F)
color:             interactive/primary-text  (#F3EFE7)
border:            none
border-radius:     0px
padding (md):      10px 24px
padding (sm):      8px 18px
padding (lg):      14px 32px
font-style:        type/ui/button
hover-bg:          color/black/graphite      (#2F343A)
transition:        background motion/duration/fast motion/ease/default

// Secondary
background:        transparent
color:             text/primary              (#12110F)
border:            1px solid text/primary    (#12110F)
border-radius:     0px
hover-bg:          bg/surface-warm           (#F3EFE7)

// Accent
background:        interactive/accent-bg     (#6A4A33)
color:             interactive/accent-text   (#F3EFE7)
border:            none
border-radius:     0px
hover-bg:          color/accent/brown-dark   (#3A2E25)

// CTA (uppercase emphasis)
background:        color/teal/deep           (#033848)
color:             color/stone/background    (#F3EFE7)
border:            none
border-radius:     0px
letter-spacing:    0.08em
padding (md):      12px 32px
font-style:        type/ui/button

// Ghost (text link style)
background:        transparent
color:             text/accent               (#6A4A33)
border:            none
text-decoration:   underline
text-underline-offset: 3px
```

---

### 8.2 Navigation Bar

```
background:        transparent (on load) → #FFFFFF (on scroll)
height:            60px
padding:           0 80px (desktop)
position:          sticky, top: 0
z-index:           100
border-bottom:     0.5px solid border/default (#DDD4C8) — appears with white bg on scroll
transition:        background motion/duration/default motion/ease/default

// Logo
font-style:        type/heading/h2 variant
color:             text/primary (#12110F)

// Nav links
font-style:        type/ui/nav
color:             text/muted   (#7B828A)
hover-color:       text/primary (#12110F)
gap between items: space/6 (24px)

// Mobile nav
pattern:           hamburger → full-screen overlay
overlay-bg:        #FFFFFF
overlay-links:     type/heading/h1, text/primary, stacked with space/8 (32px) gap

// CTA button in nav
variant:           primary
background:        text/primary (#12110F)
color:             text/on-dark (#F3EFE7)
padding:           7px 18px
```

---

### 8.3 Input Field

```
height:            48px
padding:           12px 16px
border:            1px solid border/default  (#DDD4C8)
border-radius:     0px
background:        bg/surface               (#FFFFFF)
font-style:        type/body/default
color:             text/primary             (#12110F)
placeholder-color: text/muted               (#7B828A)

focus:
  border-color:    interactive/focus         (#6A4A33)
  outline:         none

label:
  font-style:      type/ui/label
  color:           text/muted               (#7B828A)
  margin-bottom:   space/2 (6px)

// Select — inherits input styles
// add right-padding: 40px for chevron icon
```

---

### 8.4 Card — Aircraft

```
background:        color/black/primary       (#12110F)
border-radius:     0px
padding:           24px
min-height:        200px
border-top:        2px solid border/accent   (#6A4A33)

// Eyebrow label
font-style:        type/ui/label
color:             text/muted                (#7B828A)

// Model name
font-style:        type/display/large (scaled to 22–28px)
color:             text/on-dark              (#F3EFE7)
weight:            300

// Range / sub-info
font-style:        type/body/small
color:             text/on-dark-muted        (#7B828A)
margin-top:        auto (push to bottom)
```

---

### 8.5 Card — Stat

```
background:        bg/surface-warm           (#F3EFE7)
border:            0.5px solid border/default (#DDD4C8)
border-radius:     0px
padding:           20px

// Label
font-style:        type/ui/label
color:             text/muted                (#7B828A)

// Value
font-style:        type/data/stat
color:             text/primary              (#12110F)

// Unit
font-style:        type/data/stat-unit
color:             text/muted                (#7B828A)
```

---

### 8.6 Card — Editorial

```
background:        bg/surface                (#FFFFFF)
border:            0.5px solid border/default (#DDD4C8)
border-radius:     0px

// Image area
aspect-ratio:      16/9 or 3/2
border-radius:     0px
overflow:          hidden

// Body
padding:           16px

// Category
font-style:        type/ui/label
color:             text/accent               (#6A4A33)
margin-bottom:     space/2 (6px)

// Title
font-style:        type/heading/h3
color:             text/primary              (#12110F)
margin-bottom:     space/2 (8px)

// Meta
font-style:        type/body/small
color:             text/muted                (#7B828A)
```

---

### 8.7 Tag / Badge

```
border-radius:     0px
font-style:        type/ui/label
padding:           4px 12px

// Primary
background:        text/primary              (#12110F)
color:             text/on-dark              (#F3EFE7)

// Secondary
background:        border/default            (#DDD4C8)
color:             color/accent/brown-dark   (#3A2E25)

// Accent
background:        rgba(106, 74, 51, 0.12)
color:             text/accent               (#6A4A33)
border:            1px solid rgba(106, 74, 51, 0.3)

// Teal (defense / services)
background:        rgba(3, 56, 72, 0.10)
color:             color/teal/deep           (#033848)
border:            1px solid rgba(3, 56, 72, 0.3)

// Outline
background:        transparent
color:             text/muted                (#7B828A)
border:            1px solid border/default  (#DDD4C8)
```

---

### 8.8 Form — Lead Capture

```
container:
  background:      bg/surface-warm           (#F3EFE7)
  border:          0.5px solid border/default
  border-radius:   0px
  padding:         24px

heading:
  font-style:      type/heading/h2
  color:           text/primary

sub-copy:
  font-style:      type/body/small
  color:           text/muted
  margin-bottom:   space/5 (20px)

// Inputs follow 8.3 spec
// Submit button: full-width, primary variant, padding 14px
// Legal copy: type/body/small, text/muted, centered
```

---

## 9. Layout Patterns

### 9.1 Hero Section

```
min-height:        100vh (desktop) | 80vh (mobile)
background:        bg/section-dark (#1B1D20) or full-bleed photography
padding:           section/padding-vertical + nav-height offset

// Eyebrow
font-style:        type/ui/label
color:             text/accent    (#6A4A33)
margin-bottom:     space/3 (12px)

// Headline
font-style:        type/display/hero
color:             text/on-dark   (#F3EFE7)
max-width:         640px
margin-bottom:     space/5 (20px)

// Sub-copy
font-style:        type/body/large
color:             text/on-dark-muted (#7B828A)
max-width:         480px
margin-bottom:     space/8 (32px)

// CTA row
display:           flex
gap:               space/3 (12px)
align-items:       center
```

### 9.2 Section — Light / Dark Toggle

```
// Light section
background:        bg/page (#F3EFE7)
padding:           section/padding-vertical

// Dark section
background:        bg/section-dark (#1B1D20)
padding:           section/padding-vertical
// Use text/on-dark and text/on-dark-muted for all text
```

### 9.3 Spec / Data Table (Pre-owned listing)

```
container:
  background:      color/black/primary (#12110F)
  border-radius:   0px
  padding:         24px

row:
  display:         flex
  justify-content: space-between
  padding:         8px 0
  border-bottom:   0.5px solid rgba(243, 239, 231, 0.08)

key:
  font-style:      type/body/small
  color:           text/muted (#7B828A)

value:
  font-style:      type/body/small
  color:           text/on-dark (#F3EFE7)
  font-weight:     500
```

---

## 10. Iconography

- Style: line icons, 1.5px stroke, square caps, no fill
- Size: 16px (UI inline), 24px (feature icons), 40px (decorative)
- Color: inherits from context — never hardcoded
- Grid: 24×24 base grid, 2px safe margin
- Corner style: sharp (0px radius on icon corners)
- Preferred library: Phosphor Icons (regular weight) or custom

---

## 11. Accessibility Requirements

Per RFP: WCAG 2.2 Level AA minimum.

```
// Contrast minimums
text/body on bg/page:           4.5:1 minimum
type/ui/label on bg/page:       4.5:1 minimum  ← verify #7B828A at 11px
text/on-dark on bg/section-dark: 4.5:1 minimum
interactive focus ring:         3:1 against adjacent colors

// Focus visible
All interactive elements require visible focus state
Default: 2px solid interactive/focus (#6A4A33), offset 2px

// Touch targets (mobile)
Minimum: 44×44px for all interactive elements

// Motion
Respect prefers-reduced-motion — disable parallax and scroll reveals
```

> **Risk to verify early:** `text/muted` (#7B828A) on `bg/page` (#F3EFE7) at 11px (type/ui/label) — confirm contrast ratio passes 4.5:1 before locking tokens.

---

## 12. Figma File Structure (Recommended)

```
📁 Bombardier Design System
├── 📄 _Tokens
│   ├── Color primitives
│   ├── Color aliases
│   ├── Typography
│   ├── Spacing
│   └── Motion
├── 📄 Components
│   ├── Buttons (all variants + states)
│   ├── Inputs (text, select, textarea)
│   ├── Navigation
│   ├── Cards (aircraft, stat, editorial)
│   ├── Tags / Badges
│   └── Forms
├── 📄 Patterns
│   ├── Hero sections
│   ├── Section — light
│   ├── Section — dark
│   ├── Spec tables
│   └── Lead capture modules
└── 📄 Page Templates
    ├── Homepage
    ├── Aircraft product page
    ├── Pre-owned listing
    └── Campaign landing page
```

---

## 13. Open Decisions (Resolve Before Full Build)

| Decision | Status | Notes |
|----------|--------|-------|
| Display typeface | ✅ Trust | Confirmed, installed in Figma |
| Body typeface | ✅ Inter | Confirmed |
| Teal (#033848) scope | ✅ Site-wide | CTAs, sections, interactive highlights |
| Red (#5A2029) scope | ✅ Alerts only | Regional campaign use TBD — do not deploy until confirmed |
| Nav behavior | ✅ Transparent → white on scroll | White nav only, no dark variant |
| Mobile nav pattern | ✅ Hamburger | Full-screen white overlay |
| Image aspect ratios | ⏳ Placeholder | Lock when photography art direction begins |

---

*Bombardier Design System v1.0 — April 2026*  
*For use with Figma Variables (native tokens) or third-party token plugins (Tokens Studio / Style Dictionary)*

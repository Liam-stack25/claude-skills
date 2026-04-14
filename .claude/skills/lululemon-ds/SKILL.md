# Lululemon Design System — Token Reference

**Source:** shop.lululemon.com/en-ca (visual extraction, April 2026)
**Use case:** Demo DSM build in Figma via Claude Code + Figma MCP
**Companion skills:** Always reference `figma-use` for all canvas operations.

---

## 1. Color Tokens

### Primitive Palette
| Token | Hex | Notes |
|---|---|---|
| `color/white` | `#FFFFFF` | Page background, nav fill |
| `color/black` | `#000000` | Primary text, filled CTA |
| `color/gray-100` | `#F2F2F2` | Product card bg, surface fills |
| `color/gray-200` | `#E5E5E5` | Dividers, borders |
| `color/gray-500` | `#767676` | Secondary text, metadata |
| `color/red-promo` | `#CC0000` | Promo nav accent only — do not use elsewhere |

### Semantic Tokens
| Token | Maps to | Usage |
|---|---|---|
| `color/bg-page` | `color/white` | Page-level background |
| `color/bg-surface` | `color/gray-100` | Cards, image placeholders |
| `color/text-primary` | `color/black` | Body, headings, labels |
| `color/text-secondary` | `color/gray-500` | Captions, metadata, secondary UI |
| `color/text-on-dark` | `color/white` | Text on hero images or black fills |
| `color/text-promo` | `color/red-promo` | Promotional nav label only |
| `color/border` | `color/gray-200` | All UI borders |
| `color/cta-fill` | `color/black` | Primary button fill |
| `color/cta-text` | `color/white` | Primary button label |
| `color/cta-fill-ghost` | `transparent` | Ghost button fill |
| `color/cta-text-ghost` | `color/black` | Ghost button label |
| `color/cta-border-ghost` | `color/black` | Ghost button border |
| `color/image-fill` | `color/gray-100` | Placeholder behind product images |

---

## 2. Typography Tokens

### Font Families
| Token | Value | Notes |
|---|---|---|
| `font/primary` | `"Lato", sans-serif` | Used for all type — differentiation is weight + size only |

> Lululemon uses a single typeface system. There is no display/body split — hierarchy is achieved
> through weight (300 light → 600 semibold) and scale.
> Verify `font-family` in browser DevTools before committing — Lato is visually consistent
> but unconfirmed from screenshots alone.

### Type Styles
| Token | Size | Weight | Line Height | Letter Spacing | Transform |
|---|---|---|---|---|---|
| `type/hero` | 72–80px | 300 | 1.05 | -0.02em | — |
| `type/section-heading` | 40–48px | 300 | 1.1 | -0.01em | — |
| `type/product-title` | 14px | 400 | 1.4 | 0 | — |
| `type/price` | 14px | 400 | 1.4 | 0 | — |
| `type/nav` | 14px | 400 | 1.0 | 0 | — |
| `type/body` | 14px | 400 | 1.6 | 0 | — |
| `type/label` | 11px | 600 | 1.0 | 0.06em | uppercase |
| `type/caption` | 12px | 400 | 1.4 | 0 | — |

---

## 3. Spacing Tokens

### Base Scale
| Token | Value |
|---|---|
| `space/2` | 2px |
| `space/4` | 4px |
| `space/8` | 8px |
| `space/12` | 12px |
| `space/16` | 16px |
| `space/20` | 20px |
| `space/24` | 24px |
| `space/32` | 32px |
| `space/40` | 40px |
| `space/48` | 48px |
| `space/64` | 64px |
| `space/80` | 80px |
| `space/96` | 96px |
| `space/120` | 120px |

### Semantic Spacing
| Token | Value | Usage |
|---|---|---|
| `space/nav-height` | 56px | Navigation bar height |
| `space/banner-height` | 36px | Promotional announcement bar |
| `space/section-gap` | 80px | Vertical gap between page sections |
| `space/product-grid-gap` | 16px | Gap between product cards |
| `space/content-max-width` | 1440px | Page content max width |
| `space/content-padding-x` | 40px | Horizontal page padding |
| `space/card-padding` | 0px | Product images bleed to card edge |

---

## 4. Border & Radius Tokens

| Token | Value | Usage |
|---|---|---|
| `radius/none` | 0px | Product cards, image containers — all sharp |
| `radius/sm` | 4px | Color swatches, small UI chips |
| `radius/pill` | 100px | All CTA buttons |
| `border/default` | `0.5px solid color/border` | UI dividers |
| `border/none` | none | — |

> Critical pattern: Product imagery and cards are always `radius/none`. Buttons are always
> `radius/pill`. This contrast is a defining Lululemon visual signature — do not apply
> intermediate radius values anywhere in the system.

---

## 5. Shadow Tokens

| Token | Value | Notes |
|---|---|---|
| `shadow/none` | none | Default — Lululemon uses no visible elevation |
| `shadow/subtle` | `0 1px 3px rgba(0,0,0,0.08)` | Reserved; not prominent in current site |

---

## 6. Component Conventions

### Navigation Bar
- Fixed top, white background, full-width
- Logo: left-aligned, black circle + wordmark
- Nav links: `type/nav`, horizontal row, no underline, no fill on hover
- Single promo accent: `color/text-promo` for sale/promo label only — one instance max
- Right cluster: pill search input, locale selector, account icon, bag icon
- Announcement banner sits above nav: `type/label`, `color/bg-surface`, dismissible

### CTA Buttons
- **Primary:** `color/cta-fill` background, `color/cta-text` label, `radius/pill`, `type/label`, padding `12px 24px`
- **Ghost:** `color/cta-fill-ghost` background, `color/cta-border-ghost` border (1px), `color/cta-text-ghost` label, `radius/pill`
- Ghost is used over dark/image backgrounds; primary is used on white sections
- No underline-only CTAs — this distinguishes Lululemon from editorial brands like Aritzia

### Product Card
- Image container: `radius/none`, `color/image-fill` background, portrait aspect ratio (~3:4)
- Product name: `type/product-title`, below image, no decoration
- Price: `type/price`, inline or right-aligned
- Color swatches: ~16px circles, `radius/sm`, row below product name
- No card border or shadow; grid gap creates separation

### Hero Module
- Full-bleed image, viewport height
- Text block: bottom-left positioned, with `space/content-padding-x` left padding
- Headline: `type/hero`, `color/text-on-dark`, weight 300
- Sub-copy: `type/body`, `color/text-on-dark`
- CTAs: ghost pill buttons, horizontal row, `space/16` gap between
- Carousel controls: black pill with arrow icons, bottom-right corner

### Product Grid Section
- 4-column grid on desktop
- Section heading: `type/section-heading`, left-aligned, weight 300
- Section CTA: primary filled pill button, right-aligned in heading row
- Grid gap: `space/product-grid-gap`

---

## 7. Brand Language Summary

```
Personality:    Performance-premium. Functional, direct, confident.
                Aspirational without being inaccessible.

Type system:    Single family (Lato), weight-driven hierarchy.
                Light (300) for display — not a serif editorial approach.

Color system:   Near-total black/white/gray. One intentional promo red.
                No seasonal palette variation at system level.

Shape language: Sharp containers + pill buttons. No in-between.

Spacing:        Denser than editorial fashion. Grid-forward.
                Content max-width 1440px, 40px horizontal padding.

Key contrasts vs Aritzia DSM:
- Pill CTAs          vs  underline text links
- Lato light         vs  Cormorant Garamond serif
- Dense product grid vs  airy editorial layout
- Single typeface    vs  display/UI font pairing
- Functional copy    vs  atmospheric, sensation-led copy
```

---

## 8. Claude Code Prompt Seed

Use this to open your Figma DSM build session:

```
Reference skill at .claude/skills/figma-use/SKILL.md
and .claude/skills/lululemon-ds/SKILL.md.

Build a Lululemon-inspired design system in Figma using the tokens
defined in the lululemon-ds skill. This is a demo DSM.

Apply all tokens as Figma local styles and variables using the
exact naming conventions in the skill file.

Build in this order:
1. Color styles (primitives first, then semantic)
2. Text styles (all type/ tokens)
3. Spacing variables (all space/ tokens)
4. Radius + border variables
5. Component: Nav
6. Component: HeroModule
7. Component: CTAButton (primary + ghost variants)
8. Component: ProductCard
9. Component: ProductGrid (4-col layout using ProductCard)
```

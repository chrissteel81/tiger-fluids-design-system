# Tiger Fluids Australia — Design System

**Version:** 1.0.0  
**Company:** Tiger Fluids Australia Pty Ltd (ACN 164 897 689)  
**Industry:** Drilling fluids & equipment brokerage  
**Markets:** Australia & Asia-Pacific mining

---

## Brand Personality

Industrial. Bold. High-contrast. Built for engineers and drillers, not marketers. The aesthetic belongs on a rig site — functional, confident, no fluff. Every design decision should pass the question: *would a drilling contractor take this seriously?*

---

## Colour Palette

| Token | Hex | Usage |
|---|---|---|
| `brand-gold-primary` | `#F5820D` | Primary accent — CTAs, accent bars, headings on dark |
| `brand-gold-warm` | `#F5A623` | Warm gold — PDFs, print, softer digital contexts |
| `brand-gold-tint` | `#FFF8EC` | Panel backgrounds needing subtle warmth |
| `brand-black` | `#111111` | Deepest backgrounds, hero sections |
| `brand-charcoal` | `#1C1C1C` | Primary dark surface — sections, cards, footer |
| `brand-charcoal-mid` | `#2D2D2D` | Secondary dark — hover states, dark table rows |
| `brand-grey-mid` | `#4A4A4A` | Body text on light backgrounds |
| `brand-grey-text` | `#555555` | Body copy, captions |
| `brand-grey-light` | `#F0F0F0` | Page backgrounds, input fills |
| `brand-grey-lighter` | `#F5F5F5` | Form inputs, alternate table rows |
| `brand-grey-panel` | `#FAFAFA` | Alternating table rows, subtle panels |
| `brand-border` | `#D0D0D0` | Dividers, form borders |
| `brand-white` | `#FFFFFF` | Text on dark, clean document surfaces |

> **Gold note:** Two variants exist. Use `#F5820D` (more orange) for digital/web work where punch matters. Use `#F5A623` (warmer gold) for print and PDF documents where a slightly softer tone suits.

---

## Typography

### Typefaces

| Role | Family | Weights | Transform |
|---|---|---|---|
| Display / Headings | Barlow Condensed | 600, 700, 800 | UPPERCASE |
| Body | Barlow | 400, 500 | Sentence case |
| Data / Labels | Barlow Condensed | 500, 600 | UPPERCASE |

Both via Google Fonts:

```html
<link href="https://fonts.googleapis.com/css2?family=Barlow:wght@400;500&family=Barlow+Condensed:wght@600;700;800&display=swap" rel="stylesheet">
```

### Type Treatment
- Headings: always Barlow Condensed, Bold–ExtraBold, uppercase, tight tracking
- Gold on dark or dark on light depending on surface
- Navigation labels: uppercase Barlow Condensed

---

## Layout & Style Principles

- **High contrast first** — dark backgrounds with gold/orange accents is the signature look
- **Light backgrounds** used only for form-heavy or document content (credit apps, price lists)
- **No border radius** — industrial aesthetic demands sharp corners (2px maximum for badges only)
- **Full-width gold CTA bands** — orange accent bars for calls-to-action and section breaks
- **Bold gold horizontal rules** — 3px gold lines as section dividers
- **Black/charcoal footer** — always dark, white text, no exceptions
- **Uppercase navigation** — nav items all-caps, Barlow Condensed weight 600

---

## Component Patterns

### Buttons
```css
/* Primary */
background: #F5820D;
color: #111111;
font-family: 'Barlow Condensed', sans-serif;
text-transform: uppercase;
border-radius: 0;

/* Outline (on dark backgrounds) */
background: transparent;
border: 2px solid #F5820D;
color: #F5820D;
```

### Tables
```css
/* Header row */
background: #1C1C1C;
color: #FFFFFF;
font-family: 'Barlow Condensed', sans-serif;
text-transform: uppercase;

/* Alternating rows */
background: #FAFAFA; /* odd */
background: #FFFFFF; /* even */
```

### Dark Cards
```css
background: #1C1C1C;
border-top: 3px solid #F5820D; /* gold accent top bar */
color: #FFFFFF;
```

### Form Inputs
```css
background: #F5F5F5;
border: 1px solid #D0D0D0;
border-radius: 0;
/* focus state */
border-color: #F5820D;
```

### CTA Band
```css
background: #F5820D;
color: #111111;
width: 100%;
```

---

## Print / PDF Documents

For price lists, product sheets, credit applications, and proposals:

- White page background
- Gold header band (`#F5820D` or `#F5A623`) with white logo
- Charcoal body text (`#2D2D2D`)
- Gold table header rows
- Alternating light grey (`#FAFAFA`) / white table rows
- Barlow Condensed for all headings and column headers

---

## Logo

- Primary mark: Tiger Fluids wordmark in gold/orange on dark, or reversed on light
- When placing on coloured panels, remove any black background from the logo file programmatically
- Maintain clear space equal to the height of the "T" in the wordmark on all sides
- Never place the gold logo directly on the gold CTA band

---

## Voice & Tone

**Audience:** Drilling contractors, mining engineers, procurement managers  
**Tone:** Professional, direct, industry-fluent, no-nonsense  

| Use | Avoid |
|---|---|
| Technical specificity | Vague superlatives |
| Active voice | Marketing fluff |
| Metric-backed claims | Consumer-facing warmth |
| Industry terminology | Jargon explained to non-experts |

---

## Associated Brands

### Corex Drilling Supplies (`corexdrill.com`)
Sister brand used in co-branded materials (exhibition banners, joint documents).

| Token | Value |
|---|---|
| Background | `#111111` |
| Primary accent | `#C9A96E` (warm gold/tan) |
| Tagline | "The Drillers' Portal" |

Co-branding pattern: split-panel layout, Tiger Fluids left / Corex right, gold diamond divider.

---

## File Structure

```
tiger-fluids-design-system/
├── README.md          # Human-readable design system (this file)
├── tokens.json        # Machine-readable design tokens
└── assets/            # Logo files (add manually)
    ├── logo-on-dark.png
    └── logo-on-light.png
```

---

## Changelog

| Version | Date | Notes |
|---|---|---|
| 1.0.0 | 2026-06-23 | Initial design system compiled from website, PDFs, and print assets |

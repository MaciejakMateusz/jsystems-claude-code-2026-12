# Design Guidelines — JSystems brand

Extracted from <https://jsystems.pl/> on 2026-12-03 (computed styles at a desktop viewport, cookie banner declined, chat widget hidden). Machine-readable values live in [`assets/design-tokens.json`](../assets/design-tokens.json); this document explains how to use them.

## Assets

| File | Purpose |
|---|---|
| [`assets/homepage.png`](../assets/homepage.png) | Full-page reference screenshot of jsystems.pl — the visual reference for Manual QA |
| [`assets/logo.svg`](../assets/logo.svg) | JSystems wordmark with icon (colour version, 230×72 viewBox); identical to [`assets/brand/jsystems.svg`](../assets/brand/jsystems.svg) |
| [`assets/favicon.png`](../assets/favicon.png) | Favicon (red/grey dot ring) |
| [`assets/design-tokens.json`](../assets/design-tokens.json) | Design tokens: colours, typography, spacing, radii, shadows, components |

Logos are JSystems trademarks; verify usage rights before reusing or redistributing them.

## Colors

The site's UI is built on a **deep maroon** (`#800000`) used for CTAs, the top bar, active navigation and accent text. The logo uses a brighter **red** (`#ED1C24`) and **grey** (`#656263`); keep those for the logo only, not for UI elements.

### Brand

| Token | Value | Usage |
|---|---|---|
| `brand.primary` | `#800000` | Primary buttons, active nav link, brand text, top bar |
| `brand.primaryDark` | `#5A0000` | Gradient start, pressed state |
| `brand.primaryHover` | `#A00000` | Hover state, centre of CTA gradient |
| `brand.primaryBright` | `#C41010` | Gradient end, error emphasis |
| `brand.primaryGradient` | `145deg #5A0000 → #800000 → #A80000 → #C41010` | Hero promo tiles |
| `brand.logoRed` / `brand.logoGray` | `#ED1C24` / `#656263` | Logo artwork only |
| `brand.accent` / `brand.accentDark` | `#1976D2` / `#1565C0` | Secondary CTA (blue gradient pill, e.g. "Szkolenie dedykowane") |
| `brand.link` | `#006EE9` | Inline text links |
| `brand.success` / `successOnDark` / `successSubtle` | `#2E7D32` / `#8FD694` / `#E8F5E9` | "Termin gwarantowany" badges, confirmations |
| `brand.warning` / `warningSubtle` | `#F57F17` / `#FFF8E1` | "Ostatnie miejsca"-type notices |
| `brand.errorOnDark` | `#FF7A7A` | Error text on dark backgrounds |

### Backgrounds

| Token | Value | Usage |
|---|---|---|
| `background.default` | `#FFFFFF` | Page body, header, light sections |
| `background.light` | `#DEDEDE` | Testimonials band |
| `background.dark` | `#0B0F1A` | Large dark content sections (course lists) |
| `background.darkAlt` | `#0D1117` | Hero panel and dark rounded panels |
| `background.darkSurface` | `#111827` | Raised surfaces on dark |
| `background.glass` / `glassRaised` / `glassStrong` | `rgba(255,255,255,.04 / .06 / .15)` | Translucent cards and chips on dark |
| `background.topBar` | `rgba(128,0,0,.92)` | Promo strip above the header |
| `background.overlay` | `rgba(0,0,0,.45)` | Modal backdrop |

### Text

| Token | Value | Usage |
|---|---|---|
| `text.primary` | `#000000` | Body text on light |
| `text.heading` | `#1A1A1A` | Headings on light |
| `text.secondary` / `text.muted` | `#555555` / `#888888` | Meta text, captions |
| `text.onDark` | `#FFFFFF` | Headings and body on dark |
| `text.onDarkSecondary` / `text.onDarkMuted` | `rgba(255,255,255,.85)` / `rgba(255,255,255,.5)` | Secondary and meta text on dark |
| `text.brand` | `#800000` | Emphasised words in headings on light ("szkolenia IT i AI") |

## Typography

- **Family:** `"Poppins", "Poppins Fallback", Arial, sans-serif` — used for virtually every element (1,229 of 1,231 sampled text nodes).
- **Source:** Google Fonts, not self-hosted, so no font files were downloaded. Load it with
  `https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,400;0,500;0,700;0,800;1,400;1,700&display=swap`
  or self-host it via `@fontsource/poppins`. Poppins is licensed under the SIL Open Font License; confirm this still fits the app's distribution.
- The site defines a metric-adjusted `"Poppins Fallback"` `@font-face` on local Arial (`size-adjust: 108.6%` regular, `103.83%` bold) to limit layout shift. Optional.
- Icons on the site use Font Awesome 6 (self-hosted, not a brand font — not copied).

| Weight token | Value | Usage |
|---|---|---|
| `regular` | 400 | Body |
| `medium` | 500 | Search input, subtle labels |
| `semibold` | 600 | Secondary buttons |
| `bold` | 700 | Navigation, buttons, H3 |
| `extrabold` | 800 | H2, large CTAs, hero headlines (often uppercase) |

| Size token | Value | Typical usage |
|---|---|---|
| `xs` | 11px | Badges, meta |
| `sm` | 13px | Captions |
| `base` | 14px | Secondary body |
| `md` | 16px | Body, inputs |
| `lg` | 18px | Navigation, card buttons |
| `xl` | 20px | H3, primary button |
| `2xl` | 22px | H2 (line-height 1.3), large CTA |
| `3xl`–`5xl` | 28 / 36 / 46px | Section titles, hero |

## Spacing

The site uses a loose ~4px rhythm with generous section padding. Common values: 8, 10–16px inside components; 20–24px gaps; 40px between groups; 70px vertical section padding (`70px 10px 150px` on the "Dlaczego warto" section); up to 80px between large blocks. Content containers are capped around **960px** (`about__container`) with ~10px side gutters.

| Token | Value |
|---|---|
| `1`–`6` | 4, 8, 12, 16, 20, 24px |
| `8`, `10`, `12` | 32, 40, 48px |
| `15`, `18`, `20` | 60, 70, 80px |

## Border radius

| Token | Value | Usage |
|---|---|---|
| `none` | 0 | Search bar and its button (square join) |
| `sm` | 6px | Small chips |
| `md` | 8px | Form inputs, textarea |
| `lg` | 12px | Dark course cards and list rows |
| `xl` | 16px | Most cards / panels (most frequent after pills) |
| `2xl` | 22px | Light feature cards (Google rating card) |
| `section` | 30px | Hero and large rounded dark panels |
| `full` | 50px | **All buttons** — pill shape is the signature |
| `circle` | 50% | Icon buttons, avatars, carousel arrows |

## Shadows

| Token | Value | Usage |
|---|---|---|
| `sm` | `0 2px 12px rgba(0,0,0,.3)` | Rows on dark |
| `md` | `0 4px 20px rgba(0,0,0,.2)` | Floating elements |
| `lg` | `0 8px 32px rgba(0,0,0,.12)` | Cards on light |
| `card` | `0 8px 30px rgba(0,0,0,.08)` | Soft light cards |
| `brand` | `0 4px 25px rgba(128,0,0,.3)` | Primary maroon button |
| `brandGlow` | maroon shadow + 4.5px maroon ring | Hero-level CTA |

## Components

- **Top bar:** full-width strip `rgba(128,0,0,.92)`, white text, `11px 24px` padding, ~45px tall; carries a single promo link.
- **Header / navigation:** white background, logo left (~144×45px), links in Poppins 18px / 700, black; the "Kontakt" link uses maroon. Circular search toggle (`50%`, translucent white with white border) when over dark content.
- **Primary button:** maroon `#800000`, white text, pill `50px`, `14px 50px` padding, 20px / 700, `shadow.brand`. Large variant: maroon gradient, `22px 60px`, 22px / 800, faint white border and glow.
- **Secondary button:** white pill with maroon text, `12px 35px`, 17px / 600 — used on dark or maroon backgrounds ("Przejdź", "Sprawdź terminy").
- **Accent button:** blue gradient pill (`#1565C0 → #1976D2`), same size as the large primary — use sparingly for an alternative path.
- **Search:** white field with 17px text, joined to a square maroon "Szukaj" button (`16px 30px`, 700).
- **Inputs (forms):** white, no border, `8px` radius, `14px 18px` padding, 16px text; on the contact section they sit on a dark/maroon background.
- **Dark course list:** section background `#0B0F1A`; each row is a glass card (`rgba(255,255,255,.06)`, 12px radius, thin white 10% border, `shadow.sm`) with a 22px / 800 white title, meta text at 50% white, a green "termin gwarantowany" badge and a maroon "Sprawdź" pill.
- **Course tiles:** 12px radius glass cards (`rgba(255,255,255,.04)`, 8% white border) with a cover image on top and white text below.
- **Light feature card:** white, 22px radius, `#E6E6E6` border, `shadow.card`, generous `34px 26px 30px` padding.
- **Contact band:** solid maroon section with white headings and white circular icons.

## Logo usage

- Use [`assets/logo.svg`](../assets/logo.svg) in the app header on a **white or light** background, left-aligned, about 45px high. Keep clear space of at least half the icon height around it.
- The SVG uses fixed fills (`#ED1C24`, `#656263`); there is no inverted/white variant on the site (`logo-white.svg` returns 404). On dark backgrounds, place the logo on a white panel or create a monochrome white variant only after confirming brand permission.
- Use [`assets/favicon.png`](../assets/favicon.png) as the browser tab icon.

## Visual style summary

JSystems presents itself as a confident, professional IT and AI training provider. The look pairs a **classic deep maroon** with **dark, near-black tech sections** and crisp white content areas, giving a serious but modern feel. Poppins in heavy weights (700–800) and **pill-shaped buttons** make headlines and calls to action bold and friendly. Translucent "glass" cards on dark backgrounds, soft shadows and large rounded panels (16–30px) add a contemporary SaaS touch, while green badges signal reliability ("terminy gwarantowane").

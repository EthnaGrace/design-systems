---
name: "LUCIRADAE"
description: "Liquid Glassmorphism built on a Granite tonal palette, paired with Charcoal-toned photography, atmospheric gradients, and disciplined directional lighting."
---

# LUCIRADAE Design System

LUCIRADAE is a multi-platform design system uniting **Liquid Glassmorphism** with an architectural **Granite** palette, **Charcoal-toned photography**, and **atmospheric lighting**. Rather than treating translucency as an end in itself, LUCIRADAE establishes photography and the surrounding visual environment as the primary identity, using calibrated glass surfaces as optical instruments that frame content, establish depth, and preserve legibility.

---

## Overview

LUCIRADAE is designed for digital products that demand calm authority, spatial clarity, and tactile precision—spanning creative workspaces, developer consoles, executive dashboards, documentation portals, and transaction interfaces.

- **Brand Personality:** Architectural, composed, luminous, and restrained.
- **Core Philosophy:** The visual environment carries emotion and depth; interface surfaces provide structure, contrast, and effortless control.
- **Primary Visual Principle:** Restraint over spectacle. Glassmorphism is applied selectively to elevated, floating, or contextual layers so that underlying content and photography remain crisp and legible.
- **Experience Principles:**
  1. **Environment-First Depth:** Photography and atmospheric gradients establish spatial context; translucent panels sit *above* the environment rather than competing with it.
  2. **Optical Hierarchy:** Surfaces step cleanly from opaque Granite foundations to frosted Liquid Glass overlays, guided by luminance contrast and subtle specular edges.
  3. **Modular Adaptability:** One visual identity scales across marketing sites, dense developer consoles, mobile utilities, and point-of-sale terminals without forcing a single rigid layout.
  4. **Performance-Aware Craft:** Every blur, gradient, and transition is budgeted for smooth 60fps rendering and degrades gracefully on constrained hardware or reduced-transparency settings.

---

## Colors

The **Granite** palette anchors LUCIRADAE in cool-neutral mineral tones—charcoal, slate, and pale quartz—eliminating chromatic noise so that photography, data visualizations, and semantic states command immediate attention.

- **Primary (Granite Slate):** Governs primary actions, active navigation indicators, and high-emphasis interactive controls.
- **Secondary (Mineral Ash):** Supports secondary actions, muted controls, and structural chrome.
- **Tertiary (Cool Steel):** Provides subtle tonal variation for complementary badges, charts, and selection states.
- **Accent (Luminous Sky):** Reserved strictly for high-priority focal highlights, focus rings, and key interactive states.
- **Surface Hierarchy:** Dark mode serves as the signature atmospheric showcase (`#0E0E0F` base with stepped Granite containers up to `#242628`), while Light mode (`#FCF9F9` alabaster-granite base) supports high-ambient-light environments, documentation, and form-heavy workflows.
- **Semantic Status Colors:** `success`, `warning`, and `error` are reserved exclusively for system status, validation, and data feedback—never for decorative ornamentation.

```yaml
colors:
  granite-anchor: "#4B535B"
  light:
    primary: "#595F65"
    on-primary: "#F4F8FF"
    primary-container: "#DEE3EA"
    on-primary-container: "#4C5259"
    secondary: "#5D5F62"
    on-secondary: "#F9F9FC"
    secondary-container: "#E2E2E5"
    on-secondary-container: "#505254"
    tertiary: "#555F78"
    on-tertiary: "#F9F8FF"
    tertiary-container: "#D0D9F7"
    on-tertiary-container: "#434C65"
    error: "#9F403D"
    on-error: "#FFF7F6"
    error-container: "#FE8983"
    on-error-container: "#752121"
    background: "#FCF9F9"
    on-background: "#313234"
    surface: "#FCF9F9"
    surface-dim: "#DADADC"
    surface-bright: "#FCF9F9"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F3F4"
    surface-container: "#EFEDEE"
    surface-container-high: "#E9E8E9"
    surface-container-highest: "#E3E2E4"
    on-surface: "#313234"
    surface-variant: "#E3E2E4"
    on-surface-variant: "#5E5F61"
    outline: "#737375"
    outline-variant: "#B2B2B4"
    inverse-surface: "#0E0E0F"
    inverse-on-surface: "#9E9C9D"
    inverse-primary: "#F2F7FF"
    shadow: "#000000"
    scrim: "#000000"
    accent: "#006492"
    on-accent: "#FFFFFF"
    accent-container: "#CAE6FF"
    on-accent-container: "#001E2F"
    success: "#006C49"
    on-success: "#FFFFFF"
    success-container: "#8CF7C3"
    on-success-container: "#002113"
    warning: "#855300"
    on-warning: "#FFFFFF"
    warning-container: "#FFDDB8"
    on-warning-container: "#2A1700"
  dark:
    primary: "#C1C7CE"
    on-primary: "#3B4147"
    primary-container: "#41474D"
    on-primary-container: "#CBD1D8"
    secondary: "#9D9EA1"
    on-secondary: "#1E2023"
    secondary-container: "#3A3C3E"
    on-secondary-container: "#BEBFC2"
    tertiary: "#E1E8FF"
    on-tertiary: "#4B556D"
    tertiary-container: "#D0D9F7"
    on-tertiary-container: "#434C65"
    error: "#EE7D77"
    on-error: "#490106"
    error-container: "#7F2927"
    on-error-container: "#FF9993"
    background: "#0E0E0F"
    on-background: "#E6E5E7"
    surface: "#0E0E0F"
    surface-dim: "#0E0E0F"
    surface-bright: "#2B2C2E"
    surface-container-lowest: "#000000"
    surface-container-low: "#131314"
    surface-container: "#191A1B"
    surface-container-high: "#1F2021"
    surface-container-highest: "#242628"
    on-surface: "#E6E5E7"
    surface-variant: "#242628"
    on-surface-variant: "#ABABAD"
    outline: "#7A7A7C"
    outline-variant: "#47484A"
    inverse-surface: "#FCF9F9"
    inverse-on-surface: "#555555"
    inverse-primary: "#5A6066"
    shadow: "#000000"
    scrim: "#000000"
    accent: "#8CCEFF"
    on-accent: "#00344E"
    accent-container: "#004B6F"
    on-accent-container: "#CAE6FF"
    success: "#6FDBA8"
    on-success: "#003824"
    success-container: "#005236"
    on-success-container: "#8CF7C3"
    warning: "#FFB95F"
    on-warning: "#472A00"
    warning-container: "#653E00"
    on-warning-container: "#FFDDB8"
```

### Surface Hierarchy & Glass Layering

1. **Base Canvas (`surface` / `surface-container-lowest`):** Opaque architectural ground (`#0E0E0F` dark / `#FCF9F9` light) or full-bleed Charcoal photography with an atmospheric scrim.
2. **Structural Containers (`surface-container-low` / `surface-container`):** Sidebars, navigation rails, and primary content regions use opaque or near-opaque surfaces (`92%–100%` opacity) to guarantee effortless reading of dense text and tables.
3. **Liquid Glass Layers (`surface-container-high` at `65%–78%` opacity + `backdrop-filter: blur(16px) saturate(140%)`):** Reserved for floating toolbars, sticky headers, overlays, command palettes, and hero metric cards positioned over imagery.
4. **Modal & Popover Layers (`surface-container-highest` at `82%–90%` opacity + `backdrop-filter: blur(24px)`):** Highest elevation for dialogs, dropdowns, and contextual menus, ensuring crisp separation from busy backgrounds.

---

## Typography

LUCIRADAE pairs geometric architectural headlines with a crisp neo-grotesque body face and a matched monospace family for technical precision.

- **Headline (`Space Grotesk`):** Geometric construction with subtle technical character, used for display titles and section headings. Tight negative tracking (`-0.5px` to `-0.25px`) preserves poise at large sizes.
- **Body (`Geist`):** High-legibility neo-grotesque with open apertures and balanced x-height, engineered for sustained reading across dashboards, documentation, and mobile UI.
- **Monospace (`Geist Mono`):** Reserved strictly for numerical telemetry, code snippets, financial figures, timestamps, and tabular data (`tabular-nums`). Never apply monospace to decorative non-technical copy.
- **Legibility Rules:** Body paragraphs are constrained to `45–75` characters (`max-w-prose`). All display and headline levels exceeding `32px` include a dedicated `-mobile` counterpart.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 48px
    fontWeight: 600
    lineHeight: 54px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.4px
  headline-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Geist"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Geist"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Geist"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Geist"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Geist"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Geist"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Geist"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Geist"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Geist Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Geist Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

---

## Layout & Spacing

LUCIRADAE uses a disciplined **4px / 8px spatial grid**. Internal component padding is kept distinct from structural page gutters so nested elements never compete visually with section boundaries.

- **Breakpoints:**
  - **Compact (`< 640px`, Mobile):** 4-column fluid grid, `16px` page margins, `12px` gutters, single-column card stacking, `-mobile` typography tokens.
  - **Medium (`640px – 1023px`, Tablet):** 8-column fluid grid, `24px` page margins, `16px` gutters, collapsible navigation rail or drawer.
  - **Expanded (`>= 1024px`, Desktop):** 12-column grid (fluid up to `1440px` max-width for workspaces/dashboards; `1200px` max-width for editorial/documentation), `32px` page margins, `24px` gutters.
- **Density Modes:** Data-intensive applications (developer consoles, POS, admin tables) may switch to **Compact** density (`32px–36px` row height, `8px–12px` cell padding) while preserving `44px × 44px` minimum touch targets on touch-capable viewports.

```yaml
spacing:
  space-1: 4px
  space-2: 8px
  space-3: 12px
  space-4: 16px
  space-5: 20px
  space-6: 24px
  space-8: 32px
  space-10: 40px
  space-12: 48px
  space-16: 64px
```

---

## Elevation & Depth

Depth in LUCIRADAE is communicated through **optical translucency, specular hairline borders, and tonal stepping** rather than heavy drop shadows.

- **Liquid Glass Formula:**
  - **Standard Glass Panel:** `rgba(31, 32, 33, 0.72)` (dark) or `rgba(255, 255, 255, 0.76)` (light), `backdrop-filter: blur(16px) saturate(140%)`, `1px solid` specular top/outer edge (`rgba(255, 255, 255, 0.12)` dark / `rgba(49, 50, 52, 0.10)` light).
  - **Elevated Modal / Popover:** `rgba(36, 38, 40, 0.88)` (dark) or `rgba(255, 255, 255, 0.90)` (light), `backdrop-filter: blur(24px) saturate(150%)`, paired with a soft ambient shadow (`0 16px 40px -12px rgba(0, 0, 0, 0.45)`).
- **Specular Lighting:** Glass edges receive a subtle `1px` inner highlight along the top edge (`inset 0 1px 0 rgba(255, 255, 255, 0.14)`) to simulate overhead architectural lighting.
- **Restraint:** Never apply glass blur to every nested card. Nested elements inside a glass panel must use flat tonal contrast (`surface-container-low` or `1px` hairline dividers) to prevent visual muddiness and GPU overdraw.

---

## Shapes

LUCIRADAE uses crisp, architectural corner radii that feel machined rather than inflated. Pill shapes (`full`) are reserved strictly for compact status tags, toggle tracks, and avatar frames—never applied uniformly across inputs, cards, or primary navigation.

```yaml
rounded:
  none: 0px
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 20px
  full: 9999px
```

- **Radius Nesting Rule:** When placing a rounded control inside a padded container, reduce the inner radius proportionally (`innerRadius ≈ outerRadius - padding`, e.g., an `8px` button inside a `16px` card with `8px` padding).

---

## Visual Environment & Photography

Photography is the atmospheric anchor of LUCIRADAE. Images must feel architectural, tactile, and quiet—never loud, oversaturated, or stock-generic.

- **Photography Character:** High-craft, low-saturation **Charcoal** and **Granite** compositions featuring brutalist or minimalist architecture, natural stone textures, overcast mist, frosted glass reflections, and dramatic directional light-and-shadow play.
- **Recommended Unsplash Search Keywords:**
  - `"charcoal concrete architecture minimal"`
  - `"dark granite stone texture macro"`
  - `"monochrome minimalist shadow light"`
  - `"moody architectural glass facade"`
  - `"misty slate mountain minimal"`
  - `"brutalist interior directional light"`
  *(Always verify image URLs in production and download or proxy assets locally rather than linking unverified external URLs.)*
- **Composition & Subject Selection:** Select frames with generous low-frequency negative space (sky, shadow, smooth stone) in regions where glass panels or typography will sit. Avoid high-frequency busy textures directly behind body text.
- **Color Temperature:** Cool-neutral (`5200K–6000K`). Desaturate photographic highlights slightly (`saturation: 0%–25%`) so imagery harmonizes with the Granite palette.
- **Light & Shadow Distribution:** Prefer directional rim lighting or soft diffused daylight that creates natural tonal gradients across the frame.
- **Gradients & Scrims:** Every photograph supporting foreground text or glass chrome must include a directional luminance scrim:
  - Dark mode overlay: `linear-gradient(180deg, rgba(14, 14, 15, 0.35) 0%, rgba(14, 14, 15, 0.85) 100%)`
  - Light mode overlay: `linear-gradient(180deg, rgba(252, 249, 249, 0.55) 0%, rgba(252, 249, 249, 0.92) 100%)`
- **Image Positioning & Cropping:** Use `object-fit: cover` with deliberate `object-position` focal anchors (`center`, `top`, or focal coordinates) so key architectural lines are never awkwardly clipped.
- **Non-Image Background Alternatives:** When photography is omitted (e.g., dense data tables, documentation, or low-bandwidth modes), substitute a subtle radial atmospheric gradient over `surface`:
  - `radial-gradient(circle at 20% 0%, rgba(140, 206, 255, 0.06) 0%, transparent 55%)` over `#0E0E0F`.
- **Asset Optimization & Fallback Behavior:** Serve responsive `WebP`/`AVIF` assets with explicit `width`/`height` attributes to prevent layout shift. If an image fails to load, the container immediately falls back to `surface-container-low` with a subtle `outline-variant` border—preserving full text contrast without broken-image icons.

---

## Iconography & Illustration

- **Icon System:** **Material Symbols Outlined** (`weight: 400`, `optical-size: 20px–24px`), rendered at crisp `1.5px–1.75px` visual stroke weight.
- **Usage Discipline:** Icons clarify actions, navigation destinations, and system states. Never place icons solely to fill whitespace or decorate headings.
- **Illustrations:** Use minimal, geometric line-art or monochrome architectural renders in Granite tones for empty states and onboarding—avoid cartoon mascots or multi-color vector blobs.

---

## Motion & Micro-interaction

Motion in LUCIRADAE feels fluid yet decisive—like heavy precision glass gliding into place. Nothing loops continuously, and no hover effect shifts surrounding layout geometry.

- **What Moves:** Interactive state transitions (opacity, background tint, subtle scale `0.98` on press), overlay/drawer entrances, and tab indicator slides.
- **What Stays Still:** Static data rows, persistent sidebars, and decorative elements never animate autonomously.
- **Performance & Accessibility:** Animate only compositor-friendly properties (`transform`, `opacity`, `background-color`, `border-color`). Honor `@media (prefers-reduced-motion: reduce)` by collapsing durations to `0ms` or instant cross-fades.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.4, 0, 1, 1)
  glass-reveal:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

---

## Interface Architecture

LUCIRADAE maintains a unified visual identity across diverse application structures without imposing a single rigid layout:

1. **General Websites:** Full-bleed atmospheric Charcoal hero imagery with a sticky Liquid Glass navigation bar (`64px`), generous editorial whitespace, and structured content bands.
2. **Mobile Applications:** Bottom navigation bar (`64px` height + safe-area inset) or compact top header, thumb-reachable glass action sheets, and single-column fluid cards.
3. **Desktop Software:** Multi-pane window chrome with a translucent Granite sidebar (`240px–260px`), toolbar header, and opaque main workspace canvas.
4. **Documentation Websites:** High-legibility Light or Dark reading surface (`surface`), sticky left table-of-contents, `max-w-prose` reading column, and `Geist Mono` code blocks with copy actions.
5. **Developer Consoles:** Compact density, split-pane log/inspector views, persistent status bar, monospace telemetry, and keyboard-first command palette (`Cmd/Ctrl+K`).
6. **Dashboards & Admin Systems:** Left navigation rail, top KPI strip with restrained metrics, filterable data tables, and slide-over detail drawers.
7. **Editors & Workspaces:** Edge-to-edge canvas with floating Liquid Glass inspector panels and toolbars that retract or dim when not in focus.
8. **Settings Pages:** Clean two-column layout (category list + grouped form sections), explicit save/discard bars, and isolated destructive actions at the bottom.
9. **POS & Transaction Systems:** High-contrast touch targets (`>= 48px`), split cart/catalog layout, `tabular-nums` pricing, and unambiguous primary payment confirmation.
10. **Forms & Authentication:** Centered single-column container (`400px–440px` max-width) set over an atmospheric Charcoal backdrop with a subtle glass surface, clear field labels, and inline validation.

---

## Component System

Every component defines explicit visual and behavioral states: **Default**, **Hover**, **Focus** (`2px` `accent` focus ring with `2px` offset), **Active**, **Selected**, **Disabled** (`40%` opacity, `pointer-events: none`), and **Read-Only** (muted border, selectable text).

- **Button:** Primary (`primary` fill, `on-primary` text), Secondary (`surface-container-high` with `outline-variant` border), Ghost (transparent, `surface-container` on hover), Destructive (`error` fill or `error` text). Minimum height `36px` (compact) / `40px` (standard) / `44px` (touch).
- **Input & Textarea:** `surface-container-low` background, `1px` `outline-variant` border, `8px` radius. Focus transitions border to `accent` with a `2px` outer ring. Read-only omits interactive hover and displays a subtle dashed or muted border.
- **Dropdown & Selector:** Trigger matches Input height; popover uses Elevated Glass (`blur(24px)`) with `4px` vertical padding and `8px` item radius. Supports keyboard arrow navigation and `Escape` dismissal.
- **Checkbox, Radio & Switch:** `20px` hit-padded to `44px` touch area. Unchecked uses `outline` border; checked uses `primary` or `accent` fill with crisp `on-primary` checkmark/thumb.
- **Card & Panel:** Standard cards use `surface-container` (`12px–16px` radius, `1px` `outline-variant` hairline). Glass panels are used only when floating over photography or gradients. Never nest cards more than two levels deep.
- **Navigation Bar & Sidebar:** Active item receives `primary-container` fill or `accent` indicator; inactive items use `on-surface-variant`. Sticky headers use Standard Glass when scrolling over content.
- **Tab & Segmented Control:** Tabs use a `2px` bottom indicator; Segmented Controls use a `surface-container-low` track (`8px` radius) with an elevated `surface-container-highest` active pill (`6px` radius).
- **Table & List:** Crisp `1px` `outline-variant` row dividers, `tabular-nums` for numeric columns, hover row highlight (`surface-container-high`), and sticky header row.
- **Chart & Data Visualization:** Built on `primary`, `tertiary`, and `accent` tonal steps with `1px` gridlines (`outline-variant` at `30%` opacity). Interactive tooltips use Elevated Glass.
- **Dialog & Modal:** Centered container (`440px–640px`) over a `scrim` (`rgba(0, 0, 0, 0.60)`), Elevated Glass surface, clear title, concise body, and right-aligned action pair.
- **Tooltip & Contextual Menu:** Tooltips appear after `300ms` hover delay (`inverse-surface` or Elevated Glass, `label-sm`). Contextual menus support keyboard shortcuts aligned right in `mono-sm`.
- **Notification & Status Indicator:** Toast banners and inline alerts pair a semantic icon (`success`, `warning`, `error`, `accent`) with concise copy—never relying on color alone.
- **Loading, Empty, Error & Success States:**
  - *Loading:* Subtle `surface-container-high` skeleton shimmer (disabled under `prefers-reduced-motion`).
  - *Empty:* Icon + single-sentence explanation + one primary next action.
  - *Error:* Clear cause + recovery action (`Retry`, `Check connection`).
  - *Success:* Concise confirmation with optional undo or next step.

---

## Accessibility & Performance

- **WCAG 2.2 AA Baseline:** All body text meets `>= 4.5:1` contrast; large text (`>= 18.66px` bold or `>= 24px`) and UI boundaries meet `>= 3:1`.
- **Keyboard & Focus:** Every interactive element is reachable via `Tab`, operable via `Enter`/`Space`, and displays a high-contrast `2px` `accent` focus ring (`:focus-visible`).
- **Touch Targets:** Minimum `44px × 44px` interactive area on mobile/touch; minimum `24px × 24px` target size on pointer-only desktop views.
- **Reduced Transparency & Motion:**
  - `@media (prefers-reduced-transparency: reduce)`: Replace translucent glass panels with opaque `surface-container-high` fills.
  - `@media (prefers-reduced-motion: reduce)`: Disable transitions and skeleton animations.
- **Rendering Budget:** Limit simultaneous `backdrop-filter` layers to at most `3` visible regions per viewport. Avoid animating `backdrop-filter` or `box-shadow` directly; animate `opacity` or `transform` on a composited layer instead.

---

## Voice & Content Strategy

- **Tone of Voice:** Clear, composed, and direct. Write like a knowledgeable colleague—no hype, no buzzwords (*"reimagine"*, *"seamlessly"*, *"elevate"*).
- **Capitalisation:** **Sentence case** for all headings, navigation items, buttons, labels, and menu options. Title case is reserved strictly for proper nouns and brand names.
- **Action Labels:** Use specific verb-object phrases (*"Export CSV report"*, *"Save workspace"*, *"Create API key"*) rather than generic labels (*"Submit"*, *"OK"*, *"Click here"*).
- **State Copy:** Empty states explain what belongs there and how to add it. Error messages state what happened in plain language and offer a concrete recovery step.
- **Numbers, Dates & Units:** Use `tabular-nums` for all metrics, currencies, and timestamps. Format dates unambiguously (`Dec 9, 2026` or ISO `2026-12-09` in technical consoles).

---

## Developer Implementation Guide

*(The code snippets below are provided as `EXAMPLE` implementations; LUCIRADAE remains independent of any specific framework or styling library.)*

### 1. Liquid Glass Surface Utility (`EXAMPLE` CSS)

```css
/* EXAMPLE: Liquid Glass surface with reduced-transparency fallback */
.luciradae-glass {
  background: rgba(31, 32, 33, 0.72);
  backdrop-filter: blur(16px) saturate(140%);
  -webkit-backdrop-filter: blur(16px) saturate(140%);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.14);
}

@media (prefers-reduced-transparency: reduce) {
  .luciradae-glass {
    background: #1F2021;
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
  }
}
```

### 2. Photographic Scrim & Fallback (`EXAMPLE` CSS)

```css
/* EXAMPLE: Charcoal photo container with fallback and directional scrim */
.luciradae-photo-frame {
  position: relative;
  background-color: #131314; /* surface-container-low fallback */
  overflow: hidden;
}

.luciradae-photo-frame::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(
    180deg,
    rgba(14, 14, 15, 0.35) 0%,
    rgba(14, 14, 15, 0.85) 100%
  );
  pointer-events: none;
}
```

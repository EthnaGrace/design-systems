---
name: "YOUR CUSTOMER"
description: "A timeless, UX-first, flat-first design system with a strict color palette, disciplined typography, and developer-ready specifications for durable web applications."
---

# YOUR CUSTOMER

## Overview

**YOUR CUSTOMER** is an open, neutral, developer-first design system engineered for longevity. It prioritizes **User Experience (UX) over decorative UI**: every visual decision exists to reduce cognitive load, accelerate task completion, and preserve legibility across devices and years of product evolution.

Rather than chasing transient visual trends (glassmorphism, neon gradients, heavy drop shadows, or ubiquitous card-and-badge grids), this system commits to a **flat-first architectural aesthetic**. Hierarchy is achieved through disciplined typography, generous negative space, subtle tonal surface shifts, and crisp 1px structural rules. The result is an interface that feels authoritative, calm, and immediately legible—equally suited for enterprise SaaS, developer tools, customer portals, and content-rich web platforms.

### Core Principles

1. **UX Over UI:** Clarity, predictability, and keyboard/screen-reader accessibility always outrank visual novelty.
2. **Flat-First Discipline:** Do not wrap every group of data in a shadowed card or decorate every status with a pill badge. Use whitespace, alignment, and 1px hairline dividers first.
3. **Rigid Color Governance:** Color is a functional signal, not decoration. Never introduce ad-hoc hex values outside the defined token set.
4. **Timeless Craft:** Rely on classic grotesque/humanist proportions, tabular numerals for data, and restrained corner radii that will not look dated in five years.

---

## Colors

The color system enforces a **strict, rigid palette** anchored by a deep architectural slate-blue (`primary`) and a neutral cool-gray surface hierarchy. Ad-hoc colors, gradients, and decorative tints are prohibited.

### Palette Discipline (60–30–10 Rule)

- **60% Neutral Surfaces & Canvas:** `surface`, `surface-container-low`, and `surface-container-lowest` form the quiet reading and working plane.
- **30% Structural Text & Hairlines:** `on-surface`, `on-surface-variant`, and `outline-variant` establish typographic hierarchy and flat boundaries.
- **10% Functional Accent & Status:** `primary` is reserved strictly for primary actions, active navigation indicators, and focus rings. `error`, `success`, `warning`, and `info` communicate system state only—never use them for marketing decoration.

### Semantic & Data Visualization Roles

- **Primary (`#00324B` light / `#A1CCED` dark):** Primary calls to action, active states, and key links.
- **Secondary (`#51606D` light / `#B9C8D7` dark):** Supporting controls and muted interactive states.
- **Tertiary (`#452900` light / `#F0BD81` dark):** Sparingly used secondary emphasis when primary is already occupied.
- **Status Colors:** `success` (`#157347`), `warning` (`#B45309`), `info` (`#0369A1`), and `error` (`#BA1A1A` light / `#FFB4AB` dark). Always pair status color with an explicit text label or icon—never rely on color alone.
- **Chart Series (`chart-1` to `chart-5`):** A fixed, colorblind-conscious sequence for data visualization. Always assign series in strict numerical order (`chart-1` first, `chart-2` second, etc.).

```yaml
colors:
  success: "#157347"
  on-success: "#FFFFFF"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  info: "#0369A1"
  on-info: "#FFFFFF"
  chart-1: "#1B4965"
  chart-2: "#2A9D8F"
  chart-3: "#D97706"
  chart-4: "#6D597A"
  chart-5: "#64748B"
  light:
    primary: "#00324B"
    on-primary: "#FFFFFF"
    primary-container: "#1B4965"
    on-primary-container: "#8EB8D8"
    secondary: "#51606D"
    on-secondary: "#FFFFFF"
    secondary-container: "#D4E4F4"
    on-secondary-container: "#576673"
    tertiary: "#452900"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#603E0D"
    on-tertiary-container: "#DBAA70"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9F9FC"
    on-background: "#1A1C1E"
    surface: "#F9F9FC"
    surface-dim: "#D9DADC"
    surface-bright: "#F9F9FC"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3F3F6"
    surface-container: "#EEEEF0"
    surface-container-high: "#E8E8EA"
    surface-container-highest: "#E2E2E5"
    on-surface: "#1A1C1E"
    surface-variant: "#DEE3EA"
    on-surface-variant: "#41474D"
    outline: "#72787E"
    outline-variant: "#C1C7CE"
    inverse-surface: "#2F3133"
    inverse-on-surface: "#F0F0F3"
    inverse-primary: "#A1CCED"
    shadow: "#000000"
    scrim: "#000000"
  dark:
    primary: "#A1CCED"
    on-primary: "#00344E"
    primary-container: "#1B4965"
    on-primary-container: "#8EB8D8"
    secondary: "#B9C8D7"
    on-secondary: "#23323D"
    secondary-container: "#3C4B57"
    on-secondary-container: "#ABBAC9"
    tertiary: "#F0BD81"
    on-tertiary: "#472A00"
    tertiary-container: "#603E0D"
    on-tertiary-container: "#DBAA70"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#111416"
    on-background: "#E2E2E5"
    surface: "#111416"
    surface-dim: "#111416"
    surface-bright: "#37393C"
    surface-container-lowest: "#0C0E10"
    surface-container-low: "#1A1C1E"
    surface-container: "#1E2022"
    surface-container-high: "#282A2C"
    surface-container-highest: "#333537"
    on-surface: "#E2E2E5"
    surface-variant: "#41474D"
    on-surface-variant: "#C1C7CE"
    outline: "#8B9198"
    outline-variant: "#41474D"
    inverse-surface: "#E2E2E5"
    inverse-on-surface: "#2F3133"
    inverse-primary: "#386380"
    shadow: "#000000"
    scrim: "#000000"
```

---

## Typography

Typography carries the primary structural load of the interface. **Red Hat Display** provides crisp geometric authority for headings, **Commissioner** delivers high-legibility humanist proportions for body copy and UI controls, and **Source Code Pro** handles code, IDs, and tabular metrics.

### Typographic Rules

- **Tabular Numerals:** Apply `font-variant-numeric: tabular-nums` on all tables, KPIs, timestamps, and chart axes so columns align vertically.
- **Measure (Line Length):** Constrain long-form body copy to `60ch–72ch` (`max-w-prose`) for comfortable reading.
- **Scale & Zoom:** Minimum body size is `14px` (`body-md`) for primary reading; `12px` (`label-sm` / `body-sm`) is reserved strictly for secondary metadata and axis labels. All text must remain readable at 200% browser zoom.

```yaml
typography:
  display-lg:
    fontFamily: "Red Hat Display"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 52px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Red Hat Display"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  display-md:
    fontFamily: "Red Hat Display"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.25px
  display-md-mobile:
    fontFamily: "Red Hat Display"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.2px
  headline-lg:
    fontFamily: "Red Hat Display"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Red Hat Display"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.1px
  title-lg:
    fontFamily: "Commissioner"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Commissioner"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
```

---

## Layout & Spacing

The layout uses a **12-column responsive grid** on desktop (max container width `1280px` with `24px` outer margins and `24px` column gutters) that collapses cleanly to **8 columns** at tablet widths (`768px–1023px`) and **4 columns** on mobile (`<768px`, `16px` margins and `16px` gutters).

### Spacing & Density Rules

- **Strict 8px Base Rhythm (4px micro step):** Every margin, padding, and gap must map to the spacing scale below.
- **Separation of Concerns:** Never use page-level section gaps (`48px`–`64px`) inside compact components, and never use micro component padding (`4px`–`8px`) to separate distinct page sections.
- **Density Modes:** Default to **Comfortable** (`44px` minimum interactive target height, `12px–16px` table cell vertical padding). Data-dense operational views may switch to **Compact** (`36px` row height, `8px` vertical padding) without altering typography sizes.

```yaml
spacing:
  micro: 4px
  component-xs: 8px
  component-sm: 12px
  component-md: 16px
  component-lg: 24px
  gutter: 24px
  page-margin: 24px
  section-sm: 32px
  section-md: 48px
  section-lg: 64px
```

---

## Elevation & Depth

**YOUR CUSTOMER** follows a **Flat-First, Low-Contrast Outline** strategy:

1. **Zero Decorative Shadows:** Standard content blocks, navigation bars, tables, and panels do not use drop shadows.
2. **Tonal Separation & Hairline Rules:** Differentiate adjacent regions using subtle surface shifts (`surface` vs `surface-container-low` vs `surface-container-lowest`) or crisp `1px` borders in `outline-variant`.
3. **Transient Overlays Only:** Subtle elevation (`0 4px 16px rgba(0,0,0,0.08)` paired with a `1px` `outline-variant` border) is permitted *only* for elements that temporarily float above the document flow—specifically dropdown menus, popovers, tooltips, and modal dialogs.

---

## Shapes

Corner radii are crisp, understated, and functional—never bubbly or overly rounded.

- **Containers, Inputs, & Buttons:** `4px` (`DEFAULT`) or `6px` (`md`) for a clean, enduring architectural silhouette.
- **Data Tables & Structural Dividers:** `0px` (`none`) or `4px` (`DEFAULT`) outer frame; internal cells remain square.
- **Pills & Avatars:** `9999px` (`full`) is reserved for user avatars and radio indicators—avoid turning every metadata label into a rounded pill badge.

```yaml
rounded:
  none: 0px
  xs: 2px
  DEFAULT: 4px
  md: 6px
  lg: 8px
  full: 9999px
```

---

## Motion & Micro-interaction

Motion is brisk, functional, and strictly non-decorative. It confirms user input and clarifies spatial transitions without delaying workflows.

- **What Moves:** Hover/focus state transitions, accordion/drawer reveals, and modal entrances. Static data, headings, and charts do not animate continuously or loop.
- **Performance & Accessibility:** Animate only `opacity` and `transform` (plus `background-color`/`border-color` on state changes). Always respect `@media (prefers-reduced-motion: reduce)` by collapsing durations to `0ms`.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  focus-ring:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

---

## Voice & Content Strategy

Interface copy is part of the system architecture. Every label must be concise, unambiguous, and free of marketing fluff.

- **Tone:** Direct, calm, and helpful. Explain what happens next rather than apologizing or over-celebrating.
- **Capitalization:** Use **Sentence case** across all headings, navigation links, form labels, and buttons (e.g., *"Create customer record"*, not *"Create Customer Record"*).
- **Action Labels:** Use explicit `Verb + Noun` phrasing (*"Save changes"*, *"Export CSV"*, *"Delete account"*). Never use vague labels like *"OK"*, *"Yes"*, or *"Submit"*.
- **State Copy:**
  - *Empty states:* State what is missing and provide one clear next action.
  - *Error states:* State what failed, why (if known), and how the user can resolve it.
- **Formatting:** Use ISO-compatible or unambiguous dates (`2026-12-08` or `Dec 8, 2026`), consistent units, and tabular numerals.

---

## Header & Navigation Architecture

The global header is a **flat, single-row structural bar** (`64px` height on desktop, `56px` on mobile) anchored by a `1px` bottom border in `outline-variant` on `surface-container-lowest`.

- **Slot Order:** Left: Brand wordmark/logo + primary horizontal links (maximum 5–7 top-level items). Right: Optional global search/command trigger, utility icon actions, and user account menu.
- **Active State:** Indicate the active route with a crisp `2px` bottom indicator in `primary` and `font-weight: 600`—never use heavy pill backgrounds in top navigation.
- **Responsive Behavior:** Below `1024px`, collapse primary links into a clean slide-over drawer triggered by a labeled menu button (`44px × 44px` touch target).
- **Breadcrumbs:** For nested views (depth ≥ 2), render a flat breadcrumb trail (`label-md`, `on-surface-variant`, `/` separator) directly above the page title.

---

## Button & Action Hierarchy

Buttons follow a strict four-tier hierarchy to prevent visual competition:

1. **Primary (`bg-primary text-on-primary`):** Reserved for the single most important action in a viewport or form (e.g., *"Save changes"*). **Rule:** Never place more than one primary button in the same immediate action group.
2. **Secondary (`bg-surface-container-lowest border border-outline text-on-surface`):** Standard supporting actions (*"Cancel"*, *"Export"*).
3. **Ghost / Text (`bg-transparent text-primary hover:bg-surface-container-low`):** Low-emphasis inline or toolbar actions.
4. **Destructive (`bg-error text-on-error` or `border-error text-error`):** Irreversible actions (*"Delete"*), always paired with a confirmation step.

- **Sizes:** `sm` (`32px` height, `12px` horizontal padding), `md` (`40px` height, `16px` horizontal padding — default), `lg` (`48px` height, `24px` horizontal padding).
- **Accessibility:** All buttons must show a visible `2px` `primary` focus ring (`outline-offset: 2px`) on keyboard focus (`:focus-visible`). Disabled states reduce contrast intentionally (`opacity-50 cursor-not-allowed`) and must never be used to hide critical validation feedback.

---

## Data Visualization & Chart Standards

Charts prioritize **data-ink ratio** and immediate comprehension over visual flair:

- **Flat Geometry Only:** Use solid flat fills (`chart-1` through `chart-5`). Gradients, 3D extrusions, drop shadows, and glowing hover halos are forbidden.
- **Gridlines & Axes:** Render horizontal gridlines only, in `1px` solid `outline-variant` (`opacity-50`). Omit vertical gridlines and heavy axis spines.
- **Direct Labeling:** Place concise value labels directly on bars or at line endpoints where space permits so users do not have to hunt through tooltips.
- **Chart Types by Intent:**
  - *Comparison:* Horizontal or vertical bar chart (`4px` top corner radius max, `2px` gap between grouped bars).
  - *Trend over time:* Crisp `2px` stroke line chart; optional `8%` opacity flat area fill beneath a single series only.
  - *Part-to-whole:* Stacked horizontal bar preferred over pie/donut; if a donut chart is used, limit to ≤ 5 segments with a centered total KPI.
- **States:** Always provide a flat skeleton placeholder while loading and a plain-text summary when a dataset is empty (`"No data recorded for this period."`).

---

## Flat Layout Patterns & Anti-Patterns (Do's and Don'ts)

To avoid generic "AI-template" interfaces dominated by repetitive cards and floating badges, follow these structural rules:

- **DO** use **ruled lists** (`divide-y divide-outline-variant`) and **clean data tables** for collections of records, settings, and customer lists.
- **DO** render metadata inline using typography hierarchy (`label-md` + `on-surface-variant`) separated by `·` or whitespace instead of wrapping every tag in a colored pill badge.
- **DO** reserve bordered containers (`border border-outline-variant bg-surface-container-lowest`) strictly for genuinely distinct functional modules or interactive forms.
- **DON'T** nest cards inside cards, add decorative status dots/badges to every heading, or use full-bleed gradient hero banners in operational views.
- **DON'T** invent one-off hex colors, arbitrary border radii, or custom shadows outside this specification.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`

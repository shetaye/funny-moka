# Moka Design Language

A minimal, utilitarian design system inspired by academic and developer-focused interfaces. This document provides specifications for building applications with a consistent, understated aesthetic.

## Design Philosophy

1. **Clarity over decoration** — Every element serves a purpose. Avoid ornamental flourishes.
2. **Density without clutter** — Pack information tightly but maintain visual breathing room through whitespace and subtle borders.
3. **Muted confidence** — Use restrained colors for most UI; reserve bold colors for actionable elements and status.
4. **Professional warmth** — A light, paper-like background with soft grays creates an approachable yet serious tone.

---

## Color Palette

### Base Colors

| Name       | Hex       | Usage                                      |
|------------|-----------|-------------------------------------------|
| Background | `#F7F7F7` | Page background, large surfaces            |
| Foreground | `#2F3338` | Primary text, headings                     |
| Accent     | `#434D5F` | Secondary text emphasis                    |

### Grays

| Name   | Hex       | Usage                                           |
|--------|-----------|------------------------------------------------|
| Gray 1 | `#EBEBEB` | Dividers, subtle borders, table headers         |
| Gray 2 | `#D5D5D5` | Input borders, card borders, inactive elements  |
| Gray 3 | `#929292` | Placeholder text, labels, muted text            |

### Accent Colors

| Name          | Hex       | Usage                                      |
|---------------|-----------|-------------------------------------------|
| Blue          | `#37A5BE` | Primary actions, links, selection states   |
| Green         | `#26A671` | Success, formulas, positive states         |
| Orange        | `#F27200` | Warnings, secondary actions, highlights    |
| Red           | `#FF3900` | Errors, destructive actions, alerts        |
| Yellow        | `#EAEDAD` | Subtle highlights, warning backgrounds     |
| Yellow Accent | `#DCE279` | Warning borders, secondary highlights      |
| Yellow FG     | `#84876C` | Link text, olive-toned interactive text    |

### Color Usage Guidelines

- **Backgrounds**: Use `#F7F7F7` for page, `#FFFFFF` for cards/inputs, `Gray 1` for headers/toolbars
- **Text hierarchy**: `Foreground` for body, `Gray 3` for secondary/labels, `Accent` for emphasis
- **Interactive elements**: `Blue` for primary, `Green` for success, `Orange` for caution, `Red` for danger
- **Links**: Use `Yellow FG` (#84876C) — an olive/sage tone that's distinct but not distracting
- **Colored cards/buttons**: Apply solid background colors with white text and 1px black border

---

## Typography

### Font Families

```css
font-family: 'IBM Plex Sans', -apple-system, BlinkMacSystemFont, sans-serif;
font-family: 'IBM Plex Mono', 'SF Mono', Consolas, monospace; /* code/formulas */
```

### Font Sizes

| Element          | Size    | Weight | Notes                        |
|------------------|---------|--------|------------------------------|
| Base/body        | 15px    | 400    | Default for all text         |
| Small/labels     | 12px    | 500    | Form labels, captions        |
| Tiny/metadata    | 11px    | 400    | Timestamps, footnotes        |
| Code             | 0.95em  | 400    | Slightly smaller than body   |
| H1               | 1.3em   | 600    | ~19.5px at base 15px         |
| H2               | 1.1em   | 600    | ~16.5px at base 15px         |
| H3-H6            | 1.0em   | 600    | Same as body, weight differs |

### Line Height

- Body text: `1.5`
- Headings: `1.3`
- Compact UI elements: `1.2`

### Font Weight Scale

| Weight | Usage                              |
|--------|-----------------------------------|
| 300    | Light emphasis (rarely used)       |
| 400    | Body text, default                 |
| 500    | Labels, table headers, emphasis    |
| 600    | Headings, buttons, bold emphasis   |
| 700    | Logo, strong emphasis              |

---

## Spacing

Use a 4px base unit. Common values:

| Token | Value | Usage                                   |
|-------|-------|----------------------------------------|
| xs    | 4px   | Inline spacing, tight gaps              |
| sm    | 8px   | Between related elements, icon gaps     |
| md    | 12px  | Card padding, form group spacing        |
| lg    | 16px  | Section spacing, comfortable padding    |
| xl    | 24px  | Between major sections                  |
| 2xl   | 32px  | Page margins, large separations         |
| 3xl   | 40px  | Page padding (p-10 = 40px)              |

### Spacing Principles

- **Padding inside containers**: 12-16px
- **Gaps between sibling elements**: 8px
- **Gaps between sections**: 16-24px
- **Page margins**: 40px on desktop, 16-24px on mobile

---

## Borders & Radius

### Border Radius

| Context           | Radius |
|-------------------|--------|
| Buttons, inputs   | 2px    |
| Cards, containers | 2px    |
| Chips, tags       | 2px    |

Use `2px` universally. This creates subtle rounding without appearing "soft" or playful.

### Border Styles

| Context              | Style                      |
|----------------------|----------------------------|
| Input fields         | 1px solid `#D5D5D5`        |
| Cards                | 1px solid `#D5D5D5`        |
| Colored buttons/cards| 1px solid `#000000`        |
| Dividers             | 1px solid `#EBEBEB`        |
| Active/focus         | 2px solid `#37A5BE`        |

---

## Components

### Buttons

```
┌─────────────────────────────────────────────────────────────────┐
│ Primary     │ bg: Blue (#37A5BE), text: white, border: Blue    │
│ Secondary   │ bg: Gray 1, text: Foreground, border: Gray 2     │
│ Danger      │ bg: Red (#FF3900), text: white, border: Red      │
│ Ghost       │ bg: transparent, text: Foreground, border: Gray 2│
└─────────────────────────────────────────────────────────────────┘
```

- **Padding**: 8px vertical, 16px horizontal
- **Font**: 13px, weight 500
- **Hover**: Darken background 10% or add slight background for ghost

### Inputs

- **Background**: White (`#FFFFFF`)
- **Border**: 1px solid Gray 2 (`#D5D5D5`)
- **Padding**: 8px 12px
- **Focus state**: Border changes to Blue (`#37A5BE`)
- **Placeholder**: Gray 3 (`#929292`)

### Cards / Containers

- **Background**: White (`#FFFFFF`)
- **Border**: 1px solid Gray 2 (`#D5D5D5`)
- **Border radius**: 2px
- **Padding**: 12-16px

### Feature Cards (Colored)

For prominent action cards:
- **Background**: Solid accent color (Blue, Green, or Orange)
- **Text**: White
- **Border**: 1px solid black
- **Border radius**: 2px

### Links

- **Color**: Yellow FG (`#84876C`)
- **Hover**: Add 1px bottom border in Yellow (`#EAEDAD`)
- **No underline by default**

### Tables

Tables use compact padding with high-contrast header borders for visual separation.

```css
/* Table container */
table {
    border: 1px solid #D5D5D5;    /* Gray 2 - visible outer border */
    border-radius: 2px;
    border-collapse: collapse;
}

/* Header row - high contrast bottom border */
th {
    text-align: left;
    padding: 0 10px;              /* Minimal vertical padding */
    background: #EBEBEB;          /* Gray 1 */
    font-weight: 500;
    border-bottom: 0.5px solid #929292;  /* Gray 3 - darker for contrast */
}

/* Data cells - compact with visible borders */
td {
    text-align: left;
    padding: 3px 10px;            /* Tight vertical padding */
    border-bottom: 1px solid #D5D5D5;    /* Gray 2 */
}

/* Row hover (optional) */
tr:hover td {
    background: #FAFAFA;
}
```

Key characteristics:
- **Outer border**: 1px solid Gray 2 (`#D5D5D5`) with 2px radius
- **Header border**: 0.5px solid Gray 3 (`#929292`) — higher contrast than cells
- **Cell borders**: 1px solid Gray 2 (`#D5D5D5`) — horizontal only (bottom)
- **Header padding**: `0 10px` — no vertical padding, very compact
- **Cell padding**: `3px 10px` — tight vertical, comfortable horizontal
- **Font size**: 13px for data tables

### Tabs

- **Inactive**: White background, Gray 2 border, radius 2px 2px 0 0
- **Active**: Blue background, white text, Blue border
- **Padding**: 6px 14px
- **Font size**: 12px

### Notifications / Toasts

| Type    | Background | Border-left | Text color |
|---------|------------|-------------|------------|
| Info    | `#E8F4F8`  | Blue        | Foreground |
| Warning | Yellow     | Yellow Accent| Foreground|
| Error   | `#FFF0ED`  | Red         | Red        |

- **Border-left width**: 3px
- **Padding**: 10px 14px
- **Border radius**: 2px

---

## States

### Interactive States

| State    | Treatment                                              |
|----------|-------------------------------------------------------|
| Default  | Base styles                                            |
| Hover    | Subtle background shift (#FAFAFA) or 10% darker       |
| Focus    | 2px Blue outline, offset -1px                          |
| Active   | Slightly darker than hover                             |
| Disabled | 50% opacity, cursor: not-allowed                       |

### Selection States

- **Selected cell/item**: Light blue background (`#E8F4F8`), 2px Blue outline
- **Range selection**: Same background, shared outline around range

### Error States

- **Input error**: Border Red, background `#FFF0ED`
- **Error text**: Red (`#FF3900`), 12px, displayed below input

---

## Layout

### Page Structure

```
┌─────────────────────────────────────────────────────────────┐
│  p-10 (40px padding)                                        │
│  max-width: 1200px                                          │
│  margin: 0 auto (centered)                                  │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Header: logo left, search/nav right (flex between)  │   │
│  └─────────────────────────────────────────────────────┘   │
│  ─────────────────────────────────────────────────────────  │
│  1px divider (Gray 1)                                       │
│                                                             │
│  ┌─────────────────────┐  ┌─────────────────────────────┐  │
│  │ Main content        │  │ Sidebar/secondary           │  │
│  │ max-width: 600px    │  │ min-width: 280px            │  │
│  └─────────────────────┘  └─────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Responsive Breakpoints

| Breakpoint | Width   | Adjustments                          |
|------------|---------|-------------------------------------|
| Mobile     | < 580px | Stack columns, reduce padding to 24px|
| Tablet     | < 768px | 2-column grids become 1-2 columns   |
| Desktop    | > 768px | Full layout                          |

---

## Icons

Use simple, single-weight line icons or Unicode symbols. Keep icons:
- **Size**: 14-16px for inline, 20px for standalone
- **Color**: Match surrounding text color (usually Foreground or Gray 3)
- **Style**: Minimal, geometric, no fills

Common Unicode alternatives:
- Add: `+`
- Delete: `✕` (U+2715)
- Edit: `✎` (U+270E)
- Refresh: `↻` (U+21BB)
- Download: `↓`
- Upload: `↑`
- Settings: `⚙` (U+2699)
- Search: `⌕` (U+2315)
- Arrow right: `→`
- External link: `↗`

---

## Code Samples

### CSS Custom Properties

```css
:root {
    --gray-3: #929292;
    --gray-2: #D5D5D5;
    --gray-1: #EBEBEB;

    --bg: #F7F7F7;
    --fg: #2F3338;
    --accent: #434D5F;

    --blue: #37A5BE;
    --green: #26A671;
    --yellow: #EAEDAD;
    --yellow-accent: #DCE279;
    --yellow-fg: #84876C;
    --orange: #F27200;
    --red: #FF3900;

    --radius: 2px;
    --font-sans: 'IBM Plex Sans', sans-serif;
    --font-mono: 'IBM Plex Mono', monospace;
}
```

### Button Example

```css
.btn {
    padding: 8px 16px;
    border-radius: 2px;
    font-size: 13px;
    font-weight: 500;
    font-family: var(--font-sans);
    cursor: pointer;
    border: 1px solid transparent;
    transition: background 0.15s ease;
}

.btn-primary {
    background: var(--blue);
    color: white;
    border-color: var(--blue);
}

.btn-primary:hover {
    background: #2e8fa6;
}
```

### Input Example

```css
.input {
    padding: 8px 12px;
    border: 1px solid var(--gray-2);
    border-radius: 2px;
    font-size: 14px;
    font-family: var(--font-sans);
    background: white;
}

.input:focus {
    outline: none;
    border-color: var(--blue);
}

.input::placeholder {
    color: var(--gray-3);
}
```

---

## Quick Reference

| Property        | Value                                    |
|-----------------|------------------------------------------|
| Background      | `#F7F7F7`                                |
| Text            | `#2F3338`                                |
| Primary action  | `#37A5BE`                                |
| Border radius   | `2px`                                    |
| Border color    | `#D5D5D5`                                |
| Font            | IBM Plex Sans, 15px, 400                 |
| Mono font       | IBM Plex Mono                            |
| Link color      | `#84876C`                                |
| Base spacing    | 4px increments                           |
| Max content     | 1200px                                   |
| Page padding    | 40px                                     |

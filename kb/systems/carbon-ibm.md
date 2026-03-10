# IBM Carbon Design System

Carbon is IBM's open-source design system for digital products and experiences. It matters because it is the most rigorous system for building data-heavy enterprise interfaces at scale -- its 2x grid, structured spacing, and typographic discipline turn complex information into manageable layouts without sacrificing density.

## Core Philosophy

Carbon is built on IBM Design Language principles:

1. **Be essential** -- Every element must earn its place. If something can be removed without harming function, remove it.
2. **Be human** -- Technology serves people. Interfaces should be inclusive, accessible, and considerate.
3. **Be unified** -- A system of systems. Carbon enables hundreds of product teams to build coherently without centralizing every decision.

Carbon is unapologetically enterprise-focused. It does not try to be playful or consumer-friendly. It is designed for people who use software professionally, often for hours at a time, often dealing with complex data.

## The 2x Grid

The 2x Grid is Carbon's most distinctive feature. It is the geometric foundation of the entire design language.

### How It Works

The basic unit is an **8px mini unit**. Everything is built from multiples of this mini unit. The name "2x" comes from the principle of dividing space by powers of two.

### Grid Structure

| Breakpoint | Width | Columns | Margin | Gutter |
|-----------|-------|---------|--------|--------|
| Small (sm) | 320-672px | 4 | 0 | 32px |
| Medium (md) | 672-1056px | 8 | 0 | 32px |
| Large (lg) | 1056-1312px | 16 | 0 | 32px |
| X-Large (xlg) | 1312-1584px | 16 | 0 | 32px |
| Max | 1584px | 16 | Auto | 32px |

### Key Properties

- **Margins are zero** at small/medium breakpoints. Content bleeds to the edge. This is deliberate -- Carbon maximizes usable space.
- **Gutters are fixed at 32px** (2 mini units). Unlike fluid gutters in other systems, fixed gutters provide predictable spacing as content reflows.
- **Columns are fluid** within their breakpoint. Content fills the available column width.

### Fluid vs. Fixed

Carbon supports two grid modes:

| Mode | Column Width | Gutter | Use |
|------|-------------|--------|-----|
| Fluid (Wide) | Scales with viewport | 32px | Standard layouts |
| Fluid (Narrow) | Scales with viewport | 16px | Dense data tables, sidebars |
| Fixed (Condensed) | Fixed to mini unit multiples | 1px | Data visualizations, dense dashboards |

```scss
// Carbon grid usage
@use '@carbon/grid';

.layout {
  @include grid.css-grid();
}

.main-content {
  @include grid.col-span(12); // 12 of 16 columns
}

.sidebar {
  @include grid.col-span(4);
}
```

## Spacing

Carbon's spacing is rigid by design. There are no arbitrary values.

### Spacing Scale

| Token | Value | Use |
|-------|-------|-----|
| `$spacing-01` | 2px | Hairline gaps |
| `$spacing-02` | 4px | Icon padding |
| `$spacing-03` | 8px | Tight internal padding |
| `$spacing-04` | 12px | Input internal padding |
| `$spacing-05` | 16px | Standard padding |
| `$spacing-06` | 24px | Between related sections |
| `$spacing-07` | 32px | Between distinct sections |
| `$spacing-08` | 40px | Large separations |
| `$spacing-09` | 48px | Page-level spacing |
| `$spacing-10` | 64px | Major section breaks |
| `$spacing-11` | 80px | Hero spacing |
| `$spacing-12` | 96px | Maximum spacing |
| `$spacing-13` | 160px | Page-level margins |

The scale is not linear -- it accelerates. Small differences at small sizes, large jumps at large sizes. This mirrors how humans perceive space.

## Typography: Productive and Expressive

Carbon defines two typographic systems for two different contexts.

### Productive (Products and Tools)

Designed for long-form use in applications. Fixed sizes that do not change with viewport.

| Style | Size | Weight | Line Height | Use |
|-------|------|--------|-------------|-----|
| `heading-01` | 14px | Semibold | 18px | Component headings |
| `heading-02` | 16px | Semibold | 22px | Section headings |
| `heading-03` | 20px | Regular | 26px | Page subsections |
| `heading-04` | 28px | Regular | 36px | Page titles |
| `heading-05` | 32px | Regular | 40px | Large page titles |
| `body-01` | 14px | Regular | 20px | Primary body text |
| `body-02` | 16px | Regular | 24px | Larger body text |
| `label-01` | 12px | Regular | 16px | Labels, captions |
| `helper-text-01` | 12px | Regular | 16px | Help text |
| `code-01` | 12px | Regular | 16px | Inline code |

### Expressive (Marketing and Editorial)

Designed for shorter, more impactful reading. Sizes scale fluidly across breakpoints.

| Style | Min Size | Max Size | Use |
|-------|----------|----------|-----|
| `display-01` | 42px | 76px | Hero text |
| `display-02` | 42px | 84px | Large display |
| `heading-06` | 32px | 42px | Major section titles |
| `heading-07` | 36px | 54px | Editorial headlines |

### Typeface

IBM Plex is the system typeface -- a custom font family designed specifically for IBM:

| Variant | Weight Range | Use |
|---------|-------------|-----|
| IBM Plex Sans | Light to Bold | UI text, body copy |
| IBM Plex Serif | Light to Bold | Editorial, pull quotes |
| IBM Plex Mono | Light to Bold | Code, data, technical content |

IBM Plex is distinctive without being distracting. Its open counters and generous x-height make it highly legible at small sizes, which matters when your body text is 14px.

## Color

### Gray Scale

Carbon is overwhelmingly gray. The default theme uses a 100-step gray scale:

| Token | Value | Use |
|-------|-------|-----|
| `gray-10` | #F4F4F4 | UI background (light) |
| `gray-20` | #E0E0E0 | Hover states |
| `gray-30` | #C6C6C6 | Borders |
| `gray-50` | #8D8D8D | Placeholder text |
| `gray-70` | #525252 | Secondary text |
| `gray-80` | #393939 | UI background (dark) |
| `gray-90` | #262626 | Dark theme surface |
| `gray-100` | #161616 | Dark theme base |

### Themes

Carbon ships four themes:

| Theme | Background | Use |
|-------|-----------|-----|
| White | `#FFFFFF` | Light theme, content-heavy pages |
| Gray 10 | `#F4F4F4` | Light theme, application UIs |
| Gray 90 | `#262626` | Dark theme, standard |
| Gray 100 | `#161616` | Dark theme, immersive |

### Interactive Colors

Color is used functionally:

| Color | Token | Hex | Use |
|-------|-------|-----|-----|
| Blue 60 | `$interactive-01` | #0F62FE | Primary actions |
| Blue 70 | `$hover-primary` | #0353E9 | Primary hover |
| Red 60 | `$danger-01` | #DA1E28 | Destructive actions |
| Green 50 | `$support-02` | #24A148 | Success states |
| Yellow 30 | `$support-03` | #F1C21B | Warning states |

## Component Design

### Density

Carbon components are dense by default. This is not an option -- it is the baseline.

| Component | Height | Comparison |
|-----------|--------|------------|
| Button (default) | 48px | Same as Material |
| Button (small) | 32px | Smaller than Material's compact |
| Text input | 40px | Smaller than Material (56px) |
| Data table row | 48px (default), 40px (compact), 24px (short) | Denser than any other system |
| Dropdown | 40px | Compact |

### Data Table

Carbon's data table is best-in-class for enterprise use:

- **Row sizes**: Tall (64px), Normal (48px), Short (40px), Compact (24px)
- **Built-in features**: Sort, filter, pagination, batch actions, expandable rows, inline editing
- **Column types**: Text, number, date, boolean, link, custom
- **Overflow handling**: Truncation with tooltip, horizontal scroll

```jsx
<DataTable rows={rows} headers={headers} size="compact">
  {({ rows, headers, getHeaderProps, getRowProps }) => (
    <Table>
      <TableHead>
        <TableRow>
          {headers.map(header => (
            <TableHeader {...getHeaderProps({ header })}>
              {header.header}
            </TableHeader>
          ))}
        </TableRow>
      </TableHead>
      <TableBody>
        {rows.map(row => (
          <TableRow {...getRowProps({ row })}>
            {row.cells.map(cell => (
              <TableCell key={cell.id}>{cell.value}</TableCell>
            ))}
          </TableRow>
        ))}
      </TableBody>
    </Table>
  )}
</DataTable>
```

### Notifications

Carbon provides four notification types, each with clear purpose:

| Type | Use | Persistence |
|------|-----|-------------|
| Inline | Contextual, near the relevant element | Persistent until resolved |
| Toast | System-level, non-blocking | Auto-dismiss (configurable) |
| Actionable | Requires user response | Persistent |
| Banner | Page-level announcements | Persistent or dismissible |

## Data Visualization

Carbon provides a comprehensive charting library (`@carbon/charts`) that follows the same design principles:

- Color palettes designed for accessibility (colorblind-safe)
- Consistent axis, legend, and tooltip patterns
- Responsive sizing
- Dark theme support
- Chart types: bar, line, area, scatter, pie, donut, treemap, radar, meter, gauge

### Data Visualization Color Sequences

Carbon defines ordered color sequences to prevent visual chaos in multi-series charts:

```
1-Color:  Blue 60
2-Color:  Blue 60, Teal 50
3-Color:  Blue 60, Teal 50, Purple 60
4-Color:  Blue 60, Teal 50, Purple 60, Magenta 60
5-Color:  Blue 60, Teal 50, Purple 60, Magenta 60, Cyan 40
```

## When to Use Carbon

**Good fit:**
- Enterprise SaaS products, especially data-heavy ones
- Internal tools, admin panels, dashboards
- Products in regulated industries (finance, healthcare, government) where clarity trumps flair
- Multi-team organizations that need consistency across many products
- Products that display complex data (tables, charts, forms with many fields)

**Poor fit:**
- Consumer-facing mobile apps (too austere)
- Creative or media products (too restrained)
- Marketing websites (the productive type scale is too small for marketing impact)
- Products targeting younger demographics (Carbon feels institutional)
- Small teams that do not need the governance overhead

## Key Learnings to Borrow

Even if you are not building IBM products:

1. **The 2x grid with fixed gutters** -- Fixed gutters with fluid columns is more predictable than fully fluid grids. You always know how much space separates elements.
2. **Productive vs. expressive typography** -- Explicitly defining two typographic modes (product UI vs. marketing) prevents the constant tension of "this heading is too small for the landing page" / "this heading is too large for the settings panel."
3. **Data table density tiers** -- Offering compact (24px), short (40px), normal (48px), and tall (64px) row heights lets users control information density. Most systems only offer one or two sizes.
4. **Gray-first design** -- When the interface is mostly gray, the few colors that do appear carry maximum signal. Blue means interactive. Red means danger. Green means success. Nothing else competes.
5. **Structured spacing scales** -- Constrained spacing tokens prevent the "is this 12px or 14px or 15px?" debates that slow design reviews. If it is not in the scale, it does not exist.
6. **Data visualization as a system** -- Defining chart colors, axis styles, and legend patterns at the system level prevents every dashboard from inventing its own visual language.

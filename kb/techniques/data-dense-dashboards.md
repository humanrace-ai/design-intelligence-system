# Data-Dense Dashboards

Data density is a feature when users need to monitor, compare, or act on many metrics simultaneously. The goal is not minimalism -- it is clarity at high information density. Think Bloomberg Terminal, Grafana, or Linear: packed with data, but every element earns its space.

## When Density Is a Feature

Not every interface should be dense. Density is appropriate when:

- Users are professionals who spend hours per day in the tool
- The task involves monitoring, comparison, or pattern detection
- Users need to cross-reference multiple data points to make decisions
- Speed of comprehension matters more than aesthetic comfort
- Users will develop expertise and learn the interface over weeks

Density is wrong when the audience is casual, the task is infrequent, or the data is simple enough to not require it.

## Layout Principles

### Use CSS Grid for Dashboard Layouts

```css
.dashboard {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: var(--space-sm);
  padding: var(--space-sm);
}

/* Full-width panels */
.panel-wide {
  grid-column: 1 / -1;
}

/* Two-column panels */
.panel-half {
  grid-column: span 2;
}

/* KPI row across the top */
.kpi-strip {
  grid-column: 1 / -1;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: var(--space-xs);
}
```

### Small Multiples Over One Big Chart

Instead of one chart with 12 series overlaid, use 12 small charts with one series each. Small multiples let users compare patterns without the cognitive cost of decoding a legend:

```css
.small-multiples {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: var(--space-xs);
}

.small-multiple {
  background: var(--surface);
  padding: var(--space-xs);
  border-radius: 6px;
}

.small-multiple .chart {
  height: 80px;
  width: 100%;
}

.small-multiple .label {
  font-size: var(--step--2);
  color: var(--text-2);
  margin-block-start: var(--space-3xs);
}
```

## KPI Cards

KPI cards follow a strict hierarchy: the number is the primary element, the label is secondary, and the trend indicator is tertiary.

```html
<div class="kpi">
  <span class="kpi-value">2,847</span>
  <span class="kpi-label">Active Users</span>
  <span class="kpi-trend kpi-trend--up">+12.3%</span>
</div>
```

```css
.kpi {
  display: flex;
  flex-direction: column;
  padding: var(--space-xs) var(--space-sm);
  background: var(--surface);
  border-radius: 8px;
  border: 1px solid var(--border);
}

.kpi-value {
  font-size: var(--step-2);
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  line-height: 1.1;
  color: var(--text-1);
}

.kpi-label {
  font-size: var(--step--2);
  color: var(--text-3);
  margin-block-start: 2px;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.kpi-trend {
  font-size: var(--step--2);
  font-weight: 600;
  font-variant-numeric: tabular-nums;
  margin-block-start: var(--space-3xs);
}

.kpi-trend--up { color: var(--success); }
.kpi-trend--down { color: var(--danger); }
.kpi-trend--flat { color: var(--text-3); }
```

**Do not use color as the only signal.** The trend arrow/icon and +/- prefix communicate direction for colorblind users. Color reinforces, it does not replace.

## Sparklines

Sparklines are word-sized charts that convey trend without requiring dedicated chart space. Implement with inline SVG:

```html
<span class="sparkline">
  <svg viewBox="0 0 100 24" preserveAspectRatio="none">
    <polyline
      points="0,20 10,18 20,15 30,17 40,12 50,10 60,8 70,11 80,6 90,4 100,2"
      fill="none"
      stroke="currentColor"
      stroke-width="1.5"
      vector-effect="non-scaling-stroke"
    />
  </svg>
</span>
```

```css
.sparkline {
  display: inline-block;
  width: 80px;
  height: 20px;
  vertical-align: middle;
  color: var(--text-2);
}

.sparkline svg {
  width: 100%;
  height: 100%;
}

/* Color sparklines by trend */
.sparkline--positive { color: var(--success); }
.sparkline--negative { color: var(--danger); }
.sparkline--neutral  { color: var(--text-3); }
```

Sparklines work best next to the number they describe, inside table cells, or within KPI cards.

## Table Design

Tables are the backbone of data-dense interfaces. Good table design makes the difference between usable and overwhelming.

### Core Table Styles

```css
.data-table {
  width: 100%;
  border-collapse: collapse;
  font-size: var(--step--1);
  font-variant-numeric: tabular-nums;
}

.data-table th {
  position: sticky;
  top: 0;
  z-index: 1;
  background: var(--surface);
  padding: var(--space-3xs) var(--space-xs);
  text-align: left;
  font-weight: 600;
  font-size: var(--step--2);
  color: var(--text-2);
  text-transform: uppercase;
  letter-spacing: 0.04em;
  border-block-end: 2px solid var(--border-strong);
  white-space: nowrap;
}

.data-table td {
  padding: var(--space-3xs) var(--space-xs);
  border-block-end: 1px solid var(--border);
  color: var(--text-1);
}

/* Compact mode -- tighter rows for maximum density */
.data-table--compact td,
.data-table--compact th {
  padding: 4px var(--space-xs);
}

/* Alternating row backgrounds for tracking across wide tables */
.data-table tbody tr:nth-child(even) {
  background: oklch(from var(--surface) calc(l - 0.02) c h);
}

/* Hover highlight */
.data-table tbody tr:hover {
  background: var(--accent-subtle);
}
```

### Number Formatting

```css
/* Right-align numbers so decimal points line up */
.data-table td.num {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

/* Monospaced figures for alignment (tabular-nums) */
.data-table td.num,
.kpi-value,
.kpi-trend {
  font-variant-numeric: tabular-nums;
}
```

**Tabular figures** (`font-variant-numeric: tabular-nums`) give every digit the same width, so columns of numbers align vertically. This is essential for any table with numeric data. Most modern sans-serif fonts (Inter, Roboto, system-ui) support this feature.

### Consistent Decimal Places

Always format numbers to consistent decimal places within a column. If one row shows `12.50` and another shows `3.7`, the misalignment breaks scanning:

```
BAD:       GOOD:
12.5       12.50
3.7         3.70
156.23    156.23
8          8.00
```

### Sticky Headers and First Columns

```css
/* Sticky header */
.data-table thead {
  position: sticky;
  top: 0;
  z-index: 2;
}

/* Sticky first column for wide tables */
.data-table td:first-child,
.data-table th:first-child {
  position: sticky;
  left: 0;
  z-index: 1;
  background: var(--surface);
  border-inline-end: 1px solid var(--border-strong);
}
```

## Color Coding

Use color as a **secondary** signal, never the only one. Combine with icons, text labels, or position:

```css
/* Status indicators: shape + color */
.status {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: var(--step--2);
}

.status::before {
  content: '';
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex-shrink: 0;
}

.status--healthy::before { background: var(--success); }
.status--warning::before { background: var(--warning); }
.status--critical::before { background: var(--danger); }
.status--unknown::before { background: var(--text-3); }

/* Heatmap cells: use opacity for intensity, not hue variation */
.heat-low    { background: oklch(from var(--danger) l c h / 0.08); }
.heat-mid    { background: oklch(from var(--danger) l c h / 0.20); }
.heat-high   { background: oklch(from var(--danger) l c h / 0.40); }
.heat-extreme { background: oklch(from var(--danger) l c h / 0.60); }
```

## Progressive Density

Offer multiple density levels. Default to the medium density, let power users increase it:

```css
/* Density toggle via data attribute */
[data-density="comfortable"] {
  --row-padding: var(--space-xs);
  --table-font: var(--step-0);
  --card-padding: var(--space-sm);
}

[data-density="default"] {
  --row-padding: var(--space-3xs);
  --table-font: var(--step--1);
  --card-padding: var(--space-xs);
}

[data-density="compact"] {
  --row-padding: 3px;
  --table-font: var(--step--2);
  --card-padding: var(--space-3xs);
}

.data-table td {
  padding: var(--row-padding) var(--space-xs);
  font-size: var(--table-font);
}
```

## Progressive Disclosure

Not all data needs to be visible at once. Layer detail levels:

```css
/* Level 1: Summary view (default) */
.panel-summary { display: block; }
.panel-detail  { display: none; }
.panel-raw     { display: none; }

/* Level 2: Detailed view */
.panel[data-view="detail"] .panel-detail { display: block; }

/* Level 3: Raw data */
.panel[data-view="raw"] .panel-raw { display: block; }

/* Toggle buttons */
.view-toggle {
  display: flex;
  gap: 2px;
  background: var(--surface-ground);
  border-radius: 6px;
  padding: 2px;
}

.view-toggle button {
  padding: 4px 10px;
  border: none;
  border-radius: 4px;
  font-size: var(--step--2);
  background: transparent;
  color: var(--text-2);
  cursor: pointer;
}

.view-toggle button[aria-pressed="true"] {
  background: var(--surface);
  color: var(--text-1);
  font-weight: 600;
}
```

## Keyboard Shortcuts

Power users navigate dashboards by keyboard. Indicate available shortcuts:

```css
/* Keyboard shortcut hint */
kbd {
  display: inline-block;
  padding: 1px 5px;
  font-family: var(--font-mono);
  font-size: var(--step--2);
  background: var(--surface-ground);
  border: 1px solid var(--border);
  border-radius: 3px;
  color: var(--text-2);
  line-height: 1.4;
}

/* Show hints on focus/hover of actionable items */
.action .shortcut-hint {
  opacity: 0;
  transition: opacity 150ms ease;
}

.action:hover .shortcut-hint,
.action:focus-within .shortcut-hint {
  opacity: 1;
}
```

## Scrollable Containers

For panels that overflow, provide clear scroll affordances:

```css
.scroll-panel {
  max-height: 400px;
  overflow-y: auto;
  overscroll-behavior: contain;

  /* Custom scrollbar styling */
  scrollbar-width: thin;
  scrollbar-color: var(--border) transparent;
}

.scroll-panel::-webkit-scrollbar {
  width: 6px;
}

.scroll-panel::-webkit-scrollbar-thumb {
  background: var(--border);
  border-radius: 3px;
}

.scroll-panel::-webkit-scrollbar-thumb:hover {
  background: var(--border-strong);
}

/* Scroll shadow gradient to indicate more content */
.scroll-panel {
  background:
    linear-gradient(var(--surface) 30%, transparent),
    linear-gradient(transparent, var(--surface) 70%),
    linear-gradient(oklch(0 0 0 / 0.06), transparent 30%),
    linear-gradient(transparent 70%, oklch(0 0 0 / 0.06));
  background-size: 100% 40px, 100% 40px, 100% 14px, 100% 14px;
  background-attachment: local, local, scroll, scroll;
  background-repeat: no-repeat;
  background-position: top, bottom, top, bottom;
}
```

## Reference Interfaces

Study these for inspiration on density done well:

| Interface | What It Does Well |
|-----------|------------------|
| **Linear** | Clean density, keyboard-first, information hierarchy |
| **Grafana** | Panel system, flexible layouts, query-driven |
| **Figma** | Dense property panels, contextual density |
| **Bloomberg Terminal** | Maximum density for experts, color-coded status |
| **GitHub Issues** | Filterable tables, inline metadata |
| **Datadog** | Dashboard composition, widget variety |

## Anti-Patterns

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| Pie charts for comparison | Hard to compare angles | Use bar charts |
| 3D effects on charts | Distort values, waste space | Use flat 2D |
| Decorative chart borders | Waste pixels | Remove or use hairline |
| Center-aligned numbers | Cannot compare magnitudes | Right-align numbers |
| Proportional (non-tabular) figures | Columns misalign | Use `tabular-nums` |
| Rainbow color coding | No natural ordering | Use single-hue intensity scale |
| Large card padding | Wastes space in dense layouts | Use compact spacing |
| Truncated labels without tooltip | Information is hidden | Show on hover |

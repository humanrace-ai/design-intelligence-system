# Fluid Typography

Fluid typography uses CSS `clamp()` to create text that scales smoothly between minimum and maximum sizes based on viewport width, eliminating breakpoint-based jumps entirely. Combined with modular type scales, it produces consistent, proportional hierarchies that work across every screen size without a single media query.

## The `clamp()` Function

`clamp(minimum, preferred, maximum)` constrains a value between a floor and ceiling. The preferred value uses viewport-relative units to create the fluid behavior:

```css
/* Font stays between 1rem and 1.5rem, scaling with viewport */
h1 {
  font-size: clamp(1rem, 0.5rem + 2.5vw, 1.5rem);
}
```

How to read this:
- Below ~320px viewport: font-size locks at `1rem`
- Between ~320px and ~1200px: font-size scales fluidly
- Above ~1200px viewport: font-size locks at `1.5rem`

## Calculating Fluid Values

The preferred value formula interpolates between two viewport widths:

```
preferred = minSize + (maxSize - minSize) * ((100vw - minViewport) / (maxViewport - minViewport))
```

In practice, this simplifies to a `rem + vw` expression. For a range of 1rem (16px) at 320px viewport to 1.5rem (24px) at 1200px viewport:

```
slope = (24 - 16) / (1200 - 320) = 8 / 880 = 0.00909
intercept = 16 - (0.00909 * 320) = 13.09px = 0.818rem
preferred = 0.818rem + 0.909vw

Result: clamp(1rem, 0.818rem + 0.909vw, 1.5rem)
```

You do not need to compute this by hand. Use the [Utopia type scale calculator](https://utopia.fyi/type/calculator/) to generate the values.

## Modular Type Scales

A modular scale multiplies a base size by a ratio to produce each step. Pick one ratio and use it consistently:

| Ratio | Name | Character |
|-------|------|-----------|
| 1.125 | Minor Second | Tight, compact interfaces |
| 1.200 | Minor Third | General purpose, good default |
| 1.250 | Major Third | Clear hierarchy, editorial |
| 1.333 | Perfect Fourth | Strong hierarchy, marketing |
| 1.500 | Perfect Fifth | Dramatic, headline-driven |
| 1.618 | Golden Ratio | Classical proportions |

### Recommendation

Use **Minor Third (1.2)** for applications and dashboards. Use **Major Third (1.25)** or **Perfect Fourth (1.333)** for marketing and editorial content where strong visual hierarchy matters.

## Complete Fluid Type Scale

Using the Utopia approach with Minor Third (1.2) ratio, scaling from 320px to 1200px viewport:

```css
:root {
  /* Step -2: Small / Caption */
  --font-size-xs: clamp(0.6944rem, 0.6623rem + 0.1608vw, 0.8rem);

  /* Step -1: Small body */
  --font-size-sm: clamp(0.8333rem, 0.7847rem + 0.2431vw, 1rem);

  /* Step 0: Body (base) */
  --font-size-base: clamp(1rem, 0.9286rem + 0.3571vw, 1.25rem);

  /* Step 1: Large body / H4 */
  --font-size-md: clamp(1.2rem, 1.0964rem + 0.5179vw, 1.5625rem);

  /* Step 2: H3 */
  --font-size-lg: clamp(1.44rem, 1.2914rem + 0.7429vw, 1.9531rem);

  /* Step 3: H2 */
  --font-size-xl: clamp(1.728rem, 1.5171rem + 1.0543vw, 2.4414rem);

  /* Step 4: H1 */
  --font-size-2xl: clamp(2.0736rem, 1.7786rem + 1.4750vw, 3.0518rem);

  /* Step 5: Display */
  --font-size-3xl: clamp(2.4883rem, 2.0807rem + 2.0382vw, 3.8147rem);
}
```

Apply them semantically:

```css
body { font-size: var(--font-size-base); }
small, .caption { font-size: var(--font-size-xs); }
h4 { font-size: var(--font-size-md); }
h3 { font-size: var(--font-size-lg); }
h2 { font-size: var(--font-size-xl); }
h1 { font-size: var(--font-size-2xl); }
.display { font-size: var(--font-size-3xl); }
```

## Fluid Spacing

Apply the same `clamp()` approach to spacing for consistent rhythm:

```css
:root {
  /* Space scale -- matches type scale ratios */
  --space-3xs: clamp(0.25rem, 0.2143rem + 0.1786vw, 0.375rem);
  --space-2xs: clamp(0.5rem, 0.4286rem + 0.3571vw, 0.75rem);
  --space-xs:  clamp(0.75rem, 0.6429rem + 0.5357vw, 1.125rem);
  --space-sm:  clamp(1rem, 0.8571rem + 0.7143vw, 1.5rem);
  --space-md:  clamp(1.5rem, 1.2857rem + 1.0714vw, 2.25rem);
  --space-lg:  clamp(2rem, 1.7143rem + 1.4286vw, 3rem);
  --space-xl:  clamp(3rem, 2.5714rem + 2.1429vw, 4.5rem);
  --space-2xl: clamp(4rem, 3.4286rem + 2.8571vw, 6rem);
}

/* Usage */
.section { padding-block: var(--space-xl); }
.card { padding: var(--space-sm); gap: var(--space-xs); }
.stack > * + * { margin-block-start: var(--space-sm); }
```

## Line Height That Scales

Larger text needs tighter line height. Do not use a single `line-height` value across all sizes:

```css
:root {
  --leading-tight: 1.1;    /* Display, H1 */
  --leading-snug: 1.25;    /* H2, H3 */
  --leading-normal: 1.5;   /* Body text */
  --leading-relaxed: 1.65; /* Small text, captions */
}

h1 { line-height: var(--leading-tight); }
h2, h3 { line-height: var(--leading-snug); }
body { line-height: var(--leading-normal); }
small { line-height: var(--leading-relaxed); }
```

For truly fluid line height:

```css
h1 {
  font-size: var(--font-size-2xl);
  line-height: clamp(1.1, 0.9 + 0.5vw, 1.3);
}
```

## Variable Fonts

Variable fonts let you interpolate weight, width, and optical size along continuous axes instead of jumping between fixed values:

```css
@font-face {
  font-family: 'Inter';
  src: url('Inter-Variable.woff2') format('woff2-variations');
  font-weight: 100 900;          /* Weight axis range */
  font-stretch: 75% 125%;        /* Width axis range */
  font-display: swap;
}

body {
  font-family: 'Inter', system-ui, sans-serif;
  font-weight: 400;
  /* Fluid weight: slightly heavier on small screens for readability */
  font-variation-settings: 'wght' clamp(400, 380 + 0.5vw, 420);
}

/* Optical size axis -- auto-adjusts detail for small/large rendering */
h1 {
  font-variation-settings: 'opsz' 48;
}
small {
  font-variation-settings: 'opsz' 12;
}
```

## Container Query Typography

Use `cqi` (container query inline) units for typography that responds to its container, not the viewport:

```css
.card {
  container-type: inline-size;
  container-name: card;
}

@container card (min-inline-size: 300px) {
  .card-title {
    font-size: clamp(1rem, 3cqi, 1.5rem);
  }
}

/* Or without a container query -- cqi works directly */
.card-title {
  font-size: clamp(1rem, 4cqi + 0.5rem, 2rem);
}
```

This is essential for component-based design where a card might appear in a sidebar (narrow) or main content area (wide) without changing its CSS class.

## Accessibility Considerations

Fluid typography with viewport units can prevent users from zooming text, which violates WCAG 1.4.4 (Resize Text). Mitigations:

1. **Always include a `rem` component** in the preferred value. `clamp(1rem, 0.8rem + 1vw, 2rem)` zooms with the user's font size preference because of the `0.8rem` base.

2. **Never use `vw` alone** as the preferred value. `clamp(1rem, 3vw, 2rem)` ignores user zoom entirely at mid-range viewports.

3. **Test with browser zoom** at 200%. All text should scale proportionally.

```css
/* BAD: ignores user zoom */
h1 { font-size: clamp(1.5rem, 5vw, 3rem); }

/* GOOD: rem base ensures zoom works */
h1 { font-size: clamp(1.5rem, 1rem + 2.5vw, 3rem); }
```

## Measure (Line Length)

Fluid type is only half the equation. Constrain line length for readability:

```css
.prose {
  max-inline-size: 65ch;    /* 45-75 characters is the readable range */
  font-size: var(--font-size-base);
}

/* Wider measure for larger text */
h1 { max-inline-size: 25ch; }
h2 { max-inline-size: 35ch; }
```

The `ch` unit is relative to the width of the "0" character, making it a natural fit for constraining measure.

## Quick Setup Template

Copy this into any project for a complete fluid type and space system:

```css
:root {
  /* Type scale: Minor Third (1.2), 320px-1200px viewport */
  --step--2: clamp(0.6944rem, 0.6623rem + 0.1608vw, 0.8rem);
  --step--1: clamp(0.8333rem, 0.7847rem + 0.2431vw, 1rem);
  --step-0:  clamp(1rem, 0.9286rem + 0.3571vw, 1.25rem);
  --step-1:  clamp(1.2rem, 1.0964rem + 0.5179vw, 1.5625rem);
  --step-2:  clamp(1.44rem, 1.2914rem + 0.7429vw, 1.9531rem);
  --step-3:  clamp(1.728rem, 1.5171rem + 1.0543vw, 2.4414rem);
  --step-4:  clamp(2.0736rem, 1.7786rem + 1.4750vw, 3.0518rem);
  --step-5:  clamp(2.4883rem, 2.0807rem + 2.0382vw, 3.8147rem);

  /* Space scale: matches type proportions */
  --space-xs: clamp(0.75rem, 0.6429rem + 0.5357vw, 1.125rem);
  --space-s:  clamp(1rem, 0.8571rem + 0.7143vw, 1.5rem);
  --space-m:  clamp(1.5rem, 1.2857rem + 1.0714vw, 2.25rem);
  --space-l:  clamp(2rem, 1.7143rem + 1.4286vw, 3rem);
  --space-xl: clamp(3rem, 2.5714rem + 2.1429vw, 4.5rem);
}

body {
  font-size: var(--step-0);
  line-height: 1.5;
}
```

# OKLCH Color Engineering

OKLCH is the perceptually uniform color space that makes consistent, accessible palettes trivially easy to build. It replaces HSL/RGB as the foundation for modern CSS color systems because equal lightness values actually look equally bright across all hues.

## Why OKLCH Over HSL and RGB

HSL lies to you. `hsl(60, 100%, 50%)` (yellow) and `hsl(240, 100%, 50%)` (blue) both claim 50% lightness, but yellow looks dramatically brighter. This means you cannot build a palette by holding lightness constant and rotating hue -- the results will have wildly inconsistent perceived brightness.

OKLCH fixes this. It was designed by Bjorn Ottosson (2020) specifically so that equal `L` values produce equal perceived brightness regardless of hue. This single property makes palette generation, accessibility checking, and dark mode implementation fundamentally simpler.

| Channel | Range | Controls |
|---------|-------|----------|
| **L** (Lightness) | 0 to 1 | Perceived brightness (0 = black, 1 = white) |
| **C** (Chroma) | 0 to ~0.37 | Color intensity / saturation |
| **H** (Hue) | 0 to 360 | Color identity (red, blue, green, etc.) |

## The CSS `oklch()` Function

```css
/* Basic syntax */
.brand {
  color: oklch(0.7 0.15 250);          /* L=0.7, C=0.15, H=250 (blue) */
  background: oklch(0.95 0.03 250);    /* Same hue, very light tint */
  border-color: oklch(0.4 0.15 250);   /* Same hue, dark shade */
}

/* With alpha */
.overlay {
  background: oklch(0.2 0.05 250 / 0.8);  /* 80% opacity */
}
```

## Building Palettes with Consistent Lightness

The key insight: hold `L` constant, vary `H`, and every color in your palette will look equally prominent. This is impossible with HSL.

```css
:root {
  /* Functional palette -- all L=0.65, all C=0.18 */
  --color-info:    oklch(0.65 0.18 250);   /* Blue */
  --color-success: oklch(0.65 0.18 155);   /* Green */
  --color-warning: oklch(0.65 0.18 85);    /* Amber */
  --color-danger:  oklch(0.65 0.18 25);    /* Red */

  /* All four colors have identical perceived brightness.
     In HSL, you'd need to manually adjust each lightness value
     to compensate for perceptual differences. */
}
```

### Generating Shade Scales

Create a 9-step scale by varying only the lightness channel:

```css
:root {
  --blue-50:  oklch(0.97 0.02 250);
  --blue-100: oklch(0.93 0.04 250);
  --blue-200: oklch(0.87 0.08 250);
  --blue-300: oklch(0.78 0.12 250);
  --blue-400: oklch(0.70 0.15 250);
  --blue-500: oklch(0.62 0.18 250);   /* Base */
  --blue-600: oklch(0.53 0.18 250);
  --blue-700: oklch(0.44 0.16 250);
  --blue-800: oklch(0.35 0.12 250);
  --blue-900: oklch(0.25 0.08 250);
}
```

Notice chroma decreases at the extremes (very light and very dark). This is intentional -- high chroma at extreme lightness values falls outside the sRGB gamut and will be clipped.

## Tint and Shade Generation with `color-mix()`

Instead of manually computing every shade, use `color-mix()` in OKLCH space:

```css
:root {
  --primary: oklch(0.62 0.18 250);

  /* Tints: mix with white in OKLCH */
  --primary-100: color-mix(in oklch, var(--primary) 15%, white);
  --primary-200: color-mix(in oklch, var(--primary) 30%, white);
  --primary-300: color-mix(in oklch, var(--primary) 50%, white);
  --primary-400: color-mix(in oklch, var(--primary) 75%, white);

  /* Shades: mix with black in OKLCH */
  --primary-600: color-mix(in oklch, var(--primary) 75%, black);
  --primary-700: color-mix(in oklch, var(--primary) 55%, black);
  --primary-800: color-mix(in oklch, var(--primary) 40%, black);
  --primary-900: color-mix(in oklch, var(--primary) 25%, black);
}
```

This works because OKLCH mixing produces perceptually even gradations. Mixing in sRGB produces muddy, non-linear steps.

## Relative Color Syntax

CSS relative colors let you derive new colors by transforming channels of an existing color. This is the most powerful technique for dynamic theming:

```css
:root {
  --brand: oklch(0.62 0.18 250);

  /* Lighten by increasing L */
  --brand-light: oklch(from var(--brand) calc(l + 0.2) c h);

  /* Darken by decreasing L */
  --brand-dark: oklch(from var(--brand) calc(l - 0.2) c h);

  /* Desaturate by reducing C */
  --brand-muted: oklch(from var(--brand) l calc(c - 0.08) h);

  /* Complementary: rotate hue 180 degrees */
  --brand-complement: oklch(from var(--brand) l c calc(h + 180));

  /* Analogous: rotate hue 30 degrees */
  --brand-analogous: oklch(from var(--brand) l c calc(h + 30));
}
```

**Browser support**: Chrome 111+, Firefox 113+, Safari 16.2+. Relative color syntax: Chrome 119+, Firefox 128+, Safari 16.4+.

## Dark Mode via Lightness Inversion

With OKLCH, you do not need separate palettes for dark mode. Invert the lightness channel:

```css
:root {
  --surface-l: 0.97;
  --on-surface-l: 0.2;
  --primary: oklch(0.55 0.18 250);
}

@media (prefers-color-scheme: dark) {
  :root {
    --surface-l: 0.15;
    --on-surface-l: 0.9;
    /* Reduce chroma in dark mode to prevent eye strain */
    --primary: oklch(0.72 0.14 250);
  }
}

body {
  background: oklch(var(--surface-l) 0.01 250);
  color: oklch(var(--on-surface-l) 0.01 250);
}
```

The key: in dark mode, raise lightness for primary colors (they need to be brighter on dark backgrounds) and reduce chroma (saturated colors on dark backgrounds cause visual fatigue).

## The `light-dark()` Function

The CSS `light-dark()` function selects one of two values based on the active color scheme, eliminating the need for media queries in many cases:

```css
:root {
  color-scheme: light dark;
}

.card {
  background: light-dark(oklch(0.98 0.01 250), oklch(0.22 0.02 250));
  color: light-dark(oklch(0.2 0.02 250), oklch(0.92 0.02 250));
  border-color: light-dark(oklch(0.88 0.02 250), oklch(0.32 0.02 250));
}
```

## Accessible Contrast via Lightness Difference

Because OKLCH lightness is perceptually uniform, you can approximate contrast ratios using the lightness difference alone:

```css
/*
  Rule of thumb for OKLCH contrast:
  - L difference >= 0.40 roughly meets WCAG AA for normal text
  - L difference >= 0.50 roughly meets WCAG AAA for normal text
  - L difference >= 0.30 roughly meets AA for large text

  Example: text at L=0.2 on background L=0.97 = difference of 0.77 (excellent)
  Example: text at L=0.45 on background L=0.97 = difference of 0.52 (good)
  Example: text at L=0.65 on background L=0.97 = difference of 0.32 (marginal)
*/
```

This is an approximation. Always verify with a proper contrast checker. But it lets you build palettes that are accessible by construction rather than by accident.

## Complete Design Token System

Putting it all together -- a production-ready color token system:

```css
:root {
  color-scheme: light dark;

  /* Brand definition: single source of truth */
  --brand-hue: 250;
  --brand-chroma: 0.18;

  /* Semantic surfaces */
  --surface-0: light-dark(oklch(1.0 0 0), oklch(0.13 0.01 var(--brand-hue)));
  --surface-1: light-dark(oklch(0.97 0.005 var(--brand-hue)), oklch(0.18 0.01 var(--brand-hue)));
  --surface-2: light-dark(oklch(0.94 0.01 var(--brand-hue)), oklch(0.23 0.015 var(--brand-hue)));
  --surface-3: light-dark(oklch(0.91 0.015 var(--brand-hue)), oklch(0.28 0.02 var(--brand-hue)));

  /* Text */
  --text-primary: light-dark(oklch(0.15 0.01 var(--brand-hue)), oklch(0.93 0.01 var(--brand-hue)));
  --text-secondary: light-dark(oklch(0.40 0.02 var(--brand-hue)), oklch(0.70 0.02 var(--brand-hue)));
  --text-muted: light-dark(oklch(0.55 0.02 var(--brand-hue)), oklch(0.55 0.02 var(--brand-hue)));

  /* Interactive */
  --primary: light-dark(oklch(0.55 var(--brand-chroma) var(--brand-hue)), oklch(0.72 0.14 var(--brand-hue)));
  --primary-hover: light-dark(oklch(0.48 var(--brand-chroma) var(--brand-hue)), oklch(0.78 0.14 var(--brand-hue)));

  /* Status colors -- same L for equal visual weight */
  --success: light-dark(oklch(0.52 0.17 155), oklch(0.72 0.14 155));
  --warning: light-dark(oklch(0.55 0.17 85), oklch(0.75 0.14 85));
  --danger:  light-dark(oklch(0.55 0.20 25), oklch(0.72 0.16 25));

  /* Borders */
  --border: light-dark(oklch(0.85 0.01 var(--brand-hue)), oklch(0.32 0.02 var(--brand-hue)));
  --border-strong: light-dark(oklch(0.70 0.02 var(--brand-hue)), oklch(0.45 0.02 var(--brand-hue)));
}
```

## Chroma Limits by Lightness

Not all L/C combinations are displayable on sRGB screens. High chroma at extreme lightness values will be clipped. Safe maximums:

| Lightness (L) | Max safe Chroma (C) | Notes |
|---------------|---------------------|-------|
| 0.0 - 0.15 | ~0.04 | Very dark -- little room for color |
| 0.2 - 0.4 | ~0.15 | Dark tones |
| 0.4 - 0.7 | ~0.20 | Mid-range -- maximum color expression |
| 0.7 - 0.85 | ~0.12 | Light tones -- chroma decreases |
| 0.85 - 1.0 | ~0.05 | Near white -- minimal chroma |

These are approximate for sRGB. P3 displays support higher chroma values.

## Gradients in OKLCH

Always specify OKLCH as the interpolation space for gradients to avoid the muddy middle problem:

```css
.gradient {
  /* Muddy in sRGB */
  background: linear-gradient(in srgb, oklch(0.65 0.25 30), oklch(0.65 0.25 250));

  /* Clean in OKLCH -- interpolates through vivid hues */
  background: linear-gradient(in oklch, oklch(0.65 0.25 30), oklch(0.65 0.25 250));

  /* Shorter hue path (clockwise) */
  background: linear-gradient(in oklch shorter hue, oklch(0.65 0.25 30), oklch(0.65 0.25 250));

  /* Longer hue path (counter-clockwise through more hues) */
  background: linear-gradient(in oklch longer hue, oklch(0.65 0.25 30), oklch(0.65 0.25 250));
}
```

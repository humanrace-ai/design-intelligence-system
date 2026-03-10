# Dark Mode Done Right

Dark mode is not color inversion -- it is a separate visual design with its own rules for contrast, elevation, and color intensity. Getting it wrong produces interfaces that feel like an afterthought; getting it right produces interfaces that users genuinely prefer.

## Do Not Just Invert

The most common dark mode mistake is swapping white backgrounds for black and calling it done. This fails because:

- Pure black (`#000`) backgrounds cause excessive contrast with white text, producing halation (bright text bleeding into the background) that causes eye strain
- Colors that look good on light backgrounds become garish on dark ones
- Shadows (the primary depth cue in light mode) are invisible on dark backgrounds
- The visual hierarchy that relied on whitespace and shadows breaks entirely

Dark mode requires deliberate design decisions at every level.

## Surface Hierarchy via Lightness

In dark mode, communicate depth through subtle lightness shifts. Higher elevation surfaces are lighter:

```css
:root {
  color-scheme: light dark;

  /* Surface hierarchy -- light mode uses white + shadow */
  --surface-ground: light-dark(oklch(0.97 0.005 250), oklch(0.13 0.01 250));
  --surface-0:      light-dark(oklch(1.0 0 0),        oklch(0.17 0.01 250));
  --surface-1:      light-dark(oklch(1.0 0 0),        oklch(0.21 0.012 250));
  --surface-2:      light-dark(oklch(1.0 0 0),        oklch(0.25 0.014 250));
  --surface-3:      light-dark(oklch(1.0 0 0),        oklch(0.29 0.016 250));

  /* In light mode: all surfaces are white, depth comes from shadows.
     In dark mode: each level is slightly lighter, no shadows needed. */
}

.page       { background: var(--surface-ground); }
.card       { background: var(--surface-1); }
.dropdown   { background: var(--surface-2); }
.tooltip    { background: var(--surface-3); }
```

The Material Design 3 elevation model adds 1-3% lightness per elevation level. This is subtle but effective -- the eye detects the hierarchy without conscious effort.

## Reduce Chroma in Dark Mode

Saturated colors on dark backgrounds cause eye strain and visual vibration. Reduce chroma by 15-25% in dark mode:

```css
:root {
  --primary: light-dark(
    oklch(0.55 0.20 250),   /* Light: full chroma */
    oklch(0.72 0.14 250)    /* Dark: reduced chroma, higher lightness */
  );

  --success: light-dark(
    oklch(0.52 0.18 155),
    oklch(0.70 0.13 155)
  );

  --danger: light-dark(
    oklch(0.55 0.22 25),
    oklch(0.72 0.16 25)
  );

  --warning: light-dark(
    oklch(0.60 0.18 85),
    oklch(0.75 0.13 85)
  );
}
```

Notice the pattern: in dark mode, lightness goes up (so the color is visible on dark backgrounds) while chroma goes down (so it does not assault the eyes).

## The `light-dark()` Function

`light-dark()` returns its first value in light mode and second in dark mode, based on the computed `color-scheme`. This eliminates `prefers-color-scheme` media queries for most color definitions:

```css
:root {
  color-scheme: light dark;   /* Required to activate light-dark() */
}

.text-primary {
  color: light-dark(oklch(0.15 0.01 250), oklch(0.93 0.01 250));
}

.border {
  border-color: light-dark(oklch(0.85 0.01 250), oklch(0.30 0.02 250));
}
```

**Browser support**: Chrome 123+, Firefox 120+, Safari 17.5+. For older browsers, use `prefers-color-scheme` as fallback:

```css
.card {
  /* Fallback */
  background: oklch(1.0 0 0);
  /* Modern */
  background: light-dark(oklch(1.0 0 0), oklch(0.17 0.01 250));
}
```

## The `color-scheme` Property

Setting `color-scheme` on `:root` tells the browser which modes your page supports. This affects:

- Default backgrounds, text colors, and form control styling
- Scrollbar appearance
- The `light-dark()` function activation

```css
/* Support both, prefer light */
:root { color-scheme: light dark; }

/* Force dark regardless of system preference */
:root { color-scheme: dark; }

/* Per-element override */
.always-light-section { color-scheme: light; }
```

For user-controlled theme toggles, combine with a data attribute:

```css
:root { color-scheme: light dark; }
:root[data-theme="light"] { color-scheme: light; }
:root[data-theme="dark"] { color-scheme: dark; }

/* All light-dark() values now respond to the data attribute */
```

```javascript
// Toggle theme
function setTheme(mode) {
  document.documentElement.setAttribute('data-theme', mode);
  localStorage.setItem('theme', mode);
}

// On load -- respect saved preference, then system preference
const saved = localStorage.getItem('theme');
if (saved) setTheme(saved);
```

## Typography Adjustments

Dark mode renders text differently due to subpixel antialiasing:

- On macOS, dark-on-light text appears thinner than light-on-dark text
- On Windows with ClearType, the effect is less pronounced but still present

Compensate:

```css
@media (prefers-color-scheme: dark) {
  body {
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    /* Optionally increase weight slightly */
    font-weight: calc(var(--body-weight, 400) + 20);
  }
}
```

With variable fonts:

```css
body {
  font-variation-settings: 'wght' light-dark(400, 420);
}
```

## Shadows and Borders

Shadows are invisible on dark backgrounds. Replace them:

```css
.card {
  /* Light mode: shadow for depth */
  box-shadow: light-dark(
    0 1px 3px oklch(0 0 0 / 0.12),
    none
  );

  /* Dark mode: subtle border for edge definition */
  border: 1px solid light-dark(
    transparent,
    oklch(1 0 0 / 0.06)
  );

  /* Or use the elevation-via-lightness approach (preferred) */
  background: var(--surface-1);
}
```

For elements that truly need shadow in dark mode (modals, dropdowns), use very dark, highly spread shadows:

```css
.modal {
  box-shadow: light-dark(
    0 8px 30px oklch(0 0 0 / 0.15),
    0 8px 40px oklch(0 0 0 / 0.5)
  );
}
```

## Images and Media

Images designed for light backgrounds look wrong on dark ones. Adjust:

```css
img {
  /* Slightly reduce brightness in dark mode */
  filter: light-dark(none, brightness(0.92));

  /* Add a subtle border so images don't bleed into the background */
  border: light-dark(none, 1px solid oklch(1 0 0 / 0.08));
  border-radius: 4px;
}

/* Decorative illustrations may need stronger adjustment */
.illustration {
  filter: light-dark(none, brightness(0.85) saturate(0.9));
}

/* Logos with transparency */
.logo {
  filter: light-dark(none, brightness(0.9));
}
```

For SVG icons, use `currentColor` so they inherit the text color automatically:

```css
.icon {
  fill: currentColor;
  color: var(--text-primary);
}
```

## Hover and Focus States

These are commonly forgotten in dark mode. Define them explicitly:

```css
.button-ghost {
  background: transparent;
  color: var(--primary);
  border: 1px solid var(--primary);
}

.button-ghost:hover {
  background: light-dark(
    oklch(from var(--primary) l c h / 0.08),    /* Light: tinted background */
    oklch(from var(--primary) l c h / 0.15)     /* Dark: stronger tint needed */
  );
}

.button-ghost:focus-visible {
  outline: 2px solid var(--primary);
  outline-offset: 2px;
  /* Focus rings need higher contrast in dark mode */
  outline-color: light-dark(var(--primary), oklch(0.80 0.14 250));
}
```

## Complete Dark Mode Template

A production-ready system putting all the pieces together:

```css
:root {
  color-scheme: light dark;

  /* Brand */
  --hue: 250;

  /* Surfaces */
  --bg:         light-dark(oklch(0.98 0.005 var(--hue)), oklch(0.13 0.01 var(--hue)));
  --surface:    light-dark(oklch(1.0 0 0), oklch(0.17 0.01 var(--hue)));
  --surface-raised: light-dark(oklch(1.0 0 0), oklch(0.22 0.012 var(--hue)));
  --surface-overlay: light-dark(oklch(1.0 0 0), oklch(0.27 0.014 var(--hue)));

  /* Text */
  --text-1: light-dark(oklch(0.15 0.01 var(--hue)), oklch(0.93 0.01 var(--hue)));
  --text-2: light-dark(oklch(0.40 0.02 var(--hue)), oklch(0.70 0.02 var(--hue)));
  --text-3: light-dark(oklch(0.55 0.015 var(--hue)), oklch(0.55 0.015 var(--hue)));

  /* Interactive */
  --accent:       light-dark(oklch(0.55 0.20 var(--hue)), oklch(0.72 0.14 var(--hue)));
  --accent-hover: light-dark(oklch(0.48 0.20 var(--hue)), oklch(0.78 0.14 var(--hue)));
  --accent-subtle: light-dark(oklch(0.55 0.20 var(--hue) / 0.08), oklch(0.72 0.14 var(--hue) / 0.15));

  /* Borders */
  --border:       light-dark(oklch(0.88 0.01 var(--hue)), oklch(0.30 0.015 var(--hue)));
  --border-strong: light-dark(oklch(0.75 0.015 var(--hue)), oklch(0.42 0.02 var(--hue)));

  /* Shadows */
  --shadow-sm: light-dark(0 1px 2px oklch(0 0 0 / 0.06), none);
  --shadow-md: light-dark(0 4px 12px oklch(0 0 0 / 0.10), 0 4px 20px oklch(0 0 0 / 0.4));
  --shadow-lg: light-dark(0 8px 30px oklch(0 0 0 / 0.15), 0 8px 40px oklch(0 0 0 / 0.5));
}

body {
  background: var(--bg);
  color: var(--text-1);
}

@media (prefers-color-scheme: dark) {
  body {
    -webkit-font-smoothing: antialiased;
  }

  img:not([src$=".svg"]) {
    filter: brightness(0.92);
    border: 1px solid oklch(1 0 0 / 0.06);
  }
}
```

## Common Mistakes

| Mistake | Why It Is Bad | Fix |
|---------|--------------|-----|
| Pure `#000` background | Causes halation with white text | Use `oklch(0.13 0.01 hue)` |
| Pure `#fff` text | Too much contrast, causes eye strain | Use `oklch(0.93 0.01 hue)` |
| Same chroma as light mode | Saturated colors vibrate on dark backgrounds | Reduce chroma 15-25% |
| Forgetting hover/focus states | Interactions break silently | Test every interactive element |
| Box shadows for depth | Invisible on dark backgrounds | Use surface lightness elevation |
| Testing dark mode last | Bugs accumulate, feels like an afterthought | Test both modes at every stage |
| Hard-coding colors per mode | Unmaintainable, easy to miss updates | Use `light-dark()` and CSS variables |
| Bright accent on dark card | Creates a "glowing" effect | Reduce accent chroma or use outline variant |

## Testing Checklist

Before shipping dark mode:

- [ ] Toggle between modes rapidly -- no flash of unstyled content
- [ ] Check all text meets WCAG AA contrast (4.5:1 normal, 3:1 large)
- [ ] Verify all interactive states (hover, focus, active, disabled) in both modes
- [ ] Check images have appropriate treatment
- [ ] Confirm shadows/borders provide depth cues in dark mode
- [ ] Test with system preference AND manual toggle
- [ ] Verify no pure black backgrounds or pure white text
- [ ] Check form controls, selects, and inputs are styled in both modes
- [ ] Test with browser default dark mode (the `color-scheme` fallback)

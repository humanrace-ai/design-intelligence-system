# Material Design 3 (Material You)

Material Design 3 is Google's most personal design system ever, built around the idea that software should adapt to the user rather than forcing users to adapt to it. It matters because its dynamic color system solved the "brand vs. personalization" tension that every other design system struggles with.

## Core Philosophy

Material Design 3 rests on three pillars:

1. **Personal** -- The interface adapts to the user's preferences (wallpaper-derived color, font size, contrast)
2. **Adaptive** -- Layouts respond not just to screen size but to device posture, input method, and context
3. **Expressive** -- Design is warm and organic rather than rigid and mechanical

The shift from M2 to M3 was a move away from opinionated, Google-branded aesthetics toward a system that becomes invisible -- serving the user's taste rather than imposing one.

## Dynamic Color: The Defining Feature

Dynamic Color is what separates M3 from every other design system. A single seed color (typically extracted from the user's wallpaper) generates a complete, accessible color scheme.

### How It Works

1. A source color is extracted (wallpaper, brand color, or user choice)
2. The HCT (Hue, Chroma, Tone) color space maps it through CAM16 perceptual modeling
3. Five tonal palettes are generated: Primary, Secondary, Tertiary, Neutral, Neutral Variant
4. Each palette contains 13 tonal steps (0, 10, 20, 30, 40, 50, 60, 70, 80, 90, 95, 99, 100)
5. Light and dark themes are derived by mapping roles to specific tonal steps

### Color Roles

| Role | Light Theme Tone | Dark Theme Tone | Purpose |
|------|-----------------|-----------------|---------|
| Primary | 40 | 80 | Key actions, active states |
| On Primary | 100 | 20 | Text/icons on primary |
| Primary Container | 90 | 30 | Less prominent primary areas |
| Secondary | 40 | 80 | Supporting elements |
| Tertiary | 40 | 80 | Contrasting accent |
| Surface | 99 | 10 | Background |
| On Surface | 10 | 90 | Body text |
| Error | 40 | 80 | Error states |

### Practical Implication

You never hard-code colors. You reference roles (`--md-sys-color-primary`), and the system resolves them. This means:
- Brand colors and user personalization coexist
- Dark mode is free -- it is just a different tonal mapping
- Accessibility contrast ratios are guaranteed by the tonal system

```css
/* M3 tokens in CSS */
.button-filled {
  background: var(--md-sys-color-primary);
  color: var(--md-sys-color-on-primary);
  border-radius: var(--md-sys-shape-corner-full);
}
```

## Shape System

M3 replaced M2's single border-radius with a shape scale:

| Token | Value | Used For |
|-------|-------|----------|
| None | 0dp | Sharp edges (dividers) |
| Extra Small | 4dp | Small elements (chips) |
| Small | 8dp | Buttons, text fields |
| Medium | 12dp | Cards, dialogs |
| Large | 16dp | FABs, navigation drawers |
| Extra Large | 28dp | Large sheets |
| Full | 50% | Pills, circular elements |

Shapes are softer and more rounded than M2. The overall feel is friendlier, less corporate.

## Typography

M3 uses a simplified type scale with five roles instead of M2's thirteen:

| Role | Default Size | Weight | Use |
|------|-------------|--------|-----|
| Display | 57/45/36 | 400 | Hero text, large numbers |
| Headline | 32/28/24 | 400 | Section headers |
| Title | 22/16/14 | 500 | Card titles, toolbar |
| Body | 16/14/12 | 400 | Paragraph text |
| Label | 14/12/11 | 500 | Buttons, tabs, captions |

Each role has Large, Medium, and Small variants. The default typeface is Roboto, but M3 encourages custom type through the `--md-ref-typeface-*` tokens.

## Elevation and Surface

M3 replaces drop shadows with **tonal elevation**. Instead of getting darker shadows at higher elevation, surfaces get a tinted overlay from the primary color:

```
Elevation 0: Surface color (no tint)
Elevation 1: Surface + 5% primary tint
Elevation 2: Surface + 8% primary tint
Elevation 3: Surface + 11% primary tint
Elevation 4: Surface + 12% primary tint
Elevation 5: Surface + 14% primary tint
```

This is subtler than shadow-based elevation and works better in dark mode, where shadows are invisible against dark backgrounds.

## Motion

M3 motion uses **easing and duration tokens**:

- **Emphasized**: For significant transitions (page changes, dialog entry). Uses `cubic-bezier(0.2, 0, 0, 1)`, 500ms
- **Emphasized Decelerate**: Entry animations. `cubic-bezier(0.05, 0.7, 0.1, 1)`, 400ms
- **Emphasized Accelerate**: Exit animations. `cubic-bezier(0.3, 0, 0.8, 0.15)`, 200ms
- **Standard**: For subtle changes (color, opacity). `cubic-bezier(0.2, 0, 0, 1)`, 300ms

The philosophy: entrances are slower (give users time to notice), exits are faster (get out of the way).

## Component Density

M3 components are larger and more touch-friendly than M2:

- Buttons: 40dp height (was 36dp)
- Text fields: 56dp height
- List items: 56-88dp depending on content
- FAB: 56dp (regular), 96dp (large)

This reflects the mobile-first reality. For desktop density, M3 provides density tokens that can compress spacing, but the defaults favor touch.

## Layout and Grid

M3 uses responsive layouts based on window size classes:

| Class | Width | Columns | Use |
|-------|-------|---------|-----|
| Compact | < 600dp | 4 | Phone portrait |
| Medium | 600-840dp | 8 | Tablet, foldable |
| Expanded | > 840dp | 12 | Desktop, landscape tablet |

Navigation adapts per class: bottom bar (compact), rail (medium), drawer (expanded).

## When to Use Material Design 3

**Good fit:**
- Android-first or Android-primary products
- Apps where user personalization matters
- Products that need to feel native on Google platforms
- Teams that want a comprehensive, well-documented system with strong tooling
- Projects using Jetpack Compose or Flutter

**Poor fit:**
- Products targeting only iOS (use Apple HIG instead -- M3 will feel foreign)
- Highly branded products where the brand identity must dominate (dynamic color may clash)
- Dense enterprise tools where M3's generous spacing wastes screen real estate
- Products that need to look unique -- M3 apps tend to look like M3 apps

## Key Learnings to Borrow

Even if you do not adopt M3 wholesale:

1. **Tonal color systems**: Generating palettes from a seed color through perceptual color science produces better results than hand-picking colors
2. **Role-based color tokens**: Reference semantic roles (primary, surface, error) instead of raw values -- makes theming trivial
3. **Tonal elevation over shadows**: Tinted surfaces communicate hierarchy without accessibility issues in dark mode
4. **Simplified type scales**: Five roles with three sizes each covers 95% of use cases -- you probably do not need thirteen type styles
5. **Shape as a design token**: Treating border-radius as a scale rather than ad-hoc values creates visual consistency

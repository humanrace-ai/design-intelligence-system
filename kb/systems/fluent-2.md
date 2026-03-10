# Microsoft Fluent Design System 2

Fluent 2 is Microsoft's design system for building interfaces that work across web, Windows, iOS, and Android while feeling natural on each platform. It matters because it solves the hardest design system problem: maintaining coherence across a product portfolio as diverse as Microsoft's (Teams, Outlook, Azure Portal, Office, VS Code) without forcing every product to look identical.

## Core Philosophy

Fluent 2 is built around five foundational elements:

1. **Light** -- Illumination creates a sense of hierarchy through how light interacts with surfaces
2. **Depth** -- Layering, shadows, and parallax establish spatial relationships
3. **Motion** -- Purposeful animation guides attention and provides continuity
4. **Material** -- Translucent surfaces (Acrylic, Mica) create a sense of place and context
5. **Scale** -- Experiences adapt seamlessly from small screens to large displays to spatial computing

The guiding ethos: Fluent is for work. It is optimized for productivity, not delight. Every decision serves getting things done faster, with less friction.

## Materials

Fluent 2's materials are what give it a distinct visual identity. They are not decorative -- each serves a functional purpose.

### Acrylic

A semi-transparent, frosted-glass material.

```css
/* Acrylic approximation in CSS */
.acrylic-surface {
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(30px) saturate(125%);
  border: 1px solid rgba(255, 255, 255, 0.18);
}
```

| Property | Value |
|----------|-------|
| Blur | 30px Gaussian |
| Tint opacity | 70% (light), 80% (dark) |
| Noise texture | 2% opacity overlay |
| Saturation boost | 125% |

**When to use**: Transient surfaces that overlay content -- flyouts, menus, command bars, popovers. Acrylic tells users "this is temporary and related to what's behind it."

**When NOT to use**: Primary content areas, backgrounds of scrollable regions (performance cost of blur during scroll).

### Mica

An opaque material subtly tinted with the user's desktop wallpaper color.

| Property | Value |
|----------|-------|
| Opacity | Fully opaque |
| Tint source | Desktop wallpaper base color |
| Active state | Wallpaper tint visible |
| Inactive state | Falls back to neutral gray |

**When to use**: App backgrounds, title bars. Mica grounds the app in the system environment without competing with content.

### Smoke

A dimming overlay that signals blocking interactions.

```css
.smoke-overlay {
  background: rgba(0, 0, 0, 0.4);  /* Light theme */
  /* background: rgba(0, 0, 0, 0.5); Dark theme */
}
```

**When to use**: Behind modal dialogs. Smoke tells users "everything underneath is unavailable right now."

## Color System

Fluent 2 uses a **neutral-first** color approach. The majority of the interface is gray -- color appears sparingly for interactive elements and status indicators.

### Brand Colors

Each Microsoft product has a brand color, but it is used minimally:

| Element | Color Usage |
|---------|-------------|
| Primary button | Brand color background |
| Active tab indicator | Brand color underline |
| Selected items | Brand color accent |
| Links | Brand color text |
| Everything else | Neutral grays |

### Neutral Palette (Light Theme)

| Token | Value | Use |
|-------|-------|-----|
| `colorNeutralBackground1` | #FFFFFF | Primary surface |
| `colorNeutralBackground2` | #FAFAFA | Secondary surface |
| `colorNeutralBackground3` | #F5F5F5 | Tertiary surface |
| `colorNeutralForeground1` | #242424 | Primary text |
| `colorNeutralForeground2` | #616161 | Secondary text |
| `colorNeutralForeground3` | #707070 | Placeholder text |
| `colorNeutralStroke1` | #D1D1D1 | Borders |

### Dark Mode Strategy

Fluent 2 dark mode is conservative. Surfaces are dark gray (#292929 base), not pure black. Text is off-white (#FFFFFF at 100% for primary, lower opacity for secondary). This reduces contrast harshness for extended work sessions.

## Typography

Fluent 2 uses **Segoe UI Variable** on Windows and falls back to platform-native fonts elsewhere.

### Type Ramp

| Style | Size | Weight | Line Height | Use |
|-------|------|--------|-------------|-----|
| Display | 68px | Semibold | 92px | Hero banners (rare) |
| Title 1 | 28px | Semibold | 36px | Page titles |
| Title 2 | 24px | Semibold | 32px | Section headers |
| Title 3 | 20px | Semibold | 28px | Card titles |
| Subtitle 1 | 20px | Regular | 28px | Secondary titles |
| Subtitle 2 | 16px | Semibold | 22px | Emphasized body |
| Body 1 | 14px | Regular | 20px | Primary body text |
| Body 2 | 12px | Regular | 16px | Secondary body text |
| Caption 1 | 12px | Regular | 16px | Metadata, timestamps |
| Caption 2 | 10px | Regular | 14px | Fine print |

### Enterprise Density

**14px body text** is notably smaller than Apple (17pt) or Material (16sp). This is intentional. Enterprise users work with information-dense screens -- emails, spreadsheets, dashboards -- where every pixel of vertical space matters.

## Layout and Spacing

### Spacing Scale

Fluent 2 uses a 4px base unit:

| Token | Value | Use |
|-------|-------|-----|
| `spacingHorizontalXXS` | 2px | Icon-to-text gap |
| `spacingHorizontalXS` | 4px | Tight spacing |
| `spacingHorizontalS` | 8px | Default internal padding |
| `spacingHorizontalM` | 12px | Between related elements |
| `spacingHorizontalL` | 16px | Section padding |
| `spacingHorizontalXL` | 20px | Large gaps |
| `spacingHorizontalXXL` | 24px | Page margins |

### Density Modes

Fluent 2 supports explicit density configurations -- an acknowledgment that the same component may need to be compact in a data table and spacious in a settings page:

| Mode | Row Height | Padding | When |
|------|-----------|---------|------|
| Compact | 24px | 4px 8px | Data tables, tree views |
| Regular | 32px | 6px 12px | Default for most UI |
| Spacious | 44px | 8px 16px | Touch targets, onboarding |

## Component Design

### Borders and Corners

Fluent 2 uses a modest border-radius scale:

| Token | Value | Use |
|-------|-------|-----|
| `borderRadiusNone` | 0 | Dividers |
| `borderRadiusSmall` | 2px | Tags, badges |
| `borderRadiusMedium` | 4px | Buttons, inputs, cards |
| `borderRadiusLarge` | 6px | Dialogs, popovers |
| `borderRadiusXLarge` | 8px | Large containers |
| `borderRadiusCircular` | 50% | Avatars |

These are deliberately restrained. No 12-16px radius pills here -- Fluent is rectilinear, professional.

### Shadows

Fluent 2 defines four shadow levels:

```css
/* Shadow tokens */
--shadow2: 0 1px 2px rgba(0,0,0,0.14), 0 0 2px rgba(0,0,0,0.12);
--shadow4: 0 2px 4px rgba(0,0,0,0.14), 0 0 2px rgba(0,0,0,0.12);
--shadow8: 0 4px 8px rgba(0,0,0,0.14), 0 0 2px rgba(0,0,0,0.12);
--shadow16: 0 8px 16px rgba(0,0,0,0.14), 0 0 2px rgba(0,0,0,0.12);
```

Each shadow has a key shadow (directional) and an ambient shadow (omnidirectional). The two-shadow approach produces more realistic depth.

### Icons

Fluent 2 icons come in four styles:

| Style | When |
|-------|------|
| Regular (outlined) | Default state |
| Filled | Selected / active state |
| Light | On dark backgrounds |
| Color | Brand-specific (app icons) |

Toggle between regular and filled to indicate selection state (e.g., navigation items).

## Motion

### Duration Scale

| Token | Value | Use |
|-------|-------|-----|
| Ultra-fast | 50ms | Micro-interactions (hover highlight) |
| Faster | 100ms | Tooltips, small reveals |
| Fast | 150ms | Menu open, dropdown expand |
| Normal | 200ms | Page transitions |
| Slow | 300ms | Complex transitions |
| Slower | 400ms | Full-screen modal entry |

### Easing

- **Ease out** (decelerate): `cubic-bezier(0, 0, 0, 1)` -- Elements entering the screen
- **Ease in** (accelerate): `cubic-bezier(1, 0, 1, 1)` -- Elements leaving the screen
- **Ease** (both): `cubic-bezier(0.33, 0, 0.67, 1)` -- In-place transitions

Motion in Fluent 2 is fast and functional. There is no "delight" animation -- every movement exists to communicate a state change.

## When to Use Fluent 2

**Good fit:**
- Microsoft ecosystem products (Teams apps, Outlook add-ins, Azure portal extensions)
- Enterprise productivity tools where density and efficiency matter
- Windows-first desktop applications
- Data-heavy interfaces (dashboards, admin panels, CRMs)
- Cross-platform apps that include Windows as a primary target

**Poor fit:**
- Consumer-facing mobile apps (feels too "businessy")
- Creative tools where visual expressiveness matters
- Marketing sites or landing pages (Fluent's restraint reads as bland in marketing contexts)
- iOS-only apps (users expect Apple-native patterns)
- Products where brand personality needs to dominate the interface

## Key Learnings to Borrow

Even outside the Microsoft ecosystem:

1. **Materials with purpose** -- Acrylic for transient, Mica for grounding, Smoke for blocking. Each material communicates a specific relationship between surfaces. Steal this taxonomy even if you do not use the exact effects.
2. **Density as a first-class design token** -- Supporting compact, regular, and spacious modes from the start is far easier than retrofitting density controls later. Enterprise tools that do not offer density options frustrate power users.
3. **Neutral-first color** -- Using color sparingly makes the color that does appear more meaningful. If everything is colorful, nothing stands out.
4. **Small body text for productivity** -- 14px body text is a deliberate trade-off: less comfortable to read in isolation, but it lets users see more data per screen. For tools people use 8 hours a day, this is the right call.
5. **Two-shadow model** -- Combining a key shadow (directional, from light source) with an ambient shadow (uniform, from everywhere) produces more natural depth than a single box-shadow.
6. **Icon state toggling** -- Using outlined icons for default and filled icons for selected states is a clean, accessible way to show selection without relying solely on color.

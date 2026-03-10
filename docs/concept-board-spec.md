# Concept Board HTML Format Specification

A concept board is a **single self-contained HTML file** that presents a complete visual design direction. It's not a working app — it's a rendered specimen showing the entire aesthetic system.

## Requirements

- **Self-contained**: No external dependencies. All CSS inline. Google Fonts loaded via `<link>` only.
- **Browser-ready**: Opens in any modern browser with no build step.
- **Responsive**: Must look good at 1440px, 1024px, and 768px widths.
- **Dark mode**: Include a toggle or show both light and dark variants.
- **Accessible**: WCAG AA minimum. Display contrast ratios next to every color pairing.

## File Naming

```
board-{N}-{kebab-case-name}.html
```

Example: `board-3-arctic-industrial.html`

## Required Sections (7)

Every concept board MUST include all 7 sections in this order.

---

### 1. Direction Statement

The opening section that sets the tone.

```html
<section id="direction">
  <h1>[Direction Name]</h1>
  <!-- e.g., "Arctic Industrial", "Warm Editorial", "Dense Console" -->

  <p class="concept">[2-sentence concept description]</p>
  <!-- What is the mood? What feeling does this evoke? -->

  <dl>
    <dt>Archetype</dt>
    <dd>[editorial | command-palette | timeline | bento | split-inspector | data-console | map-first | conversational]</dd>

    <dt>Influences</dt>
    <dd>[2-3 specific real-world references, e.g., "Linear's dense efficiency", "Stripe's editorial clarity"]</dd>

    <dt>Target User</dt>
    <dd>[Who is this for? What context do they use it in?]</dd>
  </dl>
</section>
```

---

### 2. Color System

Rendered swatches with OKLCH values and WCAG contrast ratios.

**Must include**:
- Primary color (with 5-step tint/shade ramp)
- Secondary color (with ramp)
- Accent color (used sparingly)
- Neutral ramp (minimum 9 steps from near-white to near-black)
- Semantic colors: success, warning, error, info
- Dark mode variant of the entire palette
- **Contrast ratios displayed** next to every text-on-background pairing (AA = 4.5:1 minimum, AAA = 7:1 preferred)

**Color format**: Use OKLCH (`oklch(L C H)`) as the primary notation. Include hex fallbacks.

```html
<section id="color-system">
  <h2>Color System</h2>

  <div class="palette-group">
    <h3>Primary</h3>
    <div class="swatch" style="background: oklch(0.55 0.15 250);">
      <span class="label">Primary 500</span>
      <span class="value">oklch(0.55 0.15 250) / #2563eb</span>
      <span class="contrast">vs white: 4.7:1 AA ✓</span>
    </div>
    <!-- ... full ramp ... -->
  </div>

  <!-- Repeat for secondary, accent, neutrals, semantic -->

  <div class="dark-mode-variant">
    <h3>Dark Mode</h3>
    <!-- Same palette adapted for dark backgrounds -->
  </div>
</section>
```

---

### 3. Typography

Rendered font specimens at multiple sizes.

**Must include**:
- Font stack declaration (with fallbacks)
- Type scale with modular ratio (e.g., 1.25 major third) — all steps rendered
- Font pairing demonstration: heading + body + monospace rendered together
- Line height, letter-spacing, and font-weight specifications
- Fluid sizing using `clamp()` for responsive scaling

```html
<section id="typography">
  <h2>Typography</h2>

  <div class="font-specimen">
    <h3>Heading: [Font Name]</h3>
    <p style="font-size: 3rem; font-family: ...;">Aa Bb Cc Dd Ee</p>
    <p style="font-size: 2rem;">The quick brown fox jumps over the lazy dog</p>
    <p style="font-size: 1.5rem;">0123456789 !@#$%^&*()</p>
  </div>

  <div class="type-scale">
    <h3>Scale (ratio: 1.25 — Major Third)</h3>
    <!-- Each step rendered: xs, sm, base, lg, xl, 2xl, 3xl, 4xl -->
    <p style="font-size: clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem);">xs — Caption text</p>
    <!-- ... -->
    <p style="font-size: clamp(2.5rem, 2rem + 2.5vw, 4rem);">4xl — Display heading</p>
  </div>

  <div class="font-pairing">
    <h3>Pairing Demonstration</h3>
    <h4 style="font-family: heading-font;">Section Heading in Heading Font</h4>
    <p style="font-family: body-font;">Body text in the body font. This demonstrates how the heading and body fonts work together in a realistic content block.</p>
    <code style="font-family: mono-font;">const code = "in monospace";</code>
  </div>
</section>
```

---

### 4. Component Specimens

Interactive-looking component renderings showing all states.

**Required components** (render each with all relevant states):

| Component | States to Show |
|-----------|---------------|
| Button (primary, secondary, ghost) | default, hover, focus, active, disabled, loading |
| Text input | empty, filled, focused, error, disabled |
| Select / dropdown | closed, open, selected |
| Checkbox | unchecked, checked, indeterminate, disabled |
| Radio | unselected, selected, disabled |
| Toggle | off, on, disabled |
| Card / container | default, hover, selected |
| Navigation | active item, hover, collapsed |
| Data table row | default, hover, selected, header |
| Modal / dialog | open state with overlay |
| Toast / notification | info, success, warning, error |
| Empty state | illustration + message + CTA |
| Badge / tag | various colors, removable |
| Avatar | image, initials, group |
| Tooltip | positioned example |

```html
<section id="components">
  <h2>Component Specimens</h2>

  <div class="component-group">
    <h3>Buttons</h3>
    <div class="state-row">
      <button class="primary">Default</button>
      <button class="primary hover">Hover</button>
      <button class="primary focus">Focus</button>
      <button class="primary active">Active</button>
      <button class="primary" disabled>Disabled</button>
      <button class="primary loading">Loading...</button>
    </div>
    <!-- Repeat for secondary, ghost variants -->
  </div>

  <!-- ... all components ... -->
</section>
```

---

### 5. Layout Specimen

A representative page layout using the assigned archetype.

**Must demonstrate**:
- The archetype's characteristic layout pattern
- Spacing rhythm (consistent spacing scale applied)
- Visual hierarchy (what draws the eye first, second, third)
- Content density appropriate to the archetype
- Navigation pattern integrated into the layout
- Responsive behavior described or shown at multiple breakpoints

```html
<section id="layout">
  <h2>Layout Specimen — [Archetype Name]</h2>

  <div class="layout-demo" style="border: 1px solid var(--border); border-radius: var(--radius);">
    <!-- Full page layout simulation -->
    <!-- This should look like a realistic page, not a wireframe -->
    <!-- Use real-ish content, not "Lorem ipsum" -->
  </div>

  <div class="layout-annotations">
    <h3>Spacing Rhythm</h3>
    <p>Base unit: 4px. Scale: 4, 8, 12, 16, 24, 32, 48, 64, 96</p>

    <h3>Visual Hierarchy</h3>
    <ol>
      <li>Primary action / key metric</li>
      <li>Navigation / context</li>
      <li>Supporting content</li>
    </ol>
  </div>
</section>
```

---

### 6. Motion Spec

Animation and transition specifications.

**Must include**:
- Entrance animation (how elements appear on page load or route change)
- State transition (hover, toggle, expand/collapse)
- Reduced-motion alternative for every animation
- Easing curve specification (name + cubic-bezier values)
- Duration for each animation

```html
<section id="motion">
  <h2>Motion Specification</h2>

  <div class="motion-demo">
    <h3>Entrance — Fade Up</h3>
    <div class="demo-box" style="animation: fadeUp 0.3s ease-out;">
      Content fades up on enter
    </div>
    <dl>
      <dt>Duration</dt><dd>300ms</dd>
      <dt>Easing</dt><dd>ease-out (cubic-bezier(0, 0, 0.2, 1))</dd>
      <dt>Reduced motion</dt><dd>Instant appear (no animation)</dd>
    </dl>
  </div>

  <div class="motion-demo">
    <h3>State — Hover Scale</h3>
    <!-- ... -->
  </div>

  <style>
    @media (prefers-reduced-motion: reduce) {
      * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
    }
  </style>
</section>
```

---

### 7. Design Tokens (JSON)

Machine-readable token export at the bottom of the board.

```html
<section id="tokens">
  <h2>Design Tokens</h2>
  <pre><code class="language-json">
{
  "color": {
    "primary": { "50": "oklch(...)", "100": "...", ..., "900": "..." },
    "secondary": { ... },
    "accent": { ... },
    "neutral": { "50": "...", ..., "950": "..." },
    "semantic": {
      "success": "...", "warning": "...", "error": "...", "info": "..."
    }
  },
  "typography": {
    "fontFamily": {
      "heading": "'Font Name', serif",
      "body": "'Font Name', sans-serif",
      "mono": "'Font Name', monospace"
    },
    "scale": {
      "xs": "clamp(0.75rem, ...)",
      "sm": "clamp(0.875rem, ...)",
      "base": "clamp(1rem, ...)",
      "lg": "clamp(1.125rem, ...)",
      "xl": "clamp(1.25rem, ...)",
      "2xl": "clamp(1.5rem, ...)",
      "3xl": "clamp(2rem, ...)",
      "4xl": "clamp(2.5rem, ...)"
    },
    "lineHeight": { "tight": 1.2, "normal": 1.5, "relaxed": 1.75 },
    "fontWeight": { "normal": 400, "medium": 500, "semibold": 600, "bold": 700 }
  },
  "spacing": {
    "1": "4px", "2": "8px", "3": "12px", "4": "16px",
    "6": "24px", "8": "32px", "12": "48px", "16": "64px", "24": "96px"
  },
  "borderRadius": {
    "sm": "4px", "md": "8px", "lg": "12px", "xl": "16px", "full": "9999px"
  },
  "shadow": {
    "sm": "0 1px 2px oklch(0 0 0 / 0.05)",
    "md": "0 4px 6px oklch(0 0 0 / 0.07)",
    "lg": "0 10px 15px oklch(0 0 0 / 0.1)",
    "xl": "0 20px 25px oklch(0 0 0 / 0.1)"
  },
  "motion": {
    "duration": { "fast": "150ms", "normal": "300ms", "slow": "500ms" },
    "easing": {
      "default": "cubic-bezier(0.4, 0, 0.2, 1)",
      "in": "cubic-bezier(0.4, 0, 1, 1)",
      "out": "cubic-bezier(0, 0, 0.2, 1)",
      "bounce": "cubic-bezier(0.34, 1.56, 0.64, 1)"
    }
  }
}
  </code></pre>
</section>
```

---

## Anti-Requirements

- Do NOT use Lorem ipsum — use realistic placeholder content relevant to the brief
- Do NOT use stock illustrations (Undraw, Humaaans, etc.)
- Do NOT default to Inter, Poppins, or Montserrat without explicit justification
- Do NOT use pure black (#000000) or pure white (#FFFFFF)
- Do NOT use the same border-radius on everything
- Do NOT add decorative gradients that serve no information purpose

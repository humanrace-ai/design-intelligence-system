# Visual Hierarchy in Interface Design

Visual hierarchy controls the order in which the eye processes information on a screen. Without deliberate hierarchy, users scan randomly, miss critical actions, and feel overwhelmed -- even when the content itself is simple.

---

## Why Hierarchy Matters

Every screen competes for attention. A well-structured hierarchy ensures:

1. The user sees the most important thing first
2. Secondary information is findable but does not compete
3. The interface communicates structure without requiring the user to read everything

The test is simple: blur the screen (the "squint test"). If you can still tell what matters most, the hierarchy works. If everything blurs into a uniform gray mass, it does not.

---

## 1. Size and Scale

Larger elements are perceived as more important. This is the most direct hierarchy signal.

### Application

Limit yourself to 3 deliberate size tiers. More than 3 creates ambiguity about what ranks where.

```css
/* Three-tier type scale */
.heading-primary {
  font-size: 2rem;       /* 32px -- page title, hero */
  font-weight: 700;
  line-height: 1.2;
  letter-spacing: -0.02em;
}

.heading-secondary {
  font-size: 1.25rem;    /* 20px -- section headings */
  font-weight: 600;
  line-height: 1.3;
}

.body {
  font-size: 1rem;       /* 16px -- everything else */
  font-weight: 400;
  line-height: 1.5;
}
```

### Common Mistake

```css
/* WRONG: Too many sizes competing */
h1 { font-size: 2.5rem; }
h2 { font-size: 2rem; }
h3 { font-size: 1.75rem; }
h4 { font-size: 1.5rem; }
h5 { font-size: 1.25rem; }
h6 { font-size: 1.125rem; }
p  { font-size: 1rem; }
/* Six heading levels with small increments between them.
   On screen, h3 and h4 look nearly identical.
   The brain cannot reliably distinguish more than 3-4
   size tiers at a glance. */
```

**Rule:** If you squint and two heading levels look the same size, collapse them into one tier.

---

## 2. Color Contrast for Emphasis

Color lightness is the most reliable emphasis channel. Saturated or darker text pops; desaturated or lighter text recedes.

### Using OKLCH Lightness

OKLCH separates lightness (L), chroma (C), and hue (H). To create hierarchy, vary lightness:

```css
:root {
  /* High emphasis -- primary content, headings, actions */
  --text-primary: oklch(0.2 0 0);

  /* Medium emphasis -- body text, descriptions */
  --text-secondary: oklch(0.45 0 0);

  /* Low emphasis -- captions, timestamps, helper text */
  --text-tertiary: oklch(0.65 0 0);

  /* Accent for interactive elements */
  --text-accent: oklch(0.45 0.18 250);
}

h1, h2, h3 {
  color: var(--text-primary);
}

p, li {
  color: var(--text-secondary);
}

.caption, .timestamp, .helper {
  color: var(--text-tertiary);
}

a, .link {
  color: var(--text-accent);
}
```

### Why OKLCH Works for This

In `oklch(L C H)`, `L` controls perceived brightness uniformly. An `L` difference of 0.2 between two text elements creates a visible but comfortable hierarchy step. In older color spaces like HSL, "50% lightness" looks different across hues -- blue looks darker than yellow at the same L value. OKLCH corrects this.

### Common Mistake

```css
/* WRONG: Using hue instead of lightness for hierarchy */
h1 { color: hsl(220, 80%, 50%); }  /* Blue */
h2 { color: hsl(120, 60%, 40%); }  /* Green */
p  { color: hsl(0, 0%, 30%); }     /* Gray */
/* Hue variation does not create hierarchy -- it creates
   categories. The eye sees three different "types" of
   content, not three levels of importance. Use lightness
   for hierarchy, hue for categorization. */
```

---

## 3. Typography Weight and Size Together

Weight (bold/regular) and size interact. Use both to create distinct levels:

```css
/* Page header: large + bold = highest rank */
.page-title {
  font-size: 1.75rem;
  font-weight: 700;
  color: oklch(0.15 0 0);
  margin-bottom: 8px;
}

/* Subtitle: medium size + medium weight = supporting context */
.page-subtitle {
  font-size: 1.125rem;
  font-weight: 400;
  color: oklch(0.5 0 0);
  margin-bottom: 32px;
}

/* Section heading: moderate size + semibold = section anchor */
.section-heading {
  font-size: 1.125rem;
  font-weight: 600;
  color: oklch(0.2 0 0);
  margin-bottom: 16px;
}

/* Body: base size + regular weight = default reading level */
.body-text {
  font-size: 1rem;
  font-weight: 400;
  color: oklch(0.4 0 0);
  line-height: 1.6;
}
```

Note that `page-subtitle` and `section-heading` use the same `font-size` but different weights, colors, and positions. Context (placement, surrounding space) contributes to hierarchy too.

### Common Mistake

```css
/* WRONG: Making everything bold to seem "important" */
.card h3 { font-weight: 700; }
.card p { font-weight: 600; }
.card .meta { font-weight: 600; }
/* When everything is bold, bold loses its meaning.
   Reserve 700 for the top 1-2 elements on screen. */
```

---

## 4. Whitespace as a Hierarchy Tool

Whitespace is not empty -- it is a signal. More space around an element elevates its perceived importance. It also provides breathing room that makes scanning easier.

### Application

```css
/* Hero section: generous padding signals importance */
.hero {
  padding: 80px 24px;
  text-align: center;
}

.hero h1 {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 16px;
}

.hero p {
  font-size: 1.125rem;
  color: oklch(0.45 0 0);
  max-width: 560px;
  margin: 0 auto 32px;
}

/* Content sections: moderate padding */
.content-section {
  padding: 48px 24px;
}

/* Dense data area: tight padding */
.data-table td {
  padding: 8px 12px;
}
```

The hero has 80px of vertical padding. Content sections have 48px. Data tables have 8px. The gradient of spaciousness communicates: hero > content > data.

### Common Mistake

```css
/* WRONG: Uniform padding everywhere */
.hero { padding: 24px; }
.content-section { padding: 24px; }
.data-table td { padding: 24px; }
/* Everything has equal breathing room, so nothing feels
   more important than anything else. The hero, which should
   command the screen, looks like another card. */
```

**Rule:** Important elements get generous space. Dense, secondary content gets tight space. The ratio matters more than the absolute values.

---

## 5. Reading Flow Patterns

Eye-tracking research shows two dominant scanning patterns for screen content.

### The F-Pattern

Users scan content-heavy pages in an F-shape:

1. **First horizontal sweep** across the top (full width)
2. **Second horizontal sweep** partway down (shorter width)
3. **Vertical scan** down the left edge

**Design implication:** Place critical information in the first two lines. Start paragraphs and bullet points with meaningful words -- users scanning the left edge will only read the first 2-3 words of each line.

```html
<!-- GOOD: Information-carrying words lead each item -->
<ul>
  <li><strong>Keyboard shortcuts</strong> -- press ? to see all shortcuts</li>
  <li><strong>Bulk selection</strong> -- shift+click to select a range</li>
  <li><strong>Export options</strong> -- CSV, JSON, or PDF from the menu</li>
</ul>

<!-- BAD: Meaningful content buried after filler words -->
<ul>
  <li>You can use keyboard shortcuts by pressing ? to see all shortcuts</li>
  <li>It is possible to do bulk selection with shift+click to select a range</li>
  <li>There are various export options like CSV, JSON, or PDF from the menu</li>
</ul>
```

### The Z-Pattern

Used for less text-heavy layouts (landing pages, marketing, login screens). The eye moves:

1. **Top-left** to **top-right** (logo to nav/CTA)
2. **Diagonal** down to **bottom-left**
3. **Bottom-left** to **bottom-right** (secondary content to primary CTA)

```css
/* Z-pattern landing page layout */
.landing-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 24px;
  /* Top-left: logo. Top-right: nav/CTA */
}

.landing-hero {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
  padding: 80px 24px;
  align-items: center;
  /* Left column: headline + description (bottom-left of Z)
     Right column: image or illustration */
}

.landing-hero .cta {
  /* Bottom-right of the Z -- the final resting point for the eye.
     This is where the primary action belongs. */
  display: inline-block;
  margin-top: 24px;
}
```

### When to Use Which

| Pattern | Best For | Layout Density |
|---------|----------|---------------|
| F-pattern | Articles, documentation, settings pages | High text density |
| Z-pattern | Landing pages, login screens, simple dashboards | Low density, few elements |

---

## 6. Progressive Disclosure

Not everything needs to be visible at once. Show the essential, hide the rest behind deliberate interactions.

### Application

```css
/* Summary visible, details expandable */
.expandable-section summary {
  font-weight: 600;
  font-size: 1rem;
  color: oklch(0.25 0 0);
  cursor: pointer;
  padding: 12px 0;
  list-style: none;
  display: flex;
  align-items: center;
  gap: 8px;
}

.expandable-section summary::before {
  content: "\25B6"; /* Right-pointing triangle */
  font-size: 0.75rem;
  transition: transform 0.15s ease;
}

.expandable-section[open] summary::before {
  transform: rotate(90deg);
}

.expandable-section .detail-content {
  padding: 0 0 16px 20px;
  color: oklch(0.45 0 0);
  font-size: 0.9375rem;
  line-height: 1.6;
}
```

```html
<details class="expandable-section">
  <summary>Advanced settings</summary>
  <div class="detail-content">
    <p>Configuration options that most users will never need.</p>
    <!-- Form fields here -->
  </div>
</details>
```

### Progressive Disclosure Hierarchy

| Level | What to Show | Example |
|-------|-------------|---------|
| **Always visible** | Primary actions, critical status, main content | Save button, error banner, page title |
| **One click away** | Secondary options, configuration, details | Settings panel, "Show more", expandable sections |
| **On demand** | Advanced/expert features, raw data, logs | Developer tools, audit trail, export options |

### Common Mistake

Hiding the primary action behind a menu. Progressive disclosure is for complexity management, not for burying important things.

---

## 7. The Squint Test

A practical technique for validating hierarchy: blur the screen (literally squint at it, or apply a CSS blur) and ask:

1. Can I tell what the most important element is?
2. Can I see the primary action?
3. Do groups of related content stay visually grouped?
4. Is there a clear reading order?

```css
/* Apply temporarily during design review */
.squint-test {
  filter: blur(3px);
}
```

If the answer to any question is "no," the hierarchy needs work. The fix is almost always: increase the contrast between importance levels -- make the important thing bigger/bolder/darker, make the unimportant thing smaller/lighter/more subdued.

---

## Making a Primary Action Dominate

Here is a complete example of hierarchy in a card with a primary action:

```css
.task-card {
  background: oklch(0.99 0 0);
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0 1px 3px oklch(0 0 0 / 0.08);
}

/* Level 1: Card title -- highest rank within the card */
.task-card h3 {
  font-size: 1.125rem;
  font-weight: 600;
  color: oklch(0.15 0 0);
  margin: 0 0 4px;
}

/* Level 2: Description -- secondary, readable but receded */
.task-card p {
  font-size: 0.9375rem;
  font-weight: 400;
  color: oklch(0.5 0 0);
  line-height: 1.5;
  margin: 0 0 20px;
}

/* Level 3: Metadata -- tertiary, scannable but quiet */
.task-card .meta {
  font-size: 0.8125rem;
  color: oklch(0.6 0 0);
  margin-bottom: 16px;
}

/* Primary action: breaks the neutral palette with color */
.task-card .btn-primary {
  background: oklch(0.5 0.18 250);
  color: oklch(0.98 0 0);
  border: none;
  border-radius: 8px;
  padding: 10px 20px;
  font-weight: 600;
  font-size: 0.9375rem;
  cursor: pointer;
}

/* Secondary action: present but visually subdued */
.task-card .btn-secondary {
  background: transparent;
  color: oklch(0.5 0 0);
  border: 1px solid oklch(0.82 0 0);
  border-radius: 8px;
  padding: 10px 20px;
  font-weight: 500;
  font-size: 0.875rem;
  cursor: pointer;
}
```

Hierarchy channels used:
- **Size:** Title > body > meta
- **Weight:** Title (600) > body (400)
- **Lightness:** Title (0.15) > body (0.5) > meta (0.6)
- **Color:** Primary button uses saturated blue; everything else is neutral
- **Space:** 20px gap above the action row separates content from actions

---

## Making Secondary Content Recede

The flip side of emphasis is de-emphasis. Secondary content should be present without competing:

```css
/* Sidebar navigation: always available, never dominant */
.sidebar {
  width: 240px;
  background: oklch(0.97 0 0);
  padding: 16px;
  border-right: 1px solid oklch(0.9 0 0);
}

.sidebar-link {
  display: block;
  padding: 8px 12px;
  font-size: 0.875rem;
  font-weight: 500;
  color: oklch(0.45 0 0);
  text-decoration: none;
  border-radius: 6px;
}

.sidebar-link:hover {
  background: oklch(0.93 0 0);
  color: oklch(0.3 0 0);
}

.sidebar-link.active {
  background: oklch(0.92 0.04 250);
  color: oklch(0.35 0.12 250);
  font-weight: 600;
}
```

The sidebar recedes because:
- Smaller font size (0.875rem vs 1rem body)
- Lower contrast text (0.45 lightness vs 0.2 for main content)
- Neutral, low-chroma background
- Only the active item gets a hint of color

---

## Quick Reference

| Hierarchy Tool | Increases Importance | Decreases Importance |
|---------------|---------------------|---------------------|
| Size | Larger | Smaller |
| Weight | Bolder (600-700) | Regular (400) or Light (300) |
| Lightness | Darker (L: 0.15-0.25) | Lighter (L: 0.55-0.70) |
| Color | Saturated accent | Neutral gray |
| Whitespace | More surrounding space | Tighter spacing |
| Position | Top-left, above the fold | Below the fold, right side |
| Detail | Always visible | Behind progressive disclosure |

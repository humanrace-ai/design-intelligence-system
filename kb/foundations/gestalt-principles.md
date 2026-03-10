# Gestalt Principles for Interface Design

Humans do not perceive visual elements individually -- they organize them into groups and patterns automatically. Understanding Gestalt principles lets you design interfaces that align with how the brain already works, so users instantly grasp structure without reading a single label.

---

## 1. Proximity

**Principle:** Elements placed close together are perceived as a group. Distance implies separation.

This is the single most powerful grouping tool in interface design. It costs nothing (no borders, no colors) and communicates relationships instantly.

### Good Application

```css
/* Form field grouped with its label via tight spacing */
.form-group {
  display: flex;
  flex-direction: column;
  gap: 4px;           /* Label and input feel connected */
  margin-bottom: 24px; /* Groups feel separated from each other */
}

.form-group label {
  font-size: 0.875rem;
  color: oklch(0.45 0 0);
}

.form-group input {
  padding: 8px 12px;
  border: 1px solid oklch(0.8 0 0);
  border-radius: 6px;
}
```

```html
<!-- Each label-input pair reads as one unit -->
<div class="form-group">
  <label for="name">Full name</label>
  <input id="name" type="text" />
</div>

<div class="form-group">
  <label for="email">Email address</label>
  <input id="email" type="email" />
</div>
```

### Common Mistake

```css
/* WRONG: Equal spacing everywhere destroys grouping */
.bad-form label {
  margin-bottom: 16px;
}
.bad-form input {
  margin-bottom: 16px;
}
/* Label is equidistant from the input above AND below.
   User cannot tell which label belongs to which field. */
```

**Rule of thumb:** The space *within* a group should be noticeably smaller (roughly half or less) than the space *between* groups.

---

## 2. Similarity

**Principle:** Elements that share visual traits -- color, shape, size, typography -- are perceived as related. Consistent appearance signals consistent function.

### Good Application

```css
/* All destructive actions share a visual treatment */
.btn-danger {
  background: oklch(0.55 0.22 25);
  color: oklch(0.98 0 0);
  border: none;
  border-radius: 6px;
  padding: 8px 16px;
  font-weight: 600;
}

/* All secondary actions share a different treatment */
.btn-secondary {
  background: transparent;
  color: oklch(0.45 0 0);
  border: 1px solid oklch(0.8 0 0);
  border-radius: 6px;
  padding: 8px 16px;
  font-weight: 500;
}
```

When a user sees two red buttons, they immediately understand both are high-stakes actions -- even before reading the text.

### Common Mistake

```css
/* WRONG: Same visual style for different functions */
.nav-link {
  color: oklch(0.5 0.15 250);
  text-decoration: underline;
}

.help-text-link {
  color: oklch(0.5 0.15 250);
  text-decoration: underline;
}

/* Navigation links and inline help links look identical.
   Users cannot distinguish structural navigation from
   contextual help at a glance. Differentiate by weight,
   size, or placement. */
```

**Rule of thumb:** If two elements do different things, they should look different. If they do the same thing, they must look the same.

---

## 3. Continuity

**Principle:** The eye follows lines, curves, and alignment axes. Elements arranged along a smooth path are perceived as related and sequential.

### Good Application

```css
/* Stepper component: dots on a continuous line */
.stepper {
  display: flex;
  align-items: center;
  gap: 0;
}

.stepper-step {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-weight: 600;
  background: oklch(0.55 0.18 250);
  color: white;
}

.stepper-line {
  flex: 1;
  height: 2px;
  background: oklch(0.8 0 0);
}

.stepper-step.completed {
  background: oklch(0.55 0.18 145);
}

.stepper-line.completed {
  background: oklch(0.55 0.18 145);
}
```

```html
<div class="stepper">
  <div class="stepper-step completed">1</div>
  <div class="stepper-line completed"></div>
  <div class="stepper-step completed">2</div>
  <div class="stepper-line"></div>
  <div class="stepper-step">3</div>
</div>
```

The connecting lines create visual continuity. The user's eye flows from step 1 through to step 3 without effort.

### Common Mistake

```css
/* WRONG: Breaking alignment disrupts continuity */
.card-grid {
  display: flex;
  flex-wrap: wrap;
}

.card-grid .card:nth-child(3) {
  margin-top: 20px; /* One card drops out of alignment */
}
/* The eye stumbles. The misaligned card feels unrelated
   even if it belongs to the same dataset. */
```

**Rule of thumb:** Align elements to a shared axis or path. If elements should be scanned in sequence, connect them visually with lines, shared baselines, or consistent spacing.

---

## 4. Closure

**Principle:** The brain completes incomplete shapes. You do not need to draw every line -- suggestion is enough.

### Good Application

```css
/* Card with subtle top-border accent (not fully enclosed) */
.card {
  background: oklch(0.99 0 0);
  border-top: 3px solid oklch(0.55 0.18 250);
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 1px 3px oklch(0 0 0 / 0.1);
  /* No visible side or bottom borders -- the shadow and
     background are enough for the brain to "close" the shape */
}
```

The brain perceives a complete container even without explicit borders on all four sides. The background color and shadow provide enough closure cues.

### Common Mistake

```css
/* WRONG: Over-enclosing everything with heavy borders */
.over-bordered {
  border: 2px solid oklch(0.3 0 0);
  padding: 16px;
}

.over-bordered .inner-section {
  border: 2px solid oklch(0.3 0 0);
  padding: 12px;
  margin: 8px 0;
}
/* Borders inside borders inside borders. Heavy-handed
   closure creates visual noise. Let background differences,
   spacing, and subtle shadows do the work. */
```

**Rule of thumb:** Use the minimum visual cues needed for the brain to perceive a bounded region. Background color, whitespace, and shadows are often enough.

---

## 5. Figure-Ground

**Principle:** The brain separates visual fields into a foreground (figure) and background (ground). Good design makes the active content clearly "in front of" its surroundings.

### Good Application

```css
/* Modal dialog as figure, dimmed page as ground */
.overlay {
  position: fixed;
  inset: 0;
  background: oklch(0 0 0 / 0.5);
  display: grid;
  place-items: center;
  z-index: 100;
}

.modal {
  background: oklch(0.99 0 0);
  border-radius: 12px;
  padding: 32px;
  max-width: 480px;
  width: 90%;
  box-shadow: 0 8px 32px oklch(0 0 0 / 0.2);
}
```

The dark overlay pushes the page into the background. The bright modal with a strong shadow pops forward. There is zero ambiguity about what is actionable.

### Common Mistake

```css
/* WRONG: Weak figure-ground separation */
.weak-modal {
  background: oklch(0.95 0 0);
  /* Page background is also oklch(0.96 0 0).
     No overlay, no shadow. The modal barely separates
     from the page. Users may not even realize it opened. */
}
```

**Rule of thumb:** When an element demands attention (modals, tooltips, dropdowns), increase the contrast between it and its surroundings using overlays, shadows, or significant lightness differences.

---

## 6. Common Region

**Principle:** Elements enclosed within a shared boundary are perceived as a group -- even if they are not close together or visually similar.

### Good Application

```css
/* Toolbar buttons grouped by function inside regions */
.toolbar {
  display: flex;
  gap: 12px;
  padding: 8px;
}

.tool-group {
  display: flex;
  gap: 2px;
  background: oklch(0.95 0 0);
  border-radius: 6px;
  padding: 4px;
}

.tool-group button {
  padding: 6px 10px;
  background: transparent;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.tool-group button:hover {
  background: oklch(0.9 0 0);
}
```

```html
<div class="toolbar">
  <div class="tool-group">
    <button>Bold</button>
    <button>Italic</button>
    <button>Underline</button>
  </div>
  <div class="tool-group">
    <button>Left</button>
    <button>Center</button>
    <button>Right</button>
  </div>
</div>
```

The background regions instantly communicate that Bold/Italic/Underline are text formatting and Left/Center/Right are alignment -- no labels needed.

### Common Mistake

```css
/* WRONG: No visual region, relying only on proximity */
.flat-toolbar button {
  margin-right: 8px;
}
/* When there are 12 toolbar buttons in a row with equal
   spacing, users cannot see functional groups. Adding
   background regions or dividers fixes this instantly. */
```

**Rule of thumb:** When proximity alone is not enough to communicate grouping (dense interfaces, many elements), add a subtle background region or divider.

---

## 7. Focal Point

**Principle:** An element that breaks the visual pattern attracts attention. Contrast in size, color, shape, or motion creates a focal point that anchors the viewer's gaze.

### Good Application

```css
/* Primary CTA stands out through color contrast */
.action-bar {
  display: flex;
  gap: 12px;
  align-items: center;
}

.btn-primary {
  background: oklch(0.55 0.18 250);
  color: oklch(0.98 0 0);
  border: none;
  border-radius: 8px;
  padding: 12px 24px;
  font-weight: 600;
  font-size: 1rem;
}

.btn-ghost {
  background: transparent;
  color: oklch(0.45 0 0);
  border: none;
  padding: 12px 24px;
  font-weight: 500;
  font-size: 0.875rem;
}
```

```html
<div class="action-bar">
  <button class="btn-ghost">Cancel</button>
  <button class="btn-primary">Save changes</button>
</div>
```

The primary button dominates through color saturation, size, and weight. The ghost button recedes. The user's eye goes to "Save changes" first -- which is exactly what you want.

### Common Mistake

```css
/* WRONG: Everything is emphasized */
.bad-action-bar button {
  background: oklch(0.55 0.18 250);
  color: white;
  font-weight: 700;
  padding: 14px 28px;
  font-size: 1rem;
}
/* When every button is bold and colorful, nothing stands out.
   If everything is important, nothing is important. */
```

**Rule of thumb:** Each screen should have one clear focal point. Limit high-contrast, saturated color to the single most important action or piece of information.

---

## Applying Multiple Principles Together

In practice, these principles layer. A well-designed card component uses:

- **Proximity** -- title close to description, far from the next card
- **Similarity** -- all cards share the same shape and size
- **Common region** -- card background creates a bounded area
- **Closure** -- rounded corners and shadow imply containment without heavy borders
- **Focal point** -- the card title is larger and bolder than the body text
- **Figure-ground** -- card background is lighter than the page background

```css
.card-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;              /* Proximity: space between cards */
}

.card {
  background: oklch(0.99 0 0);  /* Figure-ground + common region */
  border-radius: 12px;          /* Closure */
  padding: 24px;
  box-shadow: 0 1px 4px oklch(0 0 0 / 0.08);
}

.card h3 {
  font-size: 1.25rem;
  font-weight: 600;
  margin: 0 0 8px;        /* Proximity: title near description */
  color: oklch(0.2 0 0);  /* Focal point: darker than body */
}

.card p {
  font-size: 0.9375rem;
  color: oklch(0.45 0 0);
  line-height: 1.5;
  margin: 0;
}
```

---

## Quick Reference

| Principle | What It Does | Primary CSS Tools |
|-----------|-------------|-------------------|
| Proximity | Groups by distance | `gap`, `margin`, `padding` |
| Similarity | Groups by appearance | `color`, `border-radius`, `font-size` |
| Continuity | Guides the eye along a path | Alignment, `border`, connector lines |
| Closure | Implies containment | `background`, `box-shadow`, `border-radius` |
| Figure-Ground | Separates layers | `z-index`, overlay backgrounds, `box-shadow` |
| Common Region | Groups by enclosure | `background` on container, `padding` |
| Focal Point | Directs attention | Color contrast, size contrast, weight |

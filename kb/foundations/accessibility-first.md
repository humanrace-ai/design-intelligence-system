# Accessibility-First Design

Accessibility is not a feature you add at the end -- it is a structural property of well-built interfaces. Designing for accessibility from the start produces better experiences for everyone: keyboard users, screen reader users, users with low vision, users in bright sunlight, users with motor impairments, and users who simply prefer efficient navigation.

---

## The Standard: WCAG 2.2 AA

WCAG 2.2 Level AA is the baseline. It is a legal requirement in many jurisdictions (ADA, EAA, Section 508) and represents the minimum for usable interfaces. Level AAA criteria are aspirational and worth pursuing where feasible.

The four principles (POUR):

| Principle | Meaning | Example Failure |
|-----------|---------|-----------------|
| **Perceivable** | Users can perceive all content | Text too low contrast, no alt text on images |
| **Operable** | Users can operate all controls | Cannot tab to a button, touch target too small |
| **Understandable** | Users can understand content and UI | Inconsistent navigation, no error messages |
| **Robust** | Works across assistive technologies | Invalid HTML, missing ARIA roles |

---

## 1. Color Contrast Ratios

Insufficient contrast is the single most common accessibility failure.

### Required Ratios (WCAG 2.2 AA)

| Element Type | Minimum Ratio | What Counts |
|-------------|---------------|-------------|
| Normal text (< 18pt / < 14pt bold) | **4.5:1** | Foreground text against its background |
| Large text (>= 18pt / >= 14pt bold) | **3:1** | Headings, large labels |
| UI components and graphical objects | **3:1** | Borders, icons, focus indicators, form field boundaries |

### Good Application

```css
:root {
  /* These combinations all pass 4.5:1 on white backgrounds */
  --text-primary: oklch(0.25 0 0);     /* ~15:1 on white */
  --text-secondary: oklch(0.42 0 0);   /* ~5.5:1 on white */
  --text-link: oklch(0.40 0.15 250);   /* ~6:1 on white */

  /* These fail */
  --text-fail: oklch(0.65 0 0);        /* ~3:1 on white -- fails for normal text */
}

body {
  color: var(--text-primary);
  background: oklch(0.99 0 0);
}

a {
  color: var(--text-link);
}

.caption {
  color: var(--text-secondary);  /* Passes at 5.5:1 */
  font-size: 0.875rem;
}

/* WRONG: Light gray text on white */
.bad-placeholder {
  color: oklch(0.75 0 0);  /* ~2:1 on white -- unreadable for many users */
}
```

### Checking Contrast with OKLCH

The OKLCH lightness channel (L) gives a perceptually uniform brightness scale from 0 (black) to 1 (white). As a rough guide:

- **L difference of 0.5+** between text and background almost always passes 4.5:1
- **L difference of 0.4** usually passes 3:1 (large text, UI components)
- **L difference below 0.35** is risky and needs a contrast checker tool

This is a heuristic, not a replacement for actual ratio calculation. Chroma (saturation) and hue also affect perceived contrast. Always verify with a tool.

```css
/* Dark mode contrast check */
.dark-theme {
  --bg: oklch(0.15 0 0);
  --text: oklch(0.85 0 0);
  /* L difference: 0.70 -- well above threshold */
}

/* Accent on dark -- needs care */
.dark-theme .accent {
  color: oklch(0.70 0.15 250);
  /* L difference from bg (0.15): 0.55 -- likely passes */
  /* But verify: saturated colors can surprise you */
}
```

### Common Mistake

```css
/* WRONG: Relying on brand colors without checking contrast */
.brand-button {
  background: oklch(0.65 0.2 145);  /* Brand green */
  color: white;
  /* oklch(0.98 0 0) on oklch(0.65 0.2 145) -- might be ~2.5:1.
     White text on medium-lightness backgrounds often fails. */
}

/* FIX: Darken the background or darken the text */
.brand-button-fixed {
  background: oklch(0.45 0.15 145);  /* Darker green */
  color: oklch(0.98 0 0);
  /* Now passes 4.5:1 */
}
```

---

## 2. Focus Indicators

Every interactive element must have a visible focus indicator when navigated to via keyboard.

### Requirements (WCAG 2.2 AA -- SC 2.4.7, SC 2.4.13)

- Focus indicator must be **visible** (not hidden by `outline: none` without replacement)
- Must have at least **3:1 contrast** between focused and unfocused states
- Must cover an area at least as large as a **2px thick perimeter** of the element

### Good Application

```css
/* Custom focus style that meets all criteria */
:focus-visible {
  outline: 2px solid oklch(0.45 0.18 250);
  outline-offset: 2px;
  border-radius: 4px;
}

/* Remove default focus ring only for mouse users */
:focus:not(:focus-visible) {
  outline: none;
}

/* High-contrast focus for dark backgrounds */
.dark-section :focus-visible {
  outline: 2px solid oklch(0.85 0.15 80);
  outline-offset: 2px;
}
```

### Common Mistake

```css
/* WRONG: Removing focus outline with no replacement */
*:focus {
  outline: none;  /* Keyboard users are now blind */
}

/* WRONG: Focus style that blends with existing borders */
input:focus {
  border-color: oklch(0.7 0.05 250);
  /* If the unfocused border is oklch(0.8 0 0), the change
     is too subtle. The 3:1 contrast-change requirement
     will likely fail. */
}
```

### Recommended Pattern

```css
/* Universal focus system */
:root {
  --focus-ring: oklch(0.45 0.2 250);
  --focus-ring-offset: 2px;
  --focus-ring-width: 2px;
}

/* :focus-visible fires only on keyboard navigation */
:focus-visible {
  outline: var(--focus-ring-width) solid var(--focus-ring);
  outline-offset: var(--focus-ring-offset);
}

/* For inputs: enhance border + add shadow instead of outline */
input:focus-visible,
select:focus-visible,
textarea:focus-visible {
  outline: none;
  border-color: var(--focus-ring);
  box-shadow: 0 0 0 3px oklch(0.45 0.2 250 / 0.2);
}
```

---

## 3. Target Sizes

Interactive elements must be large enough to activate without precision aiming.

### Requirements (WCAG 2.2 AA -- SC 2.5.8)

| Level | Minimum Size | Notes |
|-------|-------------|-------|
| AA (2.5.8) | **24x24 CSS pixels** | Or adequate spacing so 24px circles around targets do not overlap |
| AAA (2.5.5) | **44x44 CSS pixels** | Recommended as practical minimum for touch |

Exceptions: inline links in sentences, targets where size is essential to the information (e.g., map pins at scale).

### Good Application

```css
/* Buttons: minimum 44px touch target (AAA, recommended) */
.btn {
  min-height: 44px;
  min-width: 44px;
  padding: 10px 20px;
  font-size: 1rem;
}

/* Icon buttons: visual size can be smaller if hit area is padded */
.btn-icon {
  width: 36px;
  height: 36px;
  padding: 0;
  display: grid;
  place-items: center;
  position: relative;
}

/* Expand hit area beyond visual bounds */
.btn-icon::before {
  content: "";
  position: absolute;
  inset: -4px;  /* Adds 4px on each side: 36 + 8 = 44px hit area */
}

/* Navigation links: padding creates the target area */
.nav-link {
  display: block;
  padding: 12px 16px;  /* Total height well above 44px with text */
  font-size: 0.9375rem;
  text-decoration: none;
}

/* Checkbox/radio: enlarge the clickable area */
.form-check {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 0;
  cursor: pointer;
  min-height: 44px;
}

.form-check input[type="checkbox"],
.form-check input[type="radio"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
}
```

### Common Mistake

```css
/* WRONG: Tiny close button in corner */
.close-btn {
  width: 16px;
  height: 16px;
  font-size: 12px;
  /* 16x16px is unreachable for motor-impaired users
     and frustrating on touch devices */
}

/* WRONG: Links with no padding */
.inline-actions a {
  font-size: 0.75rem;
  /* The entire target area is the text bounding box --
     maybe 12px tall by 40px wide. Nearly impossible on mobile. */
}
```

---

## 4. Semantic HTML

Semantic elements provide structure that assistive technologies rely on. Use HTML elements for their meaning, not their default appearance.

### Landmark Regions

```html
<body>
  <header>
    <nav aria-label="Main navigation">
      <ul>
        <li><a href="/dashboard">Dashboard</a></li>
        <li><a href="/projects">Projects</a></li>
        <li><a href="/settings">Settings</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <h1>Dashboard</h1>
    <section aria-labelledby="recent-heading">
      <h2 id="recent-heading">Recent Projects</h2>
      <!-- content -->
    </section>
  </main>

  <aside aria-label="Activity feed">
    <!-- secondary content -->
  </aside>

  <footer>
    <p>Copyright 2026</p>
  </footer>
</body>
```

Screen reader users can jump directly to `<main>`, `<nav>`, `<aside>`, or `<footer>` using landmark navigation.

### Heading Hierarchy

```html
<!-- GOOD: Logical heading order -->
<h1>Project Settings</h1>
  <h2>General</h2>
    <h3>Project Name</h3>
    <h3>Description</h3>
  <h2>Members</h2>
    <h3>Owners</h3>
    <h3>Contributors</h3>

<!-- BAD: Skipping levels or using headings for styling -->
<h1>Project Settings</h1>
<h4>General</h4>          <!-- Skipped h2, h3 -->
<h2>Project Name</h2>     <!-- Same level as a section heading? -->
<div class="big-text">Members</div>  <!-- Not a heading at all -->
```

**Rule:** Never skip heading levels. Use CSS for visual sizing; use heading elements for document structure.

### Buttons vs Links

```html
<!-- Use <button> for actions (changes state, submits, toggles) -->
<button type="button" onclick="toggleSidebar()">Toggle sidebar</button>
<button type="submit">Save changes</button>

<!-- Use <a> for navigation (changes URL, goes somewhere) -->
<a href="/settings">Settings</a>
<a href="/docs/guide.pdf" download>Download guide</a>

<!-- WRONG: div or span as interactive element -->
<div class="clickable" onclick="doSomething()">Click me</div>
<!-- Not focusable, no keyboard activation, no role announced.
     Screen readers do not know this is interactive. -->
```

### When to Use ARIA

ARIA is a repair tool, not a first choice. Use it when native HTML cannot express the semantics:

```html
<!-- Native HTML -- preferred -->
<button>Close</button>
<nav>...</nav>
<input type="checkbox" />

<!-- ARIA -- when native elements are not available -->
<div role="tablist">
  <button role="tab" aria-selected="true" aria-controls="panel-1">Tab 1</button>
  <button role="tab" aria-selected="false" aria-controls="panel-2">Tab 2</button>
</div>
<div role="tabpanel" id="panel-1">Content 1</div>
<div role="tabpanel" id="panel-2" hidden>Content 2</div>

<!-- Live region for dynamic updates -->
<div aria-live="polite" aria-atomic="true">
  <!-- Content injected here will be announced by screen readers -->
</div>
```

---

## 5. Keyboard Navigation

Every function available by mouse must be available by keyboard.

### Tab Order

```css
/* Natural tab order follows DOM order. Do not rearrange with tabindex > 0 */
/* tabindex="0" -- adds to natural tab order (for custom elements) */
/* tabindex="-1" -- programmatically focusable but not in tab order */
/* tabindex="1+" -- AVOID. Overrides natural order, creates confusion. */
```

### Skip Links

```html
<!-- First element in the page: skip to main content -->
<a href="#main-content" class="skip-link">Skip to main content</a>

<header>
  <nav><!-- many links --></nav>
</header>

<main id="main-content">
  <!-- User lands here after activating skip link -->
</main>
```

```css
.skip-link {
  position: absolute;
  top: -100px;
  left: 16px;
  background: oklch(0.2 0 0);
  color: oklch(0.95 0 0);
  padding: 12px 24px;
  border-radius: 0 0 8px 8px;
  font-weight: 600;
  z-index: 1000;
  text-decoration: none;
}

.skip-link:focus {
  top: 0;  /* Visible only when focused via keyboard */
}
```

### Focus Traps for Modals

When a modal is open, Tab must cycle within the modal. Pressing Escape must close it.

```html
<div class="modal" role="dialog" aria-modal="true" aria-labelledby="modal-title">
  <h2 id="modal-title">Confirm deletion</h2>
  <p>This action cannot be undone.</p>
  <div class="modal-actions">
    <button class="btn-secondary" data-action="cancel">Cancel</button>
    <button class="btn-danger" data-action="confirm">Delete</button>
  </div>
</div>
```

```javascript
// Focus trap: keep Tab cycling within the modal
function trapFocus(modal) {
  const focusable = modal.querySelectorAll(
    'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
  );
  const first = focusable[0];
  const last = focusable[focusable.length - 1];

  modal.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') {
      closeModal();
      return;
    }
    if (e.key !== 'Tab') return;

    if (e.shiftKey && document.activeElement === first) {
      e.preventDefault();
      last.focus();
    } else if (!e.shiftKey && document.activeElement === last) {
      e.preventDefault();
      first.focus();
    }
  });

  first.focus(); // Move focus into the modal when it opens
}
```

---

## 6. Reduced Motion

Some users experience dizziness, nausea, or seizures from animation. Respect the `prefers-reduced-motion` setting.

### Application

```css
/* Default: animations enabled */
.fade-in {
  animation: fadeIn 0.3s ease-out;
}

.slide-up {
  animation: slideUp 0.4s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideUp {
  from { transform: translateY(16px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

/* Reduced motion: remove or simplify animations */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

### What to Reduce vs Remove

| Animation Type | Reduce To |
|---------------|-----------|
| Page transitions (slide, scale) | Instant cut or simple fade |
| Loading spinners | Keep -- functional, not decorative |
| Hover effects (color change) | Keep -- no motion involved |
| Parallax scrolling | Remove entirely |
| Auto-playing video/animation | Pause by default, let user play |
| Progress bar movement | Keep -- communicates state |

**Rule:** Motion that communicates information (loading state, progress) can stay. Motion that is decorative (parallax, bouncing, sliding) should be removed or reduced.

---

## 7. Screen Reader Considerations

### Alt Text for Images

```html
<!-- Informative image: describe what it shows -->
<img src="chart.png" alt="Bar chart showing revenue growth from $2M in 2024 to $5M in 2026" />

<!-- Decorative image: empty alt (not missing, empty) -->
<img src="decorative-wave.svg" alt="" />

<!-- Image as link: describe the destination -->
<a href="/profile">
  <img src="avatar.jpg" alt="Your profile" />
</a>

<!-- WRONG: Missing alt attribute entirely -->
<img src="logo.png" />
<!-- Screen reader announces the filename: "logo dot png" -->

<!-- WRONG: Redundant alt text -->
<img src="photo.jpg" alt="Image of a photo of a picture showing..." />
```

### ARIA Labels

```html
<!-- Icon-only buttons need labels -->
<button aria-label="Close dialog">
  <svg><!-- X icon --></svg>
</button>

<!-- Distinguish multiple similar elements -->
<nav aria-label="Main navigation">...</nav>
<nav aria-label="Footer navigation">...</nav>

<!-- Live regions for dynamic content -->
<div aria-live="polite">
  <!-- Screen reader announces when content changes -->
  <p>3 items in your cart</p>
</div>

<!-- Status messages -->
<div role="status">
  Form saved successfully.
</div>

<!-- Error summary at top of form -->
<div role="alert">
  <h2>2 errors found</h2>
  <ul>
    <li><a href="#email">Email is required</a></li>
    <li><a href="#password">Password must be at least 8 characters</a></li>
  </ul>
</div>
```

---

## 8. Color Independence

Never use color as the sole means of conveying information. Always pair color with another indicator: icon, text, pattern, or position.

### Application

```css
/* GOOD: Error indicated by color + icon + text */
.field-error input {
  border-color: oklch(0.55 0.2 25);
}

.field-error .error-icon {
  color: oklch(0.55 0.2 25);
  /* Shows warning triangle icon */
}

.field-error .error-message {
  color: oklch(0.5 0.18 25);
  font-size: 0.8125rem;
}

/* GOOD: Status badges use color + text label */
.badge-success {
  background: oklch(0.92 0.05 145);
  color: oklch(0.3 0.1 145);
}

.badge-error {
  background: oklch(0.92 0.06 25);
  color: oklch(0.35 0.12 25);
}
```

```html
<!-- GOOD: Multiple indicators -->
<div class="field-error">
  <label for="email">Email address</label>
  <input id="email" type="email" aria-invalid="true" aria-describedby="email-error" />
  <span class="error-icon" aria-hidden="true">&#9888;</span>
  <span id="email-error" class="error-message">Please enter a valid email address</span>
</div>

<!-- GOOD: Badge with text -->
<span class="badge-success">Active</span>
<span class="badge-error">Failed</span>

<!-- BAD: Color only -->
<span style="color: green;">&#9679;</span>  <!-- Green dot = success? -->
<span style="color: red;">&#9679;</span>    <!-- Red dot = error? -->
<!-- A colorblind user sees two identical gray dots. -->
```

### Charts and Data Visualization

```css
/* Use patterns or shapes in addition to color */
.chart-series-a {
  background: oklch(0.5 0.18 250);
  /* Also use solid fill pattern */
}

.chart-series-b {
  background: oklch(0.6 0.15 145);
  /* Also use diagonal stripe pattern */
  background-image: repeating-linear-gradient(
    45deg,
    transparent,
    transparent 4px,
    oklch(0.55 0.12 145) 4px,
    oklch(0.55 0.12 145) 6px
  );
}
```

---

## Pre-Flight Accessibility Checklist

Run through this before submitting any design. Every item should pass.

### Contrast and Color

- [ ] All normal text has at least **4.5:1** contrast ratio against its background
- [ ] All large text (18pt+ or 14pt+ bold) has at least **3:1** contrast ratio
- [ ] All UI components (borders, icons, focus rings) have at least **3:1** contrast ratio
- [ ] No information is conveyed by color alone -- every color signal has a text or icon companion
- [ ] Design is usable in grayscale (test with CSS `filter: grayscale(1)`)

### Focus and Navigation

- [ ] Every interactive element is reachable via Tab key
- [ ] Focus indicator is **visible** on all interactive elements (not hidden by `outline: none`)
- [ ] Focus indicator has at least **3:1** contrast change between focused and unfocused states
- [ ] Tab order follows a logical reading sequence (no `tabindex` > 0)
- [ ] Skip-to-content link is present as the first focusable element
- [ ] Modals trap focus and release it when closed
- [ ] Escape key closes modals and popups

### Target Sizes

- [ ] All touch/click targets are at least **24x24 CSS pixels** (WCAG 2.2 AA)
- [ ] Primary action buttons are at least **44x44 CSS pixels** (recommended)
- [ ] Adjacent targets have enough spacing that 24px circles centered on each do not overlap
- [ ] Icon-only buttons have expanded hit areas (padding or pseudo-element)

### Semantic Structure

- [ ] Page has exactly **one** `<h1>`
- [ ] Heading levels do not skip (h1 > h2 > h3, never h1 > h3)
- [ ] Landmark regions used: `<header>`, `<nav>`, `<main>`, `<footer>`
- [ ] Lists use `<ul>`, `<ol>`, or `<dl>` -- not styled `<div>` sequences
- [ ] Interactive elements use `<button>` (actions) or `<a>` (navigation) -- not `<div onclick>`
- [ ] Form fields have associated `<label>` elements (via `for`/`id` or wrapping)

### Screen Readers

- [ ] All images have appropriate `alt` text (informative) or `alt=""` (decorative)
- [ ] Icon-only buttons have `aria-label`
- [ ] Dynamic content updates use `aria-live` regions
- [ ] Error messages are associated with fields via `aria-describedby`
- [ ] Form validation errors are announced (using `role="alert"` or `aria-live`)
- [ ] Multiple navigation regions are distinguished with `aria-label`

### Motion and Media

- [ ] `@media (prefers-reduced-motion: reduce)` is implemented
- [ ] No content flashes more than 3 times per second
- [ ] Auto-playing media can be paused
- [ ] Essential animations (loading, progress) still function with reduced motion

### Forms

- [ ] Required fields are indicated (not by color alone)
- [ ] Error messages are specific ("Password must be 8+ characters" not "Invalid input")
- [ ] Error summary links to each error field
- [ ] `autocomplete` attributes are set for common fields (name, email, address)
- [ ] `inputmode` is set for appropriate keyboard on mobile (numeric, email, tel)

---

## Quick Reference: Common ARIA Patterns

| Pattern | Key Attributes | Notes |
|---------|---------------|-------|
| Dialog/Modal | `role="dialog"`, `aria-modal="true"`, `aria-labelledby` | Trap focus, Escape to close |
| Tabs | `role="tablist/tab/tabpanel"`, `aria-selected`, `aria-controls` | Arrow keys navigate tabs |
| Accordion | `<details>/<summary>` or `aria-expanded` | Native `<details>` preferred |
| Toast/Alert | `role="alert"` or `role="status"` + `aria-live="assertive/polite"` | `alert` = urgent, `status` = informational |
| Combobox | `role="combobox"`, `aria-expanded`, `aria-activedescendant` | Complex -- use a library when possible |
| Menu | `role="menu/menuitem"`, `aria-haspopup` | For application menus, not navigation |
| Progress | `role="progressbar"`, `aria-valuenow`, `aria-valuemin`, `aria-valuemax` | Or native `<progress>` element |

# Motion Choreography

Motion in interfaces exists to communicate -- it shows what changed, where things came from, and what to pay attention to. Every animation should answer a question the user has; if it does not answer a question, it is decoration and should be removed.

## Motion Serves Function

Every animation must justify its existence by serving one of these roles:

| Role | Purpose | Example |
|------|---------|---------|
| **Entrance** | Show where new content came from | Modal sliding up from trigger button |
| **Exit** | Show where content went | Toast sliding out to the right |
| **State change** | Communicate that something changed | Button color shift on success |
| **Feedback** | Confirm an action was received | Press scale on button click |
| **Connection** | Show relationship between elements | Card expanding into detail view |
| **Orientation** | Help user understand spatial layout | Page sliding left/right on navigation |

If an animation does not fit any of these roles, cut it.

## Duration Guidelines

Speed communicates importance and urgency. Faster animations feel more responsive; slower ones draw more attention.

| Category | Duration | Use For |
|----------|----------|---------|
| **Micro** | 100-200ms | Button press, toggle, checkbox, hover |
| **Transition** | 200-400ms | Panel open/close, dropdown, tooltip |
| **Page** | 400-700ms | Route transition, modal entrance, large reveals |
| **Ambient** | 1000ms+ | Loading shimmer, background pulse (looping only) |

Rules of thumb:
- If the user triggered it, keep it under 300ms. Users perceive delays over 300ms as sluggish.
- If the system triggered it (notification, loading), it can be slower.
- If an animation drops below 60fps, shorten it or simplify it. Janky motion is worse than no motion.

## Easing Curves

The easing curve determines the character of the motion. Use the right curve for the right context:

```css
:root {
  /* Elements entering the screen -- start fast, decelerate into place */
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);

  /* Elements leaving the screen -- accelerate away */
  --ease-in: cubic-bezier(0.55, 0, 1, 0.45);

  /* Elements moving from one position to another */
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);

  /* Snappy, responsive micro-interactions */
  --ease-snap: cubic-bezier(0.2, 0, 0, 1);

  /* Gentle, organic-feeling motion */
  --ease-gentle: cubic-bezier(0.4, 0, 0.2, 1);
}
```

**Never use `linear` for UI motion.** Linear easing feels mechanical and robotic. The only exception is progress bars and loading indicators, where constant speed communicates steady progress.

**Never use `ease` (the CSS default).** It is a compromise that fits nothing well. Be specific about your intent.

## Spring Physics with `linear()`

The CSS `linear()` timing function lets you define complex easing curves as a series of points, enabling spring and bounce effects in pure CSS:

```css
:root {
  /* Natural spring -- slight overshoot, settles smoothly */
  --spring-gentle: linear(
    0, 0.009, 0.035, 0.078, 0.141, 0.223, 0.326, 0.446,
    0.580, 0.719, 0.849, 0.956, 1.028, 1.066, 1.074,
    1.061, 1.035, 1.005, 0.980, 0.964, 0.957, 0.960,
    0.970, 0.983, 0.995, 1.003, 1.006, 1.004, 1.000
  );

  /* Bouncy spring -- more personality, use sparingly */
  --spring-bouncy: linear(
    0, 0.004, 0.016, 0.035, 0.063, 0.098, 0.141, 0.191,
    0.250, 0.316, 0.391, 0.473, 0.562, 0.660, 0.766,
    0.878, 0.998, 1.121, 1.192, 1.210, 1.195, 1.159,
    1.111, 1.062, 1.018, 0.985, 0.965, 0.960, 0.969,
    0.984, 0.999, 1.009, 1.012, 1.009, 1.003, 1.000
  );
}

.dropdown {
  transition: transform 500ms var(--spring-gentle),
              opacity 200ms var(--ease-out);
  transform-origin: top center;
}

.dropdown[open] {
  transform: scaleY(1);
  opacity: 1;
}
```

Use [CSS Spring Easing Generator](https://www.kvin.me/css-springs) to create custom spring curves. Adjust stiffness, damping, and mass to control the feel.

**Browser support**: Chrome 113+, Firefox 112+, Edge 113+. Safari support is still pending -- provide a `cubic-bezier` fallback:

```css
.animated {
  /* Fallback for Safari */
  transition-timing-function: cubic-bezier(0.16, 1, 0.3, 1);
  /* Spring for browsers that support linear() */
  transition-timing-function: var(--spring-gentle);
}
```

## Motion Tokens

Define all motion values as custom properties for consistency:

```css
:root {
  /* Durations */
  --duration-instant: 100ms;
  --duration-fast: 200ms;
  --duration-normal: 300ms;
  --duration-slow: 500ms;
  --duration-glacial: 800ms;

  /* Easings */
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in: cubic-bezier(0.55, 0, 1, 0.45);
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);

  /* Composite tokens */
  --transition-micro: var(--duration-instant) var(--ease-out);
  --transition-normal: var(--duration-fast) var(--ease-out);
  --transition-emphasis: var(--duration-normal) var(--ease-in-out);
}

button {
  transition: background-color var(--transition-micro),
              transform var(--transition-micro);
}
```

## Stagger and Cascade Patterns

Sequential reveals create rhythm and direct attention through a list:

```css
/* Stagger children using animation-delay */
.list-enter > * {
  opacity: 0;
  transform: translateY(8px);
  animation: fadeSlideIn var(--duration-normal) var(--ease-out) forwards;
}

/* Each child delays by 50ms more than the previous */
.list-enter > *:nth-child(1) { animation-delay: 0ms; }
.list-enter > *:nth-child(2) { animation-delay: 50ms; }
.list-enter > *:nth-child(3) { animation-delay: 100ms; }
.list-enter > *:nth-child(4) { animation-delay: 150ms; }
.list-enter > *:nth-child(5) { animation-delay: 200ms; }

/* Scale with custom properties for dynamic lists */
.list-enter > * {
  animation-delay: calc(var(--index, 0) * 50ms);
}

@keyframes fadeSlideIn {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

Set `--index` from JavaScript or inline styles:

```html
<ul class="list-enter">
  <li style="--index: 0">First</li>
  <li style="--index: 1">Second</li>
  <li style="--index: 2">Third</li>
</ul>
```

**Cap stagger at 5-7 items.** Beyond that, the tail items appear delayed rather than choreographed. For longer lists, stagger the first 5 and reveal the rest simultaneously.

## Reduced Motion

Always provide a reduced-motion alternative. This is not optional -- it is an accessibility requirement for users with vestibular disorders:

```css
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

A better approach preserves functional animations while removing decorative motion:

```css
@media (prefers-reduced-motion: reduce) {
  :root {
    --duration-instant: 0ms;
    --duration-fast: 0ms;
    --duration-normal: 0ms;
    --duration-slow: 0ms;
    --duration-glacial: 0ms;
  }

  /* Keep opacity transitions -- they're gentle and informative */
  .fade { transition: opacity 200ms var(--ease-out); }

  /* Remove all transform-based motion */
  .slide, .scale, .rotate {
    transition: opacity 150ms var(--ease-out);
    transform: none !important;
  }
}
```

## View Transitions API

The View Transitions API enables animated transitions between DOM states or page navigations. As of 2025, it is supported in Chrome, Edge, Firefox 144+, and Safari.

### Same-Document Transitions

```javascript
// Wrap DOM changes in startViewTransition
document.startViewTransition(() => {
  // Update DOM here
  document.querySelector('.detail').classList.add('expanded');
});
```

```css
/* Style the transition */
::view-transition-old(root) {
  animation: fade-out 200ms var(--ease-in);
}

::view-transition-new(root) {
  animation: fade-in 300ms var(--ease-out);
}

/* Named transitions for specific elements */
.card {
  view-transition-name: card-detail;
}

::view-transition-old(card-detail) {
  animation: scale-down 300ms var(--ease-in);
}

::view-transition-new(card-detail) {
  animation: scale-up 300ms var(--ease-out);
}
```

### Cross-Document (MPA) Transitions

```css
/* In the source page CSS */
@view-transition {
  navigation: auto;
}

/* Elements that should morph between pages */
.header-logo {
  view-transition-name: logo;
}

.page-title {
  view-transition-name: title;
}
```

**Important**: Each `view-transition-name` must be unique on the page. Two elements with the same name will cause the transition to fail.

## Performance Rules

Animate only properties that the GPU can handle cheaply:

| Property | Performance | Notes |
|----------|-------------|-------|
| `transform` | Excellent | translate, scale, rotate -- always prefer |
| `opacity` | Excellent | Fades are always fast |
| `filter` | Good | blur, brightness -- composited on GPU |
| `clip-path` | Good | Reveal animations |
| `background-color` | Acceptable | Causes repaint, not reflow |
| `color` | Acceptable | Causes repaint |
| `width` / `height` | Poor | Causes reflow -- avoid animating |
| `margin` / `padding` | Poor | Causes reflow -- use transform instead |
| `border-radius` | Poor | Causes repaint on large elements |

```css
/* BAD: animates width (causes reflow every frame) */
.panel {
  transition: width 300ms ease;
  width: 0;
}
.panel.open { width: 300px; }

/* GOOD: animates transform (GPU-composited) */
.panel {
  transition: transform 300ms var(--ease-out);
  transform: scaleX(0);
  transform-origin: left;
}
.panel.open { transform: scaleX(1); }
```

Use `will-change` sparingly to hint the browser about upcoming animations:

```css
/* Only on elements that WILL animate, and remove after */
.about-to-animate {
  will-change: transform, opacity;
}
```

Do not put `will-change` on everything. It consumes memory and can hurt performance if overused.

## Common Patterns

### Hover Reveal

```css
.card {
  --reveal-duration: var(--duration-fast);
}

.card-actions {
  opacity: 0;
  transform: translateY(4px);
  transition: opacity var(--reveal-duration) var(--ease-out),
              transform var(--reveal-duration) var(--ease-out);
}

.card:hover .card-actions,
.card:focus-within .card-actions {
  opacity: 1;
  transform: translateY(0);
}
```

### Expand / Collapse

```css
.collapsible {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows var(--duration-normal) var(--ease-in-out);
}

.collapsible.open {
  grid-template-rows: 1fr;
}

.collapsible-inner {
  overflow: hidden;
}
```

### Loading Shimmer

```css
.skeleton {
  background: linear-gradient(
    90deg,
    oklch(0.92 0 0) 0%,
    oklch(0.96 0 0) 50%,
    oklch(0.92 0 0) 100%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
}

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

@media (prefers-reduced-motion: reduce) {
  .skeleton {
    animation: none;
    background: oklch(0.92 0 0);
  }
}
```

### Route Transition

```css
@view-transition {
  navigation: auto;
}

::view-transition-old(root) {
  animation: 250ms var(--ease-in) fade-out;
}

::view-transition-new(root) {
  animation: 350ms var(--ease-out) fade-in;
}

@keyframes fade-out {
  from { opacity: 1; transform: translateX(0); }
  to { opacity: 0; transform: translateX(-20px); }
}

@keyframes fade-in {
  from { opacity: 0; transform: translateX(20px); }
  to { opacity: 1; transform: translateX(0); }
}

@media (prefers-reduced-motion: reduce) {
  ::view-transition-old(root),
  ::view-transition-new(root) {
    animation-duration: 0ms;
  }
}
```

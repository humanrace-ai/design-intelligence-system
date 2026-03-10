# Micro-Interactions

Micro-interactions are small, focused animations that provide feedback, communicate state, and guide attention at the component level. They should speed up comprehension, not slow it down -- if a user notices the animation more than the information it conveys, it is too much.

## The Rule: Function Over Flair

Every micro-interaction must answer one of these questions for the user:
- "Did my action register?" (feedback)
- "What changed?" (state communication)
- "What can I do here?" (affordance)
- "What happened?" (result confirmation)

If the animation does not answer any of these, remove it. The line between "delightful" and "annoying" is whether the animation adds information or just adds motion.

## Timing Principles

```css
:root {
  --micro-fast: 120ms;    /* Press, toggle, checkbox */
  --micro-normal: 180ms;  /* Color change, reveal */
  --micro-slow: 250ms;    /* Expand, slide, larger movements */
  --ease-micro: cubic-bezier(0.2, 0, 0, 1);
}
```

Micro-interactions should be fast. If it takes longer than 250ms, it is a transition, not a micro-interaction.

## Button Press Feedback

Users need confirmation that a click or tap registered. Combine scale, color, and optional ripple:

```css
.button {
  position: relative;
  overflow: hidden;
  transition:
    transform var(--micro-fast) var(--ease-micro),
    background-color var(--micro-fast) var(--ease-micro),
    box-shadow var(--micro-fast) var(--ease-micro);
}

/* Scale down slightly on press */
.button:active {
  transform: scale(0.97);
}

/* Subtle shadow lift on hover */
.button:hover {
  box-shadow: 0 2px 8px oklch(0 0 0 / 0.12);
}

/* Focus ring */
.button:focus-visible {
  outline: 2px solid var(--primary);
  outline-offset: 2px;
}
```

### Ripple Effect (CSS-only)

```css
.button-ripple {
  position: relative;
  overflow: hidden;
}

.button-ripple::after {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at var(--x, 50%) var(--y, 50%),
    oklch(1 0 0 / 0.25) 0%, transparent 60%);
  opacity: 0;
  transform: scale(0);
  transition: transform 400ms ease-out, opacity 300ms ease-out;
}

.button-ripple:active::after {
  opacity: 1;
  transform: scale(2.5);
  transition: transform 0ms, opacity 0ms;
}
```

Set `--x` and `--y` from JavaScript for position-accurate ripples:

```javascript
button.addEventListener('pointerdown', (e) => {
  const rect = button.getBoundingClientRect();
  button.style.setProperty('--x', `${e.clientX - rect.left}px`);
  button.style.setProperty('--y', `${e.clientY - rect.top}px`);
});
```

## Toggle Animations

Smooth thumb slide with color transition:

```css
.toggle {
  --toggle-w: 44px;
  --toggle-h: 24px;
  --thumb-size: 20px;
  --thumb-offset: 2px;

  width: var(--toggle-w);
  height: var(--toggle-h);
  border-radius: calc(var(--toggle-h) / 2);
  background: var(--border-strong);
  border: none;
  cursor: pointer;
  position: relative;
  transition: background-color var(--micro-normal) var(--ease-micro);
}

.toggle::after {
  content: '';
  position: absolute;
  top: var(--thumb-offset);
  left: var(--thumb-offset);
  width: var(--thumb-size);
  height: var(--thumb-size);
  border-radius: 50%;
  background: white;
  box-shadow: 0 1px 3px oklch(0 0 0 / 0.15);
  transition: transform var(--micro-normal) var(--ease-micro);
}

.toggle[aria-checked="true"] {
  background: var(--primary);
}

.toggle[aria-checked="true"]::after {
  transform: translateX(calc(var(--toggle-w) - var(--thumb-size) - var(--thumb-offset) * 2));
}

@media (prefers-reduced-motion: reduce) {
  .toggle::after {
    transition-duration: 0ms;
  }
}
```

## Form Validation

Inline validation with smooth error message appearance:

```css
.field {
  position: relative;
}

.field-input {
  width: 100%;
  padding: 10px 12px;
  border: 1.5px solid var(--border);
  border-radius: 8px;
  font-size: var(--step-0);
  transition: border-color var(--micro-normal) var(--ease-micro),
              box-shadow var(--micro-normal) var(--ease-micro);
}

.field-input:focus {
  border-color: var(--primary);
  box-shadow: 0 0 0 3px oklch(from var(--primary) l c h / 0.12);
  outline: none;
}

/* Error state */
.field-input[aria-invalid="true"] {
  border-color: var(--danger);
  box-shadow: 0 0 0 3px oklch(from var(--danger) l c h / 0.10);
}

/* Error message slides in */
.field-error {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows var(--micro-slow) var(--ease-micro);
  color: var(--danger);
  font-size: var(--step--2);
}

.field-error.visible {
  grid-template-rows: 1fr;
}

.field-error-inner {
  overflow: hidden;
  padding-block-start: 4px;
}

/* Success checkmark */
.field-input[aria-invalid="false"] {
  border-color: var(--success);
}

.field-success-icon {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%) scale(0);
  transition: transform var(--micro-normal) var(--ease-micro);
  color: var(--success);
}

.field-input[aria-invalid="false"] ~ .field-success-icon {
  transform: translateY(-50%) scale(1);
}
```

## Skeleton Loading States

Skeleton screens show the structure of content before it loads, reducing perceived wait time:

```css
.skeleton {
  --skeleton-base: light-dark(oklch(0.92 0 0), oklch(0.22 0 0));
  --skeleton-shine: light-dark(oklch(0.96 0 0), oklch(0.28 0 0));

  background: linear-gradient(
    90deg,
    var(--skeleton-base) 0%,
    var(--skeleton-shine) 40%,
    var(--skeleton-shine) 60%,
    var(--skeleton-base) 100%
  );
  background-size: 250% 100%;
  animation: shimmer 1.8s ease-in-out infinite;
  border-radius: 4px;
}

@keyframes shimmer {
  0% { background-position: 250% 0; }
  100% { background-position: -250% 0; }
}

/* Skeleton shapes */
.skeleton-text {
  height: 14px;
  margin-block-end: 8px;
}

.skeleton-text:last-child {
  width: 60%;
}

.skeleton-heading {
  height: 22px;
  width: 40%;
  margin-block-end: 16px;
}

.skeleton-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
}

.skeleton-image {
  width: 100%;
  aspect-ratio: 16 / 9;
  border-radius: 8px;
}

@media (prefers-reduced-motion: reduce) {
  .skeleton {
    animation: none;
    background: var(--skeleton-base);
  }
}
```

### Progressive Reveal

Fade skeleton into real content instead of popping:

```css
.content-loaded {
  animation: fadeIn var(--micro-slow) var(--ease-micro);
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
```

## Hover Reveals

Show actions or preview content on hover without layout shifts:

```css
.card {
  position: relative;
}

.card-actions {
  position: absolute;
  top: 8px;
  right: 8px;
  display: flex;
  gap: 4px;
  opacity: 0;
  transform: translateY(-4px);
  transition:
    opacity var(--micro-normal) var(--ease-micro),
    transform var(--micro-normal) var(--ease-micro);
  pointer-events: none;
}

.card:hover .card-actions,
.card:focus-within .card-actions {
  opacity: 1;
  transform: translateY(0);
  pointer-events: auto;
}

/* Always show on touch devices */
@media (hover: none) {
  .card-actions {
    opacity: 1;
    transform: translateY(0);
    pointer-events: auto;
  }
}
```

## Copy-to-Clipboard Confirmation

Replace the copy icon with a checkmark animation:

```css
.copy-button {
  position: relative;
}

.copy-icon,
.check-icon {
  transition: opacity var(--micro-fast) var(--ease-micro),
              transform var(--micro-fast) var(--ease-micro);
}

.copy-button[data-copied="true"] .copy-icon {
  opacity: 0;
  transform: scale(0.5);
}

.copy-button .check-icon {
  position: absolute;
  opacity: 0;
  transform: scale(0.5);
  color: var(--success);
}

.copy-button[data-copied="true"] .check-icon {
  opacity: 1;
  transform: scale(1);
}
```

```javascript
async function copyToClipboard(button, text) {
  await navigator.clipboard.writeText(text);
  button.setAttribute('data-copied', 'true');
  setTimeout(() => button.removeAttribute('data-copied'), 2000);
}
```

## Drag and Drop Feedback

Visual cues during drag operations:

```css
/* Dragging element */
.dragging {
  opacity: 0.6;
  transform: scale(1.02) rotate(1deg);
  box-shadow: 0 8px 25px oklch(0 0 0 / 0.15);
  cursor: grabbing;
  z-index: 100;
  transition: transform var(--micro-fast) var(--ease-micro),
              box-shadow var(--micro-fast) var(--ease-micro);
}

/* Drop zone when item is over it */
.drop-zone {
  border: 2px dashed var(--border);
  border-radius: 8px;
  transition: border-color var(--micro-normal) var(--ease-micro),
              background var(--micro-normal) var(--ease-micro);
}

.drop-zone.drag-over {
  border-color: var(--primary);
  background: oklch(from var(--primary) l c h / 0.05);
}

/* Insertion indicator line */
.insert-indicator {
  height: 2px;
  background: var(--primary);
  border-radius: 1px;
  transform: scaleX(0);
  transition: transform var(--micro-fast) var(--ease-micro);
}

.insert-indicator.active {
  transform: scaleX(1);
}
```

## Scroll-Linked Animations

Progress bars and subtle parallax tied to scroll position:

```css
/* Reading progress bar */
.reading-progress {
  position: fixed;
  top: 0;
  left: 0;
  height: 3px;
  background: var(--primary);
  width: 0%;
  z-index: 1000;
  /* CSS scroll-driven animation (Chrome 115+) */
  animation: progress-fill auto linear;
  animation-timeline: scroll(root);
}

@keyframes progress-fill {
  to { width: 100%; }
}

/* Fallback for browsers without scroll-driven animations */
@supports not (animation-timeline: scroll()) {
  .reading-progress {
    /* Handle with JavaScript instead */
    transition: width 100ms linear;
  }
}
```

## Toast Notifications

Slide in, display with countdown, auto-dismiss:

```css
.toast-container {
  position: fixed;
  bottom: var(--space-sm);
  right: var(--space-sm);
  display: flex;
  flex-direction: column-reverse;
  gap: var(--space-xs);
  z-index: 1000;
}

.toast {
  display: flex;
  align-items: center;
  gap: var(--space-xs);
  padding: var(--space-xs) var(--space-sm);
  background: var(--surface-overlay);
  border: 1px solid var(--border);
  border-radius: 10px;
  box-shadow: 0 4px 20px oklch(0 0 0 / 0.12);
  font-size: var(--step--1);
  animation: toast-in 300ms var(--ease-micro) forwards;
  max-width: 360px;
}

.toast.dismissing {
  animation: toast-out 200ms var(--ease-micro) forwards;
}

@keyframes toast-in {
  from {
    opacity: 0;
    transform: translateX(100%) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateX(0) scale(1);
  }
}

@keyframes toast-out {
  from {
    opacity: 1;
    transform: translateX(0) scale(1);
  }
  to {
    opacity: 0;
    transform: translateX(80px) scale(0.95);
  }
}

/* Auto-dismiss countdown bar */
.toast-progress {
  position: absolute;
  bottom: 0;
  left: 0;
  height: 3px;
  background: var(--primary);
  border-radius: 0 0 10px 10px;
  animation: countdown 4s linear forwards;
}

@keyframes countdown {
  from { width: 100%; }
  to { width: 0%; }
}

@media (prefers-reduced-motion: reduce) {
  .toast {
    animation: none;
    opacity: 1;
  }

  .toast.dismissing {
    animation: none;
    display: none;
  }
}
```

## Empty State to Populated State

When data arrives, transition from empty to populated instead of popping:

```css
.empty-state {
  text-align: center;
  padding: var(--space-xl);
  color: var(--text-3);
  transition: opacity var(--micro-slow) var(--ease-micro);
}

.empty-state.hidden {
  opacity: 0;
  position: absolute;
  pointer-events: none;
}

/* First items animate in */
.list-item:first-child {
  animation: scaleIn var(--micro-slow) var(--ease-micro);
}

@keyframes scaleIn {
  from {
    opacity: 0;
    transform: scale(0.95);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}
```

## Checkbox and Radio Animations

```css
.checkbox {
  --size: 20px;
  appearance: none;
  width: var(--size);
  height: var(--size);
  border: 2px solid var(--border-strong);
  border-radius: 4px;
  cursor: pointer;
  position: relative;
  transition: background-color var(--micro-fast) var(--ease-micro),
              border-color var(--micro-fast) var(--ease-micro);
}

.checkbox:checked {
  background: var(--primary);
  border-color: var(--primary);
}

/* Checkmark animation */
.checkbox::after {
  content: '';
  position: absolute;
  top: 2px;
  left: 6px;
  width: 5px;
  height: 10px;
  border: 2px solid white;
  border-top: none;
  border-left: none;
  transform: rotate(45deg) scale(0);
  transition: transform var(--micro-fast) var(--ease-micro);
}

.checkbox:checked::after {
  transform: rotate(45deg) scale(1);
}
```

## Performance Guidelines

1. **Animate only `transform` and `opacity`** for GPU compositing. Everything else triggers repaint or reflow.

2. **Use `will-change` on elements about to animate**, remove it after:
   ```css
   .about-to-animate { will-change: transform, opacity; }
   ```

3. **Keep micro-interactions under 250ms.** If it feels slow, it is slow.

4. **Test on low-end devices.** If a micro-interaction drops below 60fps on a 3-year-old phone, simplify it.

5. **Always include `prefers-reduced-motion: reduce`.** No exceptions. Some users get physically ill from motion.

6. **Do not animate layout properties** (`width`, `height`, `margin`, `padding`, `top`, `left`). Use `transform: translate/scale` instead.

7. **Stagger, do not synchronize.** Multiple elements animating simultaneously creates visual noise. Stagger by 30-60ms.

8. **One micro-interaction per action.** A button press should not trigger a scale AND a ripple AND a glow AND a bounce. Pick one or two complementary effects.

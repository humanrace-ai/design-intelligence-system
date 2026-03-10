# Radix UI + Radix Themes

Radix is a suite of unstyled, accessible component primitives paired with an optional pre-styled theme layer. It matters because it proves that accessibility and developer experience are not at odds -- you can have fully WAI-ARIA compliant components that are also a joy to compose, style, and extend. It is the "developer's design system" because it gives you the hard parts (keyboard navigation, focus management, screen reader support) and gets out of the way for the easy parts (how it looks).

## Core Philosophy

Radix is built on three convictions:

1. **Accessibility is an engineering problem, not a design problem** -- The hard part of building a dropdown menu is not making it look right, it is making it work correctly with screen readers, keyboard navigation, focus traps, and ARIA attributes. Radix solves the engineering problem so you can focus on the design problem.
2. **Unstyled by default** -- Primitives ship with zero visual styling. You bring your own CSS, Tailwind, CSS-in-JS, or whatever you prefer. This means Radix never fights your design system -- it IS your design system's foundation.
3. **Composition over configuration** -- Instead of prop-heavy mega-components, Radix uses compound component patterns where you compose behavior from small parts.

## Architecture: Two Layers

### Radix Primitives (The Foundation)

Unstyled, accessible components. These are the engineering layer.

```bash
npm install @radix-ui/react-dialog
npm install @radix-ui/react-dropdown-menu
npm install @radix-ui/react-tooltip
# Each primitive is its own package -- install only what you need
```

### Radix Themes (The Design Layer)

A pre-styled component library built on top of Primitives. This is for teams that want a complete design system out of the box.

```bash
npm install @radix-ui/themes
```

You can use Primitives without Themes (bring your own styles), Themes without knowing about Primitives (it just works), or both together (Themes for most things, Primitives when you need full control).

## Primitives: The Unstyled Layer

### Component Model

Every primitive follows the same compound component pattern:

```jsx
import * as Dialog from '@radix-ui/react-dialog';

<Dialog.Root>
  <Dialog.Trigger asChild>
    <button>Open dialog</button>
  </Dialog.Trigger>
  <Dialog.Portal>
    <Dialog.Overlay className="dialog-overlay" />
    <Dialog.Content className="dialog-content">
      <Dialog.Title>Edit profile</Dialog.Title>
      <Dialog.Description>
        Make changes to your profile here.
      </Dialog.Description>
      {/* Form content */}
      <Dialog.Close asChild>
        <button>Save changes</button>
      </Dialog.Close>
    </Dialog.Content>
  </Dialog.Portal>
</Dialog.Root>
```

### Key Patterns

**`asChild` prop**: Instead of rendering its own element, the primitive delegates rendering to its child. This means you control the DOM element completely:

```jsx
// Without asChild: renders <button> wrapper
<Dialog.Trigger>Open</Dialog.Trigger>
// Output: <button>Open</button>

// With asChild: merges props onto YOUR element
<Dialog.Trigger asChild>
  <a href="#">Open</a>
</Dialog.Trigger>
// Output: <a href="#" role="button" aria-haspopup="dialog">Open</a>
```

**Portal rendering**: Components that need to escape the DOM hierarchy (dialogs, tooltips, dropdown menus) use `Portal` to render at the document root, avoiding z-index and overflow issues.

**Controlled and uncontrolled**: Every primitive works both ways:

```jsx
// Uncontrolled (primitive manages state)
<Dialog.Root>...</Dialog.Root>

// Controlled (you manage state)
<Dialog.Root open={isOpen} onOpenChange={setIsOpen}>...</Dialog.Root>
```

### Available Primitives

| Category | Components |
|----------|-----------|
| **Overlays** | Dialog, Alert Dialog, Popover, Tooltip, Hover Card, Toast |
| **Navigation** | Navigation Menu, Tabs, Menubar |
| **Forms** | Checkbox, Radio Group, Select, Slider, Switch, Toggle, Toggle Group |
| **Layout** | Accordion, Collapsible, Scroll Area, Separator, Toolbar |
| **Data Display** | Avatar, Aspect Ratio, Progress |
| **Utility** | Context Menu, Dropdown Menu, Label, Portal, Visually Hidden |

### Accessibility Built In

Each primitive handles:

| Concern | Example (Dialog) |
|---------|-----------------|
| ARIA roles | `role="dialog"`, `aria-modal="true"` |
| ARIA attributes | `aria-labelledby` linked to Title, `aria-describedby` linked to Description |
| Focus management | Focus trapped inside dialog, restored to trigger on close |
| Keyboard | Escape closes, Tab cycles through focusable elements |
| Screen reader | Announces dialog title on open, content changes |

You get all of this by using the component correctly. There is nothing to configure, nothing to forget.

## Radix Themes: The Styled Layer

### Theming System

Radix Themes uses CSS custom properties organized into a coherent token system.

```jsx
import { Theme } from '@radix-ui/themes';

<Theme
  accentColor="indigo"
  grayColor="slate"
  radius="medium"
  scaling="100%"
  appearance="light"
>
  <App />
</Theme>
```

### Color System

Radix Themes provides 29 color scales, each with 12 steps designed for specific use cases:

| Step | Use |
|------|-----|
| 1 | App background |
| 2 | Subtle background |
| 3 | UI element background |
| 4 | Hovered UI element background |
| 5 | Active / selected UI element background |
| 6 | Subtle borders and separators |
| 7 | UI element border and focus rings |
| 8 | Hovered UI element border |
| 9 | Solid backgrounds (buttons, badges) |
| 10 | Hovered solid backgrounds |
| 11 | Low-contrast text |
| 12 | High-contrast text |

This 12-step scale is remarkably well-thought-out. Each step has a defined purpose, which means you never ask "which shade of blue should I use?" -- you ask "what is this element's role?" and the step follows.

```css
/* The scale in practice */
.card {
  background: var(--gray-2);    /* Subtle background */
  border: 1px solid var(--gray-6); /* Subtle border */
}

.card:hover {
  background: var(--gray-3);    /* Elevated background */
}

.primary-button {
  background: var(--accent-9);  /* Solid background */
  color: var(--accent-contrast); /* Guaranteed contrast */
}

.primary-button:hover {
  background: var(--accent-10); /* Hovered solid */
}
```

### Available Accent Colors

Tomato, Red, Ruby, Crimson, Pink, Plum, Purple, Violet, Iris, Indigo, Blue, Cyan, Teal, Jade, Green, Grass, Bronze, Gold, Brown, Orange, Amber, Yellow, Lime, Mint, Sky.

Each color has been tested for contrast at every step in both light and dark modes.

### Typography

Radix Themes uses a system font stack by default but allows customization:

```jsx
<Theme style={{ '--default-font-family': '"Inter", sans-serif' }}>
```

Type scale:

| Size | Value | Use |
|------|-------|-----|
| 1 | 12px | Fine print, labels |
| 2 | 14px | Body text, UI text |
| 3 | 16px | Large body text |
| 4 | 18px | Sub-headings |
| 5 | 20px | Section headings |
| 6 | 24px | Page headings |
| 7 | 28px | Large headings |
| 8 | 35px | Display |
| 9 | 60px | Hero text |

### Radius Scale

| Value | Pixels | Use |
|-------|--------|-----|
| none | 0 | No rounding |
| small | 4px | Subtle rounding |
| medium | 8px | Default |
| large | 12px | Prominent rounding |
| full | 9999px | Pill shapes |

### Component Variants

Most Radix Themes components support variants that control visual weight:

```jsx
// Button variants
<Button variant="solid">Primary</Button>     // Filled background
<Button variant="soft">Secondary</Button>    // Tinted background
<Button variant="outline">Tertiary</Button>  // Border only
<Button variant="ghost">Minimal</Button>     // No visual container

// Applied consistently across components
<Badge variant="soft" color="green">Active</Badge>
<Callout.Root variant="outline" color="red">Error</Callout.Root>
```

The four variants (solid, soft, outline, ghost) form a consistent visual hierarchy across all components.

### Layout Components

Radix Themes includes layout primitives:

```jsx
import { Flex, Grid, Box, Container, Section } from '@radix-ui/themes';

<Container size="3">         {/* Max-width container */}
  <Section size="2">          {/* Vertical padding */}
    <Flex direction="column" gap="4">
      <Grid columns="3" gap="3">
        {items.map(item => (
          <Box p="4" key={item.id}>
            {item.content}
          </Box>
        ))}
      </Grid>
    </Flex>
  </Section>
</Container>
```

## Radix + shadcn/ui

The most popular way to use Radix Primitives is through **shadcn/ui**, which provides copy-paste-able components built on Radix Primitives + Tailwind CSS:

```bash
npx shadcn@latest add button dialog dropdown-menu
```

shadcn/ui is not a dependency -- it copies component code into your project, giving you full ownership and customization ability. The components use Radix Primitives for behavior and Tailwind for styling.

This pattern (Radix for accessibility + Tailwind for styling + copy-paste ownership) has become the dominant approach for React projects that want design system quality without design system lock-in.

## When to Use Radix

**Good fit:**
- React projects that need accessible components without design opinions
- Teams building their own design system (Radix provides the behavioral foundation)
- Projects using Tailwind CSS (Radix Primitives + Tailwind is the most popular combination)
- Products that need to look unique but cannot afford to build accessibility from scratch
- Developers who prefer composition over configuration
- shadcn/ui-based projects

**Poor fit:**
- Non-React projects (Radix is React-only; alternatives like Ark UI cover other frameworks)
- Teams that want a fully designed system out of the box without customization (use Material UI, Chakra, or Ant Design instead)
- Projects where design consistency across a large organization matters more than developer flexibility (use Carbon or Fluent instead)
- Small projects where a full component library like Ant Design or Mantine would be faster to ship with

## Key Learnings to Borrow

Even if you do not use Radix:

1. **The 12-step color scale** -- Steps 1-12 with defined purposes (background, borders, text, solid fills) is the most intuitive color system in any design system. It eliminates "which shade?" decisions entirely.
2. **Compound component pattern** -- Breaking complex components into composable parts (Root, Trigger, Content, Close) gives developers control without requiring them to reimplement behavior. This pattern works in any framework.
3. **`asChild` / render delegation** -- Letting primitives merge their behavior onto existing elements instead of wrapping them in extra DOM nodes produces cleaner HTML and avoids styling conflicts.
4. **Behavior and style are separate concerns** -- Accessibility and interaction behavior are engineering problems that should be solved once. Visual design is a creative problem that changes per project. Separating them is correct.
5. **Four-variant system** -- Solid, soft, outline, ghost covers virtually every visual weight need. Applying this consistently across all components creates a coherent hierarchy without explicit documentation.
6. **Copy-paste ownership (shadcn model)** -- Distributing components as source code that teams copy and own, rather than as npm dependencies they cannot modify, is a powerful distribution model for design systems.

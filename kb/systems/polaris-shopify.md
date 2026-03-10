# Shopify Polaris

Polaris is Shopify's design system for building merchant-facing commerce interfaces. It matters because it is the most mature design system purpose-built for business tools -- every component, pattern, and guideline exists to help merchants manage their stores efficiently, and it shows what happens when a design system is relentlessly focused on a single user persona.

## Core Philosophy

Polaris is guided by four principles:

1. **Put merchants first** -- Every design decision is filtered through "does this help a merchant run their business better?"
2. **Empower but do not overwhelm** -- Show what matters, hide what does not, surface complexity progressively
3. **Build trust through consistency** -- Merchants interact with hundreds of Shopify apps; consistency across them reduces cognitive load
4. **Accessibility is not optional** -- WCAG 2.1 AA compliance is baked into every component, tested automatically

Polaris is opinionated about commerce. It does not try to be a general-purpose system. It knows its users are busy store owners who want to get things done, not admire the interface.

## 2025 Evolution: Web Components

In 2025, Shopify released a unified Polaris built on **Web Components** that works across Admin, Checkout, and Customer Accounts. This is a significant architectural shift:

- **Framework-agnostic**: Works with React, Vue, vanilla JS, or any framework
- **Smaller bundles**: Eliminates React runtime overhead in UI extensions
- **CDN-delivered**: Components load from Shopify's CDN, automatically updated
- **Backwards compatible**: Existing React Polaris apps continue to work

```html
<!-- Web Component usage -->
<polaris-button variant="primary" @click=${handleSave}>
  Save product
</polaris-button>

<polaris-text-field
  label="Product title"
  value=${title}
  @change=${handleChange}
></polaris-text-field>
```

## Color System

### Philosophy

Polaris uses color sparingly and functionally. The interface is predominantly white/gray, with color reserved for specific purposes.

### Surface Colors

| Token | Light | Dark | Use |
|-------|-------|------|-----|
| `--p-color-bg` | #FFFFFF | #1A1A1A | Primary background |
| `--p-color-bg-surface` | #FFFFFF | #303030 | Card/container background |
| `--p-color-bg-surface-secondary` | #F6F6F7 | #2B2B2B | Secondary surface |
| `--p-color-bg-surface-hover` | #F1F2F3 | #3A3A3A | Hover state |
| `--p-color-bg-surface-active` | #EDEEEF | #444444 | Active/pressed state |

### Interactive Colors

| Token | Value | Use |
|-------|-------|-----|
| `--p-color-bg-fill-brand` | #008060 (green) | Primary buttons, brand actions |
| `--p-color-bg-fill-brand-hover` | #006E52 | Primary button hover |
| `--p-color-bg-fill-critical` | #D72C0D | Destructive actions |
| `--p-color-bg-fill-warning` | #FFB800 | Warning states |
| `--p-color-bg-fill-success` | #008060 | Success states |
| `--p-color-bg-fill-info` | #2C6ECB | Informational states |

### The Shopify Green

Shopify's brand green (#008060) is the primary action color. It is only used for the most important action on a page. Secondary actions use neutral colors. This hierarchy is strict -- if everything is green, nothing is.

### Dark Mode

Polaris dark mode is designed for merchants who work late or prefer reduced brightness. It is not an afterthought -- every component is tested in both modes, and the token system guarantees contrast ratios.

## Typography

### Typeface

Polaris uses the system font stack:

```css
--p-font-family-sans: -apple-system, BlinkMacSystemFont, 'San Francisco',
  'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
--p-font-family-mono: ui-monospace, SFMono-Regular, 'SF Mono', Consolas,
  'Liberation Mono', Menlo, monospace;
```

This is a deliberate choice: system fonts load instantly, feel native on every platform, and are already optimized for screen reading. No custom font download means faster merchant experiences.

### Type Scale

| Token | Size | Weight | Line Height | Use |
|-------|------|--------|-------------|-----|
| `headingXl` | 27px | Bold | 32px | Page titles |
| `headingLg` | 21px | Semibold | 28px | Major section headings |
| `headingMd` | 15px | Semibold | 20px | Card headings |
| `headingSm` | 13px | Semibold | 20px | Sub-section headings |
| `bodyLg` | 15px | Regular | 20px | Primary body text |
| `bodyMd` | 13px | Regular | 20px | Standard body text |
| `bodySm` | 12px | Regular | 16px | Secondary text, metadata |

Note the small sizes: 13px is the standard body text. Polaris is denser than Material or Apple because merchants need to see product lists, order tables, and analytics without endless scrolling.

## Layout

### Page Structure

Every Polaris page follows a consistent structure:

```
┌──────────────────────────────────────┐
│  Page Header (title, primary action) │
├──────────────────────────────────────┤
│                                      │
│  ┌──────────┐  ┌──────────────────┐  │
│  │          │  │                  │  │
│  │  Primary │  │    Secondary     │  │
│  │  Content │  │    Content       │  │
│  │  (2/3)   │  │    (1/3)         │  │
│  │          │  │                  │  │
│  └──────────┘  └──────────────────┘  │
│                                      │
└──────────────────────────────────────┘
```

The two-column layout with a wider primary area and narrower secondary area (for metadata, settings, related info) is the canonical Polaris pattern.

### Spacing

| Token | Value | Use |
|-------|-------|-----|
| `--p-space-050` | 2px | Hairline gaps |
| `--p-space-100` | 4px | Tight internal spacing |
| `--p-space-150` | 6px | Between closely related items |
| `--p-space-200` | 8px | Default internal padding |
| `--p-space-300` | 12px | Between elements in a group |
| `--p-space-400` | 16px | Card padding, form gaps |
| `--p-space-500` | 20px | Between sections |
| `--p-space-600` | 24px | Large spacing |
| `--p-space-800` | 32px | Page margins |
| `--p-space-1200` | 48px | Major section breaks |

### Card Pattern

Cards are the primary organizational unit in Polaris. Nearly all content lives inside cards:

```html
<polaris-card>
  <polaris-card-header title="Product details">
    <polaris-button slot="action">Edit</polaris-button>
  </polaris-card-header>
  <polaris-card-section>
    <!-- Content -->
  </polaris-card-section>
  <polaris-card-section subdued>
    <!-- Secondary content with gray background -->
  </polaris-card-section>
</polaris-card>
```

Cards have:
- No border-radius extremes (4px, subtle)
- Subtle shadow or 1px border
- Clear header with optional actions
- Sections with optional subdued backgrounds

## Component Design Philosophy

### Action-Oriented

Every component is designed around merchant actions. Polaris asks: "What is the merchant trying to DO?"

| Component | Merchant Action |
|-----------|----------------|
| `ResourceList` | Browse and manage items (products, orders, customers) |
| `IndexTable` | Bulk select and act on many items |
| `EmptyState` | Guide merchant to their first action |
| `Banner` | Inform about something that requires attention |
| `Modal` | Confirm a decision before executing |
| `ContextualSaveBar` | Persist unsaved changes |

### ResourceList and IndexTable

These are Polaris's signature components -- purpose-built for the "list of things a merchant manages" pattern:

```jsx
<IndexTable
  resourceName={{ singular: 'order', plural: 'orders' }}
  itemCount={orders.length}
  selectedItemsCount={selectedResources.length}
  onSelectionChange={handleSelectionChange}
  headings={[
    { title: 'Order' },
    { title: 'Date' },
    { title: 'Customer' },
    { title: 'Total', alignment: 'end' },
    { title: 'Status' },
  ]}
  promotedBulkActions={[
    { content: 'Fulfill orders', onAction: handleFulfill },
  ]}
>
  {orders.map(renderRow)}
</IndexTable>
```

Features include: bulk selection, promoted and regular bulk actions, sortable columns, pagination, and responsive behavior (cards on mobile, table on desktop).

### Empty States

Polaris treats empty states as first-class design concerns, not afterthoughts:

```jsx
<EmptyState
  heading="Manage your inventory transfers"
  action={{ content: 'Add transfer', onAction: handleAdd }}
  secondaryAction={{ content: 'Learn more', url: '/help' }}
  image="https://cdn.shopify.com/..."
>
  <p>Track and receive your inventory transfers.</p>
</EmptyState>
```

Every empty state has: a clear heading, an explanation, a primary action, and optionally a secondary action and illustration. An empty table is never just blank.

### Contextual Save Bar

When a merchant has unsaved changes, a bar appears at the top of the page:

```
┌─────────────────────────────────────────┐
│ Unsaved changes  [Discard] [Save] (green) │
└─────────────────────────────────────────┘
```

This pattern prevents data loss and is surprisingly rare in other design systems.

## Accessibility

### Built-In, Not Bolted On

Every Polaris component ships with:

- Correct ARIA roles and attributes
- Keyboard navigation (tab order, arrow key navigation in lists)
- Focus management (focus traps in modals, focus return on close)
- Screen reader announcements for dynamic changes
- Color contrast meeting WCAG 2.1 AA

### Automated Testing

Polaris components include accessibility tests as part of their CI pipeline:

- axe-core automated scans on every component
- Unit tests that verify ARIA attributes
- Integration tests for keyboard navigation
- Visual regression tests for contrast

### Practical Example

The `TextField` component handles all accessibility requirements automatically:

```jsx
<TextField
  label="Product title"       // Renders as <label>, linked to input via htmlFor
  helpText="SEO-friendly..."  // Renders as aria-describedby
  error="Title is required"   // Renders as aria-invalid + aria-errormessage
  requiredIndicator            // Renders as aria-required
/>
```

Developers get accessibility for free. They cannot opt out of it.

## Patterns Library

Polaris documents common UX patterns beyond individual components:

| Pattern | Description |
|---------|-------------|
| **Error handling** | Inline validation, banner errors, toast notifications |
| **Loading** | Skeleton screens (not spinners), progressive loading |
| **Empty states** | Illustration + explanation + action |
| **Page-level feedback** | Toast for success, banner for persistent info |
| **Navigation** | Sidebar for top-level, breadcrumbs for depth |
| **Forms** | Progressive disclosure, sectioned forms, save patterns |
| **Filtering** | Filter pills, search, saved filters |

## When to Use Polaris

**Good fit:**
- Shopify apps and admin extensions (mandatory for Shopify App Store)
- Commerce and retail management tools
- Merchant-facing dashboards and order management
- Products with similar user personas (small business owners, operators)
- Tools that need strong empty states and onboarding flows

**Poor fit:**
- Consumer-facing storefronts (use Shopify's Online Store themes instead)
- Non-commerce products (Polaris patterns assume commerce vocabulary)
- Highly visual or creative tools (Polaris is utilitarian)
- Products requiring extreme density (Carbon or Fluent handle this better)
- Non-web platforms (Polaris is web-first, though mobile patterns exist)

## Key Learnings to Borrow

Even outside Shopify:

1. **ResourceList/IndexTable as a pattern** -- The "list of things you manage with bulk actions" pattern is universal in business tools. Having a dedicated, well-designed component for it saves months.
2. **Empty states as first-class design** -- An empty state is the first thing a new user sees. Making it actionable ("Add your first product") instead of blank ("No products found") dramatically improves onboarding.
3. **Contextual save bar** -- Unsaved changes should be impossible to miss. A persistent bar with "Discard" and "Save" prevents data loss and confusion about state.
4. **System fonts** -- Custom fonts add latency for marginal aesthetic benefit. System fonts load instantly and feel native. For productivity tools, this is the right trade-off.
5. **Accessibility as mandatory** -- When accessibility is built into every component and tested automatically, developers cannot ship inaccessible UI even if they try. This is more effective than guidelines and reviews.
6. **Commerce-specific vocabulary** -- A design system that uses domain language ("merchants," "products," "orders") instead of generic terms ("users," "items," "entries") is easier for designers and developers in that domain to adopt.

# Apple Human Interface Guidelines

Apple's HIG is the oldest continuously maintained design system in consumer technology, and it matters because it prioritizes how interfaces feel over how they look. Every design decision is filtered through the question: "Does this respect the user's time, attention, and intelligence?"

## Core Philosophy

Three principles govern every Apple interface:

1. **Clarity** -- Text is legible at every size. Icons are precise and lucid. Adornments are subtle and appropriate. A sharpened focus on functionality motivates the design.
2. **Deference** -- The UI helps people understand and interact with content but never competes with it. Fluid motion and a crisp interface help people understand and interact without distraction.
3. **Depth** -- Visual layers and realistic motion impart vitality and heighten delight and understanding. Distinct visual layers communicate hierarchy and position.

The HIG is opinionated but never arbitrary. Every rule has a user-centered justification.

## Liquid Glass (2025+)

Apple introduced Liquid Glass at WWDC 2025 as a unified visual language across all platforms. It is the most significant visual overhaul since iOS 7's flat design revolution.

### What Liquid Glass Is

A translucent, dynamic material that reflects and refracts surrounding content. It uses real-time rendering with:

- **Lensing** -- Content behind glass elements is subtly distorted
- **Specular highlights** -- Respond to device motion and orientation
- **Adaptive shadows** -- Depth cues that change with context
- **Interactive behaviors** -- Glass elements respond to touch and hover

### Usage Guidance

```swift
// Liquid Glass is applied through system materials
.glassEffect()           // Standard glass
.glassEffect(.regular)   // Default translucency
.glassEffect(.thick)     // More opaque, for readability
```

Apple recommends using Liquid Glass sparingly -- it highlights key UI elements (toolbars, tab bars, floating actions), not backgrounds. Overuse reduces the effect and hurts readability.

### Accessibility Considerations

Liquid Glass introduces contrast challenges. Apple provides:
- `UIAccessibility.isReduceTransparencyEnabled` -- falls back to opaque surfaces
- Increased contrast mode adjusts glass opacity automatically
- Text on glass surfaces must meet WCAG AA contrast ratios

## Typography: SF Pro

SF Pro is Apple's system font, designed for maximum legibility across all sizes. It is not one font but a family with optical size variants.

### Key Characteristics

| Feature | Detail |
|---------|--------|
| Classification | Neo-grotesque sans-serif |
| Optical sizes | Text (below 20pt) and Display (20pt+) |
| Tracking | Automatically adjusts -- tighter at larger sizes, looser at small sizes |
| Weight range | Ultralight to Black (9 weights) |
| Width variants | Condensed, Compressed, Expanded |

### Type Scale

Apple does not use a rigid type scale like Material Design. Instead, it provides **text styles** that adapt to Dynamic Type:

| Style | Default Size | Weight | Use |
|-------|-------------|--------|-----|
| Large Title | 34pt | Regular | Screen titles |
| Title 1 | 28pt | Regular | Primary headers |
| Title 2 | 22pt | Regular | Section headers |
| Title 3 | 20pt | Regular | Sub-sections |
| Headline | 17pt | Semibold | Emphasized body text |
| Body | 17pt | Regular | Main content |
| Callout | 16pt | Regular | Explanatory text |
| Subheadline | 15pt | Regular | Secondary information |
| Footnote | 13pt | Regular | Timestamps, metadata |
| Caption 1 | 12pt | Regular | Labels |
| Caption 2 | 11pt | Regular | Fine print |

### Dynamic Type

Every text style scales with the user's preferred text size. This is non-negotiable in Apple's ecosystem:

```swift
// Always use text styles, never hard-coded sizes
Text("Hello")
    .font(.body)      // Scales with Dynamic Type

// NOT this:
Text("Hello")
    .font(.system(size: 17))  // Does not scale -- accessibility violation
```

## Color Approach

### System Colors

Apple provides semantic colors that automatically adapt to light/dark mode and accessibility settings:

| Color | Purpose | Light | Dark |
|-------|---------|-------|------|
| `.label` | Primary text | Near black | Near white |
| `.secondaryLabel` | Secondary text | Gray | Light gray |
| `.systemBackground` | Primary background | White | Black |
| `.secondarySystemBackground` | Grouped content | Light gray | Dark gray |
| `.systemBlue` | Interactive elements | #007AFF | #0A84FF |
| `.separator` | Thin dividers | Very light gray | Very dark gray |

### Tint Colors

Apps choose a single **accent color** (tint) that identifies interactive elements. This is simpler than Material's three-color system -- clarity over expressiveness.

### Vibrancy

Vibrancy is a blur effect that lets background content show through with adjusted colors. Three levels:

- **Label vibrancy** -- For text over blurred backgrounds
- **Separator vibrancy** -- For thin lines
- **Fill vibrancy** -- For shapes and controls

Vibrancy ensures readability over any background without hard-coding contrast colors.

## Layout Patterns

### Safe Areas

All content must respect safe areas (notch, home indicator, dynamic island). Apple enforces this through layout constraints:

```swift
VStack {
    content
}
.padding(.horizontal)  // Respects safe area insets automatically
```

### Spacing

Apple uses an 8pt grid for spacing but is not dogmatic about it. Common spacing values:

- 4pt -- Tight spacing (between related elements)
- 8pt -- Standard spacing
- 16pt -- Section padding, margins
- 20pt -- Large spacing (between sections)

### Navigation Patterns

| Pattern | Platform | When |
|---------|----------|------|
| Tab Bar | iOS | 2-5 top-level destinations |
| Sidebar | iPadOS/macOS | Complex hierarchies |
| Navigation Stack | iOS | Drill-down content |
| Modal Sheet | All | Focused tasks, creation flows |

Apple strongly discourages hamburger menus. If your navigation cannot fit in a tab bar, reconsider your information architecture.

## Component Philosophy

### Density

Apple components are generous with spacing. A standard list row is 44pt minimum height (the minimum comfortable tap target). Controls are large enough that you never question "can I tap this?"

### Borders and Shadows

- Borders are rare -- Apple prefers spacing and background color to separate elements
- Shadows are subtle and physically motivated (light comes from above)
- With Liquid Glass, shadows are largely replaced by translucency-based depth cues

### Haptics

Haptic feedback is a first-class design element, not an afterthought. Apple defines haptic patterns:

- **Impact** -- Physical collision (toggle switch)
- **Selection** -- Light tick (picker wheel)
- **Notification** -- Success, warning, error (form submission result)

## Motion and Animation

### Principles

1. **Motion reflects the physical world** -- Objects have weight and momentum
2. **Motion communicates** -- Animation shows where something came from and where it went
3. **Motion is interruptible** -- Users can always redirect an in-progress animation

### Spring Animations

Apple defaults to spring-based animations rather than bezier curves:

```swift
withAnimation(.spring(response: 0.3, dampingFraction: 0.7)) {
    // State change
}
```

Spring animations feel natural because they overshoot and settle, like real objects.

### Transition Patterns

- **Push/Pop** -- Content slides left/right to show hierarchy depth
- **Modal presentation** -- Content slides up, previous screen scales down slightly
- **Crossfade** -- For in-place content changes (tab switching)
- **Zoom** -- Element expands from its original position (photo viewer)

## When to Use Apple HIG

**Good fit:**
- iOS, iPadOS, macOS, watchOS, or visionOS apps
- Products where platform-native feel matters (utility apps, productivity tools)
- Apps that prioritize accessibility and inclusive design
- Content-focused apps (reading, media, photography)

**Poor fit:**
- Android-only products (Apple patterns feel alien on Android)
- Heavily branded products that need a unique visual identity
- Gaming interfaces (too restrained for entertainment)
- Data-dense enterprise tools (Apple's generous spacing is wasteful for power users)
- Cross-platform web apps that need a neutral aesthetic

## Key Learnings to Borrow

Even outside the Apple ecosystem:

1. **Semantic colors over raw values** -- Colors that automatically adapt to context (dark mode, accessibility) eliminate entire categories of bugs
2. **Dynamic Type / responsive text** -- Building text scaling into the foundation, not as an afterthought, is the only way to get accessibility right
3. **Spring animations** -- They feel better than bezier curves because they model physical behavior, not mathematical curves
4. **Deference** -- The UI should never be more interesting than the content. If people notice your interface, something went wrong
5. **Haptics as design** -- Tactile feedback is information. A confirmation vibration replaces a modal dialog
6. **Safe areas as a concept** -- Even on web, the mental model of "areas where content must not go" prevents layout embarrassments
7. **Vibrancy** -- Adapting foreground colors to show through blurred backgrounds is more elegant than hard drop shadows for establishing hierarchy

# Design Knowledge Arsenal

A growing library of curated design guides, principles, and trend reports. This is the design team's institutional knowledge — every agent consults it before designing.

## How to Use

**Before any design work**, read docs in this priority order:

1. `foundations/` — always relevant (gestalt, hierarchy, cognitive load, accessibility)
2. `anti-patterns/` — always check what to avoid
3. `systems/` — the design system most relevant to your domain
4. `techniques/` — techniques relevant to the brief
5. `trends/` — latest 5 daily digests
6. `case-studies/` — relevant real-world analyses

## Index

### Foundations (Timeless Principles)

| Doc | Summary |
|-----|---------|
| `foundations/gestalt-principles.md` | Proximity, similarity, continuity, closure — how humans perceive visual groups |
| `foundations/visual-hierarchy.md` | Size, contrast, whitespace, reading patterns — making the important things obvious |
| `foundations/cognitive-load.md` | Hick's Law, Miller's Law, progressive disclosure — reducing mental effort |
| `foundations/accessibility-first.md` | WCAG 2.2, contrast ratios, focus indicators, keyboard nav — accessibility as foundation |

### Design Systems (Deep Dives)

| Doc | System | Best For |
|-----|--------|----------|
| `systems/material-design-3.md` | Google Material 3 | Cross-platform apps, Android, dynamic theming |
| `systems/apple-hig.md` | Apple HIG | iOS/macOS apps, premium consumer products |
| `systems/fluent-2.md` | Microsoft Fluent 2 | Enterprise apps, Windows, productivity tools |
| `systems/carbon-ibm.md` | IBM Carbon | Data-heavy enterprise, analytics, monitoring |
| `systems/polaris-shopify.md` | Shopify Polaris | Commerce, merchant-facing tools, admin panels |
| `systems/radix-ui.md` | Radix UI/Themes | Developer tools, composable components, React apps |

### Techniques (Modern Practices)

| Doc | Summary |
|-----|---------|
| `techniques/oklch-color-engineering.md` | Perceptually uniform color palettes with OKLCH and color-mix() |
| `techniques/fluid-typography.md` | Responsive type with clamp(), modular scales, variable fonts |
| `techniques/motion-choreography.md` | Purposeful animation with spring physics, stagger, reduced motion |
| `techniques/dark-mode-done-right.md` | Surface hierarchy, chroma reduction, elevation model |
| `techniques/data-dense-dashboards.md` | Information density that remains clear — sparklines, tables, KPIs |
| `techniques/micro-interactions.md` | Button feedback, form validation, skeleton loading, hover reveals |

### Anti-Patterns (What to Avoid)

| Doc | Summary |
|-----|---------|
| `anti-patterns/ai-slop-detection.md` | Detecting and preventing generic AI-generated design patterns |
| `anti-patterns/cargo-cult-design.md` | Copying patterns without understanding context |
| `anti-patterns/dark-patterns.md` | Manipulative UX patterns to never use |

### Trends (Auto-Populated Daily)

Files in `trends/` are written by the design scout cron worker. Format: `YYYY-MM-DD-digest.md`.

### Case Studies (Populated by Research)

Detailed analyses of exceptional real-world design work. Added manually or by research agents.

## Contributing to the KB

- **Daily scout** adds trend digests automatically
- **Manually**: write a markdown doc following existing format, add to the appropriate subdirectory, update this index
- **From Skillsmith**: when a design skill is discovered and installed, extract key knowledge into a KB doc
- **Quality bar**: every doc must be practical and actionable — not textbook theory. Include code snippets where relevant.

---
name: frontend-design
description: |
  Create distinctive, production-grade frontend interfaces with high design quality.
  Use this skill when the user asks to build web components, pages, artifacts, posters,
  or applications. Generates creative, polished code that avoids generic AI aesthetics.
  TRIGGERS: "design", "frontend", "ui", "ux", "build a page", "create a component",
  "web app", "interface", "dashboard", "landing page", "form design", "layout"
  USE WHEN: Building any web frontend or visual interface
  NOT FOR: Backend APIs, data pipelines, infrastructure
license: Apache 2.0. Based on Anthropic's frontend-design skill + Impeccable by pbakaus. See NOTICE.md for attribution.
---

This skill guides creation of distinctive, production-grade frontend interfaces that avoid generic "AI slop" aesthetics. Implement real working code with exceptional attention to aesthetic details and creative choices.

## Design Intelligence System

This skill is part of a larger **Design Intelligence System**. Before designing:

1. **Consult the Knowledge Arsenal** -- Read relevant docs from `kb/` (foundations, systems, techniques, trends, anti-patterns)
2. **Check Design Memory** -- Review `memory/` for past preferences and anti-patterns
3. **For major design work** -- Use `/design-competition` to run the full competition pipeline with multiple competing agents and human review

The KB grows daily via an automated design scout. The more competitions are run, the smarter the system becomes.

## Design Direction

Commit to a BOLD aesthetic direction:
- **Purpose**: What problem does this interface solve? Who uses it?
- **Tone**: Pick an extreme: brutally minimal, maximalist chaos, retro-futuristic, organic/natural, luxury/refined, playful/toy-like, editorial/magazine, brutalist/raw, art deco/geometric, soft/pastel, industrial/utilitarian, etc. There are so many flavors to choose from. Use these for inspiration but design one that is true to the aesthetic direction.
- **Constraints**: Technical requirements (framework, performance, accessibility).
- **Differentiation**: What makes this UNFORGETTABLE? What's the one thing someone will remember?

**CRITICAL**: Choose a clear conceptual direction and execute it with precision. Bold maximalism and refined minimalism both work--the key is intentionality, not intensity.

Then implement working code that is:
- Production-grade and functional
- Visually striking and memorable
- Cohesive with a clear aesthetic point-of-view
- Meticulously refined in every detail

---

## Impeccable Design Commands

17 specialized commands for systematic design improvement. Use `/command-name` to invoke.

### Command Workflow

```
                    +-------------------------------------+
                    |           DIAGNOSTIC                |
                    |  /audit -> /critique                |
                    +----------------+--------------------+
                                     |
        +----------------------------+----------------------------+
        v                            v                            v
+---------------+        +-----------------+        +----------------+
|   QUALITY     |        |   INTENSITY     |        |  ADAPTATION    |
|               |        |                 |        |                |
| /harden       |        | /bolder         |        | /adapt         |
| /normalize    |        | /quieter        |        | /clarify       |
| /optimize     |        |                 |        | /simplify      |
| /polish       |        |                 |        |                |
+-------+-------+        +--------+--------+        +-------+--------+
        |                         |                         |
        +-------------------------+-------------------------+
                                  v
                    +-------------------------------------+
                    |          ENHANCEMENT                |
                    |  /animate  /colorize  /delight      |
                    +----------------+--------------------+
                                     v
                    +-------------------------------------+
                    |            SYSTEM                   |
                    |  /extract  /onboard                 |
                    +-------------------------------------+
```

### Diagnostic Commands

| Command | Purpose | Leads To |
|---------|---------|----------|
| `/audit` | Comprehensive audit of interface quality across accessibility, performance, theming, and responsive design. Generates detailed report with severity ratings. | /normalize, /harden, /optimize, /adapt, /clarify |
| `/critique` | Evaluate design effectiveness from a UX perspective. Assesses visual hierarchy, information architecture, emotional resonance. | /polish, /simplify, /bolder, /quieter |

### Quality Commands

| Command | Purpose | Combines With |
|---------|---------|---------------|
| `/harden` | Improve interface resilience through better error handling, i18n support, text overflow handling, and edge case management. Makes interfaces robust and production-ready. | /optimize |
| `/normalize` | Normalize design to match your design system and ensure consistency across components. | /clarify, /adapt |
| `/optimize` | Improve interface performance across loading speed, rendering, animations, images, and bundle size. Makes experiences faster and smoother. | |
| `/polish` | Final quality pass before shipping. Fixes alignment, spacing, consistency, and detail issues that separate good from great. | |

### Intensity Commands

| Command | Purpose | Pairs With |
|---------|---------|------------|
| `/bolder` | Amplify safe or boring designs to make them more visually interesting and stimulating. Increases impact while maintaining usability. | /quieter |
| `/quieter` | Tone down overly bold or visually aggressive designs. Reduces intensity while maintaining design quality and impact. | /bolder |

### Adaptation Commands

| Command | Purpose | Combines With |
|---------|---------|---------------|
| `/adapt` | Adapt designs to work across different screen sizes, devices, contexts, or platforms. Ensures consistent experience across varied environments. | /normalize, /clarify |
| `/clarify` | Improve unclear UX copy, error messages, microcopy, labels, and instructions. Makes interfaces easier to understand and use. | /normalize, /adapt |
| `/simplify` | Strip designs to their essence by removing unnecessary complexity. Great design is simple, powerful, and clean. | /quieter, /normalize |

### Enhancement Commands

| Command | Purpose | Combines With |
|---------|---------|---------------|
| `/animate` | Review a feature and enhance it with purposeful animations, micro-interactions, and motion effects that improve usability and delight. | /delight |
| `/colorize` | Add strategic color to features that are too monochromatic or lack visual interest. Makes interfaces more engaging and expressive. | /bolder, /delight |
| `/delight` | Add moments of joy, personality, and unexpected touches that make interfaces memorable and enjoyable to use. Elevates functional to delightful. | /bolder, /animate |

### System Commands

| Command | Purpose |
|---------|---------|
| `/extract` | Extract and consolidate reusable components, design tokens, and patterns into your design system. Identifies opportunities for systematic reuse and enriches your component library. |
| `/onboard` | Design or improve onboarding flows, empty states, and first-time user experiences. Helps users get started successfully and understand value quickly. |
| `/teach-impeccable` | One-time setup that gathers design context for your project and saves it to your AI config file. Run once to establish persistent design guidelines. |

---

## Frontend Aesthetics Guidelines

### Typography

> *For detailed typography guidance, install the Impeccable plugin which includes reference docs for scales, pairing, and loading strategies.*

Choose fonts that are beautiful, unique, and interesting. Pair a distinctive display font with a refined body font.

**DO**: Use a modular type scale with fluid sizing (clamp)
**DO**: Vary font weights and sizes to create clear visual hierarchy
**DON'T**: Use overused fonts--Inter, Roboto, Arial, Open Sans, system defaults
**DON'T**: Use monospace typography as lazy shorthand for "technical/developer" vibes
**DON'T**: Put large icons with rounded corners above every heading--they rarely add value and make sites look templated

### Color & Theme

> *For detailed color guidance, install the Impeccable plugin which includes reference docs for OKLCH, palettes, and dark mode.*

Commit to a cohesive palette. Dominant colors with sharp accents outperform timid, evenly-distributed palettes.

**DO**: Use modern CSS color functions (oklch, color-mix, light-dark) for perceptually uniform, maintainable palettes
**DO**: Tint your neutrals toward your brand hue--even a subtle hint creates subconscious cohesion
**DON'T**: Use gray text on colored backgrounds--it looks washed out; use a shade of the background color instead
**DON'T**: Use pure black (#000) or pure white (#fff)--always tint; pure black/white never appears in nature
**DON'T**: Use the AI color palette: cyan-on-dark, purple-to-blue gradients, neon accents on dark backgrounds
**DON'T**: Use gradient text for "impact"--especially on metrics or headings; it's decorative rather than meaningful
**DON'T**: Default to dark mode with glowing accents--it looks "cool" without requiring actual design decisions

### Layout & Space

> *For detailed layout guidance, install the Impeccable plugin which includes reference docs for grids, rhythm, and container queries.*

Create visual rhythm through varied spacing--not the same padding everywhere. Embrace asymmetry and unexpected compositions. Break the grid intentionally for emphasis.

**DO**: Create visual rhythm through varied spacing--tight groupings, generous separations
**DO**: Use fluid spacing with clamp() that breathes on larger screens
**DO**: Use asymmetry and unexpected compositions; break the grid intentionally for emphasis
**DON'T**: Wrap everything in cards--not everything needs a container
**DON'T**: Nest cards inside cards--visual noise, flatten the hierarchy
**DON'T**: Use identical card grids--same-sized cards with icon + heading + text, repeated endlessly
**DON'T**: Use the hero metric layout template--big number, small label, supporting stats, gradient accent
**DON'T**: Center everything--left-aligned text with asymmetric layouts feels more designed
**DON'T**: Use the same spacing everywhere--without rhythm, layouts feel monotonous

### Visual Details
**DO**: Use intentional, purposeful decorative elements that reinforce brand
**DON'T**: Use glassmorphism everywhere--blur effects, glass cards, glow borders used decoratively rather than purposefully
**DON'T**: Use rounded elements with thick colored border on one side--a lazy accent that almost never looks intentional
**DON'T**: Use sparklines as decoration--tiny charts that look sophisticated but convey nothing meaningful
**DON'T**: Use rounded rectangles with generic drop shadows--safe, forgettable, could be any AI output
**DON'T**: Use modals unless there's truly no better alternative--modals are lazy

### Motion

> *For detailed motion guidance, install the Impeccable plugin which includes reference docs for timing, easing, and reduced motion.*

Focus on high-impact moments: one well-orchestrated page load with staggered reveals creates more delight than scattered micro-interactions.

**DO**: Use motion to convey state changes--entrances, exits, feedback
**DO**: Use exponential easing (ease-out-quart/quint/expo) for natural deceleration
**DO**: For height animations, use grid-template-rows transitions instead of animating height directly
**DON'T**: Animate layout properties (width, height, padding, margin)--use transform and opacity only
**DON'T**: Use bounce or elastic easing--they feel dated and tacky; real objects decelerate smoothly

### Interaction

> *For detailed interaction guidance, install the Impeccable plugin which includes reference docs for forms, focus, and loading patterns.*

Make interactions feel fast. Use optimistic UI--update immediately, sync later.

**DO**: Use progressive disclosure--start simple, reveal sophistication through interaction (basic options first, advanced behind expandable sections; hover states that reveal secondary actions)
**DO**: Design empty states that teach the interface, not just say "nothing here"
**DO**: Make every interactive surface feel intentional and responsive
**DON'T**: Repeat the same information--redundant headers, intros that restate the heading
**DON'T**: Make every button primary--use ghost buttons, text links, secondary styles; hierarchy matters

### Responsive

> *For detailed responsive guidance, install the Impeccable plugin which includes reference docs for mobile-first, fluid design, and container queries.*

**DO**: Use container queries (@container) for component-level responsiveness
**DO**: Adapt the interface for different contexts--don't just shrink it
**DON'T**: Hide critical functionality on mobile--adapt the interface, don't amputate it

### UX Writing

> *For detailed UX writing guidance, install the Impeccable plugin which includes reference docs for labels, errors, and empty states.*

**DO**: Make every word earn its place
**DON'T**: Repeat information users can already see

---

## The AI Slop Test

**Critical quality check**: If you showed this interface to someone and said "AI made this," would they believe you immediately? If yes, that's the problem.

A distinctive interface should make someone ask "how was this made?" not "which AI made this?"

Review the DON'T guidelines above--they are the fingerprints of AI-generated work from 2024-2025.

---

## Implementation Principles

Match implementation complexity to the aesthetic vision. Maximalist designs need elaborate code with extensive animations and effects. Minimalist or refined designs need restraint, precision, and careful attention to spacing, typography, and subtle details.

Interpret creatively and make unexpected choices that feel genuinely designed for the context. No design should be the same. Vary between light and dark themes, different fonts, different aesthetics. NEVER converge on common choices across generations.

Remember: Claude is capable of extraordinary creative work. Don't hold back--show what can truly be created when thinking outside the box and committing fully to a distinctive vision.

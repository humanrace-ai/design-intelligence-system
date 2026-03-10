# Design Intelligence System

A multi-agent design system for [Claude Code](https://claude.ai/code) that produces world-class UI/UX through research, competition, and continuous learning -- not single-shot generation.

## The Problem

AI-generated frontend design converges on identical patterns: cards-in-grids, dark-mode-with-neon, Inter font, identical spacing, rounded corners with drop shadows. Every output looks like "AI made this." The Design Intelligence System fixes this through a 5-layer architecture that treats design quality as a search problem requiring exploration, competition, and human judgment.

## 5-Layer Architecture

```
Layer 5: Design Memory          -- learns from every human selection
Layer 4: Human Review Gate      -- hard stop for human taste judgment
Layer 3: Competition Pipeline   -- multiple agents compete with different archetypes
Layer 2: Continuous Research     -- daily trend scouting, domain research
Layer 1: Knowledge Arsenal       -- curated design guides, principles, anti-patterns
```

### Layer 1: Knowledge Arsenal (`kb/`)

A growing library of curated design knowledge that every agent consults before designing.

| Category | Contents |
|----------|----------|
| **Foundations** | Gestalt principles, visual hierarchy, cognitive load, accessibility-first design |
| **Systems** | Deep dives into Material Design 3, Apple HIG, Fluent 2, IBM Carbon, Shopify Polaris, Radix UI |
| **Techniques** | OKLCH color engineering, fluid typography, motion choreography, dark mode, data-dense dashboards, micro-interactions |
| **Anti-Patterns** | AI slop detection, cargo cult design, dark patterns |
| **Trends** | Auto-populated daily by the design scout agent |

### Layer 2: Continuous Research

The **design-scout** agent browses Awwwards, Dribbble, Mobbin, and design engineering blogs daily, producing trend digests that keep the Knowledge Arsenal current. The **design-researcher** agent performs deep domain research before each competition.

### Layer 3: Competition Pipeline

Instead of generating one design, the system runs competitions:

1. A brief is parsed and a competition directory created
2. The **design-researcher** produces a domain research brief
3. Multiple **design-competitor** agents are spawned in parallel, each assigned a different layout archetype (editorial, timeline, bento, split-inspector, data-console, command-palette, map-first, conversational)
4. Each competitor produces a self-contained HTML concept board following the [concept board spec](docs/concept-board-spec.md)
5. The **design-judge** scores all boards on a 100-point rubric

### Layer 4: Human Review Gate

The pipeline **stops** after AI evaluation. No auto-selection. The human opens every concept board in a browser and picks the winner. AI scores are explicitly advisory -- taste, emotional response, and strategic fit can only be judged by a human.

### Layer 5: Design Memory (`memory/`)

Every competition result feeds back into persistent memory:

- **preferences.json** -- learned human taste signals (fonts, colors, layout density, motion intensity)
- **anti-patterns.json** -- approaches the human rejected, with reasoning
- **archetype-performance.json** -- win/loss records per archetype per domain
- **winners/** -- copies of winning concept boards for future reference

The system gets better with every competition.

## Installation

### Option A: As a Claude Code project extension

Copy the directories into your project:

```bash
# Clone the repo
git clone https://github.com/ruvnet/design-intelligence-system.git

# Copy agents, commands, and skills into your .claude/ directory
cp -r design-intelligence-system/agents/* your-project/.claude/agents/
cp -r design-intelligence-system/commands/* your-project/.claude/commands/
cp -r design-intelligence-system/skills/* your-project/.claude/skills/

# Copy the skill into your project's skill directory (or .claude/skills/)
cp -r design-intelligence-system/skill/* your-project/.claude/skills/frontend-design/

# Copy the knowledge base, memory, and docs into your project root
cp -r design-intelligence-system/kb/ your-project/
cp -r design-intelligence-system/memory/ your-project/
cp -r design-intelligence-system/docs/ your-project/docs/design/
cp -r design-intelligence-system/competitions/ your-project/

# Copy CLAUDE.md content into your project's CLAUDE.md
# (append or merge with existing)
```

### Option B: As a standalone project

```bash
git clone https://github.com/ruvnet/design-intelligence-system.git
cd design-intelligence-system
claude  # Start Claude Code in this directory
```

The system works as a standalone project -- run `/design-competition` and it creates everything in place.

## Quick Start

### Run a Design Competition

```
/design-competition "Build a project management dashboard for creative teams"
```

This triggers the full pipeline:
1. Research phase (domain analysis, competitor browsing, KB consultation)
2. Competition phase (5 agents compete with different archetypes, in parallel)
3. Evaluation phase (AI judge scores on 100-point rubric)
4. **Human review** (you open each board in your browser and pick a winner)
5. Memory update (your selection feeds back into the system)

### Run Standalone Research

```
/design-research "contemporary dashboard design patterns"
```

Produces a structured research brief without running a full competition.

### Post-Selection Refinement

After selecting a winning concept board, refine it with the 17 Impeccable commands:

```
/audit       # Comprehensive quality assessment
/critique    # UX effectiveness evaluation
/polish      # Final detail pass
/bolder      # Amplify visual impact
/quieter     # Tone down aggression
/animate     # Add purposeful motion
/colorize    # Strategic color enhancement
/delight     # Moments of joy and personality
/harden      # Error handling and resilience
/normalize   # Design system consistency
/simplify    # Strip to essence
/clarify     # UX copy improvement
/adapt       # Cross-device responsiveness
/optimize    # Performance optimization
/extract     # Component/token extraction
/onboard     # Onboarding flow design
/teach-impeccable  # Persistent design context
```

These commands come from the [Impeccable](https://github.com/pbakaus/impeccable) plugin by Paul Bakaus. For the full reference documentation (typography, color-and-contrast, spatial-design, motion-design, interaction-design, responsive-design, ux-writing), install the Impeccable plugin directly.

## The 8 Archetypes

Each competition assigns different archetypes to competing agents. Archetypes define the layout and interaction paradigm:

| Archetype | Characteristics |
|-----------|----------------|
| **editorial** | Magazine-like, strong typography hierarchy, asymmetric layouts, generous whitespace |
| **command-palette** | Keyboard-first, spotlight search as primary nav, minimal chrome, power-user oriented |
| **timeline** | Temporal organization, activity feeds, chronological navigation, event-driven UI |
| **bento** | Grid-based modular layout, mixed-size cards, dashboard-like information density |
| **split-inspector** | Master-detail pattern, list/detail split, contextual side panels |
| **data-console** | Dense information, tables, charts, filters, terminal-influenced, operator-focused |
| **map-first** | Spatial organization, geographic or conceptual maps as primary navigation |
| **conversational** | Chat-driven, natural language interaction, thread-based, message-centric |

## The Anti-AI-Slop Mandate

Every output is checked against these red flags:

- Pure black (#000) or pure white (#FFF) backgrounds
- Cyan-on-dark "tech" aesthetic
- Gradient text
- Identical card grids with rounded corners and drop shadows
- Inter/Poppins/Montserrat as the only font choices
- Generic hero sections with centered text and a CTA button
- Stock illustration style (Undraw, Humaaans)

If a design-literate human would immediately think "AI made this," it fails.

## Concept Board Spec

Every competition board is a self-contained HTML file with 7 required sections:

1. **Direction Statement** -- archetype, influences, target user
2. **Color System** -- OKLCH palettes with WCAG contrast ratios, dark mode
3. **Typography** -- font specimens, modular scale, fluid sizing with clamp()
4. **Component Specimens** -- buttons, inputs, selects, toggles, cards, tables, modals, toasts (all states)
5. **Layout Specimen** -- realistic page layout demonstrating the archetype
6. **Motion Spec** -- entrance, state transition, micro-interaction with reduced-motion alternatives
7. **Design Tokens (JSON)** -- machine-readable token export

See [docs/concept-board-spec.md](docs/concept-board-spec.md) for the full specification.

## Evaluation Rubric

The design judge scores each board on 100 points:

| Category | Weight | What's Evaluated |
|----------|--------|-----------------|
| Accessibility | 25 pts | WCAG contrast, focus states, touch targets, semantic HTML, reduced-motion |
| Visual Coherence | 20 pts | Palette unity, type scale consistency, spacing rhythm, dark mode quality |
| Novelty | 20 pts | Distance from AI defaults, uniqueness vs competitors, freshness vs past winners |
| Implementation Feasibility | 15 pts | Buildability with standard web tech, token completeness for handoff |
| Token Completeness | 10 pts | JSON validity, coverage, specificity |
| Motion & Interaction | 10 pts | Purposefulness, reduced-motion coverage, specification quality |

## Example Output

The `examples/2026-03-10-salonyol/` directory contains output from a real competition:

- **brief.md** -- Design brief for a luxury salon management platform
- **evaluation-report.md** -- AI judge evaluation of 5 competing concept boards
- **winner.md** -- Human-selected hybrid winner combining elements from all 5 boards

## Project Structure

```
design-intelligence-system/
├── README.md                    # This file
├── LICENSE                      # Apache 2.0
├── NOTICE.md                    # Attribution for Anthropic + Impeccable
├── CLAUDE.md                    # Operating philosophy (Claude Code reads this)
├── skill/
│   └── SKILL.md                 # Frontend design skill with Impeccable commands
├── agents/
│   ├── design-competitor.md     # Produces concept boards for assigned archetypes
│   ├── design-judge.md          # Scores boards on 100-point rubric
│   ├── design-researcher.md     # Deep domain research before competitions
│   └── design-scout.md          # Daily trend scouting
├── commands/
│   ├── design-competition.md    # Full competition pipeline orchestration
│   └── design-research.md       # Standalone research without competition
├── skills/
│   └── design-memory/
│       └── SKILL.md             # Persistent learning from competition results
├── docs/
│   ├── ADR-DESIGN-001-intelligence-system.md
│   └── concept-board-spec.md    # HTML concept board format specification
├── kb/                          # Knowledge Arsenal
│   ├── README.md
│   ├── foundations/             # Gestalt, hierarchy, cognitive load, accessibility
│   ├── systems/                 # Material 3, Apple HIG, Fluent 2, Carbon, Polaris, Radix
│   ├── techniques/              # OKLCH, fluid type, motion, dark mode, dashboards
│   ├── anti-patterns/           # AI slop, cargo cult, dark patterns
│   └── trends/                  # Daily scout digests (auto-populated)
├── memory/                      # Design Memory (persistent learning)
│   ├── preferences.json
│   ├── anti-patterns.json
│   ├── archetype-performance.json
│   └── winners/
├── competitions/                # Competition artifacts
└── examples/
    └── 2026-03-10-salonyol/     # Example competition output
```

## Attribution

This project combines and extends work from multiple sources:

- **Anthropic's frontend-design skill** -- Apache 2.0 -- the foundational design skill for Claude Code
- **[Impeccable](https://github.com/pbakaus/impeccable) by Paul Bakaus** -- Apache 2.0 -- 17 design commands for systematic interface improvement

See [NOTICE.md](NOTICE.md) for full attribution details.

## License

Apache 2.0. See [LICENSE](LICENSE).

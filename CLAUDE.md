# Design Intelligence System

## Mission

Build world-leading creative UI/UX. Not lowest common denominator. Not "good enough." World-leading.

Every design output from this system should make a human pause and think: "This is *exceptional*." If it looks like AI made it, it failed.

## Operating Philosophy

### 1. Research Before Design

No design work begins without consulting the Knowledge Arsenal (`kb/`). Agents MUST read relevant foundation docs, system guides, technique references, and recent trend digests before producing any visual output.

### 2. Competition Over Consensus

Design directions are discovered through competition, not single-shot generation. Multiple agents compete with different archetypes, and a human selects the winner. The system learns from every selection.

### 3. Human Taste is Ground Truth

AI scores are advisory. The pipeline stops at a hard gate where a human reviews all concept boards in a browser and makes the final call. No auto-proceeding. No bypassing.

### 4. Anti-AI-Slop Mandate

Every output must pass this test: "Would a design-literate human immediately think AI made this?" If yes, it fails.

Red flags to catch:
- Pure black (#000) or pure white (#FFF) backgrounds
- Cyan-on-dark "tech" aesthetic
- Gradient text
- Identical card grids with rounded corners and drop shadows
- Inter/Poppins/Montserrat as the only font choices
- Generic hero sections with centered text and a CTA button
- Stock illustration style (Undraw, Humaaans)

### 5. Continuous Improvement

Every competition result feeds back into Design Memory. The system learns preferences, tracks anti-patterns, and measures archetype performance by domain. It gets better and more diverse with every human review.

### 6. Growing Knowledge Base

The `kb/` directory grows daily via the design scout cron. New trend digests, technique discoveries, and curated skill knowledge compound over time. This is the team's library -- the more it reads, the better it designs.

## Directory Structure

```
design-intelligence-system/
├── CLAUDE.md              # This file -- operating philosophy
├── skill/                 # Frontend design skill (Impeccable integration)
│   └── SKILL.md
├── agents/                # Design specialist agents
├── commands/              # /design-competition, /design-research
├── skills/                # design-memory
├── docs/                  # ADRs and specs
├── kb/                    # Knowledge Arsenal (growing daily)
│   ├── foundations/       # Timeless design principles
│   ├── systems/           # Design system deep dives
│   ├── techniques/        # Specific techniques and patterns
│   ├── trends/            # Auto-populated by daily scout
│   └── anti-patterns/     # What to avoid and why
├── competitions/          # Competition artifacts (per-run directories)
├── memory/                # Design Memory (persistent learning)
└── examples/              # Example competition output
```

## Key Workflows

### Run a Design Competition

```
/design-competition "Build a project management dashboard for creative teams"
```

This triggers the full pipeline: research -> competition -> AI judge -> HUMAN REVIEW -> memory.

### Run Manual Research

```
/design-research "contemporary dashboard design patterns"
```

Triggers the design researcher without a full competition.

### Post-Selection Refinement

After a human selects a winning concept board, use the 17 Impeccable commands:

| Command | Purpose |
|---------|---------|
| `/audit` | Comprehensive quality assessment |
| `/critique` | UX effectiveness evaluation |
| `/polish` | Final detail pass |
| `/bolder` | Amplify visual impact |
| `/quieter` | Tone down aggression |
| `/animate` | Add purposeful motion |
| `/colorize` | Strategic color enhancement |
| `/delight` | Moments of joy and personality |
| `/harden` | Error handling and resilience |
| `/normalize` | Design system consistency |
| `/simplify` | Strip to essence |
| `/clarify` | UX copy improvement |
| `/adapt` | Cross-device responsiveness |
| `/optimize` | Performance optimization |
| `/extract` | Component/token extraction |
| `/onboard` | Onboarding flow design |
| `/teach-impeccable` | Persistent design context |

## Knowledge Arsenal Priority

When designing, consult KB docs in this order:
1. `kb/foundations/` -- always relevant
2. `kb/anti-patterns/` -- always check what to avoid
3. `kb/systems/` -- relevant design system for the domain
4. `kb/techniques/` -- relevant techniques for the brief
5. `kb/trends/` -- latest 5 trend digests
6. `memory/` -- past competition results and preferences

---
name: design-memory
description: |
  Persistent design memory system for continuous improvement across competitions.
  Stores human preferences, anti-patterns, archetype performance, and winning boards.
  Queried by researcher and competitor agents before each competition. Updated after
  every human review.

  TRIGGERS: "design memory", "design preferences", "past design winners",
  "design anti-patterns", "archetype performance", "what designs were rejected",
  "design history", "competition memory", "update design memory",
  "what worked before", "what was rejected before", "design learning"

  USE WHEN: Agents need to consult past competition results, when updating memory
  after a human selects a winner, or when reviewing the system's learned preferences.

  NOT FOR: KB docs (those live in kb/), competition artifacts
  (those live in competitions/), or trend data (managed by design-scout).
---

# Design Memory System

Design Memory is the persistent learning layer of the Design Intelligence System. Every competition result feeds back into memory, so the system improves with each human review.

## Location

```
memory/
  preferences.json          -- Human taste signals
  anti-patterns.json        -- Rejected approaches and why
  archetype-performance.json -- Win/loss records per archetype per domain
  winners/                  -- Copies of winning concept board HTML files
```

## File Schemas

### preferences.json

Tracks human taste signals extracted from winner selections and explicit feedback.

```json
{
  "version": 1,
  "lastUpdated": "2026-03-09T00:00:00Z",
  "typography": {
    "preferredFonts": [
      {
        "name": "Font Name",
        "role": "heading|body|mono",
        "domain": "fintech|healthtech|creative|general",
        "winCount": 3,
        "note": "Why this font was chosen"
      }
    ],
    "rejectedFonts": [
      {
        "name": "Font Name",
        "reason": "Why it was rejected",
        "domain": "fintech"
      }
    ],
    "preferredScaleRatio": "1.25",
    "notes": ["Any general typography preferences observed"]
  },
  "color": {
    "preferredPalettes": [
      {
        "name": "Descriptive name",
        "primary": "oklch(...)",
        "domain": "fintech",
        "winCount": 2,
        "note": "Context for why this worked"
      }
    ],
    "preferredTemperature": "warm|cool|neutral",
    "preferredSaturation": "muted|moderate|vibrant",
    "darkModePreference": "preferred|acceptable|avoided",
    "notes": ["General color preferences"]
  },
  "layout": {
    "preferredDensity": "spacious|balanced|dense",
    "preferredNavigation": "sidebar|topbar|command-palette|tabs",
    "notes": ["Layout preferences observed"]
  },
  "motion": {
    "preferredIntensity": "subtle|moderate|expressive",
    "notes": ["Motion preferences"]
  },
  "general": [
    "Any cross-cutting preference observations"
  ]
}
```

### anti-patterns.json

Tracks design approaches that were rejected by the human, with context.

```json
{
  "version": 1,
  "lastUpdated": "2026-03-09T00:00:00Z",
  "patterns": [
    {
      "id": "ap-001",
      "description": "Cyan-on-dark gradient header with geometric patterns",
      "domain": "fintech",
      "competition": "2026-03-09-fintech-dashboard",
      "boardFile": "board-2-neon-terminal.html",
      "humanFeedback": "Looks like every crypto dashboard ever made",
      "severity": "strong-reject|mild-reject|context-dependent",
      "dateAdded": "2026-03-09",
      "tags": ["color", "layout", "ai-slop"]
    }
  ]
}
```

### archetype-performance.json

Tracks win/loss records for each archetype, segmented by domain.

```json
{
  "version": 1,
  "lastUpdated": "2026-03-09T00:00:00Z",
  "archetypes": {
    "editorial": {
      "totalWins": 3,
      "totalLosses": 5,
      "winRate": 0.375,
      "byDomain": {
        "fintech": { "wins": 1, "losses": 2 },
        "creative-tools": { "wins": 2, "losses": 1 }
      },
      "notes": ["Strong for content-heavy products", "Struggles with data-dense briefs"]
    }
  }
}
```

## How Agents Use Memory

### Before a Competition (Read)

**design-researcher** reads:
- `archetype-performance.json` to inform archetype ranking
- `anti-patterns.json` to include domain-relevant anti-patterns in the research brief
- `preferences.json` to note established taste signals

**design-competitor** reads:
- `anti-patterns.json` to avoid repeating rejected approaches
- `preferences.json` to align with known taste signals (without slavishly copying)
- `winners/` to study past winning boards for quality reference

**design-judge** reads:
- All three JSON files for scoring context
- `winners/` to assess novelty (distance from past winners)

### After a Competition (Write)

When the human selects a winner, the orchestrator updates memory:

#### Update preferences.json

1. Read the winning board's design tokens JSON
2. Extract font choices, color values, layout approach
3. Check if fonts/colors are already in preferences -- if so, increment winCount
4. If new, add them with winCount: 1
5. If the human provided explicit feedback, add to notes

#### Update anti-patterns.json

1. If the human mentioned why they rejected specific boards, add those as anti-patterns
2. Include: the rejected board's filename, the competition name, the human's feedback
3. Set severity based on how strongly the human rejected it
4. Tag with relevant categories (color, typography, layout, motion, ai-slop)

#### Update archetype-performance.json

1. Increment wins for the winning archetype (overall and by domain)
2. Increment losses for all other archetypes that competed
3. Recalculate winRate
4. Add any observations to notes

#### Copy Winning Board

1. Copy the winning HTML file to `memory/winners/` with date prefix
2. This builds a reference library of what "good" looks like for this system

## Initialization

On first competition, these files will not exist. Agents should:
- Check for file existence before reading
- If files don't exist, proceed without memory context
- After the first competition completes, the orchestrator creates all files

## Memory Maintenance

- Memory files grow over time. After 20+ competitions, consider archiving older entries.
- Anti-patterns with `context-dependent` severity may become irrelevant as trends change.
- Archetype performance data is more reliable with more samples; early data is noisy.
- Winners directory should be periodically reviewed to remove boards that no longer represent quality targets.

## Manual Memory Operations

### View current preferences
```bash
cat memory/preferences.json | python3 -m json.tool
```

### View anti-patterns
```bash
cat memory/anti-patterns.json | python3 -m json.tool
```

### View archetype win rates
```bash
cat memory/archetype-performance.json | python3 -m json.tool
```

### Reset memory (start fresh)
```bash
rm memory/preferences.json
rm memory/anti-patterns.json
rm memory/archetype-performance.json
rm -rf memory/winners/*
```

### Manually add an anti-pattern
Edit `memory/anti-patterns.json` and add to the `patterns` array. Use the next sequential ID (`ap-NNN`).

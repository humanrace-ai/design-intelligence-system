# ADR-DESIGN-001: Design Intelligence System

**Status**: Accepted
**Date**: 2026-03-09
**Deciders**: Human creative director + Claude Code architect

---

## Context and Problem Statement

Frontend design output from AI agents converges on identical patterns: cards-in-grids, dark-mode-with-neon, Inter font, identical spacing, rounded corners with drop shadows. This happens because LLM priors + standard tooling collapse into the same defaults without explicit novelty constraints.

The existing `frontend-design` skill (214 lines) has good guidelines but operates single-shot: one prompt, one output. No research phase, no competing concepts, no scoring, no memory of what worked.

The broader problem: design quality is not a single-shot problem. It's a search problem requiring exploration, competition, and human judgment.

## Decision Drivers

- Design output must be world-class, not lowest common denominator
- AI cannot judge AI output alone — human taste must be the ground truth
- Design knowledge is not static — it must grow daily from the world's best sources
- Competition produces better results than consensus
- Institutional memory prevents repeating mistakes

## Considered Options

### Option 1: Upgrade the frontend-design skill prompt (Rejected)

- Pros: Simple, one file change
- Cons: Still single-shot, no competition, no learning, no research, no human gate

### Option 2: Add a competition pipeline to existing skill (Rejected)

- Pros: Less code, leverages existing infrastructure
- Cons: Not enough scope for growing KB, daily research, institutional memory. Shoehorns a system into a skill.

### Option 3: Dedicated project-design/ sub-project (Chosen)

- Pros: Full scope for KB, agents, competitions, memory, daily research, ADRs
- Cons: More files to create initially
- Rationale: This is not a feature — it's an organizational capability. It deserves its own project.

---

## Decision Outcome

**Chosen option**: Dedicated `project-design/` sub-project with five layers:

1. **Knowledge Arsenal** (`kb/`) — growing library of curated design guides
2. **Continuous Research** — daily cron scout that browses trends + Skill.sh
3. **Competition Pipeline** — multi-agent concept board competition with archetype rotation
4. **Human Review Gate** — hard gate where pipeline stops for human scoring
5. **Design Memory** — preferences, anti-patterns, archetype performance tracking

## Consequences

### Positive

- Design quality improves with every competition (memory feedback loop)
- Knowledge base compounds daily (scout + Skillsmith)
- Human taste drives the system (not AI self-evaluation)
- Archetype rotation prevents convergence
- Reuses existing infrastructure (Forge Ring, research agents, worker system, HRBrowse, Impeccable commands)

### Negative

- ~40 files to create initially (agents, KB docs, specs, commands)
- Daily cron uses Skill.sh API quota (mitigated by WASM offline mode)
- KB requires curation to prevent noise accumulation

### Mitigation

- Seed KB with 15+ hand-curated foundation docs at launch
- MVE triage on scout findings (quality threshold before adding to KB)
- Progressive disclosure prevents KB from overloading agent context

---
description: "Run a design competition. Researches the domain, spawns competing design agents with different archetypes, evaluates results, and gates on human review. Usage: /design-competition <brief description>"
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, Agent, Task, WebSearch, WebFetch
---

# Design Competition Pipeline

Run a full design competition from brief to human review.

## Step 1: Parse the Brief

Extract the design brief from $ARGUMENTS. If the brief is too terse (fewer than 10 words), ask the user to elaborate on:
- What is being designed? (dashboard, landing page, app, tool)
- Who is the target user?
- Any constraints? (mobile-first, dark mode required, accessibility-critical, etc.)

## Step 2: Create Competition Directory

```bash
SLUG=$(echo "$ARGUMENTS" | tr '[:upper:]' '[:lower:]' | sed 's/[^a-z0-9]/-/g' | sed 's/--*/-/g' | head -c 50)
DATE=$(date +%Y-%m-%d)
COMP_DIR="competitions/${DATE}-${SLUG}"
mkdir -p "$COMP_DIR"
```

## Step 3: Save the Brief

Write `brief.md` to the competition directory with:
- The original brief text
- Any clarified requirements
- Date and time of competition start

## Step 4: Run Research Phase

Spawn the `design-researcher` agent with the brief text. Wait for it to produce `research-brief.md` in the competition directory.

```
Agent(subagent_type: "design-researcher")
```

Pass the agent:
- The brief text
- The competition directory path
- Instruction to write research-brief.md to that directory

**Wait for the research brief before proceeding.** The competitors need it.

## Step 5: Select Archetypes

Choose N archetypes (default 5) from the pool based on the research brief's archetype ranking. If the research brief ranked archetypes, use the top N. Otherwise, select a diverse set.

Available archetypes:
1. editorial
2. command-palette
3. timeline
4. bento
5. split-inspector
6. data-console
7. map-first
8. conversational

**Diversity rule**: Never assign the same archetype twice in one competition.

## Step 6: Spawn Competitors IN PARALLEL

Spawn N `design-competitor` agents, one per archetype, ALL in parallel using `run_in_background: true`.

Each competitor receives:
- The brief (from brief.md)
- The research brief (from research-brief.md)
- Their assigned archetype (different for each!)
- The path to `docs/concept-board-spec.md`
- List of relevant KB docs from `kb/` to read
- The competition directory path to write their board to
- Their board number (1 through N) for the filename

```
For each archetype:
  Agent(subagent_type: "design-competitor", run_in_background: true)
```

**All competitors run simultaneously.** Do not wait for one before spawning the next.

## Step 7: Wait for All Boards

After spawning all competitors, STOP and wait. Do not poll. The system will notify when each agent completes.

Once all boards are written, verify they exist:
```bash
ls ${COMP_DIR}/board-*.html
```

If any boards are missing, note which and proceed with what exists.

## Step 8: Run Evaluation

Spawn the `design-judge` agent to evaluate all boards.

```
Agent(subagent_type: "design-judge")
```

Pass it:
- The competition directory path
- Instruction to read all board-*.html files and write evaluation-report.md

Wait for `evaluation-report.md` to be written.

## Step 9: HARD GATE -- Human Review

**THIS IS A MANDATORY STOP POINT. DO NOT PROCEED WITHOUT HUMAN INPUT.**

Present the results to the user:

1. Display the scores summary table from evaluation-report.md
2. List ALL board file paths (absolute paths) so the user can open them in a browser
3. State clearly: "AI scores are advisory only. Open each board in your browser and tell me which one you prefer."
4. If using a local dev server, offer to serve the files:
   ```bash
   cd ${COMP_DIR} && python3 -m http.server 8888
   ```

**Do NOT auto-select. Do NOT suggest "the winner is..." Do NOT proceed without the human naming a board.**

## Step 10: Record the Winner

After the human selects a board:

1. Write `winner.md` to the competition directory:
   ```markdown
   # Winner: [board filename]

   **Selected by**: Human review
   **Date**: [YYYY-MM-DD]
   **Archetype**: [winning archetype]
   **AI rank**: [where the judge ranked it]
   **Human reasoning**: [if the human provided reasoning, capture it]
   ```

2. Update Design Memory files:

   **preferences.json** -- Add/update preference signals:
   ```bash
   # Read existing, merge, write back
   ```

   **archetype-performance.json** -- Update win/loss record:
   ```bash
   # Increment win count for winning archetype in this domain
   # Increment loss count for losing archetypes
   ```

   **anti-patterns.json** -- If the human mentioned why they rejected boards, add those patterns:
   ```bash
   # Add rejection reasons as anti-patterns
   ```

3. Copy the winning board to memory:
   ```bash
   mkdir -p memory/winners/
   cp "${COMP_DIR}/[winning-board].html" "memory/winners/${DATE}-[direction-name].html"
   ```

## Competition Parameters

| Parameter | Default | Override |
|-----------|---------|---------|
| Number of competitors | 5 | User can specify: "/design-competition 3 agents: [brief]" |
| Archetypes | Top N from research | User can specify: "/design-competition archetypes editorial,bento: [brief]" |

## Error Handling

- If the research agent fails, ask the user whether to proceed without research or retry
- If a competitor agent fails, proceed with remaining boards (minimum 2 needed)
- If fewer than 2 boards are produced, the competition is invalid -- report and stop
- If the judge agent fails, present the boards without scores and ask for human review anyway

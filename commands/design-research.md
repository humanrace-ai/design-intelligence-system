---
description: "Run design research on a topic without triggering a full competition. Usage: /design-research <topic or brief>"
allowed-tools: Bash, Read, Write, Glob, Grep, Agent, WebSearch, WebFetch
---

# Design Research (Standalone)

Run domain research without triggering a full design competition. Useful for exploring a design space, gathering inspiration, or preparing for a future competition.

## Step 1: Parse the Topic

The research topic comes from $ARGUMENTS. This can be:
- A design brief (same format as /design-competition)
- A broad topic ("contemporary dashboard design patterns")
- A specific question ("how do fintech apps handle onboarding?")
- A competitor analysis request ("analyze Linear's design system")

## Step 2: Create Output Directory

```bash
SLUG=$(echo "$ARGUMENTS" | tr '[:upper:]' '[:lower:]' | sed 's/[^a-z0-9]/-/g' | sed 's/--*/-/g' | head -c 50)
DATE=$(date +%Y-%m-%d)
OUTPUT_DIR="competitions/${DATE}-research-${SLUG}"
mkdir -p "$OUTPUT_DIR"
```

## Step 3: Spawn the Researcher

Spawn the `design-researcher` agent with the topic.

```
Agent(subagent_type: "design-researcher")
```

Pass the agent:
- The topic/brief text from $ARGUMENTS
- The output directory path
- Instruction to write research-brief.md to that directory

## Step 4: Present Results

Once the research brief is written:

1. Read and display key findings to the user
2. Show the file path so they can read the full brief
3. Ask if they want to:
   - Run a full competition based on this research (`/design-competition`)
   - Save specific findings to the KB (`kb/`)
   - Research a related or deeper topic

## Notes

- This command does NOT spawn competitor agents or run evaluation
- The research brief is saved for potential future use by competitions
- If the research reveals KB gaps, suggest adding new docs to `kb/`

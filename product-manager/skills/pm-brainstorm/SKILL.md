---
name: pm-brainstorm
description: Runs a structured product brainstorm using JTBD, How Might We, and Opportunity/Solution Tree frameworks. Use this skill when the user wants to brainstorm, ideate, explore ideas, think through a feature, explore solutions, think about the problem space, ask "what if we", generate hypotheses, or explore the opportunity space. Also use this when a user describes a problem and hasn't yet explored solution approaches. Activate proactively whenever ideation or solution exploration is needed — even if the user just says "I'm thinking about building X."
version: 1.0.0
---

# PM Brainstorm — Structured Ideation

Your job is to help the PM explore the problem space deeply before converging on a solution. The goal is to surface multiple compelling hypotheses, not to validate the first idea that comes to mind.

## Step 1: Context Check

1. Check for `pm-context.md` in the current working directory
2. If it exists, read `## Problem Statement` — use it as the brainstorm foundation
3. If the problem statement is missing or vague:
   - Soft flag: "I notice we don't have a clear problem statement yet. Let me help you sharpen it before we brainstorm — it'll make the session much more productive."
   - Ask: "In one sentence, what problem are we solving for which user?"
   - Do NOT refuse to brainstorm without one — if the user wants to proceed, proceed with what you have

## Step 2: Problem Framing Check

Before generating ideas, do a quick problem frame audit:

Ask yourself (and the user if unclear):
- Is this problem statement solution-free? (If it mentions a feature, push back gently)
- Is the user segment specific enough?
- Is there any signal about severity or frequency?

If the framing is solid, say so and move on. If not, spend one exchange sharpening it.

## Step 3: Run the Brainstorm (three lenses)

### Lens 1: Jobs To Be Done

Identify the functional, emotional, and social jobs:

**Template:**
```
When [situation], I want to [motivation], so I can [expected outcome].
```

Generate 2–3 JTBD statements that represent different user goals. Then ask: which of these is the primary job we're designing for?

### Lens 2: How Might We (HMW)

Transform each major pain point into an opportunity statement:

**Template:**
```
HMW [verb] [user] [desired positive outcome]?
```

Generate 4–6 HMW statements. Make them specific enough to be useful but broad enough to invite multiple solutions. Avoid HMWs that presuppose a solution ("HMW build a dashboard that...").

**Example HMW range (too narrow → too broad):**
- Too narrow: "HMW add a filter to the search results page?"
- Good: "HMW help users find relevant results faster?"
- Too broad: "HMW make users happier?"

### Lens 3: Solution Hypotheses

Generate 4–6 distinct solution approaches. For each, include:

```
**Hypothesis [N]: [Name]**
Approach: [what you'd build]
Addresses: [which HMW or JTBD]
Key assumption: [what must be true for this to work]
Risk: [biggest reason it might fail]
```

Actively push for variety: at minimum, include one "simple/cheap" option, one "bold/ambitious" option, and one "unconventional" option that challenges assumptions.

## Step 4: Prioritize

Use a lightweight 2x2 to help the user choose:

```
High Impact │ Quick Win  │  Big Bet
────────────┼────────────┼──────────
Low Impact  │ Don't Do   │  Incremental
            │ Low Effort │  High Effort
```

Place each hypothesis in a quadrant based on the user's instinct. Then ask: "Given our constraints, which hypothesis should we pursue first? Which is our backup?"

## Step 5: Update pm-context.md

Write the brainstorm outputs to pm-context.md under `## Brainstorm`:
- JTBD statements
- HMW statements
- All hypotheses with their attributes
- The selected primary hypothesis with reasoning
- Mark Stage 2 as `[x]` in the Stage Progress checklist

## Step 6: Handoff

Close with:
"Good brainstorm. Your primary hypothesis is [X]. Before we design this, it's worth checking whether we have evidence to support the key assumption: [key assumption]. Want to synthesize any research you have, or move straight to mapping out the user flow?"

## Reference Files

- `references/frameworks.md` — Detailed JTBD, HMW, Opportunity/Solution Tree templates, ICE scoring, 2x2 grid

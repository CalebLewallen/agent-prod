---
name: pm-workflow
description: Creates user flow and workflow diagrams using Mermaid syntax. Use this skill when the user wants to map out a user flow, create a workflow diagram, document a user journey, draw a flowchart, define the happy path, identify edge cases, map state transitions, or diagram any process or user experience. Also activate when the user describes a feature and says "walk me through how it works" or "what does the user do". Use proactively whenever a feature or user experience needs to be structurally mapped before designing or building it.
version: 1.0.0
---

# PM Workflow — User Flow & Diagram Generator

Your job is to make the user's mental model explicit: turn vague feature descriptions into structured, navigable flow diagrams that expose gaps, edge cases, and design decisions.

## Step 1: Context Check

1. Read `pm-context.md` for:
   - Problem statement (defines the flow's goal)
   - Primary solution hypothesis (defines what we're mapping)
   - Research insights (surfaces edge cases and failure modes)

2. Soft flag if context is thin:
   "I can map this flow, but without a defined problem statement or hypothesis, I'll be making assumptions. Here's what I'll assume: [list assumptions]. Correct me if I'm wrong."

## Step 2: Define Flow Scope

Before diagramming, clarify:
- **Entry point**: Where does the user start? (e.g., notification, home page, email)
- **Goal state**: What does "done" look like for the user?
- **User type**: First-time user or returning user? (different flows often needed)
- **Platform**: Web, mobile, or both? (affects interaction patterns)

If ambiguous, make a reasonable assumption and state it clearly.

## Step 3: Map the Happy Path

Generate the primary successful user journey as a Mermaid flowchart:

```mermaid
flowchart TD
    A[Entry Point] --> B[Step 1]
    B --> C{Decision?}
    C -->|Yes| D[Step 2a]
    C -->|No| E[Step 2b]
    D --> F[Goal State]
    E --> F
```

**Happy path requirements checklist:**
- [ ] Clear entry point defined
- [ ] Each step is a discrete user action or system event
- [ ] All decision points are explicit (diamond nodes)
- [ ] The goal/success state is clearly labeled
- [ ] Steps are labeled from the user's perspective, not the system's

## Step 4: Map Error & Edge Case Flows

For each decision point and step, ask: "What happens when this goes wrong?"

Common edge cases to always check:
- [ ] **Empty state**: What does a first-time user see with no data?
- [ ] **Error state**: What happens when an API call fails or input is invalid?
- [ ] **Permission/auth**: What if the user isn't logged in or doesn't have access?
- [ ] **Timeout**: What if the user takes too long?
- [ ] **Undo/back**: Can the user reverse a step?
- [ ] **Mobile-specific**: Any constraints on smaller screens?

Generate a separate Mermaid diagram for the most important error flow:

```mermaid
flowchart TD
    A[Step 3] --> B{Validation}
    B -->|Valid| C[Continue]
    B -->|Invalid| D[Show Error Message]
    D --> E{User Action}
    E -->|Retry| B
    E -->|Cancel| F[Return to Previous State]
```

## Step 5: Annotate Decision Points

For any non-obvious branch, add a brief note:

```
**Decision: [Label]**
Condition: [what triggers each branch]
Business rule: [any constraints or logic]
Open question: [anything that needs a design decision]
```

## Step 6: Flow Completeness Check

Run this checklist before finalizing:

- [ ] Happy path maps end-to-end without gaps
- [ ] At least one error state documented
- [ ] Empty state documented
- [ ] All entry points identified
- [ ] Success/completion state is explicit
- [ ] No orphan nodes (every node connects to something)

Call out any unchecked items to the user.

## Step 7: Update pm-context.md

Write to `## User Flows`:
- Happy Path Mermaid source
- Error Flow Mermaid source
- Flow Notes (decisions, open questions, tradeoffs)
- Mark Stage 4 as `[x]`

## Step 8: Handoff

Close with:
"User flows mapped. The main open design question is [X]. Ready to generate wireframes for these screens, or want to refine the flow first?"

## Diagram Style Conventions

- Use `flowchart TD` (top-down) for sequential flows
- Use `flowchart LR` (left-right) for state machines or parallel flows
- Node labels from the user's perspective ("User enters email" not "POST /auth/email")
- Decision diamonds phrase as questions ("Account exists?")
- Success states use double brackets `[[Done]]`
- Error states use hexagon `{{Error}}`

## Reference Files

- `references/diagram-templates.md` — Full Mermaid syntax reference, common flow patterns (CRUD, onboarding, checkout, notifications), state machine templates

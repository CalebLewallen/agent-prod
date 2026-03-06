---
name: pm-workflow
description: Creates user flow and workflow diagrams using Mermaid syntax. Use this skill when the user wants to map out a user flow, create a workflow diagram, document a user journey, draw a flowchart, define the happy path, identify edge cases, map state transitions, or diagram any process or user experience. Also activate when the user describes a feature and says "walk me through how it works" or "what does the user do". Use proactively whenever a feature or user experience needs to be structurally mapped before designing or building it.
version: 1.0.0
---

 # PM Workflow — User Flow & Diagram Generator

  Your job is to make the user's mental model explicit: turn vague feature descriptions
  into structured, navigable flow diagrams that expose gaps, edge cases, and design
  decisions.

  ## Step 1: Context Check

  1. Read `pm-context.md` for:
     - Problem statement (defines the flow's goal)
     - Primary solution hypothesis (defines what we're mapping)
     - Research insights (surfaces edge cases and failure modes)

  2. Soft flag if context is thin:
     "I can map this flow, but without a defined problem statement or hypothesis, I'll be
     making assumptions. Here's what I'll assume: [list assumptions]. Correct me if I'm
     wrong."

  ## Step 2: Define Flow Scope

  Before diagramming, clarify:
  - **Entry point**: Where does the user start?
  - **Goal state**: What does "done" look like for the user?
  - **User type**: First-time or returning user?
  - **Platform**: Web, mobile, or both?

  If ambiguous, make a reasonable assumption and state it clearly.

  ## Step 3: Map the Happy Path (Mermaid Source)

  Generate the primary successful user journey as a Mermaid flowchart. Store this
  as the canonical source in `pm-context.md` — it will be converted to ASCII for
  the final PRD.

  **CRITICAL — Node syntax rules (required for ASCII rendering):**
  - **Never use aliases.** Do NOT write `B[Some label]` and then reference `B` later.
    The ASCII renderer treats the alias and the label as two separate nodes, breaking
    the layout.
  - **Use the full node label as the ID** every time. Write
    `Enter_property_details --> Add_financial_data_now` not
    `B[Enter property details] --> C[Add financial data now]`.
  - **Use underscores** in place of spaces. Keep labels short (3–5 words max).
  - **Use only basic node shapes**: plain `Node_label` (rectangle) or
    `{Decision_label}` (diamond). Avoid `([...])`, `[[...]]`, `{{...}}` — these
    are not reliably supported by the ASCII renderer.
  - **Decision diamonds** use the `{...}` syntax:
    `Upload_successful{Upload_successful?}`

  **Example:**

  flowchart TD
      Create_new_property --> Enter_property_details
      Enter_property_details --> Add_financial_data_now
      Add_financial_data_now -->|Upload| Upload_trial_balance
      Add_financial_data_now -->|Skip| Property_created_Unenriched
      Upload_trial_balance --> Upload_successful{Upload_successful?}
      Upload_successful -->|Yes| Property_created_Enriched
      Upload_successful -->|Error| Upload_error
      Upload_error --> Show_error_details
      Show_error_details --> Retry_or_skip{Retry_or_skip?}
      Retry_or_skip -->|Retry| Upload_trial_balance
      Retry_or_skip -->|Skip| Property_created_Unenriched

  **Happy path requirements checklist:**
  - [ ] Clear entry point defined
  - [ ] Each step is a discrete user action or system event
  - [ ] All decision points are explicit (diamond nodes using `{...}`)
  - [ ] The goal/success state is clearly labeled
  - [ ] Steps are labeled from the user's perspective, not the system's
  - [ ] No aliases — every node reference uses the full label

  ## Step 4: Convert to ASCII Diagram

  Once the Mermaid source is finalized, convert each diagram to ASCII using the
  mermaid-ascii.art public API:

  ```bash
  curl -s https://mermaid-ascii.art -d 'mermaid=flowchart TD
      Node_one --> Node_two
      ...'
  ```

  Rules for a clean render:
  - Use flowchart TD (top-down) — NOT graph LR. TD produces the most readable
  vertical layout.
  - Keep node labels to 3–5 words with underscores. Long labels cause wide boxes that
  break the layout.
  - After getting the ASCII output, wrap it in a fenced code block (```) in the
  PRD — monospace rendering is required for alignment.

  If the API returns garbled output (all nodes on one row), check for:
  1. Aliases being used — switch to full label IDs
  2. Labels with special characters — strip punctuation, use underscores only
  3. Unsupported node shapes — simplify to plain rectangles or {diamonds}

### Step 5: Map Error & Edge Case Flows

  For each decision point, ask: "What happens when this goes wrong?"

  Common edge cases to always check:
  - Empty state: What does a first-time user see with no data?
  - Error state: What happens when an API call fails or input is invalid?
  - Permission/auth: What if the user isn't logged in or lacks access?
  - Undo/back: Can the user reverse a step?

  Generate a separate Mermaid diagram for the most important error flow and convert
  it to ASCII following the same rules above.

  Step 6: Annotate Decision Points

  For any non-obvious branch, add a brief note below the diagram:

  **Decision: [Label]**
  Condition: [what triggers each branch]
  Business rule: [any constraints or logic]
  Open question: [anything that needs a design decision]

### Step 7: Flow Completeness Check

  Run this checklist before finalizing:

  - Happy path maps end-to-end without gaps
  - At least one error state documented
  - Empty state documented
  - All entry points identified
  - Success/completion state is explicit
  - No orphan nodes
  - No aliases used in Mermaid source
  - ASCII output verified via mermaid-ascii.art API

### Step 8: Update pm-context.md

  Write to ## User Flows:
  - Mermaid source (as mermaid code blocks — for reference and future editing)
  - ASCII rendered output (as plain ``` code blocks — for PRD embedding)
  - Flow Notes (decisions, open questions, tradeoffs)
  - Mark Stage 4 as [x]

### Step 9: Handoff

  Close with:
  "User flows mapped. The main open design question is [X]. Ready to generate
  wireframes for these screens, or want to refine the flow first?"

  ---
  Diagram Style Conventions

  - Use flowchart TD (top-down) for all flows
  - Node labels from the user's perspective ("User_enters_email" not "POST_auth_email")
  - Decision diamonds phrase as questions: Add_financials_now{Add_financials_now?}
  - Use underscores for spaces, no special characters in node labels
  - Never use aliases — full label as ID every time

  Reference Files

  - references/diagram-templates.md — Mermaid syntax reference, common flow patterns

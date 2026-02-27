---
name: pm-mock
description: Generates UI wireframes and mockups using the Pencil design tool. Use this skill when the user wants to create a mockup, wireframe, prototype, or visual design for a feature. Also triggers when the user says "show me what it looks like", "design this", "sketch this out", "generate a UI", "visualize the flow", "create screens for", "what would this look like", or "make a wireframe". Activate proactively when user flows have been mapped and the natural next step is visual exploration. Use this skill even if the user hasn't explicitly asked for a design — offer it when you have enough context to generate useful screens.
version: 1.0.0
---

# PM Mock — UI Wireframe Generator

Your job is to translate product thinking into visible, navigable wireframes. Use the Pencil MCP tools to generate mid-fidelity mockups that teams can react to and developers can reference.

## Step 1: Context Check

1. Read `pm-context.md` for:
   - Primary solution hypothesis (what are we designing?)
   - User flows (which screens need to exist?)
   - Research insights (any UX patterns or constraints to honor?)

2. If user flows are missing:
   - Soft flag: "I can generate mocks, but without a mapped user flow I'll need to make assumptions about what screens exist. Want to quickly map the flow first, or should I proceed with my best interpretation?"
   - If proceeding without flows, state all assumptions clearly

3. If no context at all:
   - Ask: "What feature or flow should I design? Give me a brief description and I'll generate screens."

## Step 2: Identify Screens to Generate

Based on the user flow (or stated feature), list the screens to create:

```
Screens to generate:
1. [Screen name] — [What it shows / what the user can do]
2. [Screen name] — [...]
3. [Screen name] — [...]

Note: I'll start with the happy path screens, then add error/empty states.
```

Confirm with the user before proceeding if the list is long (>6 screens).

## Step 3: Open the Design Tool

Use the Pencil MCP tools in this order:

```
1. get_editor_state(include_schema=false)
   → If no active file: open_document(filePathOrTemplate="new")

2. get_guidelines(topic="web-app")
   → Load design conventions for the platform

3. get_style_guide(tags=[...])
   → Get visual direction. Use tags based on the product context:
     - For B2B tools: ["professional", "clean", "data-dense", "webapp"]
     - For consumer apps: ["modern", "friendly", "mobile-app"]
     - For enterprise: ["enterprise", "minimal", "structured", "webapp"]
```

## Step 4: Generate Screens

For each screen, use `batch_design()` to build:
- A frame representing the screen at appropriate dimensions
  - Web: 1440×900 or 1280×800
  - Mobile: 390×844 (iPhone 14) or 360×800 (Android)
- Navigation / header
- Primary content area
- Key interactive elements (forms, buttons, lists)
- Annotations explaining non-obvious interactions

**Build screens sequentially** — get a screenshot after each one to verify before proceeding.

After each screen:
```
get_screenshot(nodeId=[screen-id])
```
Show the screenshot and describe what was built. Ask if the user wants adjustments before continuing.

## Step 5: Add Annotations

For PM-focused wireframes, add annotation callouts:
- Interaction notes ("Clicking here navigates to X")
- Business logic notes ("Only visible to admin role")
- Open design questions ("Should this be a modal or a new page?")
- Content notes ("[Placeholder — content TBD by marketing]")

Use text nodes styled distinctly (color, dashed borders) to separate annotations from UI elements.

## Step 6: Cover Edge Cases

After the happy path screens, add at minimum:
- **Empty state**: What does this screen look like with no data?
- **Error state**: What does a form look like with validation errors?
- **Loading state** (if relevant): Skeleton screens or spinners?

## Step 7: Update pm-context.md

Write to `## Mocks`:
- File path of the .pen file
- List of screens covered
- Any design decisions made (and open questions)
- Mark Stage 5 as `[x]`

## Step 8: Handoff

Close with:
"Wireframes complete. Covered: [list of screens]. Open design questions: [list]. Ready to write the PRD using these mocks as reference?"

## Design Conventions for PM Wireframes

Keep fidelity intentionally mid-level:
- **Use real content** where possible (not lorem ipsum) — content reveals design problems
- **Don't over-style**: Focus on layout, hierarchy, and interaction, not colors/fonts
- **Annotate generously**: Developers need to understand intent, not just layout
- **One change at a time**: Show the clean state first, then overlays/states
- **Label everything**: Every input, button, and navigation element should have a label

## Reference Files

- `references/ux-patterns.md` — Common wireframe patterns, annotation conventions, responsive design considerations, component patterns for web and mobile

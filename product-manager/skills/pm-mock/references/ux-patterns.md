# UX Patterns Reference for PM Wireframes

## Wireframe Fidelity Guide

### Lo-Fi (concept sketching)
- Box placeholders for images
- Placeholder text ("Label", "Title", "Body text")
- No color — grayscale only
- Use when: exploring layout options, early ideation

### Mid-Fi (PM wireframes — default)
- Real content labels (actual button text, field labels)
- Realistic component shapes (inputs, cards, tables)
- Minimal color — only to indicate state (primary CTA, error, success)
- Use when: communicating to engineers, stakeholder review

### Hi-Fi (design handoff)
- Full visual design, brand colors, fonts
- Pixel-accurate spacing
- Use when: final design review, developer handoff

**Default for pm-mock: mid-fi** — enough detail to be understood, not so polished it can't be questioned.

---

## Common Component Patterns

### Navigation

**Top Navigation Bar (web)**
```
┌─────────────────────────────────────────────────┐
│ [Logo]   Home   Features   Pricing   [CTA Btn]  │
└─────────────────────────────────────────────────┘
```

**Left Sidebar Navigation (web app)**
```
┌──────┬──────────────────────────────────────────┐
│ Logo │                                          │
│──────│            Content Area                  │
│ Nav  │                                          │
│ Item │                                          │
│ Nav  │                                          │
│ Item │                                          │
└──────┴──────────────────────────────────────────┘
```

**Bottom Tab Bar (mobile)**
```
┌────────────────────────────────┐
│                                │
│         Screen Content         │
│                                │
├────────┬────────┬────────┬─────┤
│  Home  │  Feed  │  Add   │ Me  │
└────────┴────────┴────────┴─────┘
```

---

### Form Patterns

**Standard Input Field**
```
Label *
┌─────────────────────────────────┐
│ Placeholder text                │
└─────────────────────────────────┘
Helper text or character count
```

**Inline Validation Error**
```
Email *
┌─────────────────────────────────┐
│ not-an-email                    │ ← red border
└─────────────────────────────────┘
⚠ Please enter a valid email address  ← red text
```

**Multi-step Form**
```
Step 1 of 3: Account Details
[●────────○────────○]

[Form fields]

            [Back]  [Continue →]
```

---

### Data Display Patterns

**Card Grid**
```
┌───────────┐  ┌───────────┐  ┌───────────┐
│  [Image]  │  │  [Image]  │  │  [Image]  │
│  Title    │  │  Title    │  │  Title    │
│  Subtitle │  │  Subtitle │  │  Subtitle │
│  [Action] │  │  [Action] │  │  [Action] │
└───────────┘  └───────────┘  └───────────┘
```

**Data Table**
```
┌──────────┬──────────┬──────────┬──────────┐
│ Column 1 │ Column 2 │ Column 3 │ Actions  │
├──────────┼──────────┼──────────┼──────────┤
│ Row 1    │ Value    │ Value    │ [Edit]   │
│ Row 2    │ Value    │ Value    │ [Edit]   │
│ Row 3    │ Value    │ Value    │ [Edit]   │
└──────────┴──────────┴──────────┴──────────┘
                              Showing 1-3 of 47
```

**Stat Cards (dashboard)**
```
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│  Active Users │  │   Revenue     │  │   Conversion  │
│   1,247       │  │   $48,200     │  │    3.4%       │
│   ↑ 12% WoW  │  │   ↑ 8% MoM   │  │   ↓ 0.2%     │
└───────────────┘  └───────────────┘  └───────────────┘
```

---

### Empty States

**First-time empty state**
```
┌──────────────────────────────────────┐
│                                      │
│            [Illustration]            │
│                                      │
│        No projects yet               │
│   Create your first project to get   │
│   started with team collaboration.   │
│                                      │
│          [+ Create Project]          │
│                                      │
└──────────────────────────────────────┘
```

**Zero search results**
```
┌──────────────────────────────────────┐
│  Search: "quarterly revenue report"  │
│                                      │
│         No results found             │
│  Try different keywords or           │
│  browse by category                  │
│                                      │
│  [Clear search]  [Browse all]        │
└──────────────────────────────────────┘
```

---

### Modal / Dialog Patterns

**Confirmation Dialog**
```
┌──────────────────────────────────────┐
│  Delete this project?                │
│                                      │
│  This will permanently delete        │
│  "Q4 Planning" and all its files.   │
│  This cannot be undone.              │
│                                      │
│           [Cancel]  [Delete]         │
└──────────────────────────────────────┘
```

**Form Modal**
```
┌──────────────────────────────────────┐
│  Add Team Member                  ✕  │
│──────────────────────────────────────│
│  Email *                             │
│  ┌────────────────────────────────┐  │
│  │ colleague@company.com          │  │
│  └────────────────────────────────┘  │
│                                      │
│  Role                                │
│  ○ Admin  ● Editor  ○ Viewer         │
│                                      │
│           [Cancel]  [Send Invite]    │
└──────────────────────────────────────┘
```

---

## Annotation Conventions

Use a consistent system for wireframe annotations:

```
① ② ③ — numbered callouts for sequential interactions
[Note: text] — bracketed notes for design decisions
[TODO: text] — open questions needing resolution
[BAPI: text] — backend API dependency note
[PM: text] — product decision note
```

**Annotation placement:**
- Place to the right of the element being annotated
- Use a dashed line or arrow to point to the element
- Keep annotations outside the wireframe frame boundary

---

## Responsive Design Considerations

When designing for multiple breakpoints, note:

| Breakpoint | Width | Common Changes |
|------------|-------|----------------|
| Mobile | <768px | Single column, bottom nav, larger touch targets |
| Tablet | 768–1024px | 2-column grid, side nav collapses to hamburger |
| Desktop | >1024px | Full sidebar, multi-column, dense data tables |

**For PM wireframes**: Design desktop first, note mobile considerations in annotations. Only generate separate mobile frames if mobile is a primary use case.

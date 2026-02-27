# Mermaid Diagram Templates

## Flowchart (General User Flows)

Best for: most user flows, feature walkthroughs, process diagrams.

```mermaid
flowchart TD
    A([Entry Point]) --> B[Screen or Action]
    B --> C{Decision Point?}
    C -->|Yes| D[Path A]
    C -->|No| E[Path B]
    D --> F[Next Step]
    E --> F
    F --> G([Exit / Success])
```

### Node Types
- `([text])` — rounded rectangle (entry/exit points)
- `[text]` — rectangle (screens, actions)
- `{text}` — diamond (decision points)
- `((text))` — circle (connectors for large diagrams)
- `[/text/]` — parallelogram (input/output)
- `[[text]]` — subroutine shape (sub-flows)

### Link Types
- `-->` — arrow
- `--text-->` — labeled arrow
- `-.->` — dashed arrow (optional path)
- `==>` — thick arrow (critical path)

---

## State Diagram (Object Lifecycle)

Best for: order status, task states, subscription states, approval workflows.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted : User submits
    Submitted --> UnderReview : Admin picks up
    UnderReview --> Approved : Approved
    UnderReview --> Rejected : Rejected
    Approved --> [*]
    Rejected --> Draft : User revises
```

---

## Sequence Diagram (System Interactions)

Best for: showing how the frontend, backend, and external services interact.

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant API
    participant Database
    participant ThirdParty

    User->>Frontend: Submit form
    Frontend->>API: POST /resource
    API->>Database: Insert record
    Database-->>API: Success
    API->>ThirdParty: Trigger webhook
    ThirdParty-->>API: 200 OK
    API-->>Frontend: 201 Created
    Frontend-->>User: Show success message
```

---

## User Journey Map

Best for: mapping the full end-to-end experience across touchpoints with emotional context.

```mermaid
journey
    title User Onboarding Journey
    section Discovery
      Sees ad: 3: User
      Visits landing page: 4: User
    section Sign Up
      Creates account: 3: User
      Verifies email: 2: User
    section First Use
      Completes setup wizard: 4: User
      Creates first item: 5: User
    section Retention
      Returns next day: 4: User
      Invites teammate: 5: User
```

Scores are 1–5 (1 = frustrated, 5 = delighted).

---

## Common Flow Patterns

### Onboarding Flow
```mermaid
flowchart TD
    A([User clicks Sign Up]) --> B[Email + Password form]
    B --> C[Email verification sent]
    C --> D{Email verified?}
    D -->|Yes| E[Profile setup]
    D -->|No, resend| C
    E --> F[Choose plan]
    F --> G{Free or Paid?}
    G -->|Free| H[Dashboard - Empty State]
    G -->|Paid| I[Payment form]
    I --> J{Payment success?}
    J -->|Yes| H
    J -->|No| K[Payment error - retry]
    K --> I
```

### CRUD Flow (Create / Edit)
```mermaid
flowchart TD
    A([List view]) --> B{User action?}
    B -->|Create| C[New item form - empty]
    B -->|Edit| D[Edit form - pre-filled]
    C --> E{Valid?}
    D --> E
    E -->|No| F[Inline validation errors]
    F --> C
    E -->|Yes| G[Save]
    G --> H{Save success?}
    H -->|Yes| A
    H -->|No| I[Error toast - retry option]
    I --> G
```

### Search / Filter Flow
```mermaid
flowchart TD
    A([Results list - default]) --> B{User action?}
    B -->|Search| C[Enter search query]
    B -->|Filter| D[Apply filters]
    B -->|Sort| E[Change sort order]
    C --> F{Results?}
    D --> F
    E --> F
    F -->|Results found| G[Updated results list]
    F -->|No results| H[Empty state with suggestions]
    G --> B
    H --> I{User action?}
    I -->|Clear search| A
    I -->|Try different query| C
```

---

## Edge Case Templates

### Empty State
```mermaid
flowchart TD
    A([User lands on feature]) --> B{Has data?}
    B -->|No| C[Empty state screen]
    C --> D[Explain what this feature does]
    D --> E[Primary CTA: Create first item]
    E --> F[Create item flow]
    B -->|Yes| G[Normal experience]
```

### Error State
```mermaid
flowchart TD
    A[Action triggered] --> B[API call]
    B --> C{Response?}
    C -->|200 OK| D[Success state]
    C -->|4xx Client error| E[Inline error message]
    C -->|5xx Server error| F[Error toast with retry]
    C -->|Timeout| G[Timeout message with retry]
    E --> H{User action?}
    F --> H
    G --> H
    H -->|Retry| B
    H -->|Cancel| I[Return to previous state]
```

---

## Tips for Clean Diagrams

- Keep node labels short (3–5 words max)
- One action or state per node — don't combine
- Use consistent terminology (don't call it "Login" in one place and "Sign In" in another)
- Group complex sub-flows into separate diagrams with a reference link
- Always show the empty state, error state, and success state

# Trip Management Flow

```mermaid
flowchart TD
 A([Start]) --> B[Organizer signs in]
 B --> C[Choose Create Trip]
 C --> D[Enter trip title, destination, dates and optional budget]
 D --> E{Valid fields and date range?}
 E -->|No| F[Show field errors] --> D
 E -->|Yes| G[Create trip and assign Organizer]
 G --> H[Open trip workspace]
 H --> I[Edit details / invite members / archive]
 I --> J{Action authorized and valid?}
 J -->|No| K[Reject and explain] --> H
 J -->|Yes| L[Save change and record audit if applicable]
 L --> M[Show updated trip and notify affected users if enabled]
 M --> H
```

Delete/archive behavior, ownership transfer and trip lifecycle states require PO decision.

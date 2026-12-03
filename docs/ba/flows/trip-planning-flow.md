# Trip Planning Flow

```mermaid
flowchart TD
 A([Start]) --> B[Open trip and select day]
 B --> C[Search places, browse suggestions or request AI draft]
 C --> D[Review place details, source and freshness]
 D --> E{Add candidate to plan?}
 E -->|No| C
 E -->|Yes| F[Add itinerary item with date/time/notes]
 F --> G[Validate time, ordering and required fields]
 G --> H{Valid?}
 H -->|No| I[Show conflict or validation] --> F
 H -->|Yes| J[Save draft / update itinerary]
 J --> K[Reorder or edit items]
 K --> L[Review shared plan and budget estimate]
 L --> M{Organizer confirms plan?}
 M -->|No| K
 M -->|Yes| N[Publish/mark plan confirmed if supported]
 N --> Z([End])
```

Voting, conflict detection, travel-time calculation and AI generated content need policy/data source decisions.

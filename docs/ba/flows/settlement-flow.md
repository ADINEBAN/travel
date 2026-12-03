# Expense & Settlement Flow

```mermaid
flowchart TD
 A([Start]) --> B[Organizer opens trip finance]
 B --> C[Review confirmed contributions and expenses]
 C --> D[Validate ledger completeness and split rules]
 D --> E{Missing / inconsistent record?}
 E -->|Yes| F[Correct via authorized adjustment with audit] --> C
 E -->|No| G[Calculate each member's paid amount, allocated share and net balance]
 G --> H[Generate settlement draft]
 H --> I[Organizer and permitted members review]
 I --> J{PO-approved surplus/deficit and payment policy exists?}
 J -->|No| K[Flag unresolved amounts; no automatic refund/collection]
 J -->|Yes| L[Apply approved policy and record transactions]
 K --> M[Close/review fund with status]
 L --> M
 M --> Z([End])
```

Settlement report is a calculation, not proof that real money moved. Payment confirmation must come from verified provider/transaction evidence.

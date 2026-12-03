# Group Fund Flow

**Baseline proposal:** Organizer manages the fund ledger; only verified transactions count as confirmed.

```mermaid
flowchart TD
 A([Start]) --> B[Organizer opens trip finance]
 B --> C[Set currency, budget, contribution rule and eligible members]
 C --> D[Create expected contributions]
 D --> E[Record incoming contribution]
 E --> F{Evidence / transaction verified?}
 F -->|No| G[Mark Pending; do not include in confirmed balance] --> E
 F -->|Yes| H[Post confirmed contribution to ledger]
 H --> I[Organizer records shared expense]
 I --> J[Enter amount, payer, category, date and split participants]
 J --> K{Split totals equal expense?}
 K -->|No| L[Correct split] --> J
 K -->|Yes| M[Post expense and calculate balances]
 M --> N[Review finance summary]
 N --> O[Continue recording or prepare settlement]
 O --> Z([End])
```

Organizer contribution, equal vs participant split, join/leave changes, payment integration, surplus/deficit, refunds and rounding are **CẦN PO XÁC NHẬN**. No automatic refund/collection before approved rules.

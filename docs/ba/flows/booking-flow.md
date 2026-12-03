# Booking Flow

## External booking
```mermaid
flowchart TD
 A([Start]) --> B[Search service and dates]
 B --> C[Display provider offers, price time and terms]
 C --> D{Offer selected?}
 D -->|No| B
 D -->|Yes| E[Open provider website/app]
 E --> F[User completes booking with provider]
 F --> G{TravelGo receives reliable confirmation?}
 G -->|No| H[Mark external; do not claim booked]
 G -->|Yes| I[Save provider reference/status]
 H --> Z([End])
 I --> Z
```

## In-app booking (conditional on provider integration)
Revalidate offer and price → show guest details, total and cancellation terms → explicit user confirmation → create provider booking with idempotency key → reconcile authoritative response → store confirmed/pending/failed status.

Provider contract/API, payment responsibility, refunds, cancellation, customer support and reconciliation are open decisions. Never retry an unknown booking blindly.

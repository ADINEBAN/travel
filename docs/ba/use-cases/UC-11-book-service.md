# UC-11 – Book Service

- **Primary Actor:** User
- **Supporting Actor:** External Booking Provider
- **Goal:** Continue booking a selected service with a provider
- **Status:** External link proposed; in-app booking depends on integration
- **Related:** FR-16, FR-17, US-15

## Preconditions
User selected a service and relevant dates/details; provider option exists.

## Trigger
User selects Book / Continue to Provider.

## Main Success Scenario – External
1. System displays provider and offer details, price timestamp and terms where available.
2. User selects offer.
3. TravelGo opens provider website/app.
4. User completes booking with provider.
5. TravelGo stores status only if reliable confirmation is received or user records an explicitly unverified note.

## Conditional In-app Scenario
1. Backend revalidates availability and price.
2. System shows guest details, total, cancellation terms and payment responsibility.
3. User explicitly confirms.
4. System submits booking with idempotency protection.
5. System reconciles provider response.
6. Confirmed status is saved; pending/unknown is labeled and reconciled before retry.

## Alternate / Exception Flows
- Offer expired or price changed → refresh and ask user to review.
- Provider unavailable → show error; never claim booked.
- Pending/unknown response → do not retry blindly.
- Payment/booking failed → show accurate status and provider support path.

## Open Questions
Provider/API contract, payment collection, cancellation/refund, support responsibility and status synchronization require PO/Tech Lead confirmation.
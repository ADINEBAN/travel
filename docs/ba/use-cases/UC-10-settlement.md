# UC-10 – Settlement

- **Primary Actor:** Organizer; Member reviews permitted summary
- **Goal:** Review net balances and close trip finance transparently
- **Status:** Proposed; policy TBD
- **Related:** FR-14, FR-15, US-14

## Preconditions
Ledger exists; transaction states and allocations are available; actor has access.

## Trigger
Organizer selects Prepare Settlement.

## Main Success Scenario
1. System retrieves confirmed contributions, expenses, allocations and adjustments.
2. System checks completeness and consistency.
3. System calculates paid amounts, allocated shares and net balances.
4. System displays settlement draft and separates pending items.
5. Organizer and permitted members review.
6. If approved policy exists, authorized refunds/collections/adjustments are recorded with evidence.
7. Organizer marks finance review complete or closes fund.

## Alternate / Exception Flows
- Missing record or split mismatch → return to correction.
- Pending transaction → exclude from confirmed totals and flag.
- No approved surplus/deficit policy → show unresolved amount; no automatic refund/collection.
- Unknown payment status → reconcile before retry.
- Dispute → flag for review under policy.

## Postconditions
Reviewed report and audit trail exist. Report alone is not proof that money moved.

## Open Questions
Refunds, surplus/deficit, payment channel, dispute process and rounding need PO approval.
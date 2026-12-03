# UC-08 – Manage Group Fund

- **Primary Actor:** Organizer
- **Goal:** Configure and maintain a trip fund ledger.
- **Status:** Proposed; finance policy TBD
- **Related:** FR-12, FR-13, US-12, US-13

## Preconditions
- Organizer authenticated with finance permission.
- Trip finance feature enabled.

## Trigger
Organizer opens Fund/Finance.

## Main Success Scenario
1. Organizer configures currency, planned budget, eligible members and contribution rule.
2. System displays expected contribution obligations.
3. Organizer records received contribution with reference/evidence.
4. System marks it pending until verified according to policy.
5. Verified contribution is posted to ledger.
6. Organizer records shared expenses and allocation details.
7. System validates split total and updates ledger/balances.
8. System displays finance summary and audit trail.

## Alternate / Exception Flows
- A1: Invalid amount/currency → reject.
- A2: Contribution not verified → keep pending, exclude from confirmed balance.
- A3: Duplicate transaction reference → flag and prevent duplicate posting.
- A4: Unauthorized member attempts edit → reject.
- A5: Correction needed → use auditable adjustment/reversal rather than silently deleting history.

## Open Questions
Organizer contribution, join/leave adjustments, equal vs participant split, rounding, payment integration and surplus/deficit/refund policy require PO confirmation.

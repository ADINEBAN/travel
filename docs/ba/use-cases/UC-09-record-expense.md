# UC-09 – Record Expense

- **Primary Actor:** Organizer
- **Goal:** Record a trip expense and allocate it under approved split rules.
- **Related:** FR-13, FR-14, US-13

## Preconditions
- Organizer has trip finance permission.
- Expense recording is enabled.

## Trigger
Organizer selects Add Expense.

## Main Success Scenario
1. Organizer enters amount, currency, date, category, payer, description and evidence if required.
2. Organizer selects members/participants and split method.
3. System validates amount, currency, permissions and allocation total.
4. Organizer confirms.
5. System posts expense to ledger with audit metadata.
6. System recalculates permitted member balances and displays updated summary.

## Alternate / Exception Flows
- A1: Invalid or zero/negative amount → reject.
- A2: Split total differs from expense → show mismatch and require correction.
- A3: Duplicate submission → idempotency/duplicate detection.
- A4: Edit after posting → approved adjustment/reversal workflow.
- A5: Member participation or split rule not defined → stop and ask for policy/Organizer selection allowed by PO.

## Postconditions
- Success: expense and allocations are traceable.
- Failure: ledger remains unchanged.

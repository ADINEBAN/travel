# UC-02 – Create Trip

- **Primary Actor:** Organizer
- **Goal:** Create a shared trip workspace.
- **Status:** Proposed; lifecycle policy TBD
- **Related:** FR-03, FR-04, US-04, US-05

## Preconditions
- User is authenticated.
- User has permission to create a trip.

## Trigger
User selects Create Trip.

## Main Success Scenario
1. System displays trip creation form.
2. Organizer enters title, destination, start/end dates and optional planned budget.
3. System validates required fields and date range.
4. Organizer submits.
5. System creates trip and assigns creator Organizer role.
6. System opens trip workspace and confirms success.

## Alternate / Exception Flows
- A1: Missing/invalid fields → show errors and preserve safe form input.
- A2: End date precedes start date → block submission.
- A3: Request fails or times out → show failure; retry must not create duplicate trip.
- A4: User lacks permission → reject and log as appropriate.

## Postconditions
- Success: trip exists and creator has Organizer access.
- Failure: no partial trip is visible as successfully created.

## Open Questions
- Required fields, default privacy, currency, trip status, delete/archive and ownership transfer require PO decision.

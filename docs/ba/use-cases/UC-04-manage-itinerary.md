# UC-04 – Manage Itinerary

- **Primary Actor:** Organizer / authorized Editor
- **Goal:** Build and update trip plan by day.
- **Related:** FR-07, FR-08, US-08, US-09

## Preconditions
- Actor is authenticated and a trip member.
- Actor has itinerary edit permission.

## Trigger
Actor opens itinerary and chooses add/edit/reorder.

## Main Success Scenario
1. System shows trip itinerary and selected day.
2. Actor searches/selects a place or enters itinerary item details.
3. Actor sets date/time, ordering and optional notes.
4. System validates item and scheduling data.
5. Actor saves.
6. System updates itinerary and displays latest version to authorized members.

## Alternate / Exception Flows
- A1: Invalid time/date or required field → show error and preserve draft.
- A2: Actor lacks edit permission → reject change.
- A3: Concurrent edit → apply defined conflict policy or ask actor to reload.
- A4: Place provider unavailable → allow manual entry if product policy supports it.

## Postconditions
- Success: itinerary update persisted and access-controlled.
- Failure: prior valid itinerary remains intact.

## Open Questions
Member editing, voting-to-confirm behavior, time overlap and travel time calculations require PO decisions.

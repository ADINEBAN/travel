# TravelGo – User Stories

**Status:** Proposed backlog seed; PO prioritization and research validation required.

Format: As a [role], I want [capability], so that [value].

| ID | Epic | User Story | Priority | Related FR |
|---|---|---|---|---|
| US-01 | Account | As a Guest, I want to register so that I can use personal and group features. | High | FR-01 |
| US-02 | Account | As a User, I want to sign in so that I can access my trips. | High | FR-01 |
| US-03 | Discovery | As a User, I want to search places so that I can discover trip options. | High | FR-02, FR-09 |
| US-04 | Trip | As an Organizer, I want to create a trip so that I can start planning. | High | FR-03 |
| US-05 | Trip | As an Organizer, I want to edit trip details so that the plan reflects current decisions. | High | FR-04 |
| US-06 | Collaboration | As an Organizer, I want to invite members so that the group can plan together. | High | FR-05 |
| US-07 | Collaboration | As an Invitee, I want to accept a valid invitation so that I can access the shared trip. | High | FR-06 |
| US-08 | Itinerary | As an authorized member, I want to view the itinerary so that I know the current plan. | High | FR-07 |
| US-09 | Itinerary | As an Organizer/Editor, I want to add and reorder itinerary items so that I can organize each day. | High | FR-08 |
| US-10 | Collaboration | As a Member, I want to suggest and vote on places so that the group can make choices together. | Medium | FR-10 |
| US-11 | AI | As a User, I want AI to draft itinerary ideas so that I can reduce planning effort. | Medium | FR-11 |
| US-12 | Finance | As an Organizer, I want to set a budget and fund rules so that the group can understand planned costs. | Medium | FR-12 |
| US-13 | Finance | As an Organizer, I want to record contributions and expenses so that the fund ledger stays up to date. | Medium | FR-13 |
| US-14 | Finance | As a Member, I want to view my permitted balance and settlement summary so that I understand my obligations. | Medium | FR-15 |
| US-15 | Booking | As a User, I want to open a booking provider for a selected service so that I can continue reservation externally. | Candidate | FR-16 |
| US-16 | Journal | As a Member, I want to save trip memories so that I can revisit and share the experience. | Low | FR-18 |

## Acceptance Criteria starter – US-04 Create Trip
- AC-04.1: Given an authenticated Organizer, when required trip fields are valid and submitted, then a trip is created and the user is assigned Organizer role.
- AC-04.2: If a required field is missing or invalid, the system explains the validation error and does not create the trip.
- AC-04.3: The created trip is visible only to users with permitted access.
- AC-04.4: A failed request must not create duplicate trips on retry.

## Notes
- User Stories are not final until refined and accepted by PO/team.
- Split large stories; keep them independently testable and valuable.
- Link each story to Use Case, FR, Business Rule and AC in traceability matrix.
- Do not present proto-persona or unvalidated assumptions as interview findings.

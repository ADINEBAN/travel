# UC-07 – AI Trip Planning

- **Primary Actor:** User / Organizer
- **Supporting Actor:** AI Agent
- **Goal:** Receive an editable itinerary draft from constraints and preferences.
- **Related:** FR-11, US-11

## Preconditions
- User is authenticated if trip context or saving requires it.
- AI service is enabled and data access is permitted.

## Trigger
User requests AI planning.

## Main Success Scenario
1. User enters destination, dates, group size, budget and preferences.
2. System validates inputs and trip access.
3. AI generates a draft with available source metadata and uncertainty.
4. System displays draft and warnings.
5. User reviews, edits, regenerates or rejects.
6. User explicitly confirms save.
7. System saves selected items to itinerary and prevents accidental duplicates.

## Alternate / Exception Flows
- A1: Invalid/incomplete input → ask for missing details.
- A2: Timeout/quota/service error → show failure and manual planning option.
- A3: Unsupported or unverified suggestion → label uncertainty; user can remove it.
- A4: Save denied/conflict → do not claim saved; allow review/retry.

## Postconditions
- Success: user-approved draft saved.
- Failure/reject: no unapproved AI content is written to trip.

## Guardrails
AI must not autonomously book, pay, share sensitive data or modify a trip without user confirmation.

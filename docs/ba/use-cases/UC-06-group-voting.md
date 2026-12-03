# UC-06 – Group Voting

- **Primary Actor:** Member
- **Supporting Actor:** Organizer
- **Goal:** Help a group select proposed places/activities.
- **Status:** Candidate; voting rules TBD
- **Related:** FR-10, US-10

## Preconditions
- User is an active trip member.
- Voting is enabled and a poll is open.

## Trigger
Member opens a poll and submits a vote.

## Main Success Scenario
1. System displays poll options, closing time and applicable rules.
2. Member selects option(s).
3. System validates membership, poll status and vote constraints.
4. System records vote.
5. System updates permitted results.
6. Organizer reviews outcome and decides next planning action under product policy.

## Alternate / Exception Flows
- A1: Poll closed → reject vote and show final status.
- A2: Duplicate/change vote → behavior depends on PO-approved policy.
- A3: User not a member → deny access.
- A4: Tie/no quorum → show result without inventing automatic winner.

## Open Questions
Single/multiple choice, anonymous/public vote, change vote, deadline, tie and whether outcome auto-confirms itinerary require PO confirmation.

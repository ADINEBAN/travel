# UC-03 – Invite Members

- **Primary Actor:** Organizer
- **Secondary Actor:** Invitee
- **Goal:** Invite people to collaborate on a trip.
- **Related:** FR-05, FR-06, US-06, US-07

## Preconditions
- Organizer is authenticated and has access to trip.
- Invitation feature is enabled.

## Trigger
Organizer selects Invite Members.

## Main Success Scenario
1. Organizer chooses invite method and enters invitee details.
2. System validates invite data and Organizer permission.
3. System creates invitation and displays status/link according to policy.
4. Invitee opens invitation.
5. System validates invitation status and expiry.
6. Invitee accepts.
7. System creates membership with permitted role.
8. Trip appears for invitee and invitation status updates.

## Alternate / Exception Flows
- A1: Invalid/expired/revoked invite → deny and explain safe next step.
- A2: Invitee already a member → show existing membership.
- A3: Invite delivery fails → show status and allow authorized retry.
- A4: Organizer revokes invite before acceptance → acceptance is denied.

## Postconditions
- Success: membership is active with assigned role.
- Failure: no unauthorized membership is created.

## Open Questions
Invite channels, expiration, resend/revoke, member cap, role assignment and join/leave after fund setup require PO confirmation.

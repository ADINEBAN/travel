# UC-01 – Register / Login

- **Primary Actor:** Guest / User
- **Goal:** Create an account or authenticate to access TravelGo features.
- **Status:** Proposed; auth provider and recovery policy TBD
- **Related:** FR-01, US-01, US-02

## Preconditions
- User has opened TravelGo.
- Network/auth service is available for online authentication.

## Trigger
User selects Register or Login.

## Main Success Scenario
1. User chooses Register or Login.
2. System displays required fields or supported identity provider.
3. User submits information.
4. System validates and authenticates/creates account.
5. System creates session and loads authorized profile.
6. System opens home or resumes the intended protected action.

## Alternate / Exception Flows
- A1: Missing/invalid fields → show validation and allow correction.
- A2: Authentication fails → show safe error and allow retry/recovery.
- A3: Service unavailable → explain temporary failure; do not create false success.
- A4: Session expires → request authentication and return to permitted destination.

## Postconditions
- Success: authenticated session exists.
- Failure: no authenticated session is created.

## Business Rules / Open Questions
- Password, verification, MFA, social login and recovery policies TBD.
- Error messages must not leak sensitive account existence information unless approved.

## Acceptance Criteria
- Valid authentication opens protected features.
- Invalid input is rejected with actionable feedback.
- Protected APIs enforce authorization independent of client UI.

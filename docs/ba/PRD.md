# TravelGo – Product Requirements Document (PRD)

- Version: 1.0 – BA proposal
- Status: Proposed; PO validation required
- Product: TravelGo – planning and collaboration for domestic group trips

## 1. Product overview
TravelGo aims to centralize group trip planning: destination discovery, collaborative itinerary, budget/fund tracking, and trip information in one workspace.

## 2. Problem statement
Planning information can be scattered across maps, social media, chat, spreadsheets and booking services. Group members may struggle to align plans, track costs and know the latest itinerary. These are hypotheses to validate through primary research, not established survey findings.

## 3. Product vision
Help the person organizing a group domestic trip create a shared itinerary and manage the planned budget without spending days coordinating information.

## 4. Target users
- Organizer: creates and coordinates a trip, manages itinerary and fund ledger.
- Member: joins a trip, views plans, suggests places, votes and reviews permitted finance details.
- Guest/User: discovers destinations and places.
- Admin: operates platform tools with scoped access and audit.
- AI assistant: suggests draft itinerary/place options; user remains decision-maker.

Persona details are hypotheses unless validated by interviews.

## 5. Goals and success measures
Proposed measures: trip creation completion, invite acceptance, itinerary completion, member participation, budget/expense records completeness, task success in usability tests. Baselines and target values require PO/team agreement.

## 6. Scope
### Proposed MVP
- Account and trip creation
- Invite/join members and role-based access
- Destination/place discovery
- Shared itinerary by day
- Basic planned budget and expense tracking
### Candidate later phases
- Group voting and richer collaboration
- AI itinerary suggestions
- Group fund contribution and settlement workflows
- Provider booking/payment integrations
- Offline support, journal, richer notifications and location features

MVP boundaries require PO approval.

## 7. Functional requirements
See [Functional Requirements](./requirements/functional-requirements.md).

## 8. Non-functional requirements
See [Non-functional Requirements](./requirements/non-functional-requirements.md).

## 9. User stories and use cases
- [User Stories](./user-stories/user-stories.md)
- [Use Cases](./use-cases/README.md)

## 10. Main flows
See [Main User Flow](./flows/MAIN_USER_FLOW.md) and individual flow documents.

## 11. Constraints and dependencies
- External booking and payment require provider/API access, contract, operational support and policy decisions.
- Prices, availability, reviews and place details need source/freshness indicators.
- Financial records require authorization, traceability and reconciliation.
- AI output is a draft and must not silently book, pay or write to a trip without confirmation.
- Technology stack is not fixed in this PRD until PO/Tech Lead confirms it.

## 12. Open decisions
Organizer contribution; membership changes after fund setup; equal vs participant-based split; rounding; surplus/deficit and refunds; payment provider; booking provider; AI data sources; offline conflict behavior; MVP scope.

## 13. Approval
| Role | Name | Status | Date |
|---|---|---|---|
| Product Owner | TBD | Pending | TBD |
| BA | TBD | Drafted | TBD |
| Tech Lead | TBD | Pending feasibility review | TBD |
| UX / QA | TBD | Pending review | TBD |

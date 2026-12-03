# UC-05 – Discover Places

- **Primary Actor:** Guest / User
- **Goal:** Find relevant destinations and places.
- **Related:** FR-02, FR-09, US-03

## Preconditions
- Explore/search is available; authentication is optional for public content.

## Trigger
User opens Explore or submits a search.

## Main Success Scenario
1. User enters destination, keyword or category.
2. System retrieves results and supported filters.
3. System displays results with available source/freshness context.
4. User opens a result.
5. System displays place details and available map/info.
6. User returns, changes query or starts a permitted trip action.

## Alternate / Exception Flows
- A1: No results → show empty state and allow query change.
- A2: Provider timeout → show retry/fallback state.
- A3: Stale/uncertain data → label freshness; do not claim current availability.
- A4: Protected action requires account → prompt login and resume if supported.

## Postconditions
- User can inspect public place information; no trip mutation occurs without explicit action.

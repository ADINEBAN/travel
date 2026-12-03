# TravelGo – Functional Requirements

**Status:** Proposed BA baseline; PO confirmation required. IDs are stable references for traceability.

| ID | Requirement | Actor | Priority | Notes |
|---|---|---|---|---|
| FR-01 | User can register and authenticate | Guest/User | High | Auth provider TBD |
| FR-02 | User can browse and search destination/place content | Guest/User | High | Source and freshness displayed where available |
| FR-03 | Organizer can create a trip with name, destination and dates | Organizer | High | Validation rules |
| FR-04 | Organizer can edit trip details within permissions | Organizer | High | Audit/versioning policy TBD |
| FR-05 | Organizer can invite members and see invitation status | Organizer | High | Invite mechanism TBD |
| FR-06 | Invitee can accept valid invitation and access trip | Member | High | Role assigned by policy |
| FR-07 | Authorized members can view trip details and itinerary | Member | High | Access controlled server-side |
| FR-08 | Authorized editor can add, edit and reorder itinerary items | Organizer/Editor | High | Editor role policy TBD |
| FR-09 | User can search and view place details | User | High | Data provider TBD |
| FR-10 | Members can suggest places and vote when enabled | Member | Medium | Voting rules TBD |
| FR-11 | User can request AI itinerary suggestions | User | Medium | Draft only; explicit save |
| FR-12 | Organizer can set planned budget and fund rules | Organizer | Medium | Finance rules need PO decision |
| FR-13 | Organizer can record contributions and expenses | Organizer | Medium | Evidence/status and audit required |
| FR-14 | System can calculate member shares and balances under configured rule | System | Medium | Split policy TBD |
| FR-15 | Authorized members can view finance summaries | Member | Medium | Visibility scope TBD |
| FR-16 | User can open external booking provider link | User | Candidate | External flow; TravelGo cannot assume booking confirmed |
| FR-17 | In-app booking can be initiated only with supported provider integration | User | Candidate | Contract/API/payment decisions required |
| FR-18 | Trip can be reviewed, archived and journaled | Organizer/Member | Low | Phase and privacy policy TBD |
| FR-19 | Admin can manage platform content/users with scoped roles | Admin | Candidate | Audit and security review |
| FR-20 | System can notify users of relevant trip changes | User | Candidate | Channel and preferences TBD |

## Requirement quality
Each requirement should be testable, atomic, uniquely identified, prioritized and linked to User Story, Use Case and Acceptance Criteria. TBD rules must not be treated as approved behavior.

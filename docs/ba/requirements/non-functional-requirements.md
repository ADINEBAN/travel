# TravelGo – Non-functional Requirements (NFR)

**Status:** Proposed; measurable targets require PO/Tech Lead validation.

| ID | Quality attribute | Requirement / target to define | Verification |
|---|---|---|---|
| NFR-01 | Security | Authenticate users and authorize every protected action server-side | Security tests |
| NFR-02 | Privacy | Collect only necessary personal/location data; define consent, retention and deletion | Privacy review |
| NFR-03 | Financial integrity | Prevent duplicate transaction recording; preserve ledger audit history | Integration tests/reconciliation |
| NFR-04 | Availability | Agree service uptime target and maintenance policy | Monitoring/SLA |
| NFR-05 | Performance | Agree p95 latency targets for key flows under defined load | Load tests |
| NFR-06 | Usability | Core tasks should be understandable and testable on mobile; define usability success criteria | Moderated usability test |
| NFR-07 | Accessibility | Support readable contrast, scalable text, semantic controls and assistive technologies | Accessibility review |
| NFR-08 | Compatibility | Define supported OS/browser/device matrix | Device/browser testing |
| NFR-09 | Reliability | Handle timeout, retry, partial failure and unknown provider status safely | Fault/integration tests |
| NFR-10 | Data quality | Show source and freshness for external content where available | Data review |
| NFR-11 | Offline behavior | Define cached data, stale indication and sync/conflict policy before implementation | Offline tests |
| NFR-12 | Observability | Record actionable errors and operational events without leaking secrets/PII | Log/security review |
| NFR-13 | Maintainability | Agree coding standards, test coverage gates and documentation conventions | CI/code review |
| NFR-14 | Localization | Vietnamese-first proposal; currency, date/time and locale behavior to be specified | Localization tests |

Do not invent numeric SLA, latency, retention or coverage targets. Product/engineering owners must set them.

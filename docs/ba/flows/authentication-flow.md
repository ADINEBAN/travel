# Authentication Flow

**Status:** Proposed; auth provider and account recovery policy TBD.

```mermaid
flowchart TD
 A([Start]) --> B[Open app]
 B --> C{Choose action}
 C -->|Register| D[Enter registration data]
 C -->|Login| E[Enter credentials / supported sign-in]
 D --> F[Validate data]
 F --> G{Valid?}
 G -->|No| H[Show validation error] --> D
 G -->|Yes| I[Create account through auth service]
 E --> J[Authenticate]
 I --> K{Success?}
 J --> K
 K -->|No| L[Show safe error and retry/recovery] --> C
 K -->|Yes| M[Create session and load authorized profile]
 M --> N[Open home / return to requested destination]
 N --> Z([End])
```

Alternate: unverified account, expired session, rate limit, unavailable auth provider, password reset or provider login—all require defined policy. Never expose whether a private account exists unless policy explicitly allows it.

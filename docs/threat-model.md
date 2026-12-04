
# Selected threat model

This public model uses STRIDE to connect trust boundaries with security objectives and verification. It covers ordering, payment and delivery at the level of general safeguards and observable properties.

| Assets | Why they matter |
|---|---|
| Identity and scoped business relationships | Determine the authority of each actor |
| Orders, accepted checkout context and assignment | Establish business intent and custody |
| Financial evidence | Supports valid capture, refund and reconciliation decisions |
| Account, delivery and operational records | Contain information with different access and retention needs |
| Availability and decision evidence | Preserve service continuity and investigative context |

Customers, merchant staff, couriers and support/administration have distinct authority. External providers supply specific evidence or delivery signals. Client devices and provider networks can be delayed, interrupted or compromised.

## Boundaries and assumptions

- Client to application API. Treat input, identifiers and cached state as untrusted. Resolve identity and actor context on the server.
- Application to persistence. Apply authorization and state checks before committing authoritative changes. Coordination and push delivery can fail independently of persistence.
- Application to external providers. Validate the source and correlate financial evidence. Provider timeouts can leave outcomes unresolved.
- Operations and support. Constrain access to job duties and keep unnecessary customer or commercial data out of routine views and logs.

| Scenario | STRIDE focus | Objective and safeguard | Verification approach |
|---|---|---|---|
| Authenticated actor attempts to access an unrelated order | Elevation, disclosure | Resolve resource ownership and current business relationship | Cross-resource and missing-context negative tests |
| Stale or untrusted client requests an invalid state change | Tampering | Check transition authority against authoritative state | State matrix and interrupted-client scenarios |
| Retry or duplicate message during a financial operation | Tampering, repudiation | Correlate operation identity and authoritative evidence | Duplicate and ambiguous-result integration checks |
| Concurrent dispatch claims | Tampering, denial of service | Protect a single persisted ownership transition | Race two authorized claims and assert a single winner |
| Financial callback gives incomplete or mismatched evidence | Spoofing, tampering | Verify provider evidence against expected operation | Controlled mismatch and delayed confirmation tests |
| Account abuse or a mis-scoped internal view | Spoofing, disclosure | Separate authentication and access scope. Minimize data | Negative session and role tests, review data access scope |
| Delay or failure of provider, realtime or notification service | Denial of service | Make uncertainty explicit and reconcile against persistent state | Simulated outage, recovery and replay of safe duplicate delivery |

Residual risk includes compromised legitimate identities, unavailable verification dependencies, delayed reconciliation and uncertainty across provider boundaries. The [verification record](testing-and-reliability.md) identifies the selected checks actually executed for this publication.

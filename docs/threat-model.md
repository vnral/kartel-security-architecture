
# Selected threat model

This public model uses STRIDE to connect trust boundaries with security objectives and verification. It covers ordering, payment and delivery at the level of general safeguards and observable properties.

| Assets | Why they matter |
|---|---|
| Identity and scoped business relationships | Determine the authority of each actor |
| Orders, accepted checkout context and assignment | Establish business intent and custody |
| Financial evidence | Supports valid capture, refund and reconciliation decisions |
| Account, delivery and operational records | Contain information with different access and retention needs |
| Availability and decision evidence | Preserve service continuity and investigative context |

Customers, merchant staff and couriers use the Kartel Customer App, Kartel Partner App and Kartel Courier App respectively. The Kartel Support Web Application handles operational intervention. The Central Medusa Admin Panel handles privileged platform decisions. External providers supply financial evidence or delivery signals. Client devices and provider networks can be delayed, interrupted or compromised.

## Boundaries and assumptions

- Client to application API. Treat input, identifiers and cached state as untrusted. Resolve identity and actor context on the server.
- Application to persistence. Apply authorization and state checks before committing authoritative changes. Coordination and push delivery can fail independently of persistence.
- Application to external providers. Validate the source and correlate financial evidence. Provider timeouts can leave outcomes unresolved.
- Support operations. Validate active staff identity and authority for the operation. Record selected customer-data access and operational changes for review.
- Platform administration. Apply Kartel's role checks to the Medusa Admin surface and require action-specific authorization for sensitive decisions.

| Scenario | STRIDE focus | Objective and safeguard | Verification approach |
|---|---|---|---|
| Authenticated actor attempts to access an unrelated order | Elevation, disclosure | Resolve resource ownership and current business relationship | Cross-resource and missing-context negative tests |
| Stale or untrusted client requests an invalid state change | Tampering | Check transition authority against authoritative state | State matrix and interrupted-client scenarios |
| Retry or duplicate message during a financial operation | Tampering, repudiation | Correlate operation identity and authoritative evidence | Duplicate and ambiguous-result integration checks |
| Concurrent dispatch claims | Tampering, denial of service | Protect a single persisted ownership transition | Race two authorized claims and assert a single winner |
| Financial callback gives incomplete or mismatched evidence | Spoofing, tampering | Verify provider evidence against expected operation | Controlled mismatch and delayed confirmation tests |
| Account abuse or a mis-scoped internal view | Spoofing, disclosure | Separate authentication and access scope. Minimize data | Negative session and role tests, review data access scope |
| Operational access is used to attempt a platform-level change | Elevation, tampering | Reserve merchant approval and staff role management for privileged administrators | Denied-action tests across support and administrative identities |
| A requester attempts to approve their own financial operation | Elevation, repudiation | Require a different authorized approver for selected financial actions | Same-actor refusal and approval audit checks |
| Delay or failure of provider, realtime or notification service | Denial of service | Make uncertainty explicit and reconcile against persistent state | Simulated outage, recovery and replay of safe duplicate delivery |

Residual risk includes compromised legitimate identities, unavailable verification dependencies, delayed reconciliation and uncertainty across provider boundaries. The [verification record](testing-and-reliability.md) identifies the selected checks actually executed for this publication.

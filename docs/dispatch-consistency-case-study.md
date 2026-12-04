
# Case study: dispatch consistency when clients disconnect

## Problem

Two couriers can act on views of the same available delivery while one phone has stale state. A phone may lose connectivity while a claim is being processed, then reconnect after the authoritative state has changed.

## Constraints

The platform serves mobile clients with intermittent connectivity and variable notification delivery. Assignment affects both business state and physical custody. Repeated actions are normal during interrupted workflows.

## Security and correctness risks

Treating a client action as proof of assignment can produce competing claims. A delayed notice can overwrite a fresher view. A retry can result in a different decision from the original response when ownership or state has changed.

## Alternatives considered

Client-side locking is responsive but only coordinates one device. Independent pre-check and write steps remain exposed to races. A guarded server-side claim ties eligibility and state to the persisted transition, then lets the client reconcile.

## Architectural decision

Dispatch owns the persisted assignment decision. The reviewed dispatch service uses transaction-scoped claim handling. Applications consume real-time signals and retrieve current business state after interruptions.

## Implementation principles

Protect the ownership transition at the write boundary. Treat notifications as change signals and perform an authorized state read when a client resumes or observes a conflict. UI state and server state may differ temporarily. Use the authoritative assignment when deciding who can advance delivery.

## Verification

This mechanism was reviewed in local source. The five counted suites focus on policy, ownership and payment context. A dispatch-specific acceptance test should race two eligible claims, confirm one authoritative winner and check stale-client recovery after disconnected or delayed delivery.

## Trade-offs and limitations

The server and database must be available to decide custody. Real-time transport improves responsiveness and can miss or delay signals. Mobile lifecycle, concurrent database behavior and recovery need end-to-end evidence beyond the selected unit run.

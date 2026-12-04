
# Case study: resource ownership and state-aware authorization

## Problem

The same order is visible to different parties for different reasons. A customer needs access to their own order, a merchant employee acts within a business relationship, and couriers and support staff participate for specific operations. Authentication establishes an identity. Each operation still needs a decision about that identity, this resource and its current state.

## Constraints

Policy must work across separate applications and inherited commerce routes. Staff relationships can change while a session remains valid. The back end sees authoritative business data and must make the decision even when a client has stale information.

## Security and correctness risks

A role-only rule can let a correctly authenticated actor read another party's record or attempt a transition outside their authority. A client-supplied resource identifier is a request to look up a record. It conveys no ownership or assignment.

## Alternatives considered

Three options frame the design: trust the permissions implied by each UI, use a server-side role table, or combine a role with server-resolved relationships and operation context. The first leaves authority with the client. The second handles broad capabilities and needs additional checks for object scope and transitions.

## Architectural decision

Authentication and coarse permissions establish the actor and available operations. Resource checks and workflow guards establish whether the actor can perform the operation on the current record. The reviewed implementation includes customer ownership middleware and merchant route policy.

## Implementation principles

Resolve identity and active relationships from trusted server context. Check the target resource before returning data or performing a change. Evaluate state-dependent rules against persisted state near the mutation. A missing or mismatched relationship must result in refusal or an explicit unavailable outcome.

## Verification

The merchant route-policy suite covers allowed and denied capabilities. Customer order-ownership tests cover matching ownership, unrelated resources and unavailable prerequisites. The [test evidence](testing-and-reliability.md) identifies which properties were exercised. Workflow transition examples are architecture explanations and need verification at the relevant mutation boundary.

## Trade-offs and limitations

Fresh relationship checks increase data dependencies. Central policies improve consistency while domain rules retain responsibility for state. Unit checks cover selected route and ownership decisions. Cross-application acceptance requires integration checks with representative identities and records.

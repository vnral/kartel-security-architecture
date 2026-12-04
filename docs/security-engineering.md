# Security engineering

## Authority and business context

Authentication answers who is making a request. Authorization also considers the resource, the actor's current relationship to it and the requested operation. Client-supplied identifiers, cached roles and interface visibility cannot establish that authority by themselves.

The reviewed implementation includes server-side policy and ownership controls. Selected existing unit tests exercise specific decisions; this publication does not claim exhaustive coverage of every interface or operational condition.

The following is a conceptual reasoning model, not Kartel's literal request pipeline or internal policy specification:

```mermaid
flowchart LR
  I[Verified identity] --> A[Authorization decision]
  R[Relationship to the resource] --> A
  C[Operation context] --> A
  A --> P[Permitted action within policy]
  A --> F[Refuse or defer]
```

## Financial integrity

Commercial state and external financial facts are different kinds of evidence. A redirect, notification or local state change alone does not establish a completed payment effect. Retries and ambiguous responses therefore require explicit reasoning about which facts authorize the next decision.

Database transactions, idempotency and recovery address different problems. A local transaction cannot undo an effect performed by an independent provider. These are general security and reliability principles; detailed payment procedures and business policy remain private.

## Threat-modeling approach

This case-study review uses assets, principals, trust boundaries, STRIDE categories and workflow misuse cases to organize reasoning. It does not claim that the original development followed a complete, independently validated STRIDE process.

| Review question | Property under consideration |
|---|---|
| Who is entitled to act on this resource? | Authorization and least privilege |
| Could an interrupted or repeated request change the business meaning? | Integrity under retries and partial failure |
| Which facts are supplied by an external authority? | Trust-boundary validation |
| Who needs access to a particular category of information? | Data minimization and confidentiality |
| What evidence supports a claimed outcome? | Traceability and accountable verification |

These questions demonstrate the method without publishing the platform's internal threat register, security findings or detailed control map.

## Privacy and verification

Account, delivery and operational data have different audiences and purposes. Access scope, data minimization and retention need explicit treatment. A code-level setting cannot alone prove a deployed storage or privacy property.

The case study makes no certification, complete penetration-test, GDPR-compliance or universal exactly-once claim. Its contribution is a bounded account of security reasoning supported by selected implementation observations and tests.

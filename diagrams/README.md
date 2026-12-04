# System context

This diagram explains product responsibilities at a conceptual level. It does not specify deployed services, network topology, API routes, financial protocols or complete internal workflows.

```mermaid
flowchart LR
  C[Customer application] --> A[Application services]
  V[Partner application] --> A
  R[Courier application] --> A
  S[Support and administration] --> A
  A --> D[(Business records)]
  A <--> P[External service providers]
```

[Mermaid source](system-context.mmd)

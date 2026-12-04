# Logical architecture

Kartel uses a TypeScript and Node.js backend organized as a modular application. Medusa supplies commerce primitives such as carts, orders and payment workflows. Custom modules connect those primitives to merchant operations, dispatch, support and financial policy. React-based applications use web or Capacitor runtimes appropriate to their users. A shared client layer offers typed contracts and common application behavior for selected interactions.

## Containers and responsibilities

~~~mermaid

flowchart LR
  subgraph Clients["Client trust boundary"]
    C["Customer application"]
    M["Merchant application"]
    R["Courier application"]
    S["Support and administration"]
  end
  subgraph Platform["Kartel application boundary"]
    A["Backend API"]
    I["Authentication and scoped authorization"]
    O["Medusa commerce and ordering"]
    D["Delivery and dispatch"]
    W["Payment workflows"]
    N["Realtime and notification coordination"]
    A --> I
    I --> O & D & W
    O --> D & W
    O & D --> N
  end
  C & M & R & S --> A
  O & D & W --> P[("PostgreSQL: business state")]
  N --> Q[("Redis: coordination")]
  W <--> E["External payment provider"]
  N --> F["Push and notification services"]
  N -. "Realtime signals" .-> Clients
~~~

The diagram shows logical relationships. The authorization box represents decisions across API middleware and domain operations. The persistence and provider edges reflect categories of responsibility.

| Area | Responsibility |
|---|---|
| Customer and merchant apps | Ordering and merchant fulfillment within their own business scope |
| Courier app | Delivery offers, assignment and progress with mobile lifecycle constraints |
| Support and administration | Operational actions that need separate authority and traceability |
| Backend API and policy | Resolve authenticated actor, business relationship and requested operation before reading or mutating state |
| Commerce and dispatch | Maintain order and assignment decisions. Reconcile reconnecting clients against persisted state |
| Payment workflows | Preserve accepted checkout context and correlate external evidence with local decisions |
| PostgreSQL | Authoritative business and workflow state, with local transactions for guarded mutations |
| Redis, realtime and notifications | Coordination and delivery of change signals that can be delayed or lost |
| External services | Payment operations and push delivery across separately failing boundaries |

## Why a modular application

A single application gives commerce, dispatch and payment policy a manageable place to coordinate local decisions. Modules express ownership of behavior and help isolate changes. Separate services could give stronger runtime isolation or independent scaling, at the cost of more identity, consistency and operational boundaries. Shared runtime and persistence increase the impact of a failure, so boundaries still need explicit review.

## Consistency across boundaries

Database transactions protect local changes. External payment effects require evidence and recovery because the provider commits independently. Notification and realtime messages tell clients when to refresh. Persisted state remains authoritative when devices resume, a message arrives late or a request is repeated.

[Detailed decisions](engineering-decisions.md) · [Security engineering](security-engineering.md)

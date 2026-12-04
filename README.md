# Kartel Security Architecture

Kartel is a proprietary commerce and local delivery platform that I independently designed and developed and license to an external business operator. I own my implementation and lead its architecture, security design, technical direction and continued development. I use AI-assisted development and take responsibility for review, integration and verification. Medusa and other third-party components remain subject to their own licenses.

Kartel is focused on the Greek market. Customer, partner and courier apps have public App Store and Google Play listings. Listing visibility and download eligibility can vary by storefront and account region. Merchant onboarding is underway ahead of commercial service launch. [Product status and store listings](docs/project-status.md)

## Publication scope

**This is an intentionally abridged public case study.** It presents the logical design, engineering decisions and verification evidence. The proprietary implementation, internal configuration, operational controls and detailed commercial rules remain private.

## System context

The platform coordinates ordering, merchant operations, dispatch and support. Each party has a distinct relationship to the same order. External providers contribute financial evidence and notification delivery.

~~~mermaid
flowchart LR
  C["Customer"] --> K["Kartel commerce and delivery platform"]
  M["Merchant staff"] --> K
  R["Courier"] --> K
  S["Support and administration"] --> K
  K <-->|"Financial evidence and operations"| P["External payment provider"]
  K -->|"Notification delivery"| N["Push notification services"]
~~~

[Logical architecture and trust boundaries](docs/architecture.md) · [Selected threat model](docs/threat-model.md)

## Engineering case studies

| Decision | Property |
|---|---|
| [State-aware authorization and resource ownership](docs/authorization-case-study.md) | Establish authority over this resource and operation before acting |
| [Financial integrity across service boundaries](docs/financial-integrity-case-study.md) | Preserve checkout intent and verify financial effects under uncertainty |
| [Dispatch consistency when clients disconnect](docs/dispatch-consistency-case-study.md) | Protect persisted assignment when retries, stale views and concurrent actions intersect |

## Verification

Five selected existing unit suites passed **248 tests**. They exercise platform context, merchant policy, customer order ownership, checkout context and controlled financial verification. [Suite breakdown and verification scope](docs/testing-and-reliability.md)

- [Engineering decisions](docs/engineering-decisions.md)
- [Security engineering](docs/security-engineering.md)
- [Ownership and research](docs/ownership-and-research.md)
- [Diagram sources](diagrams/README.md)

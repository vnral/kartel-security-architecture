# Kartel — Security Architecture Case Study

Engineering decisions and security reasoning for a real commerce and local delivery platform.

Kartel is developed for an external client. Its iOS and Android applications have been released, and initial merchant onboarding is under way ahead of commercial service launch. This product status is supplied by the project owner; no live order volume, active-user figure or service-level result is claimed.

## Publication scope

**This is an intentionally abridged public case study.** It presents selected engineering decisions and conceptual diagrams while preserving the client's confidential information, intellectual property and commercial know-how. The full architecture, implementation, detailed business rules, internal security reviews and operational documentation remain private.

The level of detail published here is a disclosure boundary, not the full scope of the implemented system. The material is intended to demonstrate engineering judgment without providing a reconstruction specification for the commercial product.

## The engineering challenge

A delivery order connects customer intent, merchant operations, physical custody and financial outcomes. Each participant has a different authority over the same business process. The design challenge is to keep those responsibilities consistent when requests are retried, devices disconnect or external services respond ambiguously.

## My responsibility

My role covers architecture design, technology selection, engineering decisions, security design, and the supervision and verification of AI-assisted implementation. The platform builds on Medusa and other third-party software. My contribution is described through decisions and verification, without claiming exclusive manual authorship of the entire product.

## System context

```mermaid
flowchart LR
  C[Customer application] --> A[Application services]
  V[Partner application] --> A
  R[Courier application] --> A
  S[Support and administration] --> A
  A --> D[(Business records)]
  A <--> P[External service providers]
```

This is a conceptual view of responsibilities. It does not expose a deployment topology, API contract or implementation recipe.

## Selected decisions

| Decision | Engineering reasoning |
|---|---|
| Extend an established commerce framework | Reuse foundational commerce capabilities while reviewing how they fit product-specific policy. |
| Use a modular backend | Organize related responsibilities without prematurely introducing independent distributed services. |
| Keep authorization on the server | A valid login or a visible button is insufficient evidence of authority over a particular resource. |
| Separate order state from financial evidence | A successful interaction does not establish that an external financial effect completed. |
| Design for interrupted clients | Persisted business state must remain meaningful across retries and reconnection. |

## Technology families

TypeScript/Node.js and Medusa support the backend; React, Next.js, Vite, Ionic and Capacitor support web/mobile applications. PostgreSQL and Redis support persistence and coordination. These are standard technology choices; internal configuration, versions and integration details are outside this publication.

## Evidence and scope

A focused local review exercised **5 existing unit suites: 248 tests passed** on 4 December 2026. These results cover selected policy, ownership and financial-decision behavior. They are separate from the broader application testing reported by the project owner and do not establish complete security coverage or production readiness.

## Read further

- [Architecture overview](docs/architecture.md): product responsibilities and architectural trade-offs.
- [Security engineering](docs/security-engineering.md): authorization, financial integrity, privacy and threat-modeling reasoning.
- [Engineering decisions](docs/engineering-decisions.md): choices, costs and lessons learned.
- [Testing and reliability](docs/testing-and-reliability.md): bounded verification and limitations.
- [Project status](docs/project-status.md): released applications, onboarding and evidence categories.
- [Ownership and research](docs/ownership-and-research.md): technical responsibility and postgraduate interests.

This repository contains documentation only. Commercial source code, detailed business rules, internal security reviews and operational material remain private. Read the Markdown directly; no installation or credentials are required.

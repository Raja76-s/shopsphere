# ADR-0001: Start with a Modular Monolith

- **Status:** Accepted
- **Date:** 2026-12-21
- **Deciders:** Tech Lead, Engineering team
- **Ticket:** SHOP-1

## Context

ShopSphere is a multi-vendor marketplace with many business areas: identity, catalog,
inventory, cart, orders, payments, sellers, shipping, notifications and audit.

The team is small (one team, one repository). Requirements will change often in the
early phase. Checkout must change order, inventory and payment data consistently.

We must choose between building one deployable application or many independent services.

## Decision

We will build **one Spring Boot application (a modular monolith)** backed by **one
PostgreSQL database**, split internally into modules with strict boundaries:

`identity`, `catalog`, `inventory`, `cart`, `order`, `payment`, `seller`, `shipping`,
`notification`, `audit`.

Rules:
1. Each module owns its tables. No module reads or writes another module's tables directly.
2. Modules talk to each other only through public service interfaces (or in-process events).
3. A module's internal classes are not used by other modules.

## Consequences

**Positive**
- One build, one deployment, one pipeline: simple to run locally and in CI.
- Local ACID transactions for checkout instead of Sagas.
- One stack trace when debugging; no network failures between modules.
- Module boundaries can be refactored cheaply while the domain is still being learned.

**Negative**
- All modules scale together; a hot module (e.g. search) cannot scale on its own.
- One bad deployment can affect the whole application.
- Boundaries are kept by discipline and reviews, not by the network; they can erode.
- Larger teams would conflict more in one codebase.

## Alternatives considered

| Option | Why not now |
|---|---|
| Microservices from day 1 | Needs service discovery, distributed tracing, Sagas and many pipelines before any business value; solves org-scaling problems we don't have yet. |
| Unstructured monolith (package-by-layer only) | Fast at first, but turns into a "big ball of mud" and makes later extraction very hard. |

## Revisit when

- A module needs independent scaling or a different release cadence, or
- Multiple teams need to deploy independently.

Likely first candidates for extraction: `notification`, `payment` (planned review on Day 20).

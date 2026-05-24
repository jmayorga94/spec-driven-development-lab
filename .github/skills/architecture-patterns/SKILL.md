---
name: architecture-patterns
description: "Reference guide for architecture patterns and styles in this project. Use when evaluating whether to apply Repository, CQRS, Mediator, Domain Events, Decorator, or Specification patterns. Also covers when to choose Vertical Slice vs Clean/Onion vs Layered vs Hexagonal architecture."
---

# Architecture Patterns Reference

Use patterns only when they solve a real problem present in the codebase. Never introduce a pattern speculatively.

## Patterns — when to apply them

| Pattern | Apply when | Avoid when |
|---|---|---|
| **Repository** | You need to swap or mock data sources | There is only one data source and no tests require mocking |
| **CQRS** | Reads and writes have significantly different models or scale requirements | CRUD is sufficient; adding it just adds files |
| **Mediator (MediatR)** | You have many cross-cutting concerns (logging, validation, transactions) to apply uniformly | You have 3 endpoints — direct handler calls are simpler |
| **Domain Events** | A single action must trigger multiple independent side effects | Side effects are few and synchronous — just call them directly |
| **Decorator / Pipeline** | You need to layer behaviors (retry, caching, auth) without modifying handlers | One-off logic — add it inline instead |
| **Specification pattern** | Business query rules are complex, reused, and tested independently | Simple `Where()` clauses in a repository are readable enough |

## Architecture styles — choosing the right one

| Style | Best for | Pragmatic note |
|---|---|---|
| **Vertical Slice** | Feature-driven APIs, team autonomy, independent deployability | ✅ Default for this project |
| **Clean / Onion** | Domain-heavy apps where business rules must be isolated from infra | Overkill if the domain is simple CRUD |
| **Layered (N-Tier)** | Small teams, simple domains, low complexity | Gets painful when slices need different behaviors per layer |
| **Hexagonal (Ports & Adapters)** | Apps with multiple adapters (REST + CLI + message queue) | Only worth it if you genuinely have multiple ports |

**Pragmatic rule:** Start with Vertical Slice. Introduce Clean Architecture concepts (entities, value objects, domain services) only for the parts of the domain that are genuinely complex. Do not apply them uniformly to all slices.

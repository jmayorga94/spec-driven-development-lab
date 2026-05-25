<!--
SYNC_IMPACT_REPORT
Version Change: (template/unversioned) → 1.0.0 — initial constitution creation
Modified Principles: N/A — first write; all content new
Added Sections: Core Principles (I–V), Tech Stack, Development Workflow, Governance
Removed Sections: N/A
Templates Updated:
  ✅ .specify/memory/constitution.md — written (this file)
  ✅ .specify/templates/plan-template.md — Constitution Check gates + Technical Context defaults updated
  ✅ .specify/templates/tasks-template.md — Path Conventions updated for vertical slice structure
Follow-up TODOs: None — all fields resolved from project instruction files
-->

# Spec-Driven Development Lab Constitution

## Core Principles

### I. Vertical Slice Architecture

Every feature MUST live in its own folder under `features/<name>/`. A slice owns its
handler(s), repository interface, repository implementation, FluentValidation validator,
endpoint registration, and DTOs. No slice's handler may call another slice's handler.

Shared infrastructure is permitted in `infrastructure/` (e.g., `DbContext`, external API
clients) and `common/extensions/` (e.g., `ErrorOrExtensions.cs`). These are cross-cutting
technical concerns, not business-logic dependencies between slices.

Rationale: Slices can be built, tested, and reviewed independently. Handler-to-handler
coupling is the primary cause of cascading failures and merge conflicts in API projects.

### II. Result Pattern — No Exceptions for Expected Failures

All handler methods MUST return `ErrorOr<T>` from the `ErrorOr` NuGet package. Throwing
exceptions for business or validation failures is forbidden.

Error type → HTTP status mapping (enforced via `common/extensions/ErrorOrExtensions.cs`):
- `Error.NotFound` → 404 Not Found
- `Error.Validation` → 400 Bad Request
- `Error.Conflict` → 409 Conflict
- `Error.Forbidden` → 403 Forbidden
- `Error.Unauthorized` → 401 Unauthorized
- `Error.Failure` → 500 Internal Server Error

Endpoints call `.Match(success => Ok(...), errors => errors.ToActionResult())`. Exceptions
are reserved for unexpected infrastructure failures only.

### III. Repository Pattern — Interfaces Required

All database reads and writes in feature slices MUST go through a repository interface
defined within the same slice. Direct `DbContext` access in handlers is forbidden except
for read-only aggregation queries in summary or reporting slices.

`SaveChangesAsync` is called by the handler (transaction owner), never by the repository
implementation. All schema changes MUST be applied via EF Core migrations
(`dotnet ef migrations add <Name>`).

Rationale: Repository interfaces make unit test mocking possible and make the transaction
boundary explicit without ambiguity.

### IV. Quality Gate Chain — No Code Ships Without Review

Every feature MUST pass this full sequence before merging to `main`:

```
@planner → @architect → @tasker → @developer → @tester → @code-reviewer → @security
```

- `@architect` MUST explicitly approve architecture before any code is written.
- `@tester` writes xUnit tests after `@developer` completes the feature slice.
- `@code-reviewer` checks pattern compliance, conventions, and readability.
- `@security` reviews for OWASP Top 10 vulnerabilities.

No shortcuts. No merging without a PR that has passed the full chain.

### V. Simplicity First

Every method does one thing. Target < 20 lines per method; hard limit 40 lines. No nested
ternary operators, no chained LINQ beyond 3 operations, no reflection tricks, no premature
abstractions.

Design patterns (Repository, CQRS, Mediator, Domain Events) are introduced only when a
real problem requires them — never speculatively. MediatR is not used unless cross-cutting
concerns are numerous enough to justify the overhead.

Structured logging via `ILogger<T>` is mandatory in all handlers. Log at `Information` for
normal flow, `Warning` for recoverable issues, `Error` for exceptions (always pass the
exception object to `LogError`).

## Tech Stack

| Concern | Technology |
|---|---|
| Runtime | .NET 8 (LTS), C# |
| Web framework | ASP.NET Core (minimal API or MVC controllers) |
| Database | SQLite via `Microsoft.EntityFrameworkCore.Sqlite` |
| ORM | EF Core — migrations required for all schema changes |
| Input validation | `FluentValidation.AspNetCore` — validators live inside the feature slice |
| Error handling | `ErrorOr` NuGet package — handlers return `ErrorOr<T>` |
| API documentation | `Swashbuckle.AspNetCore` — all endpoints require `[SwaggerOperation]` and `[ProducesResponseType]` |
| Testing | xUnit + NSubstitute |
| Logging | `ILogger<T>` (Microsoft.Extensions.Logging) — structured message templates |

Only NuGet packages from Microsoft, the .NET Foundation, or established OSS projects
(1M+ downloads) are permitted. Packages from unknown individual authors are forbidden.

## Development Workflow

### Agent Pipeline

```
discover → planner → architect → tasker → developer → tester → code-reviewer → security
```

SpecKit agents handle artifact generation (`speckit.specify`, `speckit.plan`,
`speckit.tasks`) and GitHub Issue creation (`speckit.taskstoissues`). Custom quality-gate
agents (`architect`, `tester`, `code-reviewer`, `security`) enforce this constitution at
each step.

### Git Conventions

- Branch naming: `feature/<short-description>`, `fix/<short-description>`, `refactor/<short-description>`
- Commit format: Conventional Commits — e.g., `feat: add GET /api/v1/foods endpoint`
- `main` is a protected branch — all changes via PR, no direct pushes
- Delete branches after merge

### API Conventions

- Path versioning: `/api/v1/...` — breaking changes go in a new version, never in the same version
- Success envelope: `{ "data": ... }` for single and collection responses;
  paginated: `{ "data": [...], "meta": { "page", "pageSize", "total" } }`
- Error responses: RFC 7807 `ProblemDetails` — no custom error envelope
- All endpoints: decorated with `[SwaggerOperation]` and `[ProducesResponseType]` for every response code

## Governance

This constitution supersedes all other practices and informal conventions. When a conflict
exists between this document and any other source, this document takes precedence.

All amendments MUST:

1. Increment `CONSTITUTION_VERSION` per semantic versioning:
   - MAJOR: principle removed or redefined in a backward-incompatible way
   - MINOR: new principle or section added
   - PATCH: clarification, wording, or typo fix
2. Update `LAST_AMENDED_DATE`.
3. Propagate changes to affected SpecKit templates (`plan-template.md`, `spec-template.md`,
   `tasks-template.md`).
4. Be reviewed by `@architect` before taking effect.

All PRs and code reviews MUST verify compliance with all five Core Principles. Non-compliant
code is blocked from merging.

**Version**: 1.0.0 | **Ratified**: 2026-05-25 | **Last Amended**: 2026-05-25

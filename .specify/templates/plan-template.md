# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: .NET 8 (LTS), C#

**Primary Dependencies**: ASP.NET Core, EF Core + `Microsoft.EntityFrameworkCore.Sqlite`, `FluentValidation.AspNetCore`, `ErrorOr`, `Swashbuckle.AspNetCore`

**Storage**: SQLite via EF Core — migrations required for all schema changes

**Testing**: xUnit + NSubstitute

**Target Platform**: Backend REST API — no frontend

**Project Type**: web-service (ASP.NET Core REST API)

**Performance Goals**: [NEEDS CLARIFICATION — specify if known]

**Constraints**: .NET 8 LTS only; only NuGet packages from Microsoft / .NET Foundation / established OSS (1M+ downloads)

**Scale/Scope**: [NEEDS CLARIFICATION — specify if known]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Gate | Requirement | Status |
|---|---|---|
| I. Vertical Slice | Feature lives in `features/<name>/` — no cross-slice handler calls | ☐ |
| II. Result Pattern | Handlers return `ErrorOr<T>` — no exceptions for business failures | ☐ |
| III. Repository Pattern | DB access via repository interface defined in the slice | ☐ |
| IV. Quality Gate Chain | @architect approved before code; tester, reviewer, security in chain | ☐ |
| V. Simplicity | Methods < 40 lines, no premature abstractions, structured logging via `ILogger<T>` | ☐ |

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
# [REMOVE IF UNUSED] Option 1: Single project (DEFAULT)
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/

# [REMOVE IF UNUSED] Option 2: Web application (when "frontend" + "backend" detected)
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [REMOVE IF UNUSED] Option 3: Mobile + API (when "iOS/Android" detected)
api/
└── [same as backend above]

ios/ or android/
└── [platform-specific structure: feature modules, UI flows, platform tests]
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |

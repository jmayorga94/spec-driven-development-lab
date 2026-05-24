---
name: spec-template
description: "Template and rules for writing feature specs. Use when writing or reviewing a spec file. Covers user story format, Given/When/Then acceptance criteria, API contract structure, and out-of-scope/assumptions sections."
---

# Spec Template

Every spec is saved to `specs/<feature-slug>/spec.md` and must follow this structure exactly.

## Template

```markdown
# Spec: <Feature Name>

## Status
Draft | Ready for Review | Approved

## Summary
One paragraph. What this feature does and why it exists.

## Personas
Who uses this feature. Be specific — not "users", but "a nutritionist managing meal plans for clients".

## User Stories

### Story 1: <Short Title>
**As a** [persona],
**I want** [goal],
**So that** [benefit].

#### Acceptance Criteria
- [ ] Given [context], when [action], then [outcome].
- [ ] Given [context], when [action], then [outcome].

## API Contract

### Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /api/v1/<resource> | ... |
| POST | /api/v1/<resource> | ... |

### Request / Response examples

#### POST /api/v1/<resource>
**Request body:**
{
  "field": "value"
}

**Response 201:**
{
  "data": {
    "id": "uuid",
    "field": "value"
  }
}

**Error responses:**
| Status | When |
|---|---|
| 400 | Validation fails |
| 404 | Resource not found |
| 409 | Conflict (e.g. duplicate) |

## Out of scope
List what this spec explicitly does NOT cover.

## Open questions
Questions that must be answered before implementation begins.

## Assumptions
Things assumed true. If any assumption is wrong, the spec must be revisited.
```

## Rules

- **Acceptance criteria must use Given/When/Then.** Vague criteria ("it should work") are not acceptable.
- **Every error case must appear in the API contract.** If an endpoint can return 404 or 409, document it.
- **Do not invent business rules.** If a rule is unclear, add it as an open question.
- **API contracts must follow `api.instructions.md`** — path versioning (`/api/v1/`), `data` envelope, RFC 7807 for errors.
- **One spec per feature.** Do not combine unrelated features.
- **Flag every assumption explicitly.** A wrong assumption wastes a developer's time.

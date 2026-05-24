# Error Codes

Reference catalog for error types used across this project. Use when writing handlers, deciding what error to return, or reviewing error handling.

All errors use the `ErrorOr` library. Endpoints convert errors to RFC 7807 `ProblemDetails` via `.ToProblemResult()`.

---

## Error type → HTTP status mapping

| `ErrorOr` Error Type | HTTP Status | When to use |
|---|---|---|
| `Error.NotFound(...)` | `404 Not Found` | Resource does not exist by ID |
| `Error.Validation(...)` | `400 Bad Request` | Business rule violation (not input validation — use FluentValidation for that) |
| `Error.Conflict(...)` | `409 Conflict` | Duplicate resource or state conflict |
| `Error.Unauthorized(...)` | `401 Unauthorized` | Identity not verified |
| `Error.Forbidden(...)` | `403 Forbidden` | Identity verified but not permitted |
| `Error.Failure(...)` | `500 Internal Server Error` | Unexpected infrastructure failure |
| `Error.Unexpected(...)` | `500 Internal Server Error` | Should never happen — defensive case |

---

## Standard error codes

Use these exact `code` strings for consistency across the API. The `code` appears in the ProblemDetails `extensions` field.

### Meals

| Code | Type | Description |
|---|---|---|
| `meal.not_found` | `NotFound` | No meal found with the given ID |
| `meal.duplicate` | `Conflict` | A meal with the same name already exists on this date |
| `meal.invalid_date` | `Validation` | Date is in the future or outside allowed range |

### Meal items

| Code | Type | Description |
|---|---|---|
| `meal_item.not_found` | `NotFound` | No meal item found with the given ID |
| `meal_item.invalid_quantity` | `Validation` | Quantity must be greater than zero |
| `meal_item.food_not_found` | `NotFound` | Referenced food does not exist |

### Foods

| Code | Type | Description |
|---|---|---|
| `food.not_found` | `NotFound` | No food found with the given ID |
| `food.duplicate` | `Conflict` | Food with same name already exists |

### Generic

| Code | Type | Description |
|---|---|---|
| `general.not_found` | `NotFound` | Use when the domain area is not yet specific |
| `general.validation` | `Validation` | Business rule violation not tied to a specific domain |
| `general.unexpected` | `Unexpected` | Should never reach the client — log and investigate |

---

## How to define an error in a handler

```csharp
// Correct — descriptive code, human-readable description
return Error.NotFound(code: "meal.not_found", description: "No meal found with ID '{id}'.");

// Correct — conflict
return Error.Conflict(code: "meal.duplicate", description: "A meal named '{name}' already exists on {date}.");

// Wrong — generic, no code
return Error.NotFound();
```

---

## How the endpoint converts errors

Use the `errors.ToProblemResult()` extension (provided by the `ErrorOr` + Minimal API integration):

```csharp
return result.Match(
    value => Results.Ok(new GetMealResponse(value)),
    errors => errors.ToProblemResult());
```

The ProblemDetails response body will look like:

```json
{
  "type": "https://tools.ietf.org/html/rfc7807",
  "title": "Not Found",
  "status": 404,
  "detail": "No meal found with ID '3fa85f64'.",
  "extensions": {
    "errorCode": "meal.not_found"
  }
}
```

---

## Rules

- **Never throw exceptions for expected business errors** — return `Error.*` instead.
- **FluentValidation handles input errors** (empty fields, wrong format). Handlers only return business errors.
- **Do not return `Error.Failure` for not-found cases** — use `Error.NotFound`.
- **Always include a `code`** — it lets clients handle errors programmatically without parsing `detail` strings.
- **Add new codes to this catalog** when you introduce a new domain concept.

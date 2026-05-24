---
applyTo: "**/*.cs"
---

# Result Pattern (ErrorOr)

Use the `ErrorOr` NuGet package (`dotnet add package ErrorOr`) for all expected error handling. Never throw exceptions for business or validation failures.

## Core principle

Handlers return `ErrorOr<T>`. Controllers match on success or errors and map to HTTP responses. Exceptions are reserved for truly unexpected infrastructure failures only.

## Error types → HTTP status mapping

| ErrorOr type | HTTP status |
|---|---|
| `Error.NotFound` | `404 Not Found` |
| `Error.Validation` | `400 Bad Request` |
| `Error.Conflict` | `409 Conflict` |
| `Error.Forbidden` | `403 Forbidden` |
| `Error.Unauthorized` | `401 Unauthorized` |
| `Error.Failure` | `500 Internal Server Error` |

## Handler — return ErrorOr\<T\>

```csharp
// Every handler returns ErrorOr<T>, never throws for expected failures
public async Task<ErrorOr<FoodDto>> HandleAsync(GetFoodQuery query, CancellationToken ct)
{
    var food = await _repository.GetByIdAsync(query.Id, ct);

    if (food is null)
        return Error.NotFound("Food.NotFound", "No food item was found with the provided ID.");

    return food.ToDto(); // implicit success
}
```

## Controller — match and map

```csharp
var result = await _handler.HandleAsync(query, ct);

return result.Match(
    food  => Ok(new ApiResponse<FoodDto>(food)),
    errors => errors.ToActionResult()   // see extension below
);
```

## Extension method — map errors to RFC 7807 ProblemDetails

Create once in `src/Common/Extensions/ErrorOrExtensions.cs`:

```csharp
public static class ErrorOrExtensions
{
    public static IActionResult ToActionResult(this List<Error> errors)
    {
        if (errors.Count == 0)
            return new StatusCodeResult(500);

        var first = errors[0];

        var problem = new ProblemDetails
        {
            Title  = first.Description,
            Status = first.Type switch
            {
                ErrorType.NotFound     => 404,
                ErrorType.Validation   => 400,
                ErrorType.Conflict     => 409,
                ErrorType.Forbidden    => 403,
                ErrorType.Unauthorized => 401,
                _                      => 500
            },
            Type = $"https://yourapi.com/errors/{first.Code.ToLower().Replace('.', '-')}"
        };

        // Include all validation errors if more than one
        if (errors.Count > 1)
            problem.Extensions["errors"] = errors.Select(e => new { e.Code, e.Description });

        return new ObjectResult(problem) { StatusCode = problem.Status };
    }
}
```

## Multiple errors (validation)

```csharp
public async Task<ErrorOr<Created>> HandleAsync(CreateFoodCommand cmd, CancellationToken ct)
{
    var errors = new List<Error>();

    if (string.IsNullOrWhiteSpace(cmd.Name))
        errors.Add(Error.Validation("Food.NameRequired", "A name is required for the food item."));

    if (cmd.Calories < 0)
        errors.Add(Error.Validation("Food.InvalidCalories", "Calories cannot be a negative number."));

    if (errors.Count > 0)
        return errors;  // return all at once, not one by one

    // ... proceed with creation
    return Result.Created;
}
```

## Rules

- **Always use named error codes** in `"Domain.ErrorName"` format — e.g. `"Food.NotFound"`, `"Order.AlreadyConfirmed"`.
- **Error descriptions must be non-technical** — written for the API consumer, not the developer.
- **Never return `Error.Failure` for business rules** — use `NotFound`, `Conflict`, or `Validation` where applicable.
- **Never catch `ErrorOr` results and re-throw** — propagate the result up to the controller.
- **Do not use `result.Value` without checking `result.IsError` first** — always use `.Match()` or guard with `if (result.IsError)`.

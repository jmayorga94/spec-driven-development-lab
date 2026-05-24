---
applyTo: "**/*.cs"
---

# REST API Conventions

## 1. Versioning

Use path-based versioning. All endpoints must include the version in the URL.

```
/api/v1/foods
/api/v2/foods   ← breaking changes go in a new version, never modify existing
```

## 2. Documentation

Every endpoint must be decorated with Swagger/OpenAPI attributes so any user — technical or not — can understand what it does.

```csharp
/// <summary>
/// Search for foods by name.
/// Returns a paginated list of matching foods with their nutritional information.
/// </summary>
[HttpGet]
[ProducesResponseType(typeof(PagedResponse<FoodDto>), StatusCodes.Status200OK)]
[ProducesResponseType(typeof(ProblemDetails), StatusCodes.Status400BadRequest)]
[SwaggerOperation(
    Summary = "Search foods",
    Description = "Returns foods that match the search term. Results are sorted by relevance. Use 'page' and 'pageSize' to navigate through large result sets.")]
public async Task<IActionResult> SearchFoods(
    [FromQuery, SwaggerParameter("The word or phrase to search for. Example: 'chicken breast' or 'apple'", Required = true)]
    string q,
    [FromQuery, SwaggerParameter("Page number, starting at 1. Default: 1")]
    int page = 1,
    [FromQuery, SwaggerParameter("Number of results per page. Min: 1, Max: 100. Default: 10")]
    int pageSize = 10)
```

- Required parameters must be marked `Required = true` in `SwaggerParameter`.
- Include at least one realistic example value in every parameter description.
- Descriptions must be written for non-technical users — avoid jargon like "entity", "payload", or "hydrate".

## 3. Response Contracts

Use consistent envelope shapes for all responses.

### Single resource
```json
{
  "data": {
    "id": "123",
    "name": "Chicken Breast",
    "calories": 165
  }
}
```

### Collection (non-paginated)
```json
{
  "data": [
    { "id": "1", "name": "Protein" },
    { "id": "2", "name": "Carbohydrates" }
  ]
}
```

### Paginated collection
```json
{
  "data": [
    { "id": "1", "title": "Chicken Breast" }
  ],
  "meta": {
    "page": 1,
    "pageSize": 10,
    "total": 45
  }
}
```

### C# response wrappers

```csharp
public record ApiResponse<T>(T Data);

public record PagedResponse<T>(
    IEnumerable<T> Data,
    PageMeta Meta);

public record PageMeta(int Page, int PageSize, int Total);
```

## 4. Pagination

All list endpoints must return paginated results. Never return the full database contents.

- Use **offset/page-based** pagination: `page` (1-based) and `pageSize`.
- Default `pageSize`: 10. Maximum: 100.
- Always include `meta.total` so clients can calculate the total number of pages.
- Reject requests where `pageSize > 100` with `400 Bad Request`.

```csharp
// Offset calculation
var skip = (page - 1) * pageSize;
var items = await query.Skip(skip).Take(pageSize).ToListAsync();
var total = await query.CountAsync();
```

## 5. HTTP Status Codes

Return the status code that accurately describes what happened. Do not always return `200`.

| Scenario | Status |
|---|---|
| Resource returned | `200 OK` |
| Resource created | `201 Created` + `Location` header |
| No content to return | `204 No Content` |
| Validation failed | `400 Bad Request` |
| Not authenticated | `401 Unauthorized` |
| Authenticated but forbidden | `403 Forbidden` |
| Resource not found | `404 Not Found` |
| Conflict (duplicate, state) | `409 Conflict` |
| Unexpected server error | `500 Internal Server Error` |

## 6. Error Responses (RFC 7807)

All errors must follow [RFC 7807 Problem Details](https://datatracker.ietf.org/doc/html/rfc7807).

```json
{
  "type": "https://yourapi.com/errors/validation-failed",
  "title": "One or more fields are invalid.",
  "detail": "The value provided for 'pageSize' must be between 1 and 100.",
  "instance": "/api/v1/foods?pageSize=999",
  "status": 400
}
```

- `title`: Short, human-readable. Written for any user, not just developers.
- `detail`: Explains what went wrong and how to fix it.
- `instance`: The request path that triggered the error.
- In **Development** environment only, include a `debugInfo` extension field with stack trace and inner exception. Never in Production.

```csharp
// In Program.cs
app.UseExceptionHandler(builder => builder.Run(async context =>
{
    var problem = new ProblemDetails
    {
        Title = "An unexpected error occurred.",
        Detail = "Please try again. If the problem persists, contact support.",
        Status = 500,
        Instance = context.Request.Path
    };

    if (app.Environment.IsDevelopment())
    {
        var ex = context.Features.Get<IExceptionHandlerFeature>()?.Error;
        problem.Extensions["debugInfo"] = ex?.ToString();
    }

    context.Response.StatusCode = 500;
    await context.Response.WriteAsJsonAsync(problem);
}));
```

# Vertical Slice Anatomy

Reference guide for what a complete feature slice looks like in this project. Use when building a new feature or reviewing an existing one.

---

## Folder structure

Every feature lives entirely inside `features/<feature-name>/`. Nothing leaks out.

```
src/MealNutrition.Api/
  features/
    create-meal/
      CreateMealCommand.cs        ← request model (record)
      CreateMealCommandValidator.cs
      CreateMealHandler.cs        ← business logic
      CreateMealEndpoint.cs       ← HTTP mapping only
      CreateMealResponse.cs       ← response model (record)
```

No `Controllers/`, no `Services/`, no `Models/` folders at the root level. Each slice is self-contained.

---

## File responsibilities

### Request model (`CreateMealCommand.cs`)
A plain record. No logic, no annotations.

```csharp
public record CreateMealCommand(string Name, DateOnly Date);
```

### Validator (`CreateMealCommandValidator.cs`)
FluentValidation only. Runs at the request boundary before the handler is called.

```csharp
public class CreateMealCommandValidator : AbstractValidator<CreateMealCommand>
{
    public CreateMealCommandValidator()
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(100);
        RuleFor(x => x.Date).NotEmpty();
    }
}
```

### Handler (`CreateMealHandler.cs`)
All business logic lives here. Returns `ErrorOr<T>`. No HTTP knowledge.

```csharp
public class CreateMealHandler
{
    private readonly IMealRepository _repository;

    public CreateMealHandler(IMealRepository repository)
    {
        _repository = repository;
    }

    public async Task<ErrorOr<Guid>> Handle(CreateMealCommand command, CancellationToken ct)
    {
        var meal = new Meal(Guid.NewGuid(), command.Name, command.Date);
        await _repository.AddAsync(meal, ct);
        return meal.Id;
    }
}
```

### Endpoint (`CreateMealEndpoint.cs`)
Maps HTTP → command, calls handler, maps result → HTTP response. No logic.

```csharp
public static class CreateMealEndpoint
{
    public static void Map(IEndpointRouteBuilder app)
    {
        app.MapPost("/api/v1/meals", async (
            CreateMealCommand command,
            CreateMealHandler handler,
            CancellationToken ct) =>
        {
            var result = await handler.Handle(command, ct);
            return result.Match(
                id => Results.Created($"/api/v1/meals/{id}", new CreateMealResponse(id)),
                errors => errors.ToProblemResult());
        })
        .WithName("CreateMeal")
        .WithTags("Meals")
        .Produces<CreateMealResponse>(StatusCodes.Status201Created)
        .ProducesValidationProblem()
        .WithOpenApi();
    }
}
```

### Response model (`CreateMealResponse.cs`)
A plain record. Shaped for the API consumer.

```csharp
public record CreateMealResponse(Guid Id);
```

---

## Registration

Register the endpoint in `Program.cs` (or a dedicated `FeatureExtensions.cs`):

```csharp
app.MapGroup("").MapCreateMeal(); // or inline: CreateMealEndpoint.Map(app);
```

Register the handler in DI:

```csharp
builder.Services.AddScoped<CreateMealHandler>();
builder.Services.AddValidatorsFromAssemblyContaining<Program>(); // picks up all validators
```

---

## Rules

- **No cross-slice imports.** A feature may not import types from another feature's folder.
- **Handler owns all business logic.** The endpoint does zero logic — it only translates HTTP ↔ domain.
- **Validator is the only place for input rules.** Do not re-validate inside the handler.
- **Handler never touches `HttpContext`.** Keep it testable without an HTTP host.
- **Response models are not domain entities.** Never return an `EF Core` entity directly.
- **One slice = one user action.** `CreateMeal`, `UpdateMeal`, `DeleteMeal` are three separate slices, not one `MealController`.

---

## Checklist for a complete slice

- [ ] Request record defined
- [ ] FluentValidation validator registered
- [ ] Handler returns `ErrorOr<T>`
- [ ] Endpoint maps to correct HTTP verb, route, and version
- [ ] Response record defined (no domain entity leaked)
- [ ] Endpoint registered in `Program.cs`
- [ ] Handler registered in DI
- [ ] Unit test for handler (happy path + error path)
- [ ] Unit test for validator (empty, boundary, invalid)
- [ ] Integration test for endpoint (201/400/404 as applicable)

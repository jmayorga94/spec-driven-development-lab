# Testing Patterns

Reference guide for writing tests in this project. Use when writing unit or integration tests.

---

## Test project structure

```
tests/
  MealNutrition.UnitTests/
    features/
      <feature-name>/
        <FeatureName>HandlerTests.cs
        <FeatureName>ValidatorTests.cs
  MealNutrition.IntegrationTests/
    features/
      <feature-name>/
        <FeatureName>EndpointTests.cs
```

---

## Unit tests

Use xUnit. Mock dependencies with **NSubstitute**.

```csharp
public class CreateMealHandlerTests
{
    private readonly IMealRepository _repository;
    private readonly CreateMealHandler _handler;

    public CreateMealHandlerTests()
    {
        _repository = Substitute.For<IMealRepository>();
        _handler = new CreateMealHandler(_repository);
    }

    [Fact]
    public async Task Handle_WhenMealIsValid_ReturnsMealId()
    {
        // Arrange
        var command = new CreateMealCommand("Lunch", DateOnly.FromDateTime(DateTime.UtcNow));
        _repository.AddAsync(Arg.Any<Meal>()).Returns(Task.CompletedTask);

        // Act
        var result = await _handler.Handle(command, CancellationToken.None);

        // Assert
        result.IsError.Should().BeFalse();
        result.Value.Should().NotBeEmpty();
    }
}
```

**Rules:**
- One `[Fact]` per behavior, not per method
- Name tests as `Method_WhenCondition_ExpectedOutcome`
- Use `FluentAssertions` for assertions (`result.Should().Be(...)`)
- Never test implementation details — test observable behavior
- Mock only direct dependencies of the unit under test

---

## Integration tests

Use `WebApplicationFactory<T>` to spin up the real app in-memory.

```csharp
public class CreateMealEndpointTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public CreateMealEndpointTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Replace real DB with in-memory or test DB
                var descriptor = services.SingleOrDefault(
                    d => d.ServiceType == typeof(DbContextOptions<AppDbContext>));
                if (descriptor != null)
                    services.Remove(descriptor);

                services.AddDbContext<AppDbContext>(options =>
                    options.UseInMemoryDatabase("TestDb"));
            });
        }).CreateClient();
    }

    [Fact]
    public async Task POST_CreateMeal_Returns201WithLocation()
    {
        // Arrange
        var request = new { name = "Lunch", date = "2026-05-24" };

        // Act
        var response = await _client.PostAsJsonAsync("/api/v1/meals", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);
        response.Headers.Location.Should().NotBeNull();
    }
}
```

**Rules:**
- Each test class gets its own `WebApplicationFactory` via `IClassFixture`
- Always replace the real database with in-memory or a dedicated test database
- Test the full HTTP round-trip: status code, response body, headers
- Do not mock repositories in integration tests — that defeats the purpose

---

## Validator tests

Test FluentValidation validators directly — no handler involved.

```csharp
public class CreateMealCommandValidatorTests
{
    private readonly CreateMealCommandValidator _validator = new();

    [Theory]
    [InlineData("")]
    [InlineData(null)]
    [InlineData("   ")]
    public async Task Validate_WhenNameIsEmpty_ReturnsError(string name)
    {
        var command = new CreateMealCommand(name, DateOnly.FromDateTime(DateTime.UtcNow));
        var result = await _validator.ValidateAsync(command);
        result.IsValid.Should().BeFalse();
        result.Errors.Should().Contain(e => e.PropertyName == "Name");
    }
}
```

---

## Edge cases to always cover

For every feature, write tests for:

| Case | What to test |
|---|---|
| Happy path | Valid input returns expected result |
| Not found | Returns `404` with ProblemDetails |
| Validation failure | Returns `400` with field-level errors |
| Duplicate / conflict | Returns `409` if applicable |
| Empty collection | Returns `200` with empty array, not `404` |
| Boundary values | Min/max lengths, zero quantities, etc. |

---

## Packages

| Package | Purpose |
|---|---|
| `xunit` | Test runner |
| `xunit.runner.visualstudio` | VS Test Explorer integration |
| `NSubstitute` | Mocking |
| `FluentAssertions` | Readable assertions |
| `Microsoft.AspNetCore.Mvc.Testing` | `WebApplicationFactory` |
| `Microsoft.EntityFrameworkCore.InMemory` | In-memory DB for integration tests |

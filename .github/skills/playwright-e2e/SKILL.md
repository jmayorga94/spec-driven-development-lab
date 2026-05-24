# Playwright E2E Testing

Reference guide for writing end-to-end API tests with Playwright in this project. Use when writing tests that must hit a real running server (auth flows, real network stack, deployment smoke tests).

Use `WebApplicationFactory` (see `testing-patterns`) for fast in-process integration tests. Use Playwright when you need a real HTTP server with a real port.

---

## When to use Playwright vs WebApplicationFactory

| Scenario | Use |
|---|---|
| Business logic tests, happy path + errors | `WebApplicationFactory` |
| Auth header / JWT flow tests | Playwright |
| Testing real serialization / content-type negotiation | Playwright |
| Smoke tests against a deployed environment | Playwright |
| Tests that must survive across process restarts | Playwright |
| Speed matters (CI unit stage) | `WebApplicationFactory` |

---

## Required packages

Add to the test project (`MealNutrition.E2ETests`):

```xml
<PackageReference Include="Microsoft.Playwright" Version="1.*" />
<PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" Version="8.*" />
```

After adding, install browser binaries once:

```bash
dotnet build
pwsh bin/Debug/net8.0/playwright.ps1 install chromium
```

For API-only projects, browser binaries are not used — Playwright's `APIRequestContext` makes HTTP calls directly. You still need to run the install step.

---

## Project structure

```
tests/
  MealNutrition.E2ETests/
    setup/
      PlaywrightFixture.cs      ← starts real server, creates APIRequestContext
    features/
      create-meal/
        CreateMealE2ETests.cs
```

---

## Server fixture

Start the real app in-process using `WebApplicationFactory`, but bind it to a real port so Playwright can connect over HTTP.

```csharp
// setup/PlaywrightFixture.cs
public class PlaywrightFixture : IAsyncLifetime
{
    private WebApplicationFactory<Program> _factory = null!;
    private IPlaywright _playwright = null!;
    private IAPIRequestContext _request = null!;

    public IAPIRequestContext Request => _request;

    public async Task InitializeAsync()
    {
        _factory = new WebApplicationFactory<Program>()
            .WithWebHostBuilder(builder =>
            {
                builder.UseUrls("http://127.0.0.1:0"); // OS assigns a free port
                builder.ConfigureServices(services =>
                {
                    // Replace real DB with test DB
                    var descriptor = services.SingleOrDefault(
                        d => d.ServiceType == typeof(DbContextOptions<AppDbContext>));
                    if (descriptor != null)
                        services.Remove(descriptor);

                    services.AddDbContext<AppDbContext>(options =>
                        options.UseInMemoryDatabase("E2ETestDb"));
                });
            });

        var server = _factory.Server;
        var baseUrl = server.BaseAddress.ToString();

        _playwright = await Playwright.CreateAsync();
        _request = await _playwright.APIRequest.NewContextAsync(new()
        {
            BaseURL = baseUrl,
            ExtraHTTPHeaders = new Dictionary<string, string>
            {
                ["Accept"] = "application/json"
            }
        });
    }

    public async Task DisposeAsync()
    {
        await _request.DisposeAsync();
        _playwright.Dispose();
        await _factory.DisposeAsync();
    }
}
```

---

## Writing a test

```csharp
// features/create-meal/CreateMealE2ETests.cs
public class CreateMealE2ETests : IClassFixture<PlaywrightFixture>
{
    private readonly IAPIRequestContext _request;

    public CreateMealE2ETests(PlaywrightFixture fixture)
    {
        _request = fixture.Request;
    }

    [Fact]
    public async Task POST_CreateMeal_Returns201WithLocationHeader()
    {
        var response = await _request.PostAsync("/api/v1/meals", new APIRequestContextOptions
        {
            DataObject = new { name = "Lunch", date = "2026-05-24" }
        });

        response.Status.Should().Be(201);
        response.Headers["location"].Should().StartWith("/api/v1/meals/");
    }

    [Fact]
    public async Task POST_CreateMeal_WhenNameMissing_Returns400WithProblemDetails()
    {
        var response = await _request.PostAsync("/api/v1/meals", new APIRequestContextOptions
        {
            DataObject = new { date = "2026-05-24" }
        });

        response.Status.Should().Be(400);

        var body = await response.JsonAsync();
        body.Value.GetProperty("title").GetString().Should().Be("Bad Request");
    }

    [Fact]
    public async Task GET_Meal_WhenNotFound_Returns404WithProblemDetails()
    {
        var id = Guid.NewGuid();

        var response = await _request.GetAsync($"/api/v1/meals/{id}");

        response.Status.Should().Be(404);

        var body = await response.JsonAsync();
        body.Value.GetProperty("extensions")
            .GetProperty("errorCode")
            .GetString()
            .Should().Be("meal.not_found");
    }
}
```

---

## Testing with authentication

When JWT auth is added, set the bearer token on the context:

```csharp
_request = await _playwright.APIRequest.NewContextAsync(new()
{
    BaseURL = baseUrl,
    ExtraHTTPHeaders = new Dictionary<string, string>
    {
        ["Authorization"] = $"Bearer {token}",
        ["Accept"] = "application/json"
    }
});
```

Or override per-request:

```csharp
var response = await _request.GetAsync("/api/v1/meals", new APIRequestContextOptions
{
    Headers = new Dictionary<string, string>
    {
        ["Authorization"] = "Bearer " + TestTokens.AdminToken
    }
});
```

---

## Running against a deployed environment

Point the fixture at a real URL instead of starting a local server:

```csharp
_request = await _playwright.APIRequest.NewContextAsync(new()
{
    BaseURL = Environment.GetEnvironmentVariable("E2E_BASE_URL") ?? "http://localhost:5000"
});
```

Then in CI:

```bash
E2E_BASE_URL=https://staging.mealnutrition.com dotnet test --filter "Category=E2E"
```

Tag E2E tests so they can be filtered separately from unit/integration tests:

```csharp
[Fact]
[Trait("Category", "E2E")]
public async Task ...
```

---

## Rules

- **Never share state between tests** — each test should seed its own data or work with a clean DB.
- **Do not use Playwright for unit-level logic** — `WebApplicationFactory` is faster and sufficient.
- **Assert the full ProblemDetails shape** on error responses, not just the status code.
- **Keep the fixture lightweight** — don't add per-test setup to `PlaywrightFixture`; use `IAsyncLifetime` on the test class itself for per-test seeding.
- **E2E tests live in a separate project** (`MealNutrition.E2ETests`) — they have a longer run time and should be in a separate CI stage.

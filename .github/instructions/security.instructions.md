---
applyTo: "**/*.cs"
---

# Security

## Input Validation
- Validate all incoming request models using Data Annotations or FluentValidation — reject invalid input with `400 Bad Request` before it reaches the service layer.
- Never trust client-supplied values without type and range checks.

```csharp
// ✅ FluentValidation rule in the feature slice
public class CreateOrderValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderValidator()
    {
        RuleFor(x => x.Quantity).InclusiveBetween(1, 1000);
        RuleFor(x => x.ProductId).NotEmpty();
    }
}
```

## SQL Injection
- Always use EF Core parameterized queries. Never interpolate user input into raw SQL strings.
- If raw SQL is needed, use `FromSqlRaw` with explicit parameters only.

```csharp
// ✅ Safe — EF Core parameterizes automatically
var result = await _db.Products.Where(p => p.Name == name).ToListAsync();

// ✅ Safe raw SQL
var result = await _db.Products.FromSqlRaw("SELECT * FROM Products WHERE Name = {0}", name).ToListAsync();

// ❌ Never interpolate
var result = await _db.Products.FromSqlRaw($"SELECT * FROM Products WHERE Name = '{name}'").ToListAsync();
```

## CORS
- Configure CORS explicitly in `Program.cs` — do not use `AllowAnyOrigin` in production.
- Restrict allowed origins via configuration (`appsettings.json`), not hardcoded strings.

```csharp
// ✅ Origins from config
builder.Services.AddCors(options =>
    options.AddPolicy("Default", policy =>
        policy.WithOrigins(builder.Configuration.GetSection("Cors:AllowedOrigins").Get<string[]>()!)
              .AllowAnyHeader()
              .AllowAnyMethod()));

// ❌ Never in production
policy.AllowAnyOrigin();
```

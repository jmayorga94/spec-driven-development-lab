---
applyTo: "**/*.cs"
---

# Logging

- Use `ILogger<T>` (injected via constructor) — never `Console.WriteLine`.
- Use structured logging with message templates: `_logger.LogInformation("Processing {EntityId}", id)`.
- Log levels: `Information` for normal flow, `Warning` for recoverable issues, `Error` for exceptions.
- Always pass the exception object to `LogError`: `_logger.LogError(ex, "Failed to ...")`.
- Do **not** log sensitive data (user input, tokens, passwords).

## Examples

```csharp
// ✅ Structured log — queryable in Kibana / Azure Monitor
_logger.LogInformation("Order {OrderId} confirmed for user {UserId}", order.Id, userId);

// ✅ Warning for recoverable state
_logger.LogWarning("Downstream service {Service} returned {StatusCode}. Retrying.", "PaymentGateway", response.StatusCode);

// ✅ Error with exception object
_logger.LogError(ex, "Failed to process order {OrderId}", order.Id);

// ❌ Never log sensitive fields
_logger.LogInformation("User logged in with password {Password}", request.Password);
```

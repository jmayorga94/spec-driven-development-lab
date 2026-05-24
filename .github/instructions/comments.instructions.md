---
applyTo: "**/*.cs"
---

# Code Comments

- Do **not** add comments to self-explanatory code.
- Add inline comments only for non-obvious logic, algorithms, or business rule exceptions.
- Use `// TODO:` for known gaps; never leave dead code commented out — delete it.
- XML doc comments (`/// <summary>`) are required only on public controllers and public service interfaces.

## Examples

```csharp
// ✅ Inline comment only where logic is non-obvious
// Retry window resets after 24h per compliance policy SLA-42
var cutoff = DateTime.UtcNow.AddHours(-24);

// ❌ Avoid — this is noise
// Set cutoff to 24 hours ago
var cutoff = DateTime.UtcNow.AddHours(-24);

// ✅ XML doc on public service interface
/// <summary>
/// Calculates the total and returns a breakdown by category.
/// </summary>
/// <param name="items">Non-empty list of line items.</param>
/// <returns>Aggregated result; never null.</returns>
Task<SummaryResult> CalculateAsync(IEnumerable<LineItem> items);
```

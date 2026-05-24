---
applyTo: "**/*.cs"
---

# Data Access (EF Core)

- Use EF Core as the ORM — all data access goes through a `DbContext`, never raw ADO.NET.
- Follow the repository pattern: define an interface (e.g. `IRepository<T>`) and a concrete EF implementation.
- Use `async`/`await` for all database calls (`ToListAsync`, `FirstOrDefaultAsync`, `SaveChangesAsync`).
- Do not call `SaveChangesAsync` inside repositories — let the service/handler control the transaction boundary.
- Use migrations for all schema changes (`dotnet ef migrations add <Name>`).

## Examples

```csharp
// ✅ Repository interface
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(Guid id, CancellationToken ct = default);
    Task AddAsync(Order order, CancellationToken ct = default);
}

// ✅ EF Core implementation — no SaveChangesAsync here
public class OrderRepository(AppDbContext db) : IOrderRepository
{
    public Task<Order?> GetByIdAsync(Guid id, CancellationToken ct)
        => db.Orders.FirstOrDefaultAsync(o => o.Id == id, ct);

    public async Task AddAsync(Order order, CancellationToken ct)
        => await db.Orders.AddAsync(order, ct);
}

// ✅ Service controls the transaction
public async Task HandleAsync(CreateOrderCommand cmd, CancellationToken ct)
{
    var order = Order.Create(cmd);
    await _repository.AddAsync(order, ct);
    await _db.SaveChangesAsync(ct); // ← transaction boundary here
}
```

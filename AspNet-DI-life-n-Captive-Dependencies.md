# DI Lifetimes and Captive Dependencies in ASP.NET Core

## 1. The three lifetimes

When you register a service, you tell the DI container how long each instance should live.

```csharp
builder.Services.AddTransient<IMyService, MyService>();
builder.Services.AddScoped<IMyService, MyService>();
builder.Services.AddSingleton<IMyService, MyService>();
```

| Lifetime | When a new instance is created | Analogy |
|---|---|---|
| **Transient** | Every time something asks for it | A paper cup: new one for every drink |
| **Scoped** | Once per HTTP request (per scope) | A restaurant table: yours for the whole visit |
| **Singleton** | Once for the whole app lifetime | The restaurant building: everyone shares it |

### Example: seeing the difference

```csharp
public class Counter
{
    public Guid Id { get; } = Guid.NewGuid();
}

builder.Services.AddTransient<TransientCounter>();
builder.Services.AddScoped<ScopedCounter>();
builder.Services.AddSingleton<SingletonCounter>();

public class TransientCounter : Counter { }
public class ScopedCounter : Counter { }
public class SingletonCounter : Counter { }

app.MapGet("/ids", (
    TransientCounter t1, TransientCounter t2,
    ScopedCounter s1, ScopedCounter s2,
    SingletonCounter g1, SingletonCounter g2) => new
{
    Transient = $"{t1.Id} | {t2.Id}",   // DIFFERENT, even in the same request
    Scoped    = $"{s1.Id} | {s2.Id}",   // SAME within a request, new on the next request
    Singleton = $"{g1.Id} | {g2.Id}"    // SAME forever, across all requests
});
```

If you call `/ids` twice:

- **Transient:** you get 4 different GUIDs in total.
- **Scoped:** the GUIDs match within each call, but the second call gets a new one.
- **Singleton:** the same GUID every time, for as long as the app runs.

### Which one to use

- **Transient:** lightweight, stateless helpers such as formatters, validators and mappers.
- **Scoped:** anything tied to one request. The classic case is `DbContext`, which `AddDbContext` registers as scoped by default. Others are the current user context and a unit of work.
- **Singleton:** expensive or shared things that are thread-safe, such as configuration, caches (`IMemoryCache`), `HttpClient` factories and loggers.

---

## 2. Captive dependencies

**Rule:** a service must not depend on a service with a **shorter** lifetime.

```
Singleton  →  can safely use: Singleton
Scoped     →  can safely use: Scoped, Singleton
Transient  →  can safely use: Transient, Scoped, Singleton
```

A **captive dependency** is what happens when a longer-lived service holds a shorter-lived one. The short-lived service gets "captured" and lives as long as its holder, which it was never designed to do.

### The bug in action

```csharp
builder.Services.AddDbContext<AppDbContext>();          // Scoped
builder.Services.AddSingleton<ReportService>();         // Singleton ❌

public class ReportService
{
    private readonly AppDbContext _db;   // captured!

    public ReportService(AppDbContext db) => _db = db;

    public List<Order> GetOrders() => _db.Orders.ToList();
}
```

Here's what happens:

1. On the first request, the container creates `ReportService` once and gives it the `AppDbContext` from **request #1's scope**.
2. Request #1 ends, and that `DbContext` gets **disposed**.
3. On request #2, the same singleton still holds the old `DbContext`, so you get `ObjectDisposedException`.
4. Even if it isn't disposed yet, many requests now share one `DbContext` at the same time. `DbContext` is **not thread-safe**, so you get random concurrency errors and stale cached data.

### A quieter version of the same bug

```csharp
builder.Services.AddTransient<GuidProvider>();       // expects a fresh one each time
builder.Services.AddSingleton<MyCache>();

public class MyCache
{
    public MyCache(GuidProvider p) { ... }  // the transient is now effectively a singleton
}
```

Nothing crashes here. You just silently get one instance where you expected many. That's dangerous if the transient holds per-use state.

---

## 3. How ASP.NET Core protects you

In the **Development** environment, scope validation is on by default. For the `ReportService` example you get an error at startup or at first resolve:

```
System.InvalidOperationException: Cannot consume scoped service 'AppDbContext'
from singleton 'ReportService'.
```

You can turn it on everywhere:

```csharp
builder.Host.UseDefaultServiceProvider(options =>
{
    options.ValidateScopes = true;    // catch Scoped-inside-Singleton
    options.ValidateOnBuild = true;   // check all registrations at startup
});
```

⚠️ This check only catches **scoped inside singleton**. It does **not** catch **transient inside singleton**, so you have to watch for that yourself.

---

## 4. How to fix a captive dependency

### Fix A: make the lifetimes match (simplest)

```csharp
builder.Services.AddScoped<ReportService>();   // ✅ now scoped like DbContext
```

### Fix B: if it really must be a singleton, create a scope when needed

This is common in `BackgroundService` and hosted services, which are always singletons.

```csharp
public class ReportService
{
    private readonly IServiceScopeFactory _scopeFactory;

    public ReportService(IServiceScopeFactory scopeFactory) => _scopeFactory = scopeFactory;

    public List<Order> GetOrders()
    {
        using var scope = _scopeFactory.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        return db.Orders.ToList();
    }   // scope disposed → DbContext disposed properly
}
```

A real background worker follows the same pattern:

```csharp
public class CleanupWorker : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    public CleanupWorker(IServiceScopeFactory f) => _scopeFactory = f;

    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            using (var scope = _scopeFactory.CreateScope())
            {
                var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
                // do work with a fresh DbContext
                await db.SaveChangesAsync(ct);
            }
            await Task.Delay(TimeSpan.FromMinutes(5), ct);
        }
    }
}
```

### Fix C: use a factory for things like DbContext

```csharp
builder.Services.AddDbContextFactory<AppDbContext>();   // the factory is safe to inject into singletons

public class ReportService(IDbContextFactory<AppDbContext> factory)
{
    public List<Order> GetOrders()
    {
        using var db = factory.CreateDbContext();
        return db.Orders.ToList();
    }
}
```

---

## 5. Cheat sheet

- **Transient** is new every time, **Scoped** is one per request, **Singleton** is one forever.
- Never inject a **shorter-lived** service into a **longer-lived** one. That's a captive dependency.
- The usual mistake is a **singleton holding a `DbContext`**. It leads to disposed objects, thread-safety bugs and stale data.
- ASP.NET Core catches scoped-in-singleton during development, but not transient-in-singleton.
- To fix it, match the lifetimes, or use `IServiceScopeFactory` or `IDbContextFactory` inside singletons and background services.

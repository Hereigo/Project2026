# ASP.NET Core Middleware Pipeline Order

## The core idea

A **middleware** is a piece of code that every HTTP request passes through. You chain them together, and that chain is the **pipeline**.

Think of it as **nested layers**, like an onion:

```
Request  ──►  [ A ──► [ B ──► [ C ──► Endpoint ] ] ]
Response ◄──  [ A ◄── [ B ◄── [ C ◄──          ] ] ]
```

- The request goes **in** through the middlewares **in the order you registered them**.
- The response comes back **out** in **reverse order**.
- Any middleware can **short-circuit**, which means it returns a response itself and doesn't call the next one.

---

## Example 1: Seeing the order

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Use(async (context, next) =>
{
    Console.WriteLine("A: before");
    await next();                 // pass to the next middleware
    Console.WriteLine("A: after");
});

app.Use(async (context, next) =>
{
    Console.WriteLine("B: before");
    await next();
    Console.WriteLine("B: after");
});

app.Run(async context =>
{
    Console.WriteLine("C: endpoint");
    await context.Response.WriteAsync("Hello!");
});

app.Run();
```

**Output for one request:**
```
A: before
B: before
C: endpoint
B: after
A: after
```

👉 Code **before** `await next()` runs on the way in. Code **after** it runs on the way out.

---

## Example 2: Short-circuiting

```csharp
app.Use(async (context, next) =>
{
    if (!context.Request.Headers.ContainsKey("X-Api-Key"))
    {
        context.Response.StatusCode = 401;
        await context.Response.WriteAsync("No API key");
        return;                   // ❌ next() NOT called, so the pipeline stops here
    }
    await next();
});

app.Run(async ctx => await ctx.Response.WriteAsync("Secret data"));
```

A request without the header never reaches the endpoint.

---

## The three building blocks

| Method | What it does | Calls next? |
|---|---|---|
| `app.Use(...)` | A normal middleware | Optional |
| `app.Run(...)` | A **terminal** middleware that ends the pipeline | Never |
| `app.Map("/path", ...)` | Branches the pipeline by path | Starts its own branch |

```csharp
app.Map("/health", branch =>
{
    branch.Run(async ctx => await ctx.Response.WriteAsync("OK"));
});
// /health is handled by the branch. Everything else continues below.
```

⚠️ Anything registered **after** `app.Run(...)` never executes.

---

## Example 3: Why order matters (the real-world pipeline)

This is the recommended order for a typical app:

```csharp
var app = builder.Build();

app.UseExceptionHandler("/error");  // 1. Outermost, so it catches exceptions from everything below
app.UseHsts();
app.UseHttpsRedirection();          // 2. Redirect HTTP → HTTPS early
app.UseStaticFiles();               // 3. Serve css/js/images and short-circuit (no auth needed)
app.UseRouting();                   // 4. Decide WHICH endpoint matches
app.UseCors();                      // 5. CORS needs routing info
app.UseAuthentication();            // 6. WHO are you?
app.UseAuthorization();             // 7. ARE YOU ALLOWED? (needs the identity from step 6)
app.MapControllers();               // 8. Execute the endpoint

app.Run();
```

### What breaks if the order is wrong

| Mistake | Result |
|---|---|
| `UseAuthorization()` **before** `UseAuthentication()` | The user is always anonymous, so you get 401/403 everywhere |
| `UseExceptionHandler()` placed **last** | Exceptions thrown earlier in the pipeline aren't caught |
| `UseStaticFiles()` **after** auth | Every CSS/JS file goes through auth checks, which is slow or gets blocked |
| `UseCors()` **after** `UseAuthorization()` | Preflight `OPTIONS` requests fail |
| Middleware registered after `app.Run(...)` | It never runs |

---

## Example 4: A custom middleware class (the production style)

```csharp
public class TimingMiddleware
{
    private readonly RequestDelegate _next;
    public TimingMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context)
    {
        var sw = Stopwatch.StartNew();
        await _next(context);                       // run the rest of the pipeline
        sw.Stop();
        Console.WriteLine($"{context.Request.Path} took {sw.ElapsedMilliseconds} ms");
    }
}

// Register it near the top so it measures everything below it
app.UseMiddleware<TimingMiddleware>();
```

Because it's registered early, the timing includes every middleware after it plus the endpoint. Register it later and it measures less.

---

## Mental model in one sentence

> **Registration order = request order; the response unwinds in reverse; and each middleware only "sees" what the middlewares before it have already done.**

That's why authentication must come before authorization (authorization needs the user that authentication set), and why the exception handler goes first (it wraps everyone else).

---

Your repo has other C# topic notes (like `IDisposable.md` and `GC-LOH.md`). I can save this as `Middleware-Pipeline.md` in the same style if you'd like.

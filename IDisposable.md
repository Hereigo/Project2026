# IDisposable / IAsyncDisposable in C#, simply explained

## The problem

The .NET **Garbage Collector (GC)** frees **memory** on its own, but you can't predict when it will run. Some objects hold things that are **not memory**:

- open files
- database connections
- network sockets
- OS handles, timers, locks

These need to be released **right away and in a known order**, not whenever the GC gets around to it. If you leave a file open, nobody else can write to it. If you leak database connections, the connection pool runs out.

**`IDisposable` is a contract that says: "I hold something important. Call `Dispose()` when you're done with me."**

```csharp
public interface IDisposable
{
    void Dispose();
}
```

---

## Example 1: Using a built-in disposable

```csharp
// ❌ Bad: if an exception happens, the file stays open
var reader = new StreamReader("data.txt");
string text = reader.ReadToEnd();
reader.Dispose();

// ✅ Good: the `using` statement
using (var reader = new StreamReader("data.txt"))
{
    string text = reader.ReadToEnd();
} // Dispose() is called here, even if an exception was thrown

// ✅ Best (C# 8+): `using` declaration
using var reader = new StreamReader("data.txt");
string text = reader.ReadToEnd();
// Dispose() is called when the variable goes out of scope (end of the method or block)
```

`using` is just shorthand. The compiler turns it into:

```csharp
var reader = new StreamReader("data.txt");
try
{
    string text = reader.ReadToEnd();
}
finally
{
    reader?.Dispose();   // always runs
}
```

---

## Example 2: Writing your own disposable class

The most common case: your class **owns** another disposable object, so it must dispose that object too.

```csharp
public class Logger : IDisposable
{
    private readonly StreamWriter _writer;
    private bool _disposed;

    public Logger(string path)
    {
        _writer = new StreamWriter(path);
    }

    public void Log(string msg)
    {
        ObjectDisposedException.ThrowIf(_disposed, this); // .NET 7+
        _writer.WriteLine($"{DateTime.Now}: {msg}");
    }

    public void Dispose()
    {
        if (_disposed) return;   // safe to call more than once
        _writer.Dispose();       // release what we own
        _disposed = true;
    }
}

// Usage
using var logger = new Logger("app.log");
logger.Log("Hello");
// file is flushed and closed automatically here
```

**Rules of thumb:**
1. If your class has a field that is `IDisposable` and your class **created** it, implement `IDisposable`.
2. `Dispose()` must be safe to call several times.
3. After disposal, using the object should throw `ObjectDisposedException`.

---

## Example 3: The "full pattern" (only for unmanaged resources)

You'll see this longer version in older code and docs. You **only** need it if you hold a raw OS handle (`IntPtr`) directly, which is rare. Usually you'd wrap that in a `SafeHandle` instead.

```csharp
public class NativeThing : IDisposable
{
    private IntPtr _handle;          // raw unmanaged resource
    private bool _disposed;

    public void Dispose()
    {
        Dispose(disposing: true);
        GC.SuppressFinalize(this);   // "GC, no need to run the finalizer"
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;
        if (disposing)
        {
            // free MANAGED disposables here (other IDisposable fields)
        }
        // free UNMANAGED resources here
        CloseHandle(_handle);
        _disposed = true;
    }

    ~NativeThing()                    // finalizer = safety net if Dispose() was forgotten
    {
        Dispose(disposing: false);
    }
}
```

👉 **For 95% of classes, Example 2 is all you need.** Mark the class `sealed` and skip the finalizer.

---

## IAsyncDisposable: when cleanup itself is slow (I/O)

Sometimes releasing a resource means **doing I/O**, such as flushing a buffer to disk, sending a "goodbye" packet over the network, or committing to a database. A synchronous `Dispose()` would **block the thread** while that happens. `IAsyncDisposable` lets cleanup be awaited:

```csharp
public interface IAsyncDisposable
{
    ValueTask DisposeAsync();
}
```

### Example 4: Using it

```csharp
await using var conn = new SqlConnection(connString);
await conn.OpenAsync();
// ... queries ...
// `await conn.DisposeAsync()` is called here, without blocking the thread
```

Note the **`await using`** instead of `using`.

### Example 5: Writing your own

```csharp
public sealed class AsyncLogger : IAsyncDisposable, IDisposable
{
    private readonly StreamWriter _writer = new("app.log");

    public Task LogAsync(string msg) => _writer.WriteLineAsync(msg);

    public async ValueTask DisposeAsync()
    {
        await _writer.FlushAsync();      // async I/O, doesn't block the thread
        await _writer.DisposeAsync();
    }

    public void Dispose() => _writer.Dispose(); // sync fallback for callers that can't await
}

// Usage
await using var log = new AsyncLogger();
await log.LogAsync("Started");
```

It's good practice to implement **both** interfaces, so callers who can't use `await` still have a way to clean up.

---

## Dependency injection (ASP.NET Core)

If you register a service in the DI container, **the container disposes it for you** at the end of its lifetime (for example, at the end of an HTTP request for `Scoped` services). Both `IDisposable` and `IAsyncDisposable` are supported.

```csharp
builder.Services.AddScoped<MyRepository>(); // disposed automatically at end of request
```

So **don't** call `Dispose()` on objects that were injected into you. You don't own them.

---

## Cheat sheet

| Situation | What to do |
|---|---|
| You create a disposable object locally | `using var x = ...;` |
| The disposable has async cleanup (DB, streams, network) | `await using var x = ...;` |
| Your class owns a disposable field | Implement `IDisposable` (and `IAsyncDisposable` if the field supports it) |
| You hold a raw OS handle | Use `SafeHandle`, or the full pattern with a finalizer |
| The object came from DI or someone else gave it to you | **Don't** dispose it. The owner does. |
| `HttpClient` | Exception: don't create and dispose one per request. Use `IHttpClientFactory` or a shared instance. |

**Key idea:** *whoever creates a disposable object is responsible for disposing it*, and `using` / `await using` is how you make sure it happens even when an exception is thrown.

# Task vs ValueTask in C#

## The basic idea

Both represent **"a result that may arrive later"**. You `await` either one in the same way.

The difference is in **memory**:

| | `Task<T>` | `ValueTask<T>` |
|---|---|---|
| Type | **class** (reference type) | **struct** (value type) |
| Memory | Always allocates an object on the heap | No heap allocation if the result is already known |
| Await it many times? | ✅ Yes | ❌ Only once |
| Cache it or store it in a field? | ✅ Yes | ❌ No |
| `Task.WhenAll`, `.Result`, etc. | ✅ Yes | ❌ Only after calling `.AsTask()` |
| Best for | Most cases (the default) | Hot paths that usually finish **synchronously** |

## How it works (simple picture)

Think of `Task<T>` as a **box** that always gets created, even when the answer is ready right away.

`ValueTask<T>` is a **wrapper** that holds one of two things:
1. **The result itself**, when it's already available. No box is created.
2. **A real Task** (or an `IValueTaskSource`) when the work really is async.

```
ValueTask<T>
 ├── result already ready → just holds T       (no allocation 🎉)
 └── needs real async     → holds a Task<T>    (allocation, same as Task)
```

## Example 1: When ValueTask helps (a cache)

```csharp
private readonly Dictionary<int, User> _cache = new();

// With Task: allocates a Task object EVERY call, even on a cache hit
public async Task<User> GetUserTask(int id)
{
    if (_cache.TryGetValue(id, out var user))
        return user;                 // still allocates a Task<User>!

    user = await _db.LoadUserAsync(id);
    _cache[id] = user;
    return user;
}

// With ValueTask: no allocation on a cache hit
public ValueTask<User> GetUserValueTask(int id)
{
    if (_cache.TryGetValue(id, out var user))
        return new ValueTask<User>(user);        // sync path, no heap allocation

    return new ValueTask<User>(LoadAndCache(id)); // async path, wraps a Task
}

private async Task<User> LoadAndCache(int id)
{
    var user = await _db.LoadUserAsync(id);
    _cache[id] = user;
    return user;
}
```

If 99% of calls hit the cache and this method runs a million times per second, `ValueTask` saves a million allocations per second. That means less pressure on the garbage collector.

Calling it looks the same either way:

```csharp
User u1 = await GetUserTask(5);
User u2 = await GetUserValueTask(5);
```

## Example 2: The ValueTask rules (common mistakes)

```csharp
ValueTask<User> vt = GetUserValueTask(5);

// ❌ WRONG: awaiting twice
var a = await vt;
var b = await vt;        // undefined behavior!

// ❌ WRONG: blocking on an unfinished ValueTask
var c = vt.Result;

// ❌ WRONG: WhenAll doesn't accept ValueTask directly
await Task.WhenAll(vt1, vt2);

// ✅ RIGHT: await it once, directly
var user = await GetUserValueTask(5);

// ✅ RIGHT: if you need Task features, convert it ONCE
Task<User> t = GetUserValueTask(5).AsTask();
await Task.WhenAll(t, otherTask);
```

Why the rules exist: a `ValueTask` may be backed by a **pooled, reusable object** (`IValueTaskSource`). Once you've awaited it, that object can be recycled for another operation. Awaiting it again could then give you someone else's result.

## Example 3: Task is fine and simpler

```csharp
public async Task<string> DownloadAsync(string url)
{
    using var http = new HttpClient();
    return await http.GetStringAsync(url);   // always truly async
}
```

This operation is **always** asynchronous (network I/O), so `ValueTask` saves nothing. Use `Task` here.

## Non-generic versions

- `Task` / `ValueTask` mean "no result", like `void`.
- `Task.CompletedTask` is already cached and free, so non-generic `ValueTask` gives a smaller benefit.

## Rule of thumb

> **Use `Task` by default.**
> Switch to `ValueTask` only when **all** of these are true:
> 1. The method often finishes **synchronously** (cache hit, buffered data, and so on).
> 2. It's on a **hot path** (called very often).
> 3. Callers will just `await` it **once**.

Real .NET examples of `ValueTask`: `Stream.ReadAsync(Memory<byte>)`, `IAsyncEnumerator.MoveNextAsync()`, and `Channel.Reader.ReadAsync()`. These are all called very often, and the data is often already available.

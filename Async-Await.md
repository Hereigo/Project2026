# C# async/await internals, explained simply

## 1. The big idea

`await` does **not** block a thread. It means: *"Pause this method here, free the thread, and continue from this line when the task finishes."*

```csharp
async Task<string> GetDataAsync()
{
    Console.WriteLine("Before");                          // runs on thread A
    var s = await httpClient.GetStringAsync(url);         // thread A is released here
    Console.WriteLine("After");                           // runs later, maybe on thread B
    return s;
}
```

To pause a method and resume it later, the compiler rewrites it into a **state machine**.

---

## 2. The state machine

The compiler turns your `async` method into a struct with:
- a **`state`** field that records where the method stopped,
- **fields** for your local variables, so they survive the pause,
- a **`MoveNext()`** method that holds your code, split into pieces at each `await`.

Your code:

```csharp
async Task DoWorkAsync()
{
    int x = 1;
    await Task.Delay(1000);
    x++;
    await Task.Delay(1000);
    Console.WriteLine(x);
}
```

Roughly what the compiler generates (simplified):

```csharp
struct DoWorkStateMachine : IAsyncStateMachine
{
    public int state;               // -1 = running/start, 0 = after 1st await, 1 = after 2nd
    public AsyncTaskMethodBuilder builder;
    int x;                          // your local variable became a field
    TaskAwaiter awaiter;

    public void MoveNext()
    {
        switch (state)
        {
            case -1:
                x = 1;
                awaiter = Task.Delay(1000).GetAwaiter();
                if (!awaiter.IsCompleted)          // not finished yet?
                {
                    state = 0;                      // remember where we stopped
                    builder.AwaitUnsafeOnCompleted(ref awaiter, ref this); // "call MoveNext again when done"
                    return;                         // RETURN — thread is free now
                }
                goto case 0;

            case 0:
                awaiter.GetResult();                // rethrows exception if task failed
                x++;
                awaiter = Task.Delay(1000).GetAwaiter();
                if (!awaiter.IsCompleted)
                {
                    state = 1;
                    builder.AwaitUnsafeOnCompleted(ref awaiter, ref this);
                    return;
                }
                goto case 1;

            case 1:
                awaiter.GetResult();
                Console.WriteLine(x);
                builder.SetResult();                // mark the returned Task as completed
                return;
        }
    }
}
```

**Key points:**
- Each `await` acts as a "save point". The method returns early and is called again later with a different `state`.
- **Fast path:** if the awaited task is already finished (`IsCompleted == true`), there is no pause. The code keeps running on the same thread.
- Exceptions are stored inside the `Task` and rethrown by `GetResult()` at the `await`.

---

## 3. SynchronizationContext: *where* does the code after `await` run?

When an `await` pauses, it captures the **current `SynchronizationContext`** (a "place to run code"). When the task finishes, the rest of the method is **posted back to that context**.

| Environment | SynchronizationContext | Code after `await` runs on… |
|---|---|---|
| WinForms / WPF / MAUI | UI context | **the UI thread** (one thread) |
| Old ASP.NET (.NET Framework) | request context | the request context (one at a time) |
| ASP.NET Core, Console apps | **none** (`null`) | any thread-pool thread |

That's why this works in WPF:

```csharp
private async void Button_Click(object sender, EventArgs e)
{
    var data = await LoadAsync();   // UI thread released, UI stays responsive
    label.Text = data;              // back on the UI thread, safe to touch controls
}
```

Without the captured context, `label.Text = ...` would run on a pool thread and throw a cross-thread exception.

---

## 4. ConfigureAwait(false)

`ConfigureAwait(false)` means: *"I don't need to come back to the original context. Continue on any thread."*

```csharp
public async Task<string> ReadFileAsync(string path)
{
    var text = await File.ReadAllTextAsync(path).ConfigureAwait(false);
    // Now we're probably on a thread-pool thread, NOT the UI thread
    return text.ToUpper();          // fine, no UI access here
}
```

**When to use it:**
- ✅ **Library code** (NuGet packages, shared services). It doesn't touch UI, and it avoids the deadlock below. It is also slightly faster.
- ❌ **UI code that touches controls after the `await`.** You need to return to the UI thread there.
- 🤷 **ASP.NET Core:** no context, so it makes no difference. Still fine to use in libraries.

Note: `ConfigureAwait(false)` only affects **that one** `await`. If the task is already completed (fast path), you stay on the current thread anyway.

---

## 5. The classic deadlock

It happens when you **block** on async code (`.Result` / `.Wait()`) **on a thread that owns a single-threaded context** (UI thread, old ASP.NET).

```csharp
// WPF / WinForms
private void Button_Click(object sender, EventArgs e)
{
    var data = GetDataAsync().Result;   // 💀 DEADLOCK
    label.Text = data;
}

async Task<string> GetDataAsync()
{
    await Task.Delay(1000);             // captures the UI context
    return "done";                      // wants to resume on the UI thread
}
```

Step by step:
1. The UI thread calls `GetDataAsync()`. It hits `await Task.Delay`, captures the **UI context**, and returns an unfinished Task.
2. The UI thread calls `.Result` and **blocks**, waiting for that Task.
3. After 1 second, the delay finishes. The continuation (`return "done"`) is **posted to the UI thread**.
4. The UI thread is busy waiting in `.Result`, so it never runs the continuation.
5. The Task never completes, so `.Result` never returns. 🔒

```
UI thread:      [ .Result — waiting for Task ] ─────────────── forever
Continuation:   "I need the UI thread to finish the Task" ──── forever
```

### Fixes (best first)

**1. Async all the way. Don't block.** ✅ Best fix.
```csharp
private async void Button_Click(object sender, EventArgs e)
{
    var data = await GetDataAsync();
    label.Text = data;
}
```

**2. `ConfigureAwait(false)` inside the library method.**
```csharp
async Task<string> GetDataAsync()
{
    await Task.Delay(1000).ConfigureAwait(false); // continuation runs on the pool, not the UI
    return "done";
}
```
This works, but it's fragile: **every** `await` in the whole call chain needs it. One missing call deadlocks again.

**3. Offload to the thread pool (last resort, for sync-over-async you can't avoid).**
```csharp
var data = Task.Run(() => GetDataAsync()).Result; // no UI context inside Task.Run
```
This still blocks the UI thread while it waits, so use it only when necessary.

### Why there's no deadlock in ASP.NET Core / console apps
They have **no SynchronizationContext**, so the continuation simply runs on any free pool thread. `.Result` there is still bad practice: it wastes threads and can cause **thread-pool starvation** under load.

---

## Cheat sheet

| Concept | One-liner |
|---|---|
| `async`/`await` | The compiler builds a state machine that pauses and resumes your method |
| State machine | `state` field + `MoveNext()` + locals stored as fields |
| SynchronizationContext | "Where to resume". UI thread in UI apps, none in ASP.NET Core |
| `ConfigureAwait(false)` | "Resume anywhere." Use it in libraries, not in UI code that touches controls |
| Deadlock | `.Result`/`.Wait()` on the UI thread + continuation that needs the UI thread |
| Golden rule | **Async all the way down.** Never block on async code. Avoid `async void` except in event handlers. |

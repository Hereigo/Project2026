# LINQ Deferred Execution in C#

## The core idea

A LINQ query is **a recipe, not the meal**. Writing the query only describes what to do. Nothing runs until you **enumerate** it, either with `foreach` or with a method like `ToList()`, `Count()` or `First()`.

```csharp
var numbers = new List<int> { 1, 2, 3 };

var query = numbers.Where(n => n > 1);   // nothing runs yet, only a recipe is stored

numbers.Add(4);                          // change the source AFTER defining the query

foreach (var n in query)                 // the query runs NOW
    Console.WriteLine(n);                // 2, 3, 4  ← includes 4!
```

`query` doesn't hold results. It holds the source plus the filter. It reads `numbers` only at the moment you loop over it.

---

## Proof: watch when the lambda runs

```csharp
var numbers = new[] { 1, 2, 3 };

var query = numbers.Where(n =>
{
    Console.WriteLine($"  checking {n}");
    return n % 2 == 1;
});

Console.WriteLine("Query defined");
foreach (var n in query)
    Console.WriteLine($"Got {n}");
```

Output:
```
Query defined          ← no "checking" printed yet
  checking 1
Got 1
  checking 2
  checking 3
Got 3
```

This also shows that items flow **one at a time** (streaming). Each item is checked and then handed to the loop. LINQ doesn't filter everything first.

---

## How it works under the hood

`Where`, `Select` and similar methods are built with `yield return`. Here's a simplified version:

```csharp
public static IEnumerable<T> MyWhere<T>(this IEnumerable<T> source, Func<T, bool> predicate)
{
    foreach (var item in source)
        if (predicate(item))
            yield return item;   // pause here, hand out one item, continue on next request
}
```

When a method uses `yield`, the compiler turns it into a small **state machine**. Calling `MyWhere(...)` only creates that object. The body starts running on the first `MoveNext()`, which `foreach` calls for you.

Chaining builds a pipeline of these objects:

```csharp
var q = list.Where(x => x > 0).Select(x => x * 2).Take(3);
// Take asks Select for an item → Select asks Where → Where asks list
```

---

## Deferred vs. immediate operators

| Deferred (lazy, returns `IEnumerable<T>`) | Immediate (runs right away) |
|---|---|
| `Where`, `Select`, `SelectMany` | `ToList`, `ToArray`, `ToDictionary` |
| `Take`, `Skip`, `TakeWhile` | `Count`, `Sum`, `Max`, `Average` |
| `OrderBy`*, `GroupBy`*, `Distinct` | `First`, `Single`, `Any`, `All` |
| `Concat`, `Zip`, `Reverse`* | `foreach` itself |

\* These are still deferred, but once they start they must read the **whole** source before returning the first item. You can't sort without seeing everything. This is called "non-streaming deferred".

Rule of thumb: if a method returns `IEnumerable<T>` or `IQueryable<T>`, it's deferred. If it returns a concrete value or collection, it's immediate.

---

## Common pitfalls

### 1. Multiple enumeration means the work runs again

```csharp
var expensive = GetUsers().Where(u => SlowCheck(u));

if (expensive.Any())                    // runs the query
    Console.WriteLine(expensive.Count()); // runs it AGAIN
foreach (var u in expensive) { }         // and AGAIN
```

The fix is to **materialize** the results once:

```csharp
var users = GetUsers().Where(u => SlowCheck(u)).ToList();  // runs once
```

With EF Core this matters even more, because each enumeration is **a separate database query**.

### 2. Captured variables are read at execution time

```csharp
int min = 1;
var q = numbers.Where(n => n > min);
min = 10;
q.ToList();   // filters with min = 10, not 1!
```

### 3. Exceptions show up later than you expect

```csharp
var q = data.Select(x => int.Parse(x));  // no error here...
// ...
var list = q.ToList();                   // FormatException is thrown HERE
```

### 4. The source can be gone by the time you enumerate

```csharp
IEnumerable<Order> GetOrders()
{
    using var db = new AppDbContext();
    return db.Orders.Where(o => o.Paid);   // returned unexecuted
}                                          // db disposed here

GetOrders().ToList();  // ObjectDisposedException
```

The fix is to call `.ToList()` inside the method, before `db` is disposed.

### 5. Modifying the collection during enumeration

```csharp
foreach (var n in list.Where(x => x > 0))
    list.Add(n);   // InvalidOperationException: Collection was modified
```

---

## Why it's designed this way

- **Efficiency:** `Take(5)` stops after 5 items, so it never processes the other million.
- **Composition:** you can build a query step by step (`if (filter) q = q.Where(...)`) and pay only once.
- **Infinite sequences:** these work fine:
  ```csharp
  IEnumerable<int> Naturals() { int i = 0; while (true) yield return i++; }
  var firstEvens = Naturals().Where(n => n % 2 == 0).Take(5).ToList(); // 0,2,4,6,8
  ```
- **Databases (`IQueryable`):** EF Core collects the whole chain and translates it into **one SQL query** when you enumerate it.

---

## Summary

> Building a query only stores what to do. `foreach`, `ToList()`, `Count()`, `First()` and similar methods actually run it, every time you call them. If you need the results more than once, or need them fixed at a specific moment, call `.ToList()`.

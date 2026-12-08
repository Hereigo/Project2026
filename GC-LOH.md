# .NET garbage collection: generations and the Large Object Heap

## 1. The main idea

The .NET garbage collector (GC) relies on one observation, often called the generational hypothesis:

> **Most objects die young.**

Most objects are short-lived: temporary strings, LINQ iterators, DTOs inside a request. A few live for a long time, such as caches, singletons and static data.

So the GC sorts the heap by object age. It checks young objects often and old objects rarely. Each young collection then only scans a small part of the heap.

```
 ┌──────────┐   survives   ┌──────────┐   survives   ┌──────────────────┐
 │  Gen 0   │ ───────────► │  Gen 1   │ ───────────► │      Gen 2       │
 │ new objs │              │  buffer  │              │ long-lived stuff │
 └──────────┘              └──────────┘              └──────────────────┘
  collected                 collected                 collected
  VERY often                sometimes                 rarely (expensive)

 ┌─────────────────────────────────────────┐
 │  LOH (Large Object Heap) ≥ 85,000 bytes │  ← logically part of Gen 2
 └─────────────────────────────────────────┘
```

## 2. The three generations

| Generation | What lives there | How often it's collected | Cost |
|---|---|---|---|
| **Gen 0** | Every new small object | Very often, when its budget fills (often a few MB) | Cheap |
| **Gen 1** | Objects that survived one Gen 0 collection | Less often | Cheap |
| **Gen 2** | Objects that survived Gen 1 | Rarely. This is a "full GC" | Expensive |

**Rules:**
- An object that survives a collection gets **promoted** to the next generation.
- Collecting gen N also collects every younger generation. A Gen 2 collection therefore cleans Gen 0, Gen 1, Gen 2 and the LOH.
- After a collection the GC **compacts** memory. It moves live objects together, so no gaps are left behind.

### Example: watch an object get promoted

```csharp
var obj = new object();
Console.WriteLine(GC.GetGeneration(obj)); // 0  -> brand new

GC.Collect();                              // obj is still referenced, so it survives
Console.WriteLine(GC.GetGeneration(obj)); // 1  -> promoted

GC.Collect();
Console.WriteLine(GC.GetGeneration(obj)); // 2  -> promoted again (max)

GC.Collect();
Console.WriteLine(GC.GetGeneration(obj)); // 2  -> stays in Gen 2 forever

GC.KeepAlive(obj); // keeps obj referenced until here (needed in Release builds)
```

> ⚠️ `GC.Collect()` is only used here for the demo. You normally shouldn't call it in real code.

### Example: short-lived objects are cheap

```csharp
for (int i = 0; i < 1_000_000; i++)
{
    var s = $"Item {i}";   // dies immediately
}

Console.WriteLine($"Gen0: {GC.CollectionCount(0)}"); // e.g. 50+
Console.WriteLine($"Gen1: {GC.CollectionCount(1)}"); // e.g. 1-2
Console.WriteLine($"Gen2: {GC.CollectionCount(2)}"); // e.g. 0
```

This creates many Gen 0 collections, but they are cheap because nearly everything in Gen 0 is already dead. The GC only has to copy survivors, and there are almost none.

### Example: the "mid-life crisis" problem

```csharp
// Bad: objects live "a little while" and then die
var cache = new List<byte[]>();
for (int i = 0; i < 100_000; i++)
{
    cache.Add(new byte[1000]);
    if (cache.Count > 10_000) cache.RemoveAt(0);
}
```

These objects live just long enough to get promoted to Gen 2, and then they die. Only an expensive Gen 2 collection can clean them up. **Objects that die young or live forever are fine. Objects that die middle-aged are costly.**

## 3. The Large Object Heap (LOH)

Any object of **85,000 bytes or more** goes to a separate area called the Large Object Heap. In practice these are almost always large arrays or large strings.

```csharp
var small = new byte[1_000];
var large = new byte[85_000];

Console.WriteLine(GC.GetGeneration(small)); // 0
Console.WriteLine(GC.GetGeneration(large)); // 2  ← LOH objects report as Gen 2 immediately!
```

### Why have a separate heap?
Compacting means copying objects. Copying an object of 1 KB is cheap, but copying one of 50 MB is expensive. So the GC handles large objects differently:

1. **They are not compacted by default.** When a large object dies, it leaves a hole, and that hole is reused later if something fits in it.
2. **They are only collected during Gen 2 collections**, which are the expensive, rare ones.
3. **Allocating one costs more**, because the memory has to be zeroed.

### The problem: fragmentation

```
LOH after some allocations and frees:
[ 100KB used ][ 200KB FREE ][ 90KB used ][ 150KB FREE ][ 300KB used ]

Now you request 250KB:
→ Total free space is 350KB, but no single hole is 250KB.
→ The runtime has to grab NEW memory from the OS, so memory keeps growing 📈
```

### Bad pattern

```csharp
// Each request allocates a fresh 1 MB buffer, which goes straight to the LOH
async Task Handle(HttpContext ctx)
{
    var buffer = new byte[1024 * 1024];   // LOH allocation every time
    await ctx.Request.Body.ReadAsync(buffer);
}
```

This puts pressure on Gen 2 and fragments the LOH, so memory usage creeps up under load.

### Fix 1: reuse buffers with `ArrayPool`

```csharp
using System.Buffers;

async Task Handle(HttpContext ctx)
{
    byte[] buffer = ArrayPool<byte>.Shared.Rent(1024 * 1024);
    try
    {
        await ctx.Request.Body.ReadAsync(buffer);
    }
    finally
    {
        ArrayPool<byte>.Shared.Return(buffer);   // give it back to be reused
    }
}
```

The buffers are allocated once and reused, so the LOH doesn't keep churning.

### Fix 2: compact the LOH once, on demand

```csharp
using System.Runtime;

GCSettings.LargeObjectHeapCompactionMode = GCLargeObjectHeapCompactionMode.CompactOnce;
GC.Collect(); // the next full GC will also compact the LOH, then the setting resets
```

Use this rarely, for example after a big one-off data import.

### Other ways to avoid the LOH
- Stream the data instead of loading it all into memory: use `Stream` rather than `File.ReadAllBytes` for big files.
- Split the data into chunks smaller than 85 KB.
- Use `Span<T>`, `Memory<T>` or `stackalloc` for temporary data.

## 4. Bonus: the Pinned Object Heap (POH, .NET 5+)

**Pinned** objects are ones the GC is not allowed to move, usually because native code or I/O is using them. A pinned object stuck in the middle of Gen 0 gets in the way of compaction. Since .NET 5 you can allocate pinned objects in their own heap:

```csharp
byte[] pinned = GC.AllocateArray<byte>(4096, pinned: true); // goes to the POH
```

## 5. Summary

| Concept | One-liner |
|---|---|
| **Gen 0** | New objects. Collected very often, and cheap. |
| **Gen 1** | Buffer zone between young and old. |
| **Gen 2** | Long-lived objects. Collected rarely, and expensive. |
| **Promotion** | Surviving a collection moves an object one generation up. |
| **LOH** | Objects of 85,000 bytes or more. Treated as Gen 2 and not compacted by default, so it can fragment. |
| **POH** | Separate heap for pinned objects (.NET 5+). |
| **Golden rule** | Make objects die young or live forever. Reuse big buffers with `ArrayPool`. |

**Tools for watching the GC live:** `dotnet-counters monitor -p <pid>` shows GC counts and heap sizes per generation. `dotnet-gcdump` and the Visual Studio or Rider memory profilers let you dig deeper.

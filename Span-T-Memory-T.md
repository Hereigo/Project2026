## The core idea

`Span<T>` and `Memory<T>` are **windows onto memory you already have**. They let you work with part of an array, string, or buffer **without copying it**.

```
array:   [10, 20, 30, 40, 50, 60]
                 └─── span ───┘      ← a "view" of items 2..4, no copy
```

---

## 1. The problem they solve

```csharp
int[] data = { 10, 20, 30, 40, 50, 60 };

// Old way: copies the elements into a NEW array (allocation and GC work)
int[] part = data.Skip(2).Take(3).ToArray();

// Span way: no copy, no allocation. It is just a view.
Span<int> slice = data.AsSpan(2, 3);   // [30, 40, 50]
```

Because a span is a view, **changes go through to the original**:

```csharp
slice[0] = 999;
Console.WriteLine(data[2]);  // 999, the original array changed
```

---

## 2. `Span<T>`: fast but restricted

Inside, a `Span<T>` is just **a pointer and a length**. It can point to:

```csharp
// 1) An array
Span<int> a = new int[10];

// 2) Stack memory (no heap allocation at all)
Span<byte> buffer = stackalloc byte[256];

// 3) Unmanaged/native memory
unsafe { Span<byte> n = new Span<byte>(ptr, 100); }
```

For read-only data, such as strings, use **`ReadOnlySpan<T>`**:

```csharp
string text = "Hello, World";
ReadOnlySpan<char> word = text.AsSpan(0, 5);   // "Hello", no new string created

// Parse a number from the middle of a string with zero allocations
string line = "Age: 42";
int age = int.Parse(line.AsSpan(5));           // 42
```

### The catch: `Span<T>` is a `ref struct`

That means it **can only live on the stack**. The compiler blocks the following:

```csharp
class Foo
{
    Span<int> _field;               // ❌ can't be a field of a class
}

async Task DoAsync()
{
    Span<int> s = new int[5];
    await Task.Delay(100);          // ❌ can't be used across await
}

object o = new Span<int>();         // ❌ can't be boxed
Func<int> f = () => span[0];        // ❌ can't be captured by a lambda
```

**Why?** A span might point to stack memory (`stackalloc`). If it could escape to the heap, it could end up pointing at stack memory that no longer exists. The rules prevent that.

---

## 3. `Memory<T>`: the version that can be stored on the heap

`Memory<T>` is the answer to "I need a span, but in an async method or a class field."

```csharp
class Parser
{
    private Memory<byte> _buffer;               // ✅ allowed as a field

    public Parser(byte[] data) => _buffer = data;

    public async Task ProcessAsync(Stream stream)
    {
        int read = await stream.ReadAsync(_buffer);   // ✅ works with await

        // When you need to do the actual work, get a Span from it:
        Span<byte> span = _buffer.Span.Slice(0, read);
        span[0] = 0xFF;
    }
}
```

Think of it like this:
- **`Memory<T>`** = a *ticket* you can store and pass around anywhere.
- **`.Span`** = turning in the ticket to get fast, temporary access.

`Memory<T>` can't point to `stackalloc` memory. That's exactly why it is allowed on the heap.

---

## 4. Side-by-side

| | `Span<T>` | `Memory<T>` |
|---|---|---|
| Where it can live | Stack only (`ref struct`) | Anywhere (normal struct) |
| Class field | ❌ | ✅ |
| Across `await` | ❌ | ✅ |
| Can point to `stackalloc` | ✅ | ❌ |
| Speed | Fastest | Slightly slower (you call `.Span` to use it) |
| Read-only version | `ReadOnlySpan<T>` | `ReadOnlyMemory<T>` |

---

## 5. A practical example: splitting a CSV line without allocations

```csharp
static int SumCsv(ReadOnlySpan<char> line)
{
    int sum = 0;
    while (true)
    {
        int comma = line.IndexOf(',');
        if (comma == -1)
        {
            sum += int.Parse(line);
            break;
        }
        sum += int.Parse(line.Slice(0, comma));
        line = line.Slice(comma + 1);           // just moves the window forward
    }
    return sum;
}

Console.WriteLine(SumCsv("1,2,3,4,5"));   // 15
```

`string.Split(',')` would create an array plus 5 new strings. This version creates **zero** objects on the heap.

---

## 6. Rule of thumb

1. **Synchronous method that processes data?** Take a `Span<T>` or `ReadOnlySpan<T>` parameter.
2. **Async method, or you need to store it?** Use `Memory<T>` or `ReadOnlyMemory<T>`, and call `.Span` when you actually do the work.
3. **Small temporary buffer?** Use `Span<byte> buf = stackalloc byte[128];`. Keep it small, because the stack is limited (around 1 MB).
4. **Large reusable buffer?** Rent one from `ArrayPool<T>.Shared` and wrap it in a `Span` or `Memory`.

The short version: **`Span` is a fast, temporary view. `Memory` is the same view, but one you can keep and use with async code.**

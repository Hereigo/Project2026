# Generic variance in C#

Variance answers one question. If `Cat` is an `Animal`, can a `Something<Cat>` be used where a `Something<Animal>` is expected?

The answer depends on which way the data flows through the type.

```csharp
class Animal { public string Name = "animal"; }
class Cat : Animal { public void Meow() => Console.WriteLine("Meow"); }
```

---

## 1. Invariance (the default): no conversion either way

```csharp
List<Cat> cats = new List<Cat>();
List<Animal> animals = cats;   // ❌ compile error
```

**Why it's blocked:** if this were allowed, you could do this:

```csharp
animals.Add(new Dog());   // a Dog put into a list of Cats 💥
```

`List<T>` both **reads** T (`cats[0]`) and **writes** T (`Add`). That makes conversion unsafe in both directions, so the compiler blocks it.

---

## 2. Covariance (`out T`): you can use a more specific type

Covariance works when T only **comes out** of the type: it is returned and never passed in.

```csharp
IEnumerable<Cat> cats = new List<Cat> { new Cat() };
IEnumerable<Animal> animals = cats;   // ✅ OK

foreach (Animal a in animals)
    Console.WriteLine(a.Name);        // every Cat is an Animal, so this is safe
```

It's safe because `IEnumerable<T>` has no `Add`. You can only *get* items out, and any Cat you get out is a valid Animal.

The interface is declared like this:

```csharp
public interface IEnumerable<out T> { IEnumerator<T> GetEnumerator(); }
```

**Rule:** `out T` means T can appear only as a **return type**.

Other built-in covariant types: `IEnumerable<out T>`, `IReadOnlyList<out T>`, `IReadOnlyCollection<out T>` and `Func<out TResult>`.

```csharp
Func<Cat> makeCat = () => new Cat();
Func<Animal> makeAnimal = makeCat;    // ✅ it returns a Cat, which is an Animal
```

---

## 3. Contravariance (`in T`): you can use a more general type

Contravariance works when T only **goes in**: it is a parameter and is never returned. Here the conversion runs the other way.

```csharp
Action<Animal> printAnimal = a => Console.WriteLine(a.Name);
Action<Cat> printCat = printAnimal;   // ✅ OK (general → specific)

printCat(new Cat());
```

It's safe because `printAnimal` can handle *any* animal. It can therefore handle a Cat.

A more realistic example uses a comparer:

```csharp
class AnimalByNameComparer : IComparer<Animal>
{
    public int Compare(Animal x, Animal y) => x.Name.CompareTo(y.Name);
}

IComparer<Cat> catComparer = new AnimalByNameComparer();  // ✅
var cats = new List<Cat>();
cats.Sort(catComparer);   // one comparer reused for any subtype
```

Declaration:

```csharp
public interface IComparer<in T> { int Compare(T x, T y); }
```

**Rule:** `in T` means T can appear only as a **parameter type**.

Built-in contravariant types: `Action<in T>`, `IComparer<in T>`, `IEqualityComparer<in T>` and `Predicate<in T>`.

---

## 4. Both at once: `Func<in T, out TResult>`

```csharp
Func<Animal, string> describe = a => a.Name;
Func<Cat, object> f = describe;   // ✅ input widened (in), output widened (out)
```

---

## 5. Writing your own variant interface

```csharp
interface IProducer<out T> { T Produce(); }          // covariant
interface IConsumer<in T>  { void Consume(T item); } // contravariant

class CatShelter : IProducer<Cat> { public Cat Produce() => new Cat(); }
class Vet : IConsumer<Animal> { public void Consume(Animal a) => Console.WriteLine($"Treating {a.Name}"); }

IProducer<Animal> p = new CatShelter();  // ✅
IConsumer<Cat> c = new Vet();            // ✅
```

The compiler enforces the rules:

```csharp
interface IBad<out T> { void Put(T item); }
// ❌ error CS1961: Invalid variance: T must be contravariantly valid
```

---

## Limitations to remember

| Limitation | Example |
|---|---|
| Only **interfaces and delegates** can be variant, not classes | `class Box<out T>` ❌ |
| Only **reference types** benefit | `IEnumerable<int>` → `IEnumerable<object>` ❌ (int is a value type and would need boxing) |
| Arrays are covariant, but unsafe (a legacy design) | `object[] arr = new string[1]; arr[0] = 5;` compiles, then throws `ArrayTypeMismatchException` at runtime |

---

## Cheat sheet

| Keyword | Name | T is used as | Direction | Example |
|---|---|---|---|---|
| *(none)* | Invariant | in and out | no conversion | `List<T>` |
| `out` | Covariant | return only | `Cat` → `Animal` | `IEnumerable<T>`, `Func<T>` |
| `in` | Contravariant | parameter only | `Animal` → `Cat` | `Action<T>`, `IComparer<T>` |

**Memory trick:**
- **out** works like a *producer*: "it gives me Cats, and I'm happy to treat them as Animals."
- **in** works like a *consumer*: "it can eat any Animal, so it can certainly eat a Cat."

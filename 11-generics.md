<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Generics

```kode
fn first<T>(xs: [T]) -> T? {
    if xs.len() == 0 { return none }
    return xs[0]
}

print(first([1, 2, 3]))     # 1
```

- `fn name<T>(...)` declares type parameters; each call infers them from its
  argument types. A parameter used twice must get one type: `pair(1, "a")`
  is E0208.
- Each concrete combination becomes its own native function
  (monomorphization), so generics cost nothing at run time.
- `T` must appear in a parameter type (E0250); `f = first` is E0251.
- A method may declare its own type parameters, and a class may be generic
  (ADR 0040).
- Not yet: generic constraints, explicit type arguments
  (`first::<int>(...)`), generic interfaces.
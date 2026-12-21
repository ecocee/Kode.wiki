<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Collections

## In this article

- [Lists](#lists)
- [Slices](#slices)
- [Maps](#maps)
- [Iteration](#iteration)
- [Reference counting](#reference-counting)

## Lists

```kode
xs = [1, 2, 3]
xs.add(10)                  # append
xs.sort()                   # [int], [float], [string], [bool]
print(xs[0], xs.len(), len(xs))
print(xs.contains(2), xs.index_of(2))   # -1 when missing
print(xs.first(), xs.last())
xs.insert(0, 7)
xs.remove_at(0)

doubled = xs.map(|x: int| x * 2)
evens = xs.filter(|x: int| x % 2 == 0)
```

An empty list needs a declared type: `xs: [int] = []`.

List methods work on `[int]`, `[float]`, `[string]`, `[bool]` and on
optional scalar lists such as `[int?]`, `[float?]` and `[bool?]`.

## Slices

```kode
part = xs[1..3]             # a copy: items 1 and 2
head = xs[..2]              # from the start
tail = xs[2..]              # to the end
inc = xs[0..=2]             # includes index 2
print(xs[10..20].len())     # 0: bounds clamped, not an error
```

A slice is a copy; the original is unchanged.

## Maps

```kode
ages = {"asha": 30, "ravi": 25}
ages["ravi"] = 25
for k, v in ages { print(k, v) }    # insertion order
```

Maps always have string keys. An empty map needs a declared type:
`m: {string: int} = {}`.

## Iteration

```kode
for i, x in xs { print(i, x) }
for k, v in ages { print(k, v) }
```

## Reference counting

Lists and maps are reference counted: `b = a` shares one list.
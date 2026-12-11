<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Classes, enums and interfaces

## In this article

- [Classes](#classes)
- [Enums](#enums)
- [Interfaces](#interfaces)
- [Match](#match)
- [Optional fields](#optional-fields)

## Classes

```kode
class User {
    name: string
    tags: [string] = []

    fn greet() -> string => "hi ${name}"
}

u = User(name: "Asha")     # named arguments
print(u.greet())
```

- Classes are reference types; `v = u` is the same object.
- No inheritance: compose, or implement an interface.
- Classes can have generic type parameters (ADR 0040).

## Enums

```kode
enum Color { Red, Green, Blue }

c = Color.Green
print(c)                    # Color.Green
```

Enums are ints underneath, so `==` and `match` work. `print` writes an enum
the way it is written in source.

## Interfaces

```kode
interface Greeter {
    fn greet() -> string
}

class User implements Greeter {
    name: string
    fn greet() -> string => "hi ${name}"
}
```

## Match

```kode
match c {
    Color.Red => print("red")
    Color.Green => print("green")
    _ => print("other")
}
```

## Optional fields

Classes can hold optional fields (`name: string?`). Optional scalars are stored
without boxing.
<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Interfaces

## In this article

- [Declaring](#declaring)
- [Implementing](#implementing)
- [Using](#using)
- [Notes](#notes)

An interface declares a set of methods a class must implement. Dispatch is
static where the concrete type is known.

## Declaring

```
interface Printable {
    fn print(self)
}
```

## Implementing

A class implements an interface by providing all of its methods:

```
class User {
    name: string

    fn print(self) {
        print(self.name)
    }
}
```

## Using

Interfaces can be used as parameter and field types where the concrete type is
known at compile time. Generic constraints, explicit type arguments and generic
interfaces are not yet available (see the planned list in the spec).

## Notes

- `kode lsp` supports go-to-definition, references and rename for interface
  methods.
- See ADR 0040 for generic classes and methods.

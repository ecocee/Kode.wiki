<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Functions

## In this article

- [Declaration](#declaration)
- [Default parameters](#default-parameters)
- [Expression body](#expression-body)
- [Function values and closures](#function-values-and-closures)
- [Generics](#generics)
- [Rules](#rules)

## Declaration

```kode
fn add(a: int, b: int) -> int {
    return a + b
}
```

## Default parameters

```kode
fn add(a: int, b: int = 0) -> int {
    return a + b
}
```

## Expression body

```kode
fn double(n: int) -> int => n * 2
```

## Function values and closures

```kode
fn apply(f: fn(int) -> int, n: int) -> int => f(n)

f = double                          # a named function is a value
add = |x: int| x + 10               # a closure
print(apply(|x: int| x * x, 7))
```

- A function type is `fn(int) -> int`; `fn()` takes nothing.
- A closure captures every variable visible where it is written, by value.
- An optional number or bool cannot be captured yet (E0219).
- Call a value by name: `f(1)`.
- Inside a closure a field of `this` is not visible (E0242); copy it out first.

## Generics

See [Generics](11-generics).

## Rules

- Parameters are borrowed; assignment, storage and return take ownership.
- Every function has one exit that releases locals.
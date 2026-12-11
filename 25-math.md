<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Math

## In this article

- [Functions](#functions)
- [Constants](#constants)
- [Notes](#notes)
- [Example](#example)

The `math` module provides floating-point math functions and constants. It is
also reachable as built-in functions through the module name.

## Functions

`math.sqrt`, `math.abs`, `math.floor`, `math.ceil`, `math.round`, `math.pow`,
`math.min`, `math.max`, `math.sin`, `math.cos`, `math.tan`, `math.log`,
`math.exp`.

## Constants

`math.pi`, `math.e`.

## Notes

- `math.min` and `math.max` take two floats.
- `floor`, `ceil` and `round` return floats, like Python.
- A variable with the same name shadows a module.

## Example

```
print(math.sqrt(2.0), math.pi, math.floor(2.9))
print(math.pow(2.0, 10.0))
```

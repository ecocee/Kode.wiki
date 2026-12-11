<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Memory model

## In this article

- [Ownership](#ownership)
- [Strings and bytes](#strings-and-bytes)
- [Cycles](#cycles)
- [Optional scalars](#optional-scalars)
- [Fixed-width integers](#fixed-width-integers)

Kode uses reference counting. There is no garbage collector and no manual
free. Values are freed when their reference count reaches zero.

## Ownership

- Class instances are reference-counted objects.
- Assigning an object to a new variable increments the count; the old value is
  released.
- Function arguments and returns follow the same rules.

## Strings and bytes

- Strings are immutable; operations return new strings.
- `bytes(n)` allocates a mutable buffer of `n` zero bytes; use `b.set` to fill
  it.

## Cycles

Reference counting cannot break a cycle: two objects that point at each other
leak. `weak` references are designed (ADR 0038) but not yet available. Until
then, break cycles manually by clearing fields.

## Optional scalars

`int?`, `float?` and `bool?` work as locals, class fields, parameters and
returns. They are not allowed inside a list or map (`E0219`).

## Fixed-width integers

Only 64-bit `int` is available. `u8`/`i32` are `E0303`. Use `bytes(n)` and
`StringBuilder` for binary data.

See `docs/design/memory-model.md` and ADR 0038 for the full design.

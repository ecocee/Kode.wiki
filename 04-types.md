<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Types

## In this article

- [Built-in types](#built-in-types)
- [Declarations](#declarations)
- [Optionals](#optionals)
- [Numbers](#numbers)
- [Base literals](#base-literals)
- [Bytes](#bytes)
- [StringBuilder](#stringbuilder)

## Built-in types

| Type | Meaning |
|---|---|
| `int` | 64-bit signed integer. `+ - *` wrap on overflow for now. |
| `float` | 64-bit floating point. |
| `bool` | `true` or `false`. |
| `string` | Immutable, reference-counted text. |
| `bytes` | A buffer of bytes. |
| `[T]` | A list of `T`. |
| `{string: T}` | A map with string keys. |
| `T?` | An optional `T`. |
| `fn(T) -> R` | A function type. |
| class / enum / interface | User-defined types. |
| `Task<T>` | A running task. |
| `Channel<T>` | A channel of `T`. |

## Declarations

```kode
x = 5                     # inferred
x: int = 5                # declared
name: string? = none      # optional
```

A declared type is written once.

## Optionals

`int?`, `float?` and `bool?` work as local variables, class fields,
parameters and returns. They are stored as a value plus a present flag, with no
boxing. As a parameter, return type, field or list item they are still E0219
for the wider types.

## Numbers

Numbers never convert on their own: use `int(x)` or `float(x)`.

## Base literals

```kode
mask = 0xff               # hex
bits = 0b1010             # binary
perm = 0o755              # octal
```

## Bytes

```kode
buf = bytes(4)            # 4 zero bytes
buf.size()                # size
buf.get(i)                # byte at i
buf.set(i, v)             # set byte
```

A `bytes` buffer is not printable and not a `[int]`.

## StringBuilder

```kode
sb = StringBuilder()
sb.push("a")
sb.push("b")
text = sb.build()         # "ab"
```

Push in a loop, build once. Not printable.
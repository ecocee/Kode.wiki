<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Strings and memory

## In this article

- [Strings](#strings)
- [Bytes](#bytes)
- [StringBuilder](#stringbuilder)
- [Memory model](#memory-model)

Strings are immutable and reference counted. There is no garbage collector
and no manual freeing.

## Strings

```kode
s = "hi ${n}"              # interpolation
print("answer:", 42)        # stdout: `answer: 42`
stderr("kode: warning")     # stderr
```

- `print(...)` writes to stdout; `stderr(...)` to stderr. Both separate
  arguments with a space and end the line.
- `print(xs)` and `"${xs}"` show a list or map: `[1, 2, 3]`, `{"name": "Asha"}`.
  Strings inside a collection are quoted and escaped.

## Bytes

```kode
buf = bytes(4)              # 4 zero bytes
```

A `bytes` buffer has `size()`, `get(i)` and `set(i, v)`. It is not printable
and not a `[int]`.

## StringBuilder

```kode
sb = StringBuilder()
sb.push("a")
sb.push("b")
text = sb.build()           # "ab"
```

Build text without quadratic `+`. Push in a loop, build once.

## Memory model

- Reference counted. `v = u` shares the object.
- The compiler inserts retain/release. Follow the ownership rules in
  `crates/kode-mir/src/lower/mod.rs`.
- Run with `KODE_LEAK_CHECK=1` to report leaks.
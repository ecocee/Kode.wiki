<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Standard library

## In this article

- [Console](#console)
- [Text](#text)
- [Bytes](#bytes)
- [Strings](#strings)
- [Lists and maps](#lists-and-maps)
- [Files, program, time](#files-program-time)
- [Modules](#modules)
- [Web server](#web-server)
- [PostgreSQL](#postgresql)
- [JSON](#json)
- [Math](#math)

## Console

- `print(...)` — write values to stdout, separated by spaces, then a newline.
- `stderr(...)` — the same, on stderr (ADR 0045).

Values that cannot be printed are E0203.

## Text

- `StringBuilder()` — growable text buffer (ADR 0044); not printable.
- `sb.push(s)` — append a string.
- `sb.build()` — the text so far as a new string.

## Bytes

- `bytes(n)` — buffer of `n` zero bytes (ADR 0043); not printable. A size that
  overflows or cannot be allocated is a catchable runtime error, not an abort.
- `b.size()`, `b.get(i)`, `b.set(i, v)`.

## Strings

`s.size()` (bytes), `s.byte_at(i)`, `s.slice(a, b)`, `s.contains(t)`,
`s.starts_with(t)`, `s.ends_with(t)`, `s.find(t)`, `s.upper()`, `s.lower()`,
`s.trim()`, `s.replace(a, b)`, `s.repeat(n)`, `s.split(sep)`, `s.lines()`,
`s.char_at(i)`, `s.is_empty()`, `s.count(sub)`, `s.to_int()`, `s.to_float()`,
`chr(n)`. An `s.repeat(n)` result that is too large or cannot be allocated is a
catchable runtime error: the program prints `kode: runtime error: ...` and exits
1, instead of aborting.

## Lists and maps

`xs.sort()` (also `[bool]`), `xs.pop()`, `xs.clear()`, `xs.reverse()`,
`xs.contains(v)`,
`xs.index_of(v)`, `xs.insert(i, v)`, `xs.remove_at(i)`, `xs.first()`,
`xs.last()`, `words.join(sep)`, `m.remove(key)`, `m.values()`.

## Files, program, time

`read_file`, `write_file`, `read_dir`, `is_file`, `is_dir`, `args()`, `env`,
`exit`, `sleep`, `now_ms`, `exec(program, args, cwd)`.

## Modules

`json`, `http`, `fs`, `time`, `math` — see spec chapter 13.

## Web server

`serve(port, handler)`, `serve_tls(port, cert, key, handler)`, `Router()`,
`Request`, `Response`.

## PostgreSQL

`pg.connect`, `pg.exec`, `pg.query`, `pg.close`.

## JSON

`json_parse`, `json_stringify`, `json_obj`, `json_int`, `json_string`, etc.

## Math

`math.sqrt`, `math.abs`, `math.floor`, `math.ceil`, `math.round`, `math.pow`,
`math.min`, `math.max`, `math.sin`, `math.cos`, `math.tan`, `math.log`,
`math.exp`; constants `math.pi`, `math.e`.
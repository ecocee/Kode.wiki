<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Process and environment

## In this article

- [Program arguments](#program-arguments)
- [Environment](#environment)
- [Running programs](#running-programs)
- [Exit and timing](#exit-and-timing)
- [Module form](#module-form)

Kode can read arguments and environment, run other programs, sleep, and exit.

## Program arguments

`args()` returns program arguments: `kode run app.kode -- a b` gives `["a", "b"]`.
If an argument is not valid UTF-8, each invalid byte sequence becomes U+FFFD in
the returned string. The program does not abort. On the compiler's own command
line, a non-UTF-8 path is refused with a usage error (exit 2), not a panic.

## Environment

`env(name)` returns `string?` — the value of an environment variable, or `none`
when it is not set.

## Running programs

`exec(program, args, cwd)` runs a program without a shell and returns
`ProcessResult { code, stdout, stderr }`. An empty `cwd` inherits the current
directory. A program that cannot start raises an error; a non-zero exit is a
`code`, not an error.

## Exit and timing

- `exit(code)` — terminate the program with the given code.
- `sleep(ms)` — pause for the given number of milliseconds.
- `now_ms()` — current time in milliseconds.

## Module form

```
now = time.now_ms()
text = fs.read("notes.txt")
```

`time` module functions: `now_ms`, `sleep`. They map to `now_ms` and `sleep`.

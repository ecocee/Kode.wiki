<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Optionals and errors

## In this article

- [Optionals](#optionals)
- [Errors](#errors)

## Optionals

```kode
name: string? = none
score: int? = none
score = 5

print(name ?? "guest")      # a default
print(score == none, score!)
if score != none {
    print(score + 1)        # narrowed to int inside the branch
}
```

- `?.` reads a field only when the object is not none.
- `int?`, `float?` and `bool?` work as locals, fields, parameters and returns.
- Narrowing holds inside `if x != none { }`, inside `while x != none { }`,
  and after `if x == none { return }`. An assignment ends it.

## Errors

```kode
throw "boom"                            # an Error with a message
throw Error(message: "missing", code: 404)

try {
    might_fail()
} catch e {
    print(e.message, e.code)
} finally {
    print("always")                     # cleanup
}

v = might_fail() catch e { -1 }         # handle one expression
```

- An uncaught error leaves the function and ends the program with a message.
- Every diagnostic has a stable code; `kode explain E0220` shows it.
- Error codes are listed in [docs/errors/index.md](https://github.com/ecocee/Kode/blob/main/docs/errors/index.md).
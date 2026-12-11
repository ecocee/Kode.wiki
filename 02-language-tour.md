<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Language tour

## In this article

- [Values and types](#values-and-types)
- [Optionals](#optionals)
- [Lists, maps and slices](#lists-maps-and-slices)
- [Enums](#enums)
- [Functions, classes and interfaces](#functions-classes-and-interfaces)
- [Closures](#closures)
- [Tasks and channels](#tasks-and-channels)
- [Errors](#errors)
- [Generics](#generics)
- [Files and processes](#files-and-processes)
- [PostgreSQL](#postgresql)

A short walk through Kode. Each section links to a reference chapter.

## Values and types

```kode
n = 42                      # int (64-bit)
f = 3.5                     # float (64-bit)
ok = true                   # bool
s = "hi ${n}"               # string, with ${} interpolation
n: int = 0                  # a declared type, written once
mask = 0xff                 # base 2, 8, 16: 0b1010, 0o755, 0x6b
```

Types are `int`, `float`, `bool`, `string`, `bytes`, `[T]`, `{string: T}`,
classes, enums, interfaces, `Task<T>`, `Channel<T>`, `fn(T) -> R` and `T?`.

Numbers never convert on their own: use `int(x)` or `float(x)`.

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

`?.` reads a field only when the object is not none.

## Lists, maps and slices

```kode
xs = [1, 2, 3]
xs.add(10)
print(xs[0], xs.len(), len(xs))

part = xs[1..3]             # a copy: items 1 and 2
head = xs[..2]
tail = xs[2..]
inc = xs[0..=2]             # includes index 2

ages = {"asha": 30, "ravi": 25}
for k, v in ages { print(k, v) }   # insertion order
for i, x in xs { print(i, x) }
```

Maps always have string keys. Lists and maps are reference counted: `b = a`
shares one list.

## Enums

```kode
enum Color { Red, Green, Blue }

c = Color.Green
print(c)                    # Color.Green

match c {
    Color.Red => print("red")
    Color.Green => print("green")
    _ => print("other")
}
```

## Functions, classes and interfaces

```kode
fn add(a: int, b: int = 0) -> int {
    return a + b
}

fn double(n: int) -> int => n * 2

class User {
    name: string
    tags: [string] = []

    fn greet() -> string => "hi ${name}"
}

u = User(name: "Asha")
print(u.greet())
```

Classes are reference types. No inheritance: compose, or implement an interface.

## Closures

```kode
fn apply(f: fn(int) -> int, n: int) -> int => f(n)

f = double
add = |x: int| x + 10
print(apply(|x: int| x * x, 7))
```

## Tasks and channels

```kode
jobs: Channel<int> = channel()

fn produce(out: Channel<int>) {
    for i in 0..3 { send(out, i) }
}

t = spawn produce(jobs)
print(recv(jobs), recv(jobs), recv(jobs))
await t
close(jobs)
```

## Errors

```kode
throw "boom"

try {
    might_fail()
} catch e {
    print(e.message, e.code)
} finally {
    print("always")
}

v = might_fail() catch e { -1 }
```

## Generics

```kode
fn first<T>(xs: [T]) -> T? {
    if xs.len() == 0 { return none }
    return xs[0]
}

print(first([1, 2, 3]))     # 1
```

## Files and processes

```kode
text = read_file("notes.txt")
r = exec("/usr/bin/cc", ["-c", "main.s", "-o", "main.o"], "")
print(r.code, r.stdout, r.stderr)
```

## PostgreSQL

```kode
db = pg.connect("postgres://user:pass@127.0.0.1:5432/app?sslmode=disable")
rows = pg.query(db, "select id, name from t", [])
for row in rows["rows"].as_list() {
    print(row["id"].as_int())
}
pg.close(db)
```

See the [reference chapters](README) for the full rules.
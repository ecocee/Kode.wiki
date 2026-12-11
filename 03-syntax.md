<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Syntax

## In this article

- [Lexical rules](#lexical-rules)
- [Keywords](#keywords)
- [Operators](#operators)
- [Statements](#statements)
- [Expressions](#expressions)
- [Declarations](#declarations)
- [Classes and enums](#classes-and-enums)
- [Functions](#functions)
- [Imports](#imports)
- [Limits](#limits)

## Lexical rules

- Source files end in `.kode` and are UTF-8. A leading UTF-8 BOM is skipped;
  a BOM anywhere else is E0007.
- A statement ends at the end of the line. There are no semicolons (`;` is an
  error, E0007).
- `#` starts a comment to end of line.
- Indentation is not significant.

## Keywords

`fn`, `class`, `enum`, `interface`, `match`, `if`, `else`, `while`, `for`,
`in`, `return`, `throw`, `try`, `catch`, `finally`, `spawn`, `await`, `send`,
`recv`, `close`, `import`, `test`, `pub`, `none`, `and`, `or`, `not`, `true`,
`false`.

## Operators

From highest to lowest precedence:

| Level | Operators |
|---|---|
| postfix | `()`, `[]`, `.`, `?.`, `!` |
| unary | `-`, `not` |
| multiplicative | `*`, `/`, `%` |
| additive | `+`, `-` |
| shift | `<<`, `>>` |
| bitwise | `&`, `|`, `^` |
| comparison | `==`, `!=`, `<`, `>`, `<=`, `>=` |
| logical | `and`, `or` |
| range | `..`, `..=`, `..=` (inclusive) |
| assignment | `=`, `+=`, etc. |

Logical operators are words: `and`, `or`, `not`. `&&`, `||`, `!` are not
aliases.

## Statements

```kode
if score >= 90 {
    grade = "A"
} else if score >= 80 {
    grade = "B"
} else {
    grade = "C"
}

while n > 0 {
    n = n - 1
}

for i in 0..10 { print(i) }
for x in xs { print(x) }
for i, x in xs { print(i, x) }
for k, v in m { print(k, v) }
```

Blocks use `{ }`. There are no semicolons.

## Expressions

```kode
x = 1 + 2 * 3
s = "value is ${x}"
r = xs[0]
y = obj?.field
z = opt!
```

String interpolation uses `${}`. `?.` reads a field only when the object is
not none. `!` unwraps an optional.

## Declarations

```kode
x = 5                     # inferred type
x: int = 5                # declared type
const PI: float = 3.14    # constant
```

## Classes and enums

```kode
class User {
    name: string
    tags: [string] = []

    fn greet() -> string => "hi ${name}"
}

enum Color { Red, Green, Blue }
```

## Functions

```kode
fn add(a: int, b: int = 0) -> int {
    return a + b
}

fn double(n: int) -> int => n * 2
```

## Imports

```kode
import "lib/util"
import "utils/strings" as u
```

## Limits

Expressions and blocks nest at most 128 levels (E0118). A long `+` chain
counts one level per term.
<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Control flow

## In this article

- [if / else](#if-else)
- [while](#while)
- [for](#for)
- [match](#match)
- [Ranges](#ranges)
- [Logical operators](#logical-operators)

## if / else

```kode
if score >= 90 {
    grade = "A"
} else if score >= 80 {
    grade = "B"
} else {
    grade = "C"
}
```

## while

```kode
while n > 0 {
    n = n - 1
}
```

## for

```kode
for i in 0..10 { print(i) }          # range
for x in xs { print(x) }              # list
for i, x in xs { print(i, x) }       # index + value
for k, v in m { print(k, v) }         # map (insertion order)
```

## match

```kode
match c {
    Color.Red => print("red")
    Color.Green => print("green")
    _ => print("other")
}
```

`match` covers every case or ends with `_ =>` (E0224).

## Ranges

```kode
0..10          # 0 to 9
0..=10         # 0 to 10 (inclusive)
```

## Logical operators

The logical operators are words: `and`, `or`, `not`.

```kode
if a and b { ... }
if not done { ... }
```
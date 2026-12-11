<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Testing

## In this article

- [Test blocks](#test-blocks)
- [Assertions](#assertions)
- [Conformance](#conformance)
- [Leak checking](#leak-checking)

## Test blocks

```kode
test "addition" {
    assert add(1, 2) == 3
}
```

Run all tests:

```sh
kode test
```

## Assertions

Use `assert` for checks. A failing assertion stops the test and reports the
location.

## Conformance

The compiler's own suite lives in `tests/run-pass/` and `tests/compile-fail/`.
A run-pass program writes its expected output to a `.out` file; a compile-fail
program writes its expected error code to a `.err` file.

## Leak checking

Run with `KODE_LEAK_CHECK=1` to report leaks:

```sh
KODE_LEAK_CHECK=1 kode run app.kode
```
<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Getting started

## In this article

- [Install](#install)
- [First program](#first-program)
- [Build a binary](#build-a-binary)
- [Type check only](#type-check-only)
- [Format](#format)
- [Next steps](#next-steps)

## Install

**macOS or Linux** — one line in a terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/ecocee/Kode/main/setup.sh | sh
```

**Windows** — one line in PowerShell:

```powershell
irm https://raw.githubusercontent.com/ecocee/Kode/main/setup.ps1 | iex
```

Check the install with `kode doctor`.

## First program

Create `hello.kode`:

```kode
fn main() {
    print("Hello, Kode!")
}
```

Run it:

```sh
kode run hello.kode
```

Output:

```
Hello, Kode!
```

## Build a binary

```sh
kode build hello.kode
./hello
```

`kode build` produces one native executable. There is no VM and no runtime to
install beside it.

## Type check only

```sh
kode check hello.kode
kode check hello.kode --format=json   # for editors
```

## Format

```sh
kode fmt hello.kode
```

## Next steps

- Read the [language tour](02-language-tour).
- Try the [tutorials](17-tutorials).
- Look up shapes in the [cheat sheet](https://github.com/ecocee/Kode/blob/main/docs/cheatsheet.md).
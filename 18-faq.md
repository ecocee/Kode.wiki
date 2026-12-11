<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# FAQ

## In this article

- [Does Kode have a garbage collector?](#does-kode-have-a-garbage-collector)
- [Is there inheritance?](#is-there-inheritance)
- [Are strings mutable?](#are-strings-mutable)
- [Can I use `&&` and `||`?](#can-i-use-and)
- [Are there generics?](#are-there-generics)
- [Is there a package manager?](#is-there-a-package-manager)
- [What platforms are supported?](#what-platforms-are-supported)

## Does Kode have a garbage collector?

No. Memory is reference counted. The compiler inserts retain/release.

## Is there inheritance?

No. Compose objects, or implement an interface.

## Are strings mutable?

No. Strings are immutable. Use `StringBuilder` to build text.

## Can I use `&&` and `||`?

No. Use `and`, `or`, `not`.

## Are there generics?

Yes. `fn name<T>(...)`. See [Generics](11-generics).

## Is there a package manager?

`kode install` resolves path dependencies. A registry is not yet available.

## What platforms are supported?

macOS and Linux (x86-64, arm64). Windows is a preview target.
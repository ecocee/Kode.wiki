<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# FAQ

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
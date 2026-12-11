<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Modules and imports

## In this article

- [Files](#files)
- [Project layout](#project-layout)
- [kode.toml](#kode-toml)
- [Commands](#commands)
- [Visibility](#visibility)

## Files

```kode
import "lib/util"                # another file in this package
import "utils/strings" as u      # a dependency
```

## Project layout

```
kode.toml                    # [package] and [dependencies] with path
src/main.kode                # the program
kode.lock                    # resolved versions, written by kode install
```

## kode.toml

```toml
[package]
name = "myapp"
version = "0.1.0"
kode = "0.3"                 # compiler requirement, like go.mod

[dependencies]
utils = { path = "../utils" }
```

## Commands

```sh
kode install                 # resolve dependencies, write kode.lock
kode doctor                  # toolchain and package state
```

## Visibility

`pub` marks items exported from a module. `kode doc` generates HTML for `pub`
items.
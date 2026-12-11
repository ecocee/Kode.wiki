<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Tools

## In this article

- [Commands](#commands)
- [Environment](#environment)
- [Editors](#editors)

## Commands

```sh
kode run app.kode            # compile and run
kode check app.kode          # type check only
kode check app.kode --format=json
kode build app.kode          # standalone native binary
kode test                   # run test blocks
kode fmt app.kode           # format
kode doc src -o docs/api    # HTML reference for pub items
kode explain E0220          # show an error code
kode mir file.kode           # show compiled MIR
kode tokens / kode ast       # dumps
kode doctor                 # toolchain and package state
```

## Environment

- `KODE_LEAK_CHECK=1` — report leaks.
- `KODE_LEAK_CHECK=1 kode run ...` for leak checking.

## Editors

`kode check --format=json` gives structured diagnostics for editors. The
language server is `kode lsp`. See `docs/editors.md`.
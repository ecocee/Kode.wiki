<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Platform support

## In this article

- [Supported](#supported)
- [Installing](#installing)
- [Notes](#notes)

Kode compiles to a single native binary. There is no VM and no runtime to
install beside it.

## Supported

- **Linux** — x86_64 and aarch64. Released as a tarball and a `.deb`.
- **macOS** — Apple Silicon and Intel. Released as a `.dmg`.
- **Windows** — build path and CI job exist; a verified Windows release is
  pending before a download is offered.

## Installing

See [Getting started](01-getting-started) and [docs/install.md](https://github.com/ecocee/Kode/blob/main/docs/install.md)
for per-platform instructions.

## Notes

- `kode` is a single static binary; copy it anywhere on `PATH`.
- The language server (`kode lsp`) works on all supported platforms.
- TLS uses rustls, so no system OpenSSL is required.

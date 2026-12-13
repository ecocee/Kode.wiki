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

- **Linux** — x86_64 is released as a tarball and a `.deb`. aarch64 builds
  from source; no release asset is published.
- **macOS** — Apple Silicon (arm64) is released as a `.tar.gz`, ad-hoc signed.
  There is no `.dmg` and no Intel release asset; build Intel from source.
- **Windows** — x86_64 is a **preview** target. A CI-built `.tar.gz` and
  `Kode-Setup.exe` ship with each release. The published binary has not been run
  by hand on a Windows machine, and it is unsigned, so SmartScreen may warn.

## Installing

See [Getting started](01-getting-started) and
[docs/guides/install.md](https://github.com/ecocee/Kode/blob/main/docs/guides/install.md)
for per-platform instructions. The precise matrix, with how each claim was
checked, is in
[docs/reference/platforms.md](https://github.com/ecocee/Kode/blob/main/docs/reference/platforms.md).

## Notes

- `kode` is a single static binary; copy it anywhere on `PATH`.
- The language server (`kode lsp`) works on all supported platforms.
- TLS uses rustls, so no system OpenSSL is required.

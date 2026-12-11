<p align="center">
  <img src="banner.svg" alt="Kode" width="480" />
</p>

# Error codes

Kode uses stable diagnostic codes. Every error message starts with a code such as
`E0203`, and `kode explain E0203` prints the one-line explanation.

The full list lives in [docs/errors/index.md](https://github.com/ecocee/Kode/blob/main/docs/errors/index.md). Common groups:

- **E01xx** — syntax and parsing errors.
- **E02xx** — type and semantic errors (unknown name, wrong type, missing
  field, non-printable value).
- **E03xx** — feature not available (fixed-width integers, checked arithmetic).
- **E04xx** — package and module errors (missing manifest, version mismatch,
  duplicate package name).

`kode check` and `kode build` report these codes with file, line and column.
The language server reports the same codes for the open buffer.

For the formal list and the explanation text, see
[docs/errors/index.md](https://github.com/ecocee/Kode/blob/main/docs/errors/index.md).
